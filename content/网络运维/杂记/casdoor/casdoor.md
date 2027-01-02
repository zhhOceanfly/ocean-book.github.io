# casdoor

## 速览

| 项 | 内容 |
|----|------|
| 文档 | https://casdoor.org/zh/docs/overview |
| 部署 | Docker + MySQL，`casbin/casdoor:v1.913.0` |
| 数据库 | 需手动创建库 `casdoor`，连接串用 `$MYSQL_PASSWORD` |
| 默认管理员 | 产品默认 `admin` / 见官方文档（勿写死弱口令入库） |
| SDK | casdoor-go-sdk，`app-built-in` 的 clientId/Secret 可全局共享 |

## 部署 / 命令

```bash
docker run -e driverName=mysql \
  -e dataSourceName='root:$MYSQL_PASSWORD@tcp(127.0.0.1:3306)/' \
  -p 8000:8000 casbin/casdoor:v1.913.0
```

1. 需手动创建数据库 `casdoor`。
2. 默认管理员账号为产品默认（官方文档：`admin` + 初始密码，首次登录后修改）。

## 说明

### casdoor-go-sdk

- https://github.com/casdoor/casdoor-go-sdk
- 初始化填的 clientId、clientSecret 使用 `app-built-in` 的就行，全局共享的。
- 相同组织下的用户名不能相同，而不是应用级别的。

### Unity Casdoor

- Unity Windows 平台不支持 WebView，所以不能使用聚合的 signinurl 功能，只能自己写逻辑。

### 方案

- 目前是实现基于 JWT 的认证注册登录系统。
- WebView 走 OAuth 的认证码模式。
- 注册登录通过 API，调取添加 token 的 API，注册 API 是用 signup 还是 add-user?
- Golang 使用第三方 OAuth 库实现。
- OAuth 的隐式认证模式，直接用户名密码登录，但测试只返回一个 token，没有返回 refresh_token。
