# CrossDesk 调研笔记（zpt 团队）

> 本目录是我们（zpt）对 [CrossDesk](https://github.com/kunkundi/crossdesk) 的调研与使用笔记，随代码一起放在 fork 的 `docs/zpt/` 下，方便后续自用与优化。

## 一句话结论

CrossDesk 是一款**跨平台远程桌面**（Windows / macOS / Linux / iOS / Android / 鸿蒙 + Web + 终端 CLI + AI Agent/MCP），基于 **MiniRTC / WebRTC**（libdatachannel + libnice），**GPL-3.0 开源**。它**已经有官方 DSH 插件（MCP 集成）并上架 [dshplugin.store](https://www.dshplugin.store/plugin/kunkundi/crossdesk)**，所以「变成你的插件」直接可用，也能 fork 后二次开发。

## 你关心的 4 个问题速览

| # | 问题 | 结论 |
|---|------|------|
| 1 | 能变成你的（DSH）插件吗？ | ✅ 已有官方 CrossDesk DSH 插件（MCP），`dsh plugin` 一条命令安装即可用；源码在 `apps/mcp`，可 fork 自研，详见 [01](01-dsh-plugin.md) |
| 2 | 详细使用方式 | 桌面 / 手机 / Web / CLI / MCP(Agent) 五种主控端 + 桌面墙 DeskHub，详见 [02](02-usage.md) |
| 3 | 所有通信方式 | 设备ID（云信令 + P2P/TURN）、IP 直连（LAN）、自托管信令、MCP 本地服务、可信设备配对，详见 [03](03-communication.md) |
| 4 | 其他关注点 | GPL-3.0 传染性、默认分支是 `mcp`、服务器成本、安全、局限与风险，详见 [04](04-notes.md) |

## 文档目录

- [01-能否做成 DSH 插件](01-dsh-plugin.md)
- [02-详细使用方式](02-usage.md)
- [03-通信方式与优化](03-communication.md)
- [04-其他关注点](04-notes.md)
- [05-安装到 DSH & 账号同步说明](05-install-and-sync.md)
- [06-自建服务操作手册](06-self-hosting.md)

## 仓库与分支约定

- 上游：[kunkundi/crossdesk](https://github.com/kunkundi/crossdesk)（默认分支 **`mcp`**，注意不是 `main`/`master`）
- 我们的 fork：[Zpt-a/crossdesk](https://github.com/Zpt-a/crossdesk)
- 分支策略（**不污染 `mcp`**）：
  - `mcp`：上游镜像，保持干净，只从上游同步
  - `daily`：我们的日常使用分支（文档、配置、常用改动）
  - `dev`：开发分支，从 `daily` 切出，日常开发在这里做，成熟后合回 `daily`

## 元信息

- 调研时间：2026-12-02
- 依据源码提交：`57208a45 [feat] add incoming connection history and a direction switch`（`mcp` 分支）
- 上游 star：约 1.0 万；主语言：C++；构建：xmake；GUI：Slint
- 未初始化 submodule：`deps/submodules/minirtc`（构建前需 `git submodule update --init --recursive`）
