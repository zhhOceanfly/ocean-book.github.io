# aws_cdn — Amazon CloudFront

> 一句话：CDN 缓存、预热、安全访问与协议能力  
> 状态：笔记可用；静态托管流程见 [aws_s3](./aws_s3.md)

## 速览

| 项 | 值 |
|----|-----|
| 失效 | 控制台/API 创建 Invalidation，如 `/static/js/*` |
| 预热 | 无原生「预热」按钮；靠批量请求 / Lambda@Edge |
| 协议 | WebSocket 默认可用；gRPC 看 `Content-Type: application/grpc` |
| 私有内容 | 签名 URL / 签名 Cookie + 密钥组 |
| 静态源 | S3 私有桶 + OAI/OAC，见 [aws配置sts访问s3](./aws配置sts访问s3.md) |

## 部署 / 配置

### 刷新缓存

- 创建失效路径，例如对 JS：`/static/js/*`

### 预热

- 用 CloudFront API 或 AWS CLI 批量请求热门 URL
- 控制台可手动请求内容，但无单独「预热」操作
- 可用 Lambda@Edge 在边缘侧触发预取（按业务设计）

### WebSocket / gRPC

- **WebSocket**：基于 TCP 的长连接，双向通信；分发上自动启用
- **gRPC**：HTTP/2 RPC；把 gRPC 服务配为源。`Content-Type` 为 `application/grpc` 时按 gRPC 处理

### 优化缓存命中

- 源站对象加 `Cache-Control: max-age=…`，尽量取合理最大值
- 调整行为上的最小 / 最大 / 默认 TTL
- 查询字符串转发策略三选一：
  - 不转发到源
  - 转发并按全部参数缓存
  - 转发并按选定参数缓存
- 参数约定：名称顺序与大小写固定；避免与签名 URL 参数冲突（`Expires` / `Key-Pair-Id` / `Policy` / `Signature` 会在转发前被剥离）
- 默认忽略 Cookie；仅 Cookie 不同的两请求会被视为同一对象

### 安全有限访问

- 查看器强制 HTTPS；若源是 **S3 网站终端节点**，CloudFront→源无法 HTTPS（网站端点不支持）；其它 S3 REST 源可要求 HTTPS
- **签名 URL vs 签名 Cookie**
  - 签名 URL：限制单文件；客户端不支持 Cookie
  - 签名 Cookie：多文件、不想改 URL
- 建议用户只走 CloudFront URL，避免绕过签名限制直打源
- 查看器开启「限制查看器访问」，创建密钥组与密钥对
- 限制对 AWS 源 / ALB 的访问（仅允许 CloudFront 回源）

### 生成密钥与签名 Cookie（openssl）

```bash
# 生成 CloudFront 用 RSA 密钥对
openssl genrsa -out CloudFront-Private.pem 2048
openssl rsa -pubout -in CloudFront-Private.pem -out CloudFront-Public.pem

# 转为 PKCS#1（部分旧工具需要）
openssl rsa -in CloudFront-Private.pem -out CloudFront-Private_pkcs1.pem

# OpenSSL 3.x 默认不一定是 PKCS#1，可用 genpkey / pkey
openssl genpkey -algorithm RSA -out rsa_private_key.pem -pkeyopt rsa_keygen_bits:2048
openssl pkey -in rsa_private_key.pem -out rsa_private_key_pkcs1.pem -outform PEM
openssl version
```

可选：安装 OpenSSL 1.1.1（仅当环境强制需要旧格式时）：

```bash
# 编译安装 openssl-1.1.1n 到 /opt/openssl（示例）
yum remove openssl   # 谨慎：会影响系统依赖
cd /opt
wget https://www.openssl.org/source/openssl-1.1.1n.tar.gz
tar -zxvf openssl-1.1.1n.tar.gz
cd openssl-1.1.1n/
./config --prefix=/opt/openssl
make depend && make && make install
ln -sf /opt/openssl/bin/openssl /usr/bin/openssl
echo "/opt/openssl/lib/" >> /etc/ld.so.conf
ldconfig -v
openssl version
```

预设策略签名 Cookie 需设置（示例字段，值按你的签名结果填充）：

```
CloudFront-Expires=<epoch>; Path=/; Domain=$CLOUDFRONT_DOMAIN; Secure; HttpOnly;
```

也可用 EC2 密钥对命令生成材料（名称自定）：

```bash
aws ec2 create-key-pair --key-name $CF_KEY_NAME \
  --query 'KeyMaterial' --output text > $CF_KEY_NAME.pem
```

> 说明：CloudFront 可信密钥组通常上传 **公钥**；上面 openssl 流程是常用做法。EC2 key-pair 用途不同，按控制台实际步骤选用。

### CloudFront 与 IAM 协同

> 占位：角色/策略如何限制「仅某身份可建分发、失效缓存」等——待补。

### AWS WAF 保护

> 占位：把 WAF Web ACL 关联到分发、常见规则组与速率限制——待补。

## 排障

| 现象 | 处理 |
|------|------|
| 更新未生效 | 建 Invalidation；或缩短 TTL / 改 Cache-Control |
| 签名 URL 403 | 查时钟、策略资源路径、密钥组是否挂到行为 |
| 源站 S3 403 | 配 OAI/OAC + 桶策略，见 [aws配置sts访问s3](./aws配置sts访问s3.md) |
| 静态站细节 | [aws_s3](./aws_s3.md) 静态托管与 SPA 错误页 |

## 说明

- 静态网站托管主流程写在 [aws_s3](./aws_s3.md)；本页聚焦 CDN 行为与签名
- 临时密钥直打 S3 经第三方 CDN 时，认证头/过期易踩坑；优先 CloudFront OAI/OAC 或预签名 URL（见 STS 页）

## 相关

- [aws](./aws.md) · [aws_s3](./aws_s3.md) · [aws配置sts访问s3](./aws配置sts访问s3.md) · [README](../README.md)
