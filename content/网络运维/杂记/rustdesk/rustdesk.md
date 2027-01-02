# rustdesk

## 速览

| 项 | 内容 |
|----|------|
| 定位 | 开源远程桌面，可自建 hbbs/hbbr 服务端 |
| 版本 | 开源版（Docker）/ Pro 版（Web 控制台、SSO、审计） |
| 端口 | hbbs 21114–21118，hbbr 21117/21119（见下表） |
| 客户端 | ID Server / Key / Relay / API Server 填自建域名 |
| 排障 | 手机受限需海外自建；API+WebClient 需反代 WebSocket |

### 计划对比

| 计划 | 价格 | 要点 |
|------|------|------|
| 免费 | $0/月 | 1 登录用户，20 管理设备，社区支持 |
| 个人专业版 | $9.90/月（年付） | 20 设备，双因素认证 |
| 基础版 | $19.90/月（年付） | 10 用户，100 设备，Web 控制台、OIDC/LDAP、审计、定制客户端 |
| 定制版 | $19.90/月（年付） | 基础版 + 分布式中继 |

## 部署 / 命令

### 自托管安装（开源版）

**步骤 1：安装 Docker**

```bash
bash <(wget -qO- https://get.docker.com)
```

**步骤 2：下载 compose.yml**

```bash
wget rustdesk.com/oss.yml -O compose.yml
# 或 Pro 版
wget rustdesk.com/pro.yml -O compose.yml
```

**步骤 3：启动 Compose**

```bash
docker compose up -d
```

准备就绪！

**参数说明**：

- `-k`：启用密钥验证，要求客户端提供公钥进行加密连接，下划线 `_` 表示使用默认密钥。
- `-r`：指定中继服务器的地址和端口。
- `-s`：启动序列化 ID（正版）。

### 从计划到生产的引导旅程（Pro）

```bash
bash <(wget -qO- https://get.docker.com)
wget rustdesk.com/pro.yml -O compose.yml
docker compose up -d
```

1. 探索计划并选择一个计划。
2. 输入电子邮件和支付信息。
3. 通过您输入的电子邮件获取许可证密钥。
4. 在 RustDesk Server Pro 的 Web 控制台中输入许可证密钥。
5. 准备就绪！

## 说明

### 自建服务器开源版

- 支持 Docker、群晖、Windows & PM2/NSSM 等。
- **开源版基础能力**：私有化部署、基本远程连接和中继、端到端加密、跨平台（Windows/macOS/Linux/Android/iOS）。
- **专业版增值功能**：
  - Web 控制台：图形化管理用户、设备，查看连接日志。
  - 设备管理与访问控制：集中管理大量设备，精细化访问权限。
  - 日志审计：满足企业安全审计要求。
  - 自定义客户端：带品牌 Logo、预置服务器地址和 Key。
  - 单点登录 (SSO) 集成：OIDC、LDAP 等。
  - 高级配置选项：90+ 可配置项，可强制禁用某些功能增强安全。
- 自建服务器专业版需付费（个人版约 888 元/年，基础版约 1788 元/年起）。

### 需开放的端口

确保在防火墙中打开这些端口：

**hbbs**（HearBeat Broker Server，信令服务器 / 牵线人，管理所有客户端的「在线状态」）：

| 端口 | 协议 | 用途 |
|------|------|------|
| 21114 | TCP | 网页控制台（仅 Pro） |
| 21115 | TCP | NAT 类型测试 |
| 21116 | TCP/UDP | ID 注册、心跳、TCP 打洞和连接 |
| 21118 | TCP | 网页客户端 |

**hbbr**（HearBeat Broker Relay Server，中继服务器，P2P 失败时转发数据）：

| 端口 | 协议 | 用途 |
|------|------|------|
| 21117 | TCP | 中继服务 |
| 21119 | TCP | 网页客户端 |

如果不需要网页客户端支持，可以禁用 21118、21119。

### 工作流程

1. 电脑 A 启动 → 连接服务器，告诉 hbbs：「我上线了，我的 ID 是 123。」
2. 手机 B 启动 → 同样注册 ID 456。
3. 电脑 A 控制手机 B → 问 hbbs：「ID 456 在线吗？」hbbs 回答地址。
4. **尝试直连（P2P）**：
   - 成功：流量不经过服务器，速度最快。
   - 失败：hbbs 让双方都找 hbbr 转发数据。

### 中继服务器

- 配置中继服务器，支持配置导入导出。
- 客户端自定义 ID。

### 客户端连接

