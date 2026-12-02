# 01 · 能不能变成 DeepSeek Harness（DSH）插件？

**结论：能，而且已经有官方现成的，直接装即可用；也能 fork 后自己改。**

## 现状：官方 CrossDesk DSH 插件已存在

CrossDesk 通过 **MCP（Model Context Protocol）** 方式接入 AI 助手，官方已发布 **DeepSeek Harness 桌面版** 插件，并上架 [DSH 插件商店](https://www.dshplugin.store/plugin/kunkundi/crossdesk)。

- 插件包名：`@chunkdash/crossdesk-mcp`
- 能力：在你的授权下让 Agent（我）**查看、操作远程电脑**，包括截图、键鼠输入、剪贴板、文件传输、远端声音、多设备会话、多显示器操作。
- 画面显示：DSH 桌面版当前对话的**右侧浏览器侧栏**（Harness 网页版不支持此侧栏）。

## 安装到 DSH（本机）

1. 下载「平台安装包」：登录 GitHub 打开 [CrossDesk 构建页](https://github.com/kunkundi/crossdesk/actions/workflows/build-cli.yml)，选一次成功运行，在 Artifacts 下载对应平台产物（如 `crossdesk-mcp-win32-x64`），解压 `.zip` 得到 `.tgz`（如 `chunkdash-crossdesk-mcp-0.2.0.tgz`）。
2. 在 Harness 插件页面选本地 `.tgz` 安装，或终端执行：

   ```sh
   dsh plugin --profile desktop add "/absolute/path/chunkdash-crossdesk-mcp-0.2.0.tgz"
   ```

   macOS 找不到 `dsh` 时用应用自带命令：

   ```sh
   "/Applications/DeepSeek Harness.app/Contents/Resources/runtime/cli/bin/dsh" plugin --profile desktop add "/absolute/path/chunkdash-crossdesk-mcp-0.2.0.tgz"
   ```

3. 重启 Harness，在插件页确认 CrossDesk 已启用。
4. 对话里说：

   > 打开 CrossDesk，让我选择远程电脑。

5. 右侧出现设备连接面板：输入远端 **设备 ID + 访问密码**，选授权范围（仅查看 / 允许操作），点「授权并连接」。

## 连接后的日常用法

- 直接对 Agent 描述任务：「看一下远程屏幕」「在远程浏览器搜索…」「把远端某文件下载到本机 Downloads」等。
- 面板里可：暂停/恢复 Agent、人工接管、播放远端声音、放大画面、断开连接。
- 密码只填在面板、不进入对话；可保存设备 / 记住密码 / 允许下次自动连接（存系统凭据库）。

## 限制（截至调研时）

- 最多 8 个并发设备会话。
- MCP 走原生 CLI 以「设备 ID」建会话，服务端需支持临时 `cli` 身份。
- 若被控端开启「仅允许可信设备控制」，当前 MCP 缺配对能力，暂不能用（需桌面/移动端）。
- 侧栏仅在 macOS 的 Codex 与 DSH 0.2.2-rc.1 验证过；Harness 网页版无侧栏。

## 想自己改 / 二次开发

- MCP 源码在 `apps/mcp/`（`DEVELOPMENT.md`：宿主集成、工具接口、打包发布；`integrations/deepseek-harness/README.md`：DSH 简明安装指南）。
- 更底层的接入点：`apps/cli` 的 [自动化接口](../cli/docs/automation-protocol.md) 与 [终端桥接接口](../cli/docs/bridge-protocol.md)，可对接脚本、应用或自定义界面。
- 整个项目 **GPL-3.0**：改完再分发需继续开源（见 [04](04-notes.md)）。
