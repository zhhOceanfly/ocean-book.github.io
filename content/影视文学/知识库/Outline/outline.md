# outline

团队 Wiki 自托管笔记。

## 速览

| 项 | 说明 |
|---|---|
| 密钥 | `openssl rand -hex 32` → `$OUTLINE_SECRET_KEY` |
| 数据库 | docker-compose 初始化 |
| 认证 | 不支持本地认证，须配 OAuth（如 Slack） |
| 域名 | 示例 `wiki.tellhowxr.com`，SSL 时 localhost 亦走 HTTPS |

---

## 配置

### 速览

| 步骤 | 说明 |
|------|------|
| 生成密钥 | `openssl rand -hex 32` |
| 创建数据库 | `docker-compose run --rm outline yarn db:create` |
| 启动 | `docker-compose -f outline.yml up -d` |

### 步骤

1. 生成 SECRET_KEY：

```bash
openssl rand -hex 32
# 写入环境变量 $OUTLINE_SECRET_KEY
```

2. 创建数据库：

```bash
docker-compose -f outline.yml run --rm outline yarn db:create --env=production-ssl-disabled
```

3. 启动服务：

```bash
docker-compose -f outline.yml up -d
```

---

## 准备域名

- 示例域名：`wiki.tellhowxr.com`
- 若放置 SSL 证书，本地亦强制 `https://localhost:3000`，故常用 HTTPS 内网穿透到 HTTP 后端。

### 配置 frp

```toml
[[proxies]]
name = "outline"
type = "https"
customDomains = ["wiki.tellhowxr.com"]
[proxies.plugin]
type = "https2http"
localAddr = "172.16.167.184:3000"
crtPath = "./tellhowxr.com.pem"
keyPath = "./tellhowxr.com.key"
hostHeaderRewrite = "wiki.tellhowxr.com"
requestHeaders.set.x-form-where = "frp"
requestHeaders.set.x-forwarded-proto = "https"
```

---

## outline 不支持本地认证，必须配置一个认证方式

### 配置 Slack 登录认证

#### 速览

| 项 | 值（占位） |
|---|---|
| app-id | `$SLACK_APP_ID` |
| client-id | `$SLACK_CLIENT_ID` |
| client-secret | `$SLACK_CLIENT_SECRET` |
| signing-secret | `$SLACK_SIGNING_SECRET` |
| verification-token | `$SLACK_VERIFICATION_TOKEN` |
| Redirect URL | `https://wiki.tellhowxr.com:18790/auth/slack.callback` |

#### 说明

- **basic information**：填入上述 Slack 应用凭证（勿提交仓库）。
- **oauth & permissions**：Redirect URLs 设为 `https://wiki.tellhowxr.com:18790/auth/slack.callback`。

---

## 相关
