# 第三方组件与许可证

本项目是 AirSIM 的衍生集成，自身以 **PolyForm Noncommercial License 1.0.0** 发布（源可用，**不是 OSI 开源**）。
下面列出运行、构建或参考时用到的项目。各项目的权利归原作者；许可证以其仓库为准，
发布包内保留原始 LICENSE/NOTICE 文本与依赖许可证（`/usr/share/doc/airsim/dependency-licenses/`）。

> 说明：本表用于归属与合规，不构成对任何项目的官方背书，也不改变任何上游许可。
> 本项目是**个人自用分支自用版**（见 [FORK-NOTICE.md](FORK-NOTICE.md)），设备端源码基于下列上游的公开源码；
> 作者本人仅在自己的设备上非商业使用。

## 核心依赖

| 项目 | 链接 | 许可证 | 用途 |
| --- | --- | --- | --- |
| AirSIM（iOS/Android 客户端 + Agent） | <https://github.com/kai-wu-cortex/AirSIM> | PolyForm Noncommercial 1.0.0 | 客户端、CallKit/VoWLAN 协议、上游 Agent 基线（固定 commit，见 `SOURCES.md`） |
| AirSIM for MU300（本集成上游） | <https://github.com/kai-wu-cortex/airsim-mu300> | PolyForm Noncommercial 1.0.0 | OpenWrt 集成、LuCI 插件、音频与恢复流程 |
| mu300-linux | <https://github.com/dikeckaan/mu300-linux> | 以上游仓库声明为准 | 模块的 Linux/OpenWrt 平台、AT、短信服务；只依赖已安装服务，不分发完整系统镜像 |
| mu300-audio | <https://github.com/dikeckaan/mu300-audio> | 内核模块 GPL-2.0；脚本/工具 MIT | U30 Air 的音频内核模块与工具（上游组件；本设备 BE10000 不使用）；源码镜像保留原始归属 |
| mu300-audio-firmware（DSP 固件） | <https://github.com/dikeckaan/mu300-audio-firmware> | 上游未声明（保留所有权利） | 仅在缺失时按固定 SHA-256 离线回退，**不在本项目的 PolyForm/GPL/MIT 授权范围内** |
| 随行号（Suixinghao）语音路由助手 | 上游项目 `deploy/unraid/`（MIT, Copyright 2026 Suixinghao contributors） | MIT | QDC507 路由脚本与 host 侧助手；设备端仓库 `third_party/qdc507-tools/` 原样保留并附哈希 |
| 模组侧厂商二进制（qdc507_aprv3.ko / qdc507_voice.ko / mavo-pcm-bridge.armv7） | 随行号部署的模组 assets（模组内核 3.18.44） | 上游未提供源码/许可声明 | 仅由路由脚本按哈希推送到模组；不在本项目授权范围内 |
| e5-linux（短信收件库兼容） | <https://github.com/sprd-linux-devs/e5-linux> | 以上游仓库声明为准 | 只做 JSON 收件库格式兼容读取，不重新分发 |
| OpenWrt | <https://openwrt.org> / <https://github.com/openwrt/openwrt> | GPL-2.0 及混合许可 | 运行平台、procd、rpcd、uclient、防火墙等 |
| LuCI | <https://github.com/openwrt/luci> | Apache-2.0 | Web 管理界面框架 |
| alsa-lib 1.2.11 | <https://www.alsa-project.org> | LGPL-2.1-or-later | PCM 采集/播放 |
| alsa-utils 1.2.11 | <https://www.alsa-project.org> | GPL-2.0-or-later | `arecord`/`aplay` 等工具 |
| Go 标准库 / 工具链 | <https://go.dev> | BSD-3-Clause | 编译与运行时 |

## Go 依赖（vendor 固定）

| 模块 | 许可证 | 用途 |
| --- | --- | --- |
| `github.com/gorilla/websocket` | BSD-2-Clause | 云端媒体/命令 WebSocket |
| `github.com/grandcat/zeroconf` | MIT（见仓库 LICENSE） | 局域网 mDNS 发现 |
| `github.com/warthog618/sms` | MIT | 短信 PDU 解析（兼容路径） |
| `github.com/cenkalti/backoff` | MIT | 重试退避 |
| `github.com/damonto/euicc-go` | MIT | eSIM/LPA 相关能力 |
| `github.com/damonto/wwan-go` | MIT | WWAN/调制解调器辅助 |
| `github.com/miekg/dns` | BSD-3-Clause | DNS 解析辅助 |
| `github.com/sirupsen/logrus` | MIT | 日志 |
| `github.com/vishvananda/netns` | Apache-2.0 | 网络命名空间 |
| `github.com/iniwex5/netlink` | Apache-2.0（`vishvananda/netlink` 分支，见 vendor） | 网络链路事件 |
| `github.com/iniwex5/quectel-qmi-go` | MIT | QMI/VoLTE 控制 |
| `go.uber.org/zap` / `zap` 依赖（`multierr`、`yaml`） | MIT / MIT / 见仓库 | 结构化日志与配置 |
| `golang.org/x/{mod,net,sync,sys,tools}` | BSD-3-Clause | 标准库扩展 |

> 精确版本以 `go.mod`/`go.sum` 与 `vendor/modules.txt` 为准；发布包内附各模块 LICENSE/NOTICE。

## 可选、不随仓库分发的服务

| 服务 | 链接 | 许可证 | 说明 |
| --- | --- | --- | --- |
| Tailscale | <https://tailscale.com> | BSD-3-Clause | 可选的配对/远程管理链路；不内嵌、不改防火墙 |
| Cloudflare DDNS 脚本 | OpenWrt `ddns-scripts` 包 | GPL-2.0 | 可选，用于公网直连的域名更新 |
| Relay 服务端 | AirSIM 仓库 `push-relay-worker/` | PolyForm Noncommercial 1.0.0 | 自建 Relay 时部署，属于 AirSIM 上游 |

## 未使用 / 未捆绑

- 本仓库不分发 Android APK、完整 OpenWrt 系统镜像、内核或 DSP 固件二进制；
- 不捆绑第三方 UI 主题（LuCI 主题按各自项目许可单独安装）；
- 不在本仓库内嵌任何商业服务或闭源驱动。

## 合规提示

1. 二次分发时必须保留：本项目的 LICENSE/NOTICE、上游 AirSIM 的 LICENSE/NOTICE、`dependency-licenses/`；
2. 修改 GPL/LGPL 组件并分发二进制时，需按相应许可证提供对应源码；
3. DSP 固件上游未声明许可，**不要**把它计入本项目的授权范围；
4. 商业使用本集成或基于它提供服务，需先取得 AirSIM 版权方书面许可。
