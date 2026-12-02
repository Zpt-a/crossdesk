# 02 · 详细使用方式

CrossDesk 的「主控端」有 5 类：桌面、移动、Web、终端 CLI、AI Agent(MCP)；另有「桌面墙 DeskHub」集中管理多台设备。

## 1. 桌面端（Windows / macOS / Linux，可主控 + 被控）

- 下载：官网 [crossdesk.cn](https://www.crossdesk.cn/) 或 GitHub Releases。
  - Windows 10+ x64（`.exe`，支持便携版）；macOS 14.0+（`.pkg`）；Linux Ubuntu 20.04+（`.deb`；无桌面的服务器用 `crossdesk-virtual-desktop-xfce-…deb`）。
- 首次启动 macOS 需授权「屏幕录制」「辅助功能」。
- 连接方式二选一（左上角模式按钮切换）：
  1. **设备 ID 模式**：被控端选 ID 模式，等到「服务器已连接」，记下 9 位 ID 与密码；主控端输入 ID + 密码连接。
  2. **IP 直连模式**：两端都切到 IP 直连（若按钮隐藏，到「设置 → 常规 → 网络连接」勾选「启用 IP 直连」）；主控端填被控端显示的 `IP:端口`（默认 52888）+ 6 位直连密码。
- 会话内：切换显示器、画质/帧率/远端分辨率、声音、文字剪贴板、双向文件传输（双栏文件浏览器，支持拖拽与任务管理）。
- **DeskHub（桌面墙）**：多设备实时预览、分组、放大操控、群控输入、批量发文件。

## 2. 手机端（仅主控，不能当被控端）

- **iOS / iPadOS**：App Store 安装（app id 6828859211）。支持触控 + 虚拟鼠标、多显示器、远端声音、文件传输、剪贴板（单次 ≤128 KiB）。
- **Android**：Android 8.0+ arm64，装签名 APK。支持触控、外接键鼠、显示器切换、文件、剪贴板、画中画。
- **鸿蒙**（开发中）：手机/平板 ArkUI 主控；PC 端可主控+被控。物理机与长会话仍在验证。

## 3. Web 客户端（仅主控，零安装）

- 打开 [web.crossdesk.cn](https://web.crossdesk.cn/)，输入设备 ID + 密码即可（需 WebRTC 浏览器）。

## 4. 终端 CLI（仅主控，开发特性）

- 安装：Node.js 22+，`npm install -g @chunkdash/crossdesk-cli@latest`（或 `npx @chunkdash/crossdesk-cli@latest`）。
- 连接：`crossdesk-cli 123456789`（设备 ID 模式），按提示输密码。默认只读、静音。
- 渲染：`--renderer ansi | kitty | sixel`（默认 `auto` 依次试 Kitty→Sixel→ANSI）。
- 按键：只读模式按 `c` 开控制；`+`/`-`/滚轮缩放；`f` 回全景；退出先 `Ctrl+]` 再 `q`。
- 限制：不支持 IP 直连、音频、文件传输、剪贴板同步、可信设备限制的机器。
- 源码构建（仓库根目录）：`xmake f -y --CROSSDESK_BUILD_DESKTOP=n --CROSSDESK_BUILD_CLI=y --USE_CUDA=n -m release && xmake build crossdesk-cli`。

## 5. AI Agent / MCP（仅主控，控制 + 监看）

- 见 [01-dsh-plugin.md](01-dsh-plugin.md)。DSH 桌面版装一个插件包即自动注册 MCP 工具 + 右侧画面；Codex 桌面版 / CLI 用 Node 22+ 手工配 `config.toml`。

## 6. 无人值守 / 无头

- Windows：CrossDesk Service 支持锁屏、登录前、安全桌面；Release 版「开机自启」可登录前后同 ID。
- macOS：可自动创建虚拟显示器（无显示器也能被控）。
- Linux：复用现有桌面，或独立 Xvfb / Xfce 会话。

## 7. 自托管（用自己的服务器）

- 自建信令 + TURN，两端在「设置 → 常规 → 自建服务器配置」填同一服务地址。
- 服务端源码：[crossdesk-server](https://github.com/kunkundi/crossdesk-server)；Web 客户端部署：[crossdesk-web-client](https://github.com/kunkundi/crossdesk-web-client)。
