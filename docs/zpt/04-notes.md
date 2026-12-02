# 04 · 其他关注点

## 1. 许可证：GPL-3.0-only（重要）

- 源码 GPL-3.0；**只要「分发」修改版（对外提供），就必须以 GPL 开源整个衍生作品**。自用 / 内部使用不受限。
- 如果我们改完只想自己用（不发布），无强制开源义务；一旦对外发二进制，需附源码或书面 offer 源码。

## 2. 技术栈与仓库结构

- 语言 C++，构建 xmake，GUI Slint；传输层 MiniRTC（依赖 libdatachannel、libnice）。
- 目录：`apps/`（desktop / ios / android / harmony / cli / mcp）、`docs/`、`libs/`、`deps/submodules/minirtc`（submodule，构建前 `git submodule update --init --recursive`）。
- 默认分支是 **`mcp`**（不是 main/master），同步上游、发 PR 都以它为准。

## 3. 服务器成本 /「免费还剩什么」

- 官方提供信令 + TURN 中继；P2P 能通时走直连（省服务器），打不通才走 TURN（耗服务器带宽）。
- 自托管：crossdesk-server + crossdesk-web-client，一台 VPS 即可，隐私与成本可控。这也是它与商业远程（向日葵/UU 收费）相比的核心差异点。

## 4. 安全要点

- 传输加密：原生走 DTLS + SRTP；但 ID 模式存在旧端兼容分支（可能部分明文），尽量都用新版客户端。
- IP 直连密码：Argon2id，带限流（20/5 次，900 秒冷却）。
- 身份：Ed25519 私钥 + 挑战签名，设备 ID 与私钥绑定（重装前记得备份 `identity.json` 和可信名单，否则要重新配对）。
- 可信设备：默认关闭，建议公网场景开启。

## 5. 与向日葵 / UU 远程的定位

- CrossDesk：开源、可自托管、跨平台广（含 Web/CLI/MCP）、无强制订阅；但成熟度、商业支持、移动端被控能力（手机不能当被控端）、易用性略逊。
- 适合：技术向用户、想自托管 / 接 AI Agent / 二次开发的场景。

## 6. 局限与风险（调研时点）

- 手机（iOS/Android/鸿蒙）**只能主控，不能当被控端**。
- CLI 不支持 IP 直连、音频、文件、剪贴板、可信设备。
- MCP 暂不支持可信设备配对。
- 鸿蒙仍标注「开发中」。
- 上游迭代快（一天多版），文档与界面以所用版本为准。

## 7. 其他

- 隐私政策：`PRIVACY.md`；官方 Windows 包经 SignPath.io 签名。
- 赞助：Ko-fi / GitHub Sponsors / 爱发电；有 API 中转赞助商（华龙算力）。
- 反馈：桌面端「主菜单 → 反馈与建议」导出诊断日志。
