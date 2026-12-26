# AdGuard Home

## 速览

| 项 | 内容 |
|----|------|
| 用途 | 局域网 DNS 过滤 / 广告拦截 |
| Windows | 管理员安装为系统服务 |
| 路由器 | 固定本机 IP+MAC，DNS 指向 AdGuard 主机 |
| DNS 重写 | 内网域名 → 内网 IP（如 `gitea.example.com` → `192.168.31.87`） |
| 排障 | 重写不生效时重启网络适配器 |

## 部署 / 命令

### 安装

1. Windows 安装 AdGuard Home，路由器固定此电脑 IP 和 MAC 绑定。
2. 以管理员运行：

```powershell
.\AdGuardHome.exe -s install
```

服务管理：

```powershell
.\AdGuardHome.exe -s uninstall   # 卸载服务
.\AdGuardHome.exe -s start       # 启动服务
.\AdGuardHome.exe -s stop        # 停止服务
.\AdGuardHome.exe -s restart     # 重启服务
.\AdGuardHome.exe -s status      # 查看状态
```

### 配置

1. 设置管理端口。
2. 设置管理员账号。
3. 路由器后台设置 DNS 为此 Windows 的 IP，重启路由器生效。

### DNS 重写

进入 AdGuard 配置 DNS 重写，例如：

```text
gitea.zhenyueyouguang.com 192.168.31.87
```

## 排障

- 局域网测试没生效：重启网络适配器。
