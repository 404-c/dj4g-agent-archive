# 个人自用声明与来源

本项目是作者**个人自用**的分支自用版，不是上游官方发布，不对外提供商业分发或兼容承诺。

- **用途**：仅用于作者本人的 OpenWrt 路由器 + 大疆 4G 模块 + AirSIM 客户端这一套自建设备；
- **性质**：设备端源码是 [AirSIM for MU300](https://github.com/kai-wu-cortex/airsim-mu300)
  与 [AirSIM](https://github.com/kai-wu-cortex/AirSIM) 公开源码的分支自用版，本仓库只是它的
  文档与部署说明；对上游代码的修改只服务于本机部署；
- **不背书**：不代表任何上游项目、商标或官方渠道，不得暗示官方认可；
- **可撤回**：若上游作者提出要求，可随时停止分发/删除；
- **非商业**：作者本人不以此牟利。AirSIM 采用 PolyForm Noncommercial 1.0.0（**源可用，不是 OSI 开源**），
  商业使用需按上游许可另行取得授权；非商业转发/引用请保留 LICENSE、NOTICE 与第三方许可文本。

## 设备端源码

- 自用分支：<https://github.com/404-c/airsim-mu300-dj4g>
- 其中包含的上游快照、补丁、依赖哈希见该仓库的 `SOURCES.md`、`FORK-NOTICE.md`、
  `third_party/sources.lock.json`。

## 用到的上游项目与来源

| 上游项目 | 来源 | 许可证 | 本项目用它做什么 |
| --- | --- | --- | --- |
| AirSIM（iOS/Android 客户端 + Agent） | <https://github.com/kai-wu-cortex/AirSIM> | PolyForm Noncommercial 1.0.0 | iPhone 端 CallKit/PushKit、VoWLAN 协议、设备端 Agent 基线 |
| AirSIM for MU300 | <https://github.com/kai-wu-cortex/airsim-mu300> | PolyForm Noncommercial 1.0.0 | 自用分支的直接上游（OpenWrt/LuCI/音频/恢复） |
| mu300-linux | <https://github.com/dikeckaan/mu300-linux> | 以上游仓库声明为准 | 模块的 Linux/OpenWrt 平台、AT、短信服务 |
| mu300-audio | <https://github.com/dikeckaan/mu300-audio> | 内核模块 GPL-2.0；脚本/工具 MIT | 音频内核模块与工具（源码镜像保留归属） |
| DSP 固件 | <https://github.com/dikeckaan/mu300-audio-firmware> | 上游未声明（保留所有权利） | 仅缺失时按固定哈希回退，不在本项目授权范围 |
| 随行号（Suixinghao） | 上游项目 `deploy/unraid/`（MIT） | MIT | QDC507 语音路由助手脚本；模组侧厂商二进制单独说明 |
| OpenWrt | <https://openwrt.org> | GPL-2.0 及混合 | 运行平台（procd、rpcd、uclient、防火墙） |
| LuCI | <https://github.com/openwrt/luci> | Apache-2.0 | Web 管理框架 |
| alsa-lib / alsa-utils | <https://www.alsa-project.org> | LGPL-2.1+ / GPL-2.0+ | PCM 采集/播放 |
| Go 标准库与依赖 | 见 `go.mod` / `vendor/modules.txt` | BSD/MIT/Apache 等 | Agent 运行时 |
| Tailscale（可选） | <https://tailscale.com> | BSD-3-Clause | 可选配对/管理链路，不内嵌 |

完整清单与依赖许可证见 [THIRD_PARTY.md](THIRD_PARTY.md)。
