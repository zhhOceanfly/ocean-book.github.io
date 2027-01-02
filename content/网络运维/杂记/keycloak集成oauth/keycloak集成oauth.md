# keycloak集成oauth

[← oauth 地图](./oauth.md)

## 速览

| 项 | 内容 |
|----|------|
| 默认管理 | `$KEYCLOAK_ADMIN` / `$KEYCLOAK_ADMIN_PASSWORD`（示例 admin/admin） |
| 常用端口 | 8080 |
| 镜像 | `quay.io/keycloak/keycloak:25.0.0 start-dev` |
| OpenProject | 通过 `Setting.plugin_openproject_openid_connect` 注册 provider |
| 回调路径 | `/auth/keycloak/callback` |

## 集成keycloak

- 安装运行keycloak

    ```text
    - windows下载keycloak
        - bin目录下cmd启动
            kc.bat start-dev
        - 以服务方式启动
            下载keycloakservice放入bin目录，编辑xml文件
            keycloakservice.exe install
    - docker启动
        docker run -d --name keycloak \
        -p 8080:8080 \
        -e KEYCLOAK_USER=admin \
        -e KEYCLOAK_PASSWORD=admin \
        jboss/keycloak:10.0.0
        docker run -p 8080:8080 --net bridge -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:25.0.0 start-dev
        docker network connect eframe_default great_lovelace #指定网络
        docker network inspect eframe_default
    - 默认admin/admin登录
        Set Valid redirect URIs to https://www.keycloak.org/app/*
        Set Web origins to https://www.keycloak.org
        http://localhost:8080/realms/hello/account/
        http://localhost:8080/realms/hello/protocol/openid-connect/auth
        http://localhost:8080/realms/hello/protocol/openid-connect/token
        callback: http://localhost:8100/auth/keycloak/callback
    - linux启动使用
        配置 JAVA_HOME
        配置 conf/keycloak.conf 里的https证书
        export KEYCLOAK_ADMIN=admin
        export KEYCLOAK_ADMIN_PASSWORD=admin
        修改kc.sh脚本配置JAVA和JAVA_HOME
        bin/kc.sh start-dev
        nginx配置反向代理
        http://$HOST/auth/keycloak/callback
    ```

- openproject配置keycloak

    ```
    - openproject企业试用版一个邮箱绑定一个域名
        $USER_EMAIL-$HOST
    - openproject的rails控制台执行
        options = {
        "display_name"=>"tellhow",
        "host"=>"$KEYCLOAK_HOST",
        "identifier"=>"openproject",
        "secret"=>"",
        "authorization_endpoint" => "/realms/hello/protocol/openid-connect/auth",
        "token_endpoint" => "/realms/hello/protocol/openid-connect/token",
        "userinfo_endpoint" => "/realms/hello/protocol/openid-connect/userinfo"
        }
        Setting.plugin_openproject_openid_connect = Hash(Setting.plugin_openproject_openid_connect || {}).deep_merge({
        "providers" => {
            "keycloak" => options
            }
        })
    https://$KEYCLOAK_HOST/realms/hello/login-actions/authenticate?session_code=...&execution=...&client_id=openproject&tab_id=...
    https://$KEYCLOAK_HOST/realms/hello/protocol/openid-connect/token
        "#{Setting.protocol}://#{Setting.host_name}/auth/keycloak/callback"
        # access_token: $KEYCLOAK_ACCESS_TOKEN
    修改Setting.host_name = "$HOST"
    - 请求流程
      http://$HOST/auth/keycloak
        ?origin=http%3A%2F%2F$HOST%2F
      https://$KEYCLOAK_HOST/realms/hello/protocol/openid-connect/auth
        ?client_id=openproject&nonce=...
        &redirect_uri=http%3A%2F%2F$HOST%2Fauth%2Fkeycloak%2Fcallback
        &response_type=code&scope=openid%20email%20profile
        &state=...
      http://$HOST/auth/keycloak/callback
        ?state=...&session_state=...&code=...
      https://$KEYCLOAK_HOST/realms/hello/login-actions/authenticate
        ?session_code=...&execution=...&client_id=openproject&tab_id=...
      http://$HOST/auth/keycloak/callback
        ?state=...&session_state=...&code=...
  #开启授权码认证模式
    OAuth 2.0 Device Authorization Grant
  ```

## openproject集成自定义oidc程序

```text
options = {
    "display_name"=>"mylogin",
    "host"=>"$OIDC_HOST",
    "identifier"=>"selfproj",
    "secret"=>"",
    "authorization_endpoint" => "/auth",
    "token_endpoint" => "/token",
    "userinfo_endpoint" => "/userinfo"
}
Setting.plugin_openproject_openid_connect = Hash(Setting.plugin_openproject_openid_connect || {}).deep_merge({
    "providers" => {
        "mylogin" => options
    }
    })
```
