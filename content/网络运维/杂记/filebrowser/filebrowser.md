# filebrowser

## 速览

| 项 | 内容 |
|----|------|
| 用途 | Web 文件管理，浏览/上传/下载挂载目录 |
| Windows | 官方脚本安装二进制，在挂载目录运行 |
| Docker | `filebrowser/filebrowser:s6`，映射 db/config/srv |
| 无认证 | `filebrowser config set --auth.method=noauth` |
| 排障 | 容器内改配置可能 timeout，改在宿主机对应目录执行 |

## 部署 / 命令

### Windows 二进制安装

1. **安装**（PowerShell）：

```powershell
iwr -useb https://raw.githubusercontent.com/filebrowser/get/master/get.ps1 | iex
```

2. **在需要挂载资源的目录下运行**：

```powershell
filebrowser.exe
filebrowser.exe config set --auth.method=noauth
```

### Docker 安装

```yaml
filebrowser:
  image: filebrowser/filebrowser:s6
  container_name: devops-filebrowser
  hostname: devops-filebrowser
  ports:
    - "8001:80"
  restart: "no"
  volumes:
    - /c/Users/zoceanfly/work/docker/192.168.31.2/filebrowser/db:/database
    - /c/Users/zoceanfly/work/docker/192.168.31.2/filebrowser/config:/config
    - /c/Users/zoceanfly/Downloads:/srv
  environment:
    - TZ=Asia/Shanghai
    - PUID=$(id -u)
    - PGID=$(id -g)
```

**启动后**关闭认证：

```bash
docker-compose exec -it devops-filebrowser bash
filebrowser config set --auth.method=noauth
```

## 排障

- **容器内执行 `config set` 报 timeout**：不要在容器里执行，直接在 Windows 宿主机对应挂载目录下运行即可，例如：

```powershell
cd Downloads
filebrowser config set --auth.method=noauth
```

## 说明

### filestash

（待补充）