| 字段 | 值 |
|------|-----|
| ID Server | hbbs 主机名或 IP，如 `rustdesk.zhenyueyouguang.com` |
| Key | 加密公钥，通常在 `id_ed25519.pub` |
| API Server | Pro 登录和 Web 控制台，`http://rustdesk.zhenyueyouguang.com:21113` |
| Relay Server | 可选，通常与 ID Server 相同 |

### 开源版扩展 Web 管理页面

- https://github.com/lejianwen/rustdesk-api
- https://github.com/kingmo888/rustdesk-api-server

### rustdesk-api

容器里无法访问 `rustdesk.zhenyueyouguang.com`：

```bash
nslookup rustdesk.zhenyueyouguang.com
# 容器内置 DNS：cat /etc/resolv.conf → nameserver 127.0.0.11
```

## 排障

### 电脑远程连接手机端提示 Access to mobile devices is restricted in your country.

因为 RustDesk 被境外的电信诈骗团伙滥用，用来远程操控受害者的手机并转移资金。为了从源头阻断这种犯罪行为，RustDesk 的开发者决定屏蔽来自中国大陆地区的手机设备被控功能。

**自建服务器（唯一途径）**：

1. 租用一台非中国大陆的云服务器（如中国香港、美国、日本、新加坡）。
2. 在服务器上通过 Docker 或二进制文件部署 rustdesk-server。
3. 在手机客户端「设置 → 网络」中，填入自建服务器的 IP/域名和 Key。

完成以上设置后，远程控制数据将完全由你自己的服务器处理，不会再经过官方服务器，也就能成功连接手机了。

### API 服务器和 WebClient 连接问题

- Web 是必须设定反向代理 + WebSocket 的。
- 配置 API 服务器后，登录了的 RustDesk 客户端就必须使用 WebSocket 才能连接。

```
配置 API 服务器后，登录了的 rustdesk 客户端无法连接
  因为 server 不会发起客户端的 secure_tcp 请求，所以客户端超时。
  相关代码位置：https://github.com/rustdesk/rustdesk/blob/master/src/client.rs
  可看到当 key 和 token 都不为空时，会调用 secure_tcp，但是 server 端不会响应，所以客户端超时
但不登录 API 账户，则不会有 token，所以非登录状态下不会超时，但非登录状态下还是可以加密链接的
```

**解决**：

- Server 端使用系统生成的 key，或者自定义的密钥对；如果 client 已登录，链接时容易超时或者链接不上，可以退出登录后再链接，WebClient 可以不用退出登录。
- 或者使用 fork 的客户端。

### DMCA 侵权

《数字千年版权法》（Digital Millennium Copyright Act）：

- 禁止破解技术保护措施。
- 为在线平台提供「避风港」：YouTube、GitHub、网盘等平台，用户上传侵权内容，平台及时删除则不用承担法律责任。

**与自建穿透相关**：

- 在云服务器上通过 frp 或 Tailscale 提供涉及盗版内容的流媒体服务，收到侵权投诉后，云厂商会按 DMCA 流程通知并可能关停服务器。
- GitHub 是 DMCA 的坚定执行者，破解工具、受版权保护代码或密钥容易被投诉删除甚至封号。
- 公开分享盗版资源站、破解版游戏私服暴露到公网，均可能被投诉。

### frp 内网穿透外网无法连接

发现搭建在 NAS 上外网无法连接，一模一样配置搭建在 Ubuntu 上可以。

- 如果主要做 TCP 穿透（如 SSH、远程桌面）：直接用 frp，简单可靠。
- 如果有大量 UDP 流量（如游戏、视频会议）：frp 可以工作，但建议先小范围测试延迟和丢包。若要求极高，可考虑 Tailscale 或 ZeroTier。
- 使用原生的 FRPC 进行测试，不建议使用容器化。

### 所有客户端均填写了映射后的公网 IP+端口

- 内网客户端无法访问映射成公网的服务器 IP？因为家用路由设备不支持地址转换，产生 NAT 回环的故障。
- 内网客户端地址设置成内网 IP 地址就不会产生回环：修改内网客户端 hosts 文件，强制解析域名；外网客户端直接 DNS 解析公网 IP。

### 使用 Tailscale 连接

- Tailscale 设置 Disable Key expired。
- RustDesk 配置：开启允许 IP 直接访问，跳过中转服务器，使用 Tailscale 的虚拟内网进行点对点通讯。
- 在电脑上 RustDesk 输入另一个电脑的虚拟 IP，然后输入固定密码即可访问。
- 自带远程桌面也可以。

### 雨云-公网服务器

- https://www.rainyun.com/NTI3NDI5
- 注册码：NTI3NDI5
