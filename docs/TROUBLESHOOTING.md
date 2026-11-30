# 排障与已知边界

现场先分清四层：**模块（AT/QMI）→ 音频（UAC）→ Agent（控制面）→ App（CallKit）**。
不要用“能上网”或“AirSIM 显示在线”替代任何一层。

## 0. 三条命令先看全局

```sh
# 1) Agent 状态（模块、信号、通话、音频）
curl -s http://127.0.0.1:7581/status

# 2) 服务是否都起来
logread | grep -E "voice server|airsim-tls|DJ4G|airsim-agent" | tail -30

# 3) 端口
netstat -tlnp | grep -E "8581|8582|9544|19446|8575"
```

App 的「Verbose 调试 → 手动读取安卓日志」读的就是 `/api/debug`，能拿到设备侧事件（`agent_events`）。

## 1. 来电不显示 / 推送不到

按顺序查：

1. 设备是否认为有新来电：`logread | grep 来电` 或 `/api/debug` 里 `voice/event 来电`；
2. 是否发出推送：`logread | grep "call push"`，失败会有 `call push attempt ... failed/rejected`；
3. 推送注册是否有效：`/api/push/status`，Relay 地址与 token 是否过期；
4. 手机侧是否收到 PushKit：App verbose 里 `收到 PushKit 来电` → `CallKit 系统来电上报成功`；
5. 如果前一通来电一直响着（没人接/拒接丢失），线路被占，后续来电可能不推送——这是已知边界，见第 4 节。

常见原因：Relay 地址填错、设备时间不对（推送过期）、上一通未结束、模块无 VoLTE。

## 2. 拒接/挂断没反应

看设备端有没有收到请求：

```sh
logread | grep "POST /api/calls/reject"
# 有 start 且 -> 200：请求到了并执行（可能带 client-gone）
# 完全没有：请求没到设备，看 App 侧
```

- 有 `start ... -> 200 (client-gone)`：App 在命令执行后断开了，但**命令已生效**；
- 没有 `start`：请求没离开手机。锁屏/蜂窝下 iOS 会在 CallKit 结束后很快挂起 App，App 的网络层来不及发出——这是 App 侧问题，设备端收不到就无从执行（上游 issue #57）。

## 3. CallKit 报错 2 / 4 / 5

| 错误 | 含义 | 处理 |
| --- | --- | --- |
| `incomingcall 2` | 同一 UUID 重复上报来电 | 检查是否两条来电推送（集成版已合并为一条）；App 侧也可能重复上报 |
| `requesttransaction 4` | 事务的 UUID 已不存在 | App 本地状态问题；拒接请求可能仍已发出 |
| `requesttransaction 5` | 用已存在的 UUID 发起通话 | 多出现在接听路径；设备端没有收到 answer 就说明是 App 本地失败 |

设备侧能做的：`/api/calls/resolve` 支持 `local:` 展示身份并返回 200，避免 App 因 409 二次上报；
日志里出现 `resolve ...: bound to active ringing incoming call` 表示绑定成功。

## 4. 来电一直响、线路被占

- 设备端不会自动挂断（按需求移除）；没人处理时呼叫方会一直听回铃，直到他自己挂断或运营商超时；
- 这期间线路被占，后续来电可能不显示/不推送；
- 处理：接到就接/拒；或重启服务释放（会结束当前通话，谨慎）。

## 5. 早期媒体：没声音 / 满幅噪声 / 提示音不对

- 确认预热是否发生：`logread | grep "\[early\]"`，正常应有 `grant issued` / `reuse prewarmed capture`；
- 满幅噪声：检查 `downlink_peak` 是否 32768；这类帧会被噪声门控替换为静音，若仍出现说明预热接管时序异常；
- 无声：检查 PCM 桥是否在跑（`[pcm] call active`）、UAC 设备名是否正确、增益是否被设为 0；
- 提示音只在接通前下行，接通后由通话音频接管；本地回铃音已移除。

## 6. 接通后没声音 / 只有一边有声

1. 看 `MEDIA_STATISTICS`：`downlink_bytes`/`uplink_bytes` 是否增长；
2. 检查音频路由（听筒/扬声器/蓝牙）与麦克风权限；
3. 检查上下行增益（LuCI → 外观与设置 → 通话音量），默认 0 dB / 8 dB；
4. 云端模式检查媒体 WS 是否连上、缓冲协商是否匹配；
5. App 侧音频引擎失败（日志 `START_ENGINE` 错误、`没有可用的麦克风输入设备`）属于客户端，重启 App 或切换扬声器重试。

## 7. 短信

- 收不到：`logread | grep -E "CMGF|CPMS|sms"`，确认模块短信模式与存储；原生目录缺失时走 E5 JSON 收件库回退；
- 重复：按模块索引去重，确认（ack）后删除模块副本；模块副本已不存在时按内存记录删除；
- 发送失败：先确认工具形态（stdin vs 位置参数）；未知结果不要换模式重发，避免重复发送。

