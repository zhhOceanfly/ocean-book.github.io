# tailscale

## 速览

| 项 | 内容 |
|----|------|
| 定位 | WireGuard 虚拟私网，把设备连进同一 tailnet |
| 典型用途 | 远程 SSH、文件共享、访问私有云/RDS、子网路由 |
| 认证 | 无交互登录用 `$TAILSCALE_AUTHKEY` |
| 高级 | 子网路由器、固定出口 IP、Tailscale SSH |
| 对照 | Headscale 自托管见 [headscale.md](./headscale.md) |

把 Tailscale 想象成一根「虚拟网线」，把你的电脑、手机和云服务器（比如 AWS 上的 EC2）连进同一个安全的私有网络。核心「大用处」：连接一切私有资源。

## 部署 / 命令

### mac 和手机组网

```bash
tailscale status
# 100.102.95.69  oceanflymacbook-pro  zhhOceanfly@  macOS
# 100.73.164.11  v2238a               zhhOceanfly@  android  idle, tx 708 rx 476
```

- 可以修改机器名称来访问而不用使用 IP 地址。
- **测试 Web 服务**：
  - Mac 开启：`python3 -m http.server 8000`
  - 使用手机可以访问：`100.102.95.69:8000`
- **测试远程登录**：
  - Mac 开启：系统设置 → 共享 → 远程登录 → 开启
  - 手机使用 Termius 连接：`ssh oceanfly@100.102.95.69`
- 文件传输也可以：Mac 右键 → 共享 → Tailscale → 选择手机。

### 子网路由器（高级用法）

使用子网路由器，让本地网络之外的设备能够访问特定子网内的服务。使用 Tailscale 扩展您的私有网络。

- 子网路由器允许您扩展 Tailscale 网络（称为尾网），使其包含那些无法或不能运行 Tailscale 客户端的设备。
- **子网路由器**：访问 AWS RDS 是把云上的私有服务「拉进」你的内部网络，让你在外面也能安全访问。
- **固定出口 IP**：固定出口 IP 是把你的内部网络流量「导出去」访问外部系统，并且让外部系统看到一个固定的身份（IP）。

#### AWS RDS 私有访问

AWS 上的数据库（RDS）默认是放在私有网络里的，没有公网 IP，普通人无法直接访问。传统方法是用「跳板机」（VPN），配置复杂。

Tailscale 的做法：

1. 在 AWS 的同一私有网络里，启动一台最便宜的 EC2 虚拟机（作为「子网路由器」）。
2. 在这台 EC2 上安装 Tailscale，并告诉它：「你能访问 172.31.0.0/16 这个网段」。
3. 你在自己电脑的 Tailscale 里点一下「接受路由」。
4. 搞定。现在你电脑上的任何程序，都可以直接连接 RDS 的内网地址，就像坐在 AWS 机房里一样安全、快速。

**其他场景**：

- 远程办公：安全访问公司内网，淘汰传统 VPN，配置简单，速度更快。
- 云上运维：管理 AWS/GCP/Azure 资源，访问云上没有公网 IP 的 EC2、K8s 内部服务、Redis/MongoDB 等；避免为临时访问给服务器绑定公网 IP，更省钱、更安全。
- 本地开发：在家写代码，需要连接公司云上的测试数据库，本地程序直接连接云数据库的内网地址即可。
- 团队协作、服务互联：连接多个云 VPC，把 AWS 的一个 VPC 和阿里云的一个 VPC 通过各自的「子网路由器」连起来，实现跨云通信。

#### 固定出口 IP（受监管环境）

为受监管环境（如银行、医疗机构）提供一个固定的出口 IP 地址。

很多公司的内部系统出于安全考虑，会设置 IP 白名单：只允许来自某个或某几个固定公网 IP 的流量访问。在云上（如 AWS）部署一台有固定公网 IP 的虚拟机（称为「出口节点」或 Egress Node），并强制所有团队成员访问该受监管系统的流量，都经由这台虚拟机出去。

文档通过配置 Tailscale 的策略文件（Policy File） 来实现精细控制：

1. 创建标签和用户组。
2. 设定访问规则。
3. 部署并配置出口虚拟机：
   - 在云上创建一台有静态公网 IP 的 Linux 虚拟机。
   - 安装 Tailscale，启用 IP 转发，并用 `--advertise-tags=tag:regulated-egress-node` 和 `--advertise-routes=<目标系统IP>` 命令启动，将它声明为一个特殊的出口节点。

#### 远程办公部署

**子网路由器 (Subnet Router)**：要实现远程办公，关键是在公司网络内部设置一台「桥接」设备。它可以是公司里一台一直开着的电脑、树莓派，或者一个软路由。它的作用是把公司内网（比如 192.168.0.0/24）的地址「告诉」 Tailscale 网络。

| 方式 | 说明 |
|------|------|
| 软件路由器（最简单） | 公司有一台你可以操作的、不关机的电脑（如 Mac mini、工控机） |
| 硬件路由器（更稳定） | 公司有路由器权限，或可以加装小型路由器（如树莓派、GL.iNet） |
| 云上跳板（最灵活） | 公司使用云服务（如 AWS、阿里云）VPC 网络 |

