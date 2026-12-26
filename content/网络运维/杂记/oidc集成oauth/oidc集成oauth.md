# oidc集成oauth

[← oauth 地图](./oauth.md)

## 速览

| 项 | 内容 |
|----|------|
| 推荐库 | [zitadel/oidc](https://gitcode.com/zitadel/oidc)（Go 1.21+） |
| OP 示例 | `go run github.com/zitadel/oidc/v3/example/server` → `:9998` |
| RP 示例 | `CLIENT_ID=web CLIENT_SECRET=$CLIENT_SECRET ISSUER=http://localhost:9998/ ...` → `:9999` |
| 发现端点 | `GET http://localhost:9998/.well-known/openid-configuration` |
| 备选库 | go-oidc（仅 RP）、ory/fosite、FanGaoXS/oidc-demo |

## zitadel/oidc项目

- https://gitcode.com/zitadel/oidc --推荐go1.21

  ```
  - start oidc op server
    go run github.com/zitadel/oidc/v3/example/server
    - GET-http://localhost:9998/.well-known/openid-configuration
  - git bash start oidc web client (in a new terminal)
    CLIENT_ID=web CLIENT_SECRET=$CLIENT_SECRET ISSUER=http://localhost:9998/ SCOPES="openid profile" PORT=9999 go run ./example/client/app
    # 示例：CLIENT_SECRET=secret（仅本地 demo）
  - 认证流程
    - 访问GET-http://localhost:9999/login
    - GET-http://localhost:9998/auth?client_id=web&prompt=Welcome+back%21&redirect_uri=http%3A%2F%2Flocalhost%3A9999%2Fauth%2Fcallback&response_type=code&scope=openid+profile&state=a73c52c3-fcd4-43c6-bff1-11ec362ba011
    - GET-http://localhost:9998/login/username?authRequestID=d94df353-6d50-467e-a87b-c0f0322bbab6
    - 用户名/密码 ：test-user@localhost/verysecure（示例账号）
    - POST-http://localhost:9998/login/username (id，name，password)
    - GET-http://localhost:9998/auth/callback?id=d94df353-6d50-467e-a87b-c0f0322bbab6
    - GET-http://localhost:9999/auth/callback?code=...&state=a73c52c3-fcd4-43c6-bff1-11ec362ba011
  - 其他实现库
    - https://github.com/coreos/go-oidc
      - The go-oidc does only support RP and is not feasible to use as OP that's why we could not rely on go-oidc
    - https://github.com/ory/fosite
      - We did not choose fosite because it implements OAuth 2.0 on its own and does not rely on the golang provided package. Nonetheless this is a great project.
    - https://github.com/FanGaoXS/oidc-demo
  ```

- 库使用的软件包结构

  ```
  /pkg
    /client 客户端使用 OP 来检索、交换和验证令牌       
        /rp OIDC 依赖方（客户端）的定义和实施
        /rs OAuth 资源服务器 (API) 的定义和实现
    /op 定义和实现 OIDC OpenID 提供商（服务器）
    /oidc   客户端和服务器共享的/oidc 定义
  /example
    /client/api 使用 token 自省的 api / 资源服务器实现示例
    /client/app web 应用程序 / RP 使用各种身份验证方法（代码、PKCE、JWT 配置文件）演示授权代码流
    /client/github 扩展 OAuth2 库的示例，为 HTTP 客户端提供重用令牌源
    /client/service JWT 配置文件授权的演示
    /server OpenID 提供程序实现的示例（包括动态的），带有一些非常基本的登录 UI
  ```

- 访问流程

  ```
  - http://localhost:9999/login
  - http://localhost:9998/auth?client_id=web&prompt=Welcome+back%2  redirect_uri=http%3A%2F%2Flocalhost%3A9999%2Fauth%2Fcallback&response_type=code&scope=openid+profil  state=5a672959-3181-4727-989d-0b4b7bc40ae1
  - http://localhost:9998/login/username?authRequestID=32d41717-1eca-43c0-8592-46f59e30eccb(GET)
  - http://localhost:9998/login/username(登陆提交POST)
  - http://localhost:9998/auth/callback?id=a8f49b06-9706-44d0-98c1-7b9186b531cb
  - http://localhost:9999/auth/callback?code=...&state=51eab5b7-46b5-4fd0-bd89-410bc106fc12
    - TokenHandler 使用code请求交换access_token，配置了IsOauth2Only=false，还会得到idtoken
    - UserinfoCallback 使用token请求用户信息
    - userinfoHandler 验证token返回json格式用户信息
  - 如果cookie.go中设置SameSite为none，则必须securyOnly设为true
  ```
