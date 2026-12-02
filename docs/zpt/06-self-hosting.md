# 06 · 自建服务（信令 + TURN）操作手册

> 背景：担心 CrossDesk 以后收费 / 想摆脱官方服务器。CrossDesk 支持完全自托管——自建「信令服务」+「TURN 中继」，两端改填自建地址即可。P2P 能直连时不耗服务器带宽，只有打不通时才走 TURN 中继。

## 一、原理（先搞清要建什么）

| 组件 | 作用 | 来源 |
|---|---|---|
| 信令服务 | WSS：设备登录、在线状态、Join/密码验证、SDP/ICE 候选交换 | [crossdesk-server](https://github.com/kunkundi/crossdesk-server) |
| TURN 中继 | Coturn：P2P 打不通时中转媒体数据 | 同上（compose 里含 Coturn） |
| Web 客户端（可选） | 浏览器里控电脑 | [crossdesk-web-client](https://github.com/kunkundi/crossdesk-web-client) |

信令只搬「控制消息」，画面/声音走 P2P 或 TURN，不走信令 WebSocket。

## 二、前置条件

- 一台 Linux 服务器（已装 **Docker Engine + Compose 插件**，`docker compose version` 可用）。
- 公网 IP（或域名 + 证书）。
- 能改防火墙 / 云安全组（放行下述端口）。

## 三、部署服务端（步骤）

1. 到 [crossdesk-server Releases](https://github.com/kunkundi/crossdesk-server/releases) 下载配套的 `compose.yaml` 和 `env.example`，放同一目录。
2. 生成配置：
   ```bash
   cp env.example .env
   ```
3. 编辑 `.env`，至少核对以下项（完整以配套环境文件为准）：

   | 变量 | 填写 |
   | --- | --- |
   | `CROSSDESK_IMAGE` | 与 compose 匹配的固定发布 tag |
   | `EXTERNAL_IP` / `INTERNAL_IP` | 服务器真实公网 / 内网 IP（别用示例值） |
   | `CROSSDESK_SERVER_PORT` | 信令端口，如 `9099` |
   | `COTURN_PORT` | 中继端口，如 `3478` |
   | `MIN_PORT` / `MAX_PORT` | TURN 媒体 UDP 端口范围 |
   | `COTURN_AUTH_SECRET` | 信令与 Coturn 共享密钥（**不填入客户端**） |
   | `COTURN_STATELESS_NONCE_SECRET` | 独立生成、持久保存的 nonce 密钥 |
   | `CROSSDESK_DATA_DIR` / `CROSSDESK_LOG_DIR` | 数据 / 证书 / 日志持久化目录 |

   两个密钥分别用 `openssl rand -hex 32` 生成。
4. 防火墙 / 云安全组放行：**信令端口 TCP、中继端口 TCP/UDP、媒体端口范围 UDP**。
5. 启动：
   ```bash
   sudo docker compose config -q
   sudo docker compose pull
   sudo docker compose up -d
   sudo docker compose ps
   ```

## 四、配置两端客户端

1. 断开现有会话，主窗口右上角 **☰ → 设置**。
2. 找到 **自托管配置** 行，点 **编辑**。
3. 填 **服务器地址** + **信令服务端口**，点确认。地址可用主机名/IP，也支持带路径或 `https://`/`wss://` URL。
4. 打开 **自托管配置** 右侧开关，再点 **保存**。
5. **控制端和被控端都做同样配置**，等两端都显示「已连接服务器」，再用被控端当前显示的 ID 连接。

> 切换服务器后本机 ID 会变（设备身份与服务端相关），重新复制当前 ID。

## 五、证书信任（重要）

客户端走 TLS 连信令服务，证书必须覆盖你填的域名/IP 且被系统信任。

- 用受信 CA 证书：按服务端说明配置证书链。
- 用自签证书：把服务端数据目录 `certs/` 下的根证书（如 `api.crossdesk.cn_root.crt`）下载到每台客户端，导入信任：

  **Windows（管理员 PowerShell）**
  ```powershell
  certutil -addstore "Root" "C:\path\to\api.crossdesk.cn_root.crt"
  ```
  **Ubuntu / Debian**
  ```bash
  sudo cp /path/to/api.crossdesk.cn_root.crt /usr/local/share/ca-certificates/
  sudo update-ca-certificates
  ```
  **macOS**
  ```bash
  sudo security add-trusted-cert -d -r trustRoot \
    -k /Library/Keychains/System.keychain /path/to/api.crossdesk.cn_root.crt
  ```

> 默认证书脚本只把 `EXTERNAL_IP` 写进证书；改用域名需配置含该域名的证书。iOS 若拒绝 3650 天自签证书，按服务端指南换证并在设备上信任新根证书。

## 六、Web 与 iOS

- **Web**：按 [crossdesk-web-client](https://github.com/kunkundi/crossdesk-web-client) 配置自己的信令连接；浏览器必须信任该证书（不要靠关闭 TLS 校验解决）。
- **iOS**：设置 → 服务器，填信令服务器、信令端口、STUN/TURN 端口；装根证书描述文件后，在「设置 → 通用 → 关于本机 → 证书信任设置」开启完全信任。

## 七、排查顺序

| 现象 | 先查 |
| --- | --- |
| 未连服务器 / TLS 错误 | 地址、信令端口、证书有效期、证书主机名、根证书信任 |
| 已连服务器但设备离线 | 两端是否同一服务、被控端在运行、重新复制当前 ID |
| P2P 失败 | 开「强制中继连接」验证；查 Coturn 状态、TURN 端口、媒体端口范围、版本兼容 |
| 改了 `.env` 不生效 | 在配置目录重跑 `sudo docker compose up -d`（单纯重启容器不应用新环境变量） |

## 八、运维要点

- 两端必须使用**同一**服务地址/端口。
- 升级顺序：**先升服务端，再升客户端**（新版客户端可能要求设备身份认证协议）。
- 日志 / 备份 / 迁移见 [crossdesk-server](https://github.com/kunkundi/crossdesk-server) 维护说明。
