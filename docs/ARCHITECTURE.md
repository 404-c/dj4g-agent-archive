# 架构与数据流

本文说明 DJ-4G Agent 在设备端的组成、端口、协议与关键状态机。实现以 `cmd/airsim-integrated`（集成版单进程）为准；
`components/` 下是同一套能力的独立组件版本，供拆分部署或对照排查。

## 1. 组件

| 组件 | 集成版位置 | 职责 |
| --- | --- | --- |
| 模块 Agent | 进程内 | 串口 AT/URC、短信、QMI VoLTE、通话状态（CLCC） |
| 语音服务（mu300voice） | `:8575`（127.0.0.1） | 拨号/接听/挂断、早期媒体、PCM 启停 |
| App 协议桥 | `:8581` | `/api/calls/*`、`/api/sms/*`、签名校验、会话 |
| PCM 桥 | `:8582` | 音频采集/播放（App 侧 8 kHz；默认厂商路由内部 48k/16k 采集后重采样），增益与录音 |
| TLS 前端 | `:9543/:9544/:9545` | 公网直连入口，反向代理到 8580/8581/8582 |
| Relay/云端 | `:19446` | 命令通道、状态心跳、媒体 WS、推送 |
| 录音服务 | `:8790` | 录音列表/试听/下载（token 保护） |
| LuCI 插件 | `/www/luci-static/...` | 状态看板、配对、短信、录音、设置 |

## 2. 三种控制链路

```
① 局域网 VoWLAN      iPhone ──(mDNS/固定 IP)──▶ :8581 / :8582
② 公网 TLS 直连      iPhone ──TLS──▶ :9544 ──▶ 192.168.31.1:8581（媒体 :9545 ──▶ :8582）
③ 云端 Relay         iPhone ──HTTPS──▶ Relay ──命令/事件──▶ 设备 :19446（媒体走 WSS）
```

客户端会按网络变化在 ①/②/③ 之间切换；设备端三种入口最终都落到同一套 `/api/calls/*` 处理与同一个通话簿。

## 3. 控制 API（App 协议）

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/api/calls/status` | 当前通话 + 历史 + revision |
| GET | `/api/calls/events?after=` | 通话事件长轮询 |
| POST | `/api/calls/resolve` | 推送来电身份绑定（含 `local:` 展示身份） |
| POST | `/api/calls/dial` / `answer` / `reject` / `hangup` / `dtmf` | 通话控制 |
| POST | `/api/calls/audio/host/warmup` / `register` | 接听前预热、音频宿主登记 |
| GET/POST | `/api/sms`、`/api/sms/ack`、`/api/sms/send` | 短信 |
| POST | `/api/push/register`、`/api/push/mode` | 推送注册与模式 |
| GET | `/api/events` | Agent 事件长轮询（调试/状态） |
| GET | `/api/debug?after=&limit=` | App「Verbose 调试」读取设备事件 |

**签名**：请求头 `X-AirSIM-VoWLAN-Version: 1`、`-Nonce`、`-Timestamp`、`-Signature`。
签名内容为 `METHOD\nPATH\nsha256(body)\nts\nnonce` 的 HMAC-SHA256；时间戳窗口 ±30s，nonce 进重放缓存（约 61s）。
校验失败一律 401，不区分“没带”和“签名错”。

## 4. 通话身份

- 设备侧 call id：`mu300-at<slot>-<毫秒时间戳>-<seq>`，由通话簿在发现新通话时生成，**贯穿通话生命周期不变**；
- App 侧展示身份：`local:<base64(agent_id)>:<generation>:<uuid>`，只在客户端内部使用；
- `/api/calls/resolve` 的匹配顺序：
  1. 与设备 call id 完全一致 → 200；
  2. `local:` 形式 → 解出 agent，校验归属后按**当前唯一响铃来电**绑定（1.5s 内重查 CLCC，多通不猜）；
  3. 其余 → 409（`call not found` / `call identity mismatch`）。
- 通话簿：CLCC 每 2s 刷新；用户显式挂断后 `forceEnd` 立即落终态；缺失确认窗口 = 振铃 10s / 已接通 4s，避免 AT 瞬时失败造成假结束。

## 5. 语音与早期媒体

设备端有两条音频后端，默认走第一条：

```
① 默认（厂商路由，已验证）
   运营商 ──VoLTE──▶ 模组(Android 3.18.44)
        ──adb/mavo-pcm-bridge──▶ qdc507pcm / usb-audio ──▶ PCM 桥(:8582) ──▶ App(8 kHz)