**在公司 Mac mini 上安装并配置 Tailscale**：

1. 安装 Tailscale 并登录你的公司账号（建议为这类设备单独创建一个账号或使用非登录密钥）。
2. 打开终端，启用 IP 转发：

```bash
# 临时启用
sudo sysctl -w net.inet.ip.forwarding=1
# 永久启用（创建文件）
echo 'net.inet.ip.forwarding=1' | sudo tee -a /etc/sysctl.conf
```

3. 启动 Tailscale 并宣告公司的内网网段（假设公司内网是 192.168.1.0/24）：

```bash
sudo tailscale up --advertise-routes=192.168.1.0/24
sudo tailscale set --advertise-routes=192.0.2.0/24,198.51.100.0/24
```

4. 在 Tailscale 管理后台批准路由：登录 Tailscale Admin Console → 找到 Mac mini → Edit route settings → 打开 192.168.1.0/24 路由开关并保存。
5. 为已通告的子网路由添加访问规则；验证：`tailscale ip -4`。
6. 在家里的电脑上启用子网路由：

```bash
sudo tailscale up --accept-routes
sudo tailscale set --accept-routes
```

**带 Auth Key 的一键启动示例**：

```bash
tailscale up \
  --auth-key=$TAILSCALE_AUTHKEY \
  --hostname=oceanfly-mac \
  --advertise-routes=192.168.31.0/24 \
  --accept-routes
```

两个设备都宣告各自所在网段的路由，通常没问题，甚至是推荐的做法，这正好能实现两个局域网（比如你家和公司）的互联互通。但是，如果两个设备宣告的网段完全相同（比如都是 192.168.1.0/24），就会产生路由冲突。使用 `--accept-routes` 要谨慎：在家用电脑上开启 `--accept-routes` 后，它会接受所有已被批准的、来自其他设备的路由。

### Tailscale SSH

让 Tailscale 管理尾网中 SSH 连接的身份验证和授权。

Mac 执行 `tailscale set --ssh` 可能报错：`The Tailscale SSH server does not run in sandboxed Tailscale GUI builds.` 因为在 macOS App Store 版本的 Tailscale GUI 应用中，出于系统沙盒限制，无法使用 `tailscale set --ssh` 命令来启动 SSH 服务。

**解决方案**：

- 使用命令行版本的 tailscale 客户端：
  - 使用官方安装脚本（会同时安装 GUI 和 CLI）：`curl -fsSL https://tailscale.com/install.sh | sh`
  - 或者从官网下载非 App Store 版本。
- 使用系统原生 SSH：在电脑上开启 macOS 自带的「远程登录」功能（系统设置 → 共享 → 远程登录），然后通过 Tailscale IP 直接 SSH 连接。

## 排障

### mac 机器重复

因为 Tailscale 把重装系统/重置客户端/新用户登录识别成了新设备。

Tailscale 识别设备的唯一标识是：

- 机器 ID（存储在本地配置文件）
- 设备密钥（首次注册时生成）

Tailscale 免费版限制 20 个设备，删旧的不占名额。

- 固定机器名（避免混淆）。
- 不要使用 `tailscale logout`，使用 `tailscale down/up`。
- 可以在 Tailscale Admin Console 的设置里配置 Keys、MagicDNS：
  - 设置一个 Auth keys，Authenticate devices without an interactive login.
  - 勾选 reusable；不勾选 Ephemeral。
  - 默认是自动加入；如需手动批准，需额外配置 ACL。

```bash
tailscale logout
tailscale up --auth-key=$TAILSCALE_AUTHKEY --hostname=oceanfly-mac
```

但只要使用默认的 `tailscale login` 就还是会有两条。

## 说明

### ZeroTier 和 EasyTier

这三款都是流行的异地组网工具，能把不同地方的设备组成一个虚拟的「局域网」。它们最大的区别在于设计理念和控制的主动权：ZeroTier 和 Tailscale 更成熟、功能更全，但依赖官方的控制服务；而 EasyTier 主打的是完全去中心化和极致的简单。

| 工具 | 特点 |
|------|------|
| EasyTier | 完全去中心化，节点平等，不依赖任何中心服务器；数据不经过第三方；可自建中转节点优化国内访问 |
| ZeroTier | 虚拟以太网交换机，依赖官方根服务器进行节点发现，流量 P2P；可自建 Moon 服务器优化连接；免费根服务器在国外，打洞失败时走海外中继会很慢 |
| Tailscale | 基于 WireGuard 的零信任 Mesh 网络，依赖官方协调服务器交换密钥；也可通过自建 Headscale 服务端实现完全控制；官方服务器在国外，初次连接或打洞失败时可能走海外服务器 |

### Astral

是一个基于 EasyTier 的现代化跨平台网络应用，旨在简化 P2P 网络连接和虚拟专用网络的创建与管理。Astral 也是一款跨平台 P2P 游戏联机软件，适合小团队与个人玩家快速搭建稳定的联机环境。
