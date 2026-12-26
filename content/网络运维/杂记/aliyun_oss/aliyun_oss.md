# 阿里云 OSS

> 一句话：对象存储开通、RAM 授权、静态网站托管（域名 / CDN / HTTPS）与 ossutil。  
> 状态：运维备忘

## 速览

| 项 | 值 |
|----|-----|
| 产品 | 对象存储 OSS |
| 密钥 | RAM 用户 AccessKey（或主账号 Key，不推荐日常用） |
| 常用权限 | `AliyunOSSFullAccess`（可再收窄为自定义策略） |
| 静态站 | Bucket → 自定义域名 → CDN → CNAME → HTTPS → 跳转 / 重写 / 回源 |
| 客户端 | `ossutil`：`config` / `ls` |
| 密钥存放 | `$OSS_ACCESS_KEY_ID` / `$OSS_ACCESS_KEY_SECRET`，勿写入仓库 |

## 部署 / 用法

### 创建访问密钥与授权

1. IAM（访问控制）→ 身份管理 → 用户 → 创建 RAM 用户及访问密钥  
   - 也可直接使用主账号访问密钥（仅应急；日常用 RAM）
2. 授予权限：如 `AliyunOSSFullAccess`（生产建议按 Bucket 收窄）

### 配置静态网站托管

官网常见步骤：

```text
- oss配置bucket
- 自定义域名绑定
- cdn加速
- 修改域名cname
- https证书
- 强制跳转
- 重写访问url
- 私有bucket回源
```

#### Todo（笔记待决）

- 是否开启自动 CDN 刷新？
- 是否开启 CDN 防刷？
  - Referer 防盗链
  - URL 鉴权
  - 远程鉴权
  - IP 黑 / 白名单
  - UA 黑 / 白名单
  - 边缘安全防护
    - DCDN 边缘 WAF
    - DDoS

#### 配置 CDN 后检测

```bash
# 域名换成实际业务域名
nslookup -type=CNAME www.example.com
curl "https://www.example.com" -voa
```

### ossutil

```bash
# 交互写入 endpoint / AK（或环境变量），勿把 Secret 提交进仓库
ossutil config
ossutil ls oss://<bucket>
```

## 排障

| 现象 | 处理 |
|------|------|
| 403 AccessDenied | RAM 是否含 OSS 权限；Bucket ACL / 策略是否拒绝；临时 STS 是否过期 |
| 自定义域名打不开 | DNS CNAME 是否指向 CDN/OSS；证书是否匹配；是否未开强制 HTTPS 导致混用 |
| 私有 Bucket 站点 404/403 | 回源与鉴权配置；CDN 回源是否带正确鉴权 |
| `ossutil` 列不出 | endpoint 地域是否与 Bucket 一致；AK 是否属于有权限的 RAM 用户 |

## 相关