② 纯 UAC（实验，AIRSIM_AUDIO_BACKEND=uac）
   运营商 ──VoLTE──▶ 模组 ──标准 USB 音频(/dev/snd, Baiwang)──▶ PCM 桥 ──▶ App(8 kHz)
```

- 默认路径需要 adb 与模组侧路由助手，**接通前提示音**（空号/忙/被挂断）也从这条路走；
- 纯 UAC 路径不碰 adb/驱动，但实测**只能承载已接通的通话音频**，早期媒体为静音（模组固件限制）；
- 接通前（早期媒体）只下行转发运营商提示音；未接通不发计时、不上行；
- 预热（prewarm）在拨号/来电时启动，接管时排空旧帧，避免“提示音变杂音/满幅噪声”；
- 下行 -12 dB 衰减用于通话音量平衡（可通过 LuCI 的 0～12 dB 增益覆盖）；
- 录音分三段：`*-out-*.wav`（混音）、`-remote`（对方）、`-local`（自己），按天归档到 `/opt/airsim/recordings/`。

## 6. 推送与 CallKit

```
新来电 → 通话簿生成 call id → POST <relay>/v2/events/call
      → Relay → APNs(VoIP) → iPhone PushKit → CallKit 上报
```

- 集成版**只保留设备端一条来电推送**；云端 agent 从 Android/Telecom 侧再推一次会产生第二个 `call_uuid`，
  客户端会二次上报 CallKit（`incomingcall 2`）并引发出按钮 `requesttransaction 4/5`；
- 推送去重键是 call id，失败可重试；
- App 的 `resolve` 用于把推送身份绑定到设备通话；绑定成功后才有 `PUSH_IDENTITY_BOUND`。

## 7. 云端 Relay

- 设备主动连 Relay：命令通道（WebSocket + 轮询兜底）、状态心跳、媒体 WS；
- 命令带 `command_id`、过期时间与归属校验；重复/迟到命令按幂等或拒绝处理；
- 云端媒体：WSS ⇄ PCM 桥，支持 240/480/720/960 ms 缓冲协商与重连清空。

## 8. TLS 前端（公网直连）

- 9543 配对、9544 控制、9545 媒体；反向代理固定从 `192.168.31.1` 出站，复用网关的私网配对校验；
- 控制端口禁用 HTTP/2（避免网络切换后把控制 POST 复用到失效连接）；
- 控制类 POST **与客户端连接解绑**：先读完小请求体，再用 `WithoutCancel`+30s 上限转发。
  这样 App 在命令到达后被 iOS 挂起（`client-gone`）也不会撤销已经到达的拒接/挂断；
- 证书热加载：默认 `/etc/ssl/acme/<域名>.fullchain.crt` + `.key`，可用 `AIRSIM_TLS_CERT` / `AIRSIM_TLS_KEY` 覆盖；
  Relay 侧证书用 `AIRSIM_RELAY_TLS_CERT` / `AIRSIM_RELAY_TLS_KEY`。
- 出站源地址固定为 `192.168.31.1`（代码常量，换网段需改 `front.go` 的 `lanIP`）。

## 9. 短信

- 收：优先文本模式（`CMGF=1` + `CSCS`），兼容 PDU 与既有 E5 JSON 收件库；按模块存储索引去重、确认后删除；
- 发：文本模式与 stdin/位置参数两种工具形态兼容；失败不盲目换模式重发；
- App 侧走 `/api/sms`、`/api/sms/ack`，与通话共用签名与 agent 归属。

## 10. 状态与落盘

| 路径 | 内容 |
| --- | --- |
| `/opt/airsim/data` | 配对、推送注册、云端媒体凭据等 |
| `/opt/airsim/recordings/<date>/` | 录音 |
| `/var/lib/mu300voice.revbase` | 事件 revision 基线（重启后保持单调） |
| `/run/airsim-*` | 运行时标记（answer source、cloud media 凭据、音频宿主） |

## 11. 失败与恢复原则

- **查询失败不等于挂断**：AT/CLCC 瞬时忙不写假 ended；
- **命令幂等**：同一 call id 的重复 answer/reject 返回成功或 `already_ended`，不让客户端回滚；
- **不猜身份**：resolve 只在一通响铃来电时绑定，多通保持 409；
- **不静默改状态**：云端/局域网双通道重复命令以“已到即成功”收敛，不重复执行 AT；
- **日志不留隐私**：号码、短信正文、token、私钥不写入 verbose 或系统日志。
