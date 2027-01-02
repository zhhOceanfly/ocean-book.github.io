# authing集成oauth

## 速览

| 项 | 内容 |
|----|------|
| 示例项目 | node-oidc-provider |
| OP 端口 | 3000 |
| 静态页 | 8080（http-server） |
| 流程 | app1.html → /auth → callback → rp.html → /session/check |

### authing的node-oidc-provider

```
cd node-oidc-provider
npm install
cd example
node ./express.js
cd ..
npm install -g http-server
http-server .
#过程
    http://localhost:8080/app1.html
    http://localhost:3000/auth?client_id=1&redirect_uri=http://localhost:8080/app1.html&scope=openid%20profile&response_type=code&state=455356436
    http://localhost:8080/app1.html?code=EDPQEMhbm1zcmxx6UbSGtc_7tsSq5Ztd8KCDmLycm_q&state=455356436&session_state=83HeEG9BRNMf43BO0TUxhoFj_iDx4DB4nQh21VLdSPw
    http://localhost:8080/rp.html
    http://localhost:3000/session/check
```
