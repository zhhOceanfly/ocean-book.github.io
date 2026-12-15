# aws_s3 — Amazon S3

> 一句话：对象存储：桶策略、静态站、生命周期与 CLI  
> 状态：笔记可用；临时凭证深潜见 STS 页

## 速览

| 项 | 值 |
|----|-----|
| Free Tier（常见） | 5GB 标准存储 · 2 万 Get · 2 千 Put · 100GB 传出（以控制台为准） |
| 访问要素 | 桶名 + `$AWS_ACCESS_KEY_ID` + `$AWS_SECRET_ACCESS_KEY` + Region |
| 桶名规则 | 小写字母、数字、`.`、`-`；全局唯一 |
| 静态站 HTTPS | S3 网站端点本身无 HTTPS → 用 CloudFront，见 [aws_cdn](./aws_cdn.md) |
| 临时凭证 | [aws配置sts访问s3](./aws配置sts访问s3.md) |

## 部署 / 配置

### 权限与实践分桶

- 公有访问可通过 ACL、桶策略、接入点策略或其组合授予；生产默认启用「阻止所有公有访问」
- **公共资源桶**：严格 Bucket Policy 限制范围，或经 CloudFront 暴露；可配 Referer 防盗链
- **私有资源桶**：Block All Public Access + 预签名 URL；也可换成 CloudFront 签名 URL
  - 预签名 URL 的主机名可替换为 CloudFront 分发域名（需 CORS/缓存策略配合）
- **临时资源桶**：生命周期按天过期；更细粒度可用 Lambda + EventBridge，或 Inventory + Glue 清理
- **最小权限**：私有桶限定路径的 Put/Get；公共桶仅 GetObject
- 用 Access Analyzer 预览外部访问

### 带 token 访问文件的方式

- IAM 角色 + STS（细节 → [aws配置sts访问s3](./aws配置sts访问s3.md)）
- 预签名 URL
- SDK / 库封装

### App 端取 S3 文件（选型）

| 方式 | 说明 |
|------|------|
| AWS SDK | 标准集成 |
| IAM 角色 | 适合 EC2/Lambda；勿把长期密钥打进 App |
| Cognito 用户池 | 移动/Web 更合适：认证后拿临时凭证 |
| 后端 STS | 服务端 AssumeRole，再安全下发临时凭证 |

### AWS CLI

```bash
aws help
aws configure                    # 配置访问密钥（写入本机 profile，勿提交仓库）
aws configure --profile sts
aws s3 ls --profile sts

# 兼容 S3 API 的自建端点示例（MinIO 等）
aws --endpoint http://$S3_ENDPOINT:9000 s3 cp ./local/dir s3://$BUCKET --recursive
```

### 桶策略模板

开放公共只读（路径级）：

```json
{
  "Version": "2012-10-17",
  "Id": "PublicReadPrefix",
  "Statement": [
    {
      "Sid": "AllowPublicGet",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/$PREFIX/*"
    }
  ]
}
```

仅允许特定 IAM 用户：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::$ACCOUNT_ID:user/$USER_NAME"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/$PREFIX/*"
    }
  ]
}
```

仅允许 CloudFront 服务主体（完整 OAC 条件见 STS 页）：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/$PREFIX/*"
    }
  ]
}
```

### 生命周期（自动清理）

```json
{
  "Rules": [
    {
      "ID": "AutoDeleteTmpPrefix",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "tmp/"
      },
      "Expiration": {
        "Days": 1,
        "ExpiredObjectDeleteMarker": false
      },
      "NoncurrentVersionExpiration": {
        "NoncurrentDays": 1
      }
    }
  ]
}
```

> 注：生命周期最小粒度通常为「天」；`Days: 0` 语义以当前文档为准，勿假设「立即」一定生效。

## 排障

| 现象 | 处理 |
|------|------|
| S3 静态站无 HTTPS | 前挂 CloudFront；网站端点本身不支持 HTTPS |
| SPA 动态路由 404 | 错误页重定向到 `index.html` |
| CloudFront→源 HTTP 报错 | 源若为 EC2，用公有 DNS 且协议一致；HTTPS 源需有效证书 |
| EC2 公有 DNS TLS handshake / no certificate | 公有 DNS 非你拥有的域名，ACM/免费 CA 通常无法签发；测试用自签或 certbot 仅限实验，生产绑自定义域名 + 弹性 IP |
| 前端跨域 | 静态打包后 CORS 必须由后端或代理处理，浏览器端改不了策略 |
| CLI ListAllMyBuckets 拒绝 | 身份策略缺权限；临时访问走 STS 角色策略，见 STS 页 |

### 静态网站托管（S3 + CloudFront）摘要

1. 建桶、上传静态资源；桶保持私有，由 CloudFront 访问（OAI/OAC → STS 页）
2. 分配中选 S3（网站端点或 REST）；Alternate Domain Names + ACM 证书（SNI）
3. DNS CNAME 指向分发域名：`dig www.example.com`
4. Viewer Protocol Policy：Redirect HTTP to HTTPS 或 HTTPS Only
5. 细节与签名 Cookie/密钥 → [aws_cdn](./aws_cdn.md)

自签证书（仅测试）：

```bash
# 生成自签名证书（勿用于生产）
openssl req -x509 -newkey rsa:2048 \
  -keyout /etc/ssl/private/selfsigned.key \
  -out /etc/ssl/certs/selfsigned.crt \
  -days 365 -nodes
```

## 说明

- SDK/CLI 会按区域拼端点；桶名在 S3 全局唯一
- 公共资源优先 CloudFront，降低直打 S3 次数与延迟
- STS / OAI / OAC / AssumeRole 全文只维护在 [aws配置sts访问s3](./aws配置sts访问s3.md)，本页只链过去

## 相关

- [aws](./aws.md) · [aws配置sts访问s3](./aws配置sts访问s3.md) · [aws_cdn](./aws_cdn.md) · [README](../README.md)