## 8. 配对失败

- 端口：局域网 8581（配对 8580），公网 9543/9544；确认防火墙放行；
- 证书：公网直连必须证书有效（自签需在手机信任）；
- 时间：签名窗口 ±30s，设备与手机时间偏差大会 401；
- 配对码：一次性、有有效期，重新生成即可；
- 已配对设备可在 LuCI 查看指纹并移除。

## 9. 网络切换后控制超时

- 已在 TLS 前端禁用 HTTP/2、控制端口保持 keep-alive，并把控制 POST 与客户端连接解绑；
- 若仍超时，看设备端是否出现 `start`：没有就是请求没到（客户端网络栈），有就是设备/代理侧，继续看 `->` 耗时；
- 长轮询（`/api/calls/events`、`/api/events`）本身会占连接，属正常。

## 10. 升级/回退

```sh
md5sum /root/DJ4G-Agent            # 确认当前版本
cp /root/DJ4G-Agent /root/DJ4G-Agent.bak
# 替换后
/etc/init.d/DJ4G-Agent restart
```

重启后确认 `/status`、`voice server`、`airsim-tls` 三处日志；历史 revision 会被持久化，不会回退。

## 11. 已知边界

- **音频**：本设备（Xiaomi BE10000）用 USB UAC + QDC507 助手，不使用 U30 Air 的专用音频扩展；换内核需重新验证 USB 声卡/串口与通话；
- **DSP 固件**：上游未声明许可，仓库只做固定哈希的离线回退，不主张授权；
- **锁屏拒接/接听**：受 iOS 挂起与 App CallKit 事务限制，设备端无法修复（issue #57）；
- **多运营商/多硬件**：仅参考平台完成过真机验证，其他组合需按 `HARDWARE_ADAPTATION.md` 重新验收；
- **隐私**：日志与发布物不得包含号码、短信正文、密钥；排障时注意脱敏。

## 12. 纯 UAC 模式（实验）

**结论**：已接通通话双向有声；但**接通前提示音（空号/忙音/被挂断）听不到**——QDC507 这版固件只把早期媒体放在厂商内部路由里。
日常使用请保持默认厂商路由；纯 UAC 只适合“能接通、不需要提示音”的场景（例如没有 adb 的主机）。

`AIRSIM_AUDIO_BACKEND=uac` 的行为：

- 音频只走 `/dev/snd` 的标准 USB 音频（`hw:CARD=Baiwang`，宿主内核需 `snd-usb-audio`）；
- **不再** adb 进模组、不推 `qdc507_*.ko`/`mavo-pcm-bridge`、不跑 `module-route.sh`，也不检查 qdc507 助手；
- 默认**不开启**：只设 `AIRSIM_QDC507_UAC=1` 仍是原来的厂商路由路径（已验证）。

开启方式（设备上）：

```sh
# 编辑 /etc/init.d/DJ4G-Agent 的 procd_set_param env，追加一项：
#   AIRSIM_AUDIO_BACKEND=uac
/etc/init.d/DJ4G-Agent restart
logread | grep "audio backend=uac"
```

实测结果（2026-11-30）：

| 场景 | 结果 |
| --- | --- |
| 拨 10086，接通后 | ✅ 双向有声（对方能听到本机，本机也能听到对方） |
| 拨本机号码 / 空号 | ❌ 没有提示音 |
| 对方挂断 | ❌ 没有忙音/提示 |

设备日志显示早期媒体会话确实建立了（`[early] reuse prewarmed capture`），但 App 侧同一时间 `downlink_peak=0`——采到的是静音。

为什么不能靠 UAC 解决：模块 `f_audio` 打开后 adbd 会被隐藏，主机侧无法用 adb 把厂商路由停掉；设备上还有每 2 分钟一次的
`airsim-ensure-voice-route.sh` 会在 adb 可见时重建路由。也就是说这台设备上“纯 UAC”并不能真正脱离厂商路由，
测试时路由一直在，早期媒体仍然只走厂商路径。

如果你仍要验证自己的硬件：

1. 先确认 `arecord -D hw:CARD=Baiwang,DEV=0` 能录到声音；
2. 拨 10086 接听，确认双向有声、`MEDIA_STATISTICS` 的 `downlink_bytes`/`uplink_bytes` 都在增长；
3. 早期媒体在当前固件下**预期仍为空**；若你的固件能在 UAC 上承载接通前音频，这一项才算通过。

出现“有提示音、通话没声/单向”说明 UAC 节点只承载了早期媒体、没承载通话音频，同样属于固件边界，改回默认即可
（删掉 `AIRSIM_AUDIO_BACKEND`，不影响已验证路径）。
