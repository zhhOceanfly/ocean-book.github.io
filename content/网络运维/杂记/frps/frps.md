# frps

## 速览

| 项 | 内容 |
|----|------|
| 定位 | 反向代理 / 内网穿透（类似花生壳，需自建公网服务端） |
| 发布 | https://github.com/fatedier/frp/releases |
| 典型场景 | 微信测试号回调、RDP/SSH/FTP 穿透 |
| 凭据 | RDP/SSH 密码用 `$RDP_PASSWORD`，公网主机用 `$FRP_HOST` |
| 客户端 | Windows `frpc.ini` + 计划任务 / AlwaysUp 自启 |

## 说明

## frps 的原理

实际上就是一个反向代理软件。利用服务端进行转发，通过公网电脑来访问内网电脑，和花生壳原理类似，只是花生壳提供了公网服务器。

### 内网穿透的实现和原理解析

- **需求场景**：基于微信平台开发服务号，本地移动端测试时需在微信平台注册测试号，填写接口配置信息需要服务器资源 URL 才能正确响应微信发送的 token 验证。
- **如何让外网访问到本地服务器**：需用到内网穿透技术 NAT，注意微信只支持 80 和 443 端口。
- **微信平台开发踩坑**：
  - 花生壳用不了；nat123 泛域严重，VIP 比较贵；NatApp 域名会强制变更，不稳定；Ngrok 有泛域问题，隧道不稳定。
  - 如果微信平台开发，先试 ngrok，再看 NatApp，最后 nat123。

### frps + 软路由/PC 搭建 NAS，内网穿透实现外网访问

- 谷歌云安装 frp 服务端，开启某个端口。

## 部署 / 命令

### Windows 配置 frpc 客户端

1. 配置好 `frpc.ini`，打开 cmd 运行：

```text
c:\frpc\frpc.exe -c c:\frpc\frpc.ini
```

2. Windows 可以安装 AlwaysUp 软件来自启动，或者编写批处理 `frpStart.bat` 即可在 frp 异常时重新自动启动。
3. 批处理文件放入 frp 根目录，利用任务计划程序开机启动 frpc。

### Windows 远程桌面

- Windows 设置远程桌面，默认端口号 3389，如果要修改需要进入注册表中。
- 手机安装 Microsoft 远程桌面 app 也可以直接连接 Windows。
- Mac 远程桌面连接 Windows，连接 `$FRP_HOST:33433` 即可远程连接桌面 `Administrator:$RDP_PASSWORD`。

### Windows 配置 FTP、SSH 服务

**方案 A：WSL**

- Windows 安装 Ubuntu 子系统 bash on ubuntu，打开 Win10 上的更多 Windows 功能，启用适用于 Linux 的 Windows 子系统。
- Windows 重启后还需进入 cmd 进行激活，一系列繁琐的步骤教程。

**方案 B：OpenSSH**

- 或者 Windows 打开 OpenSSH 服务器功能，`net start sshd`，`c:\windows\System32\OpenSSH\` 文件目录。
- `netstat -ano | findstr 22` 进入服务开启 openssh 服务。

**Mac 连接**：

```bash
ssh -p 33233 Administrator@$FRP_HOST
# 输入 $RDP_PASSWORD
```

### sshfs：基于 SSH 挂载远程目录

frps 和 PC 端配置好后，Mac 来访问 PC 上的服务，并通过 sshfs 挂载到本地目录下：

```bash
sshfs -p 3322 oceanfly@$FRP_HOST:/Users/oceanfly/clickhouse /mnt/frp
sshfs root@$FRP_HOST:/root /mnt/frp
diskutil umount /mnt/frp
```

### frps 配置 Windows 远程桌面连接

```toml
[[proxies]]
name = "club"
type = "tcp"
localIP = "127.0.0.1"
localPort = 3389
remotePort = 33389
# customDomains = ["th.oceanfly.club"]
```

### Windows 设置 frps 自启动

**方案 A：计划任务**

新建 bat 文件：

```bat
@echo off
:home
C:\Users\Administrator\Desktop\EFRAME\frp\frps.exe -c C:\Users\Administrator\Desktop\EFRAME\frp\frps.toml
goto home
```

打开计划任务配置，参考：https://blog.csdn.net/qq1170993239/article/details/124421103

**方案 B：winsw 服务**

下载 winsw.exe，新建 `winsw.xml`：

```xml
<service>
  <id>frpc-client</id>
  <name>frpc-client</name>
  <description>frpc-client</description>
  <executable>E:\frp\frps.exe</executable>
  <arguments>-c E:\frp\frps.toml</arguments>
  <logmode>reset</logmode>
</service>
```

`winsw.xml` 和 `winsw.exe` 放在同个目录下，启动 cmd：

```text
winsw.exe install
winsw.exe start
```
