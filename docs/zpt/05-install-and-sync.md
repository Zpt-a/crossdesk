# 05 · 安装到 DSH & 账号同步说明

> 本机已按官方方式装好，本页同时给出「另一台电脑」的完整步骤，并回答「同一个账号能否同步」。

## 一、本机安装（已完成，作为记录）

- 环境：DeepSeek Harness 桌面版 **0.2.2-rc.5**，profile = `desktop`。
- 安装包：**`@chunkdash/crossdesk-mcp@0.2.0`**（npm 上的官方 DSH bundle，GPL-3.0，`engines.dsh: >=0.2.2-rc.1 <0.3.0`，与本机版本匹配）。
- 安装方式（二者等价）：
  1. **CLI**（本质是把参数转发给 profile 目录里的 pnpm）：
     ```sh
     dsh plugin --profile desktop add @chunkdash/crossdesk-mcp
     ```
  2. **插件页面**：Plugins → Add plugin → 安装 `@chunkdash/crossdesk-mcp`（或选本地 `.tgz`）。
- 原生程序：Windows 的 `@chunkdash/crossdesk-cli-windows-x64` 会作为 optionalDependency **自动带下**，无需 C++ 工具链。
- 验证结果：
  - 插件挂载为 `include:crossdesk`（`@chunkdash/crossdesk-mcp`）。
  - 对话里出现一整套 `mcp__crossdesk__*` 工具（截图、键鼠、剪贴板、文件传输、多显示器、音频、解锁等）。
  - 说「**打开 CrossDesk，让我选择远程电脑**」会在右侧出现设备连接面板。

## 二、另一台电脑的完整步骤

1. 在另一台电脑安装 **DeepSeek Harness 桌面版**（官网下载，登录你的账号）。
2. 打开终端，执行（或走插件页面）：
   ```sh
   dsh plugin --profile desktop add @chunkdash/crossdesk-mcp
   ```
   - 若系统提示找不到 `dsh`，Windows 下它是 `D:\application\deepseekHarness\resources\runtime\cli\bin\dsh.cmd`；macOS 下是 `/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh`（按实际安装位置）。
3. 重启 Harness（或等 HMR），在「插件」页确认 CrossDesk 已启用。
4. 在**被控的那台电脑**上装并运行 [CrossDesk 桌面客户端](https://www.crossdesk.cn/)，记下它的 9 位设备 ID 与密码。
5. 回到主控电脑的对话里说「打开 CrossDesk」，在右侧面板输入设备 ID + 密码 → 选授权范围（仅查看 / 允许操作）→ 授权并连接。

> 更新到新版：重新执行 `dsh plugin --profile desktop add @chunkdash/crossdesk-mcp` 即可；卸载用 `dsh plugin --profile desktop remove @chunkdash/crossdesk-mcp`。

## 三、同一个账号能同步吗？

**结论：插件本身不随账号同步，每台电脑都要单独装一次。**

- DSH 的插件是**按 profile 装在本机**的：安装动作 = 在 `C:\Users\<用户>\.dsh\profiles\<profile>` 目录里 `pnpm add`，包落盘在 `…\profiles\desktop\node_modules`。这是纯本地操作，不会上传到账号或云端。
- 所以换电脑后，即使登录同一个 DeepSeek 账号，**已安装的插件不会自动出现**，需要重跑上面的安装命令。
- 同理，CrossDesk 里「已保存的设备」「记住的密码」存在**本机系统凭据库**，也不会跨设备同步，需在新电脑重新授权一次。
- 账号同步的是**登录态 / 账号相关**（以及可能的会话记录等），不是已安装的插件包，更不是插件里的本地凭据。

**建议**：把这条命令存进你自己的安装笔记或脚本，换电脑时一条命令重装；或者干脆放到本仓库（见下方 README 索引）。
