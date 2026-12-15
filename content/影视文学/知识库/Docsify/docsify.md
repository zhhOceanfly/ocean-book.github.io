# docsify

轻量 Markdown 文档站。

## 速览

| 方式 | 说明 |
|------|------|
| Docker 本地 | 挂载 docs 目录，`serve` 后浏览器访问 |
| GitHub Pages | 推仓库，Settings 开启 Pages，指向 docs 目录 |
| 网页加密 | 第三方 DES 工具（见链接） |

---

## docker 安装

### 速览

| 步骤 | 说明 |
|------|------|
| CLI（可选） | `npm i docsify-cli -g` + `docsify init` |
| 容器 | 映射端口、挂载 docs 与 data 卷 |
| 访问 | 例 `localhost:8003` |

### 步骤

1. （可选）本机安装 docsify-cli 并初始化项目目录。
2. 运行 Docker 容器，映射端口并挂载文档目录。
3. 浏览器访问映射端口。

### 命令

```bash
npm i docsify-cli -g
docsify init E:\Workspace\doc\flybook

docker run --name flybook -it -p 8003:3000 --privileged=true \
  -v E:\docker\docsify\Doc.Server\:/docs \
  -v E:\docker\docsify\data:/home/data \
  sujaykumarh/docsify:latest serve
```

访问 `localhost:8003` 即可。

---

## 快速部署 docsify

1. 上传到 GitHub。
2. 仓库 Settings 开启 GitHub Pages，配置到 `docs` 目录。
3. GitHub 为每人提供 `*.github.io` 个人域名。

---

## 网页加密

- https://www.sojson.com/encrypt_des.html

---

## 相关
