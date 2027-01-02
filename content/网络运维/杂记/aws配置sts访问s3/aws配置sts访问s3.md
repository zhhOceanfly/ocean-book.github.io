# aws配置sts访问s3

> 一句话：用 STS AssumeRole 发临时凭证访问私有 S3，并配合 CloudFront OAI/OAC  
> 状态：流程可用；凭证输出一律占位，勿把真实密钥写入仓库

## 速览

| 项 | 值 |
|----|-----|
| 模式 | IAM 用户（可 AssumeRole）→ Role（S3 策略）→ `sts assume-role` 临时密钥 |
| 会话时长 | 默认角色最大约 1h；可调到最长 12h；CLI `--duration-seconds` 常见 900–43200 |
| Profile | `aws configure --profile sts` 存**长期**调用方密钥 |
| 占位 | `$ACCOUNT_ID` · `$BUCKET` · `$ROLE_NAME` · `$AWS_ACCESS_KEY_ID` 等 |
| CloudFront | 私有桶优先 OAC（推荐）或 Legacy OAI |

## 配置

### 1. 调用方：可 AssumeRole 的 IAM 用户

IAM 策略示例（`sts-iam`）：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAssumeRole",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "*"
    }
  ]
}
```

- 创建 IAM 用户（如 `sts-iam`），附加上述策略，并创建长期访问密钥  
- **不能用 root 去 AssumeRole**（Roles may not be assumed by root accounts）  
- 该用户本身通常**没有**直接 `s3:ListAllMyBuckets`；直接 `aws s3 ls` 会失败是预期，需先换角色

```bash
aws configure --profile sts
# 写入调用方长期密钥到本机 profile（勿提交仓库）
aws s3 ls --profile sts
# 预期：sts-iam is not authorized to perform: s3:ListAllMyBuckets ...
```

### 2. 角色信任关系

创建角色（如 `sts-iam-role`），信任策略允许该用户 AssumeRole：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TrustStsIamUser",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::$ACCOUNT_ID:user/sts-iam"
      },
      "Action": [
        "sts:AssumeRole",
        "sts:TagSession"
      ]
    }
  ]
}
```

### 3. CLI 获取临时凭证

```bash
aws sts assume-role \
  --profile sts \
  --role-arn arn:aws:iam::$ACCOUNT_ID:role/$ROLE_NAME \
  --role-session-name "test" \
  --duration-seconds 1000
```

成功时结构示意（**值全部为占位，勿粘贴真实输出到仓库**）：

```json
{
  "Credentials": {
    "AccessKeyId": "$AWS_ACCESS_KEY_ID",
    "SecretAccessKey": "$AWS_SECRET_ACCESS_KEY",
    "SessionToken": "$AWS_SESSION_TOKEN",
    "Expiration": "$EXPIRATION_ISO8601"
  },
  "AssumedRoleUser": {
    "AssumedRoleId": "$ASSUMED_ROLE_ID",
    "Arn": "arn:aws:sts::$ACCOUNT_ID:assumed-role/$ROLE_NAME/$SESSION_NAME"
  }
}
```

### 4. 面向 S3 的角色策略（按标签前缀隔离）

策略示例（`sts-s3`），挂到 `sts-s3-role`：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListYourObjects",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": [
        "arn:aws:s3:::$BUCKET"
      ],
      "Condition": {
        "StringLike": {
          "s3:prefix": [
            "private/${aws:PrincipalTag/displayid}/"
          ]
        }
      }
    },
    {
      "Sid": "ReadWriteDeleteYourObjects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": [
        "arn:aws:s3:::$BUCKET/private/${aws:PrincipalTag/displayid}/",
        "arn:aws:s3:::$BUCKET/private/${aws:PrincipalTag/displayid}/*"
      ]
    }
  ]
}
```

带会话标签 Assume，并验证：

```bash
# DurationSeconds 超过角色 MaxSessionDuration 会报错 → 在角色上调高上限（最长 12h）
aws sts assume-role \
  --profile sts \
  --role-arn arn:aws:iam::$ACCOUNT_ID:role/sts-s3-role \
  --role-session-name my-session \
  --tags Key=displayid,Value=$DISPLAY_ID \
  --duration-seconds 1800

# 将返回的临时三件套配到 profile（或 export 环境变量）
aws configure --profile tmp-s3
# AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY / AWS_SESSION_TOKEN

aws s3 --profile tmp-s3 cp ./local.png "s3://$BUCKET/private/$DISPLAY_ID/"
aws s3 --profile tmp-s3 cp "s3://$BUCKET/private/$DISPLAY_ID/local.png" ./
```

也可不用 STS、直接用长期 IAM 密钥收窄权限——安全性较差，仅作对照。

### 5. 临时密钥与签名 / CDN

- AWS 临时密钥走 **SigV4**；MinIO 兼容 S3 API + SigV4
- 阿里云签名体系不同，不能直接套 AWS 临时密钥
- 经 CDN 回源时：认证头可能被代理改写；临时密钥过期会影响直打 S3 的回源
- **推荐**：桶保持私有，CloudFront 用 **OAI/OAC** 回源，终端用户用 CloudFront URL（签名 URL/Cookie 或公开行为）
- 非 CloudFront 的 CDN：更稳妥是用临时密钥生成**预签名 URL**，再让 CDN 拉该 URL

### 6. CloudFront OAI / OAC 访问私有 S3

- Legacy：来源访问身份（OAI）
- 推荐：来源访问控制（OAC），桶策略限制仅该分发可读

OAI 桶策略模板：

```json
{
  "Version": "2012-10-17",
  "Id": "PolicyAllowOAI",
  "Statement": [
    {
      "Sid": "AllowOAIGet",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::cloudfront:user/$OAI_ID"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/$PREFIX/*"
    }
  ]
}
```

OAC 桶策略模板：

```json
{
  "Version": "2012-10-17",
  "Id": "PolicyForCloudFrontPrivateContent",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::$ACCOUNT_ID:distribution/$DISTRIBUTION_ID"
        }
      }
    }
  ]
}
```

## 排障

| 现象 | 处理 |
|------|------|
| root 无法 AssumeRole | 改用 IAM 用户 |
| `ListAllMyBuckets` denied | 调用方本无 S3 列表权；先 Assume 到带策略的角色 |
| `DurationSeconds exceeds MaxSessionDuration` | 提高角色最大会话时长，或缩短 `--duration-seconds` |
| 临时密钥经第三方 CDN 403 | 改 OAI/OAC 或预签名 URL；见上文「临时密钥与 CDN」 |
| 标签前缀对不上 | `assume-role --tags Key=displayid,Value=…` 与策略 `${aws:PrincipalTag/displayid}` 一致 |

## 说明

- 本页是 STS + 私有 S3 + CloudFront 回源的**唯一深潜**；[aws_s3](./aws_s3.md) / [aws_cdn](./aws_cdn.md) 只保留链接与摘要
- CLI 打印的 `Credentials` **禁止**贴进笔记；用环境变量或本地 profile
- 账户 ID、桶名、分发 ID 在模板里用 `$ACCOUNT_ID` / `$BUCKET` / `$DISTRIBUTION_ID` 替换

## 相关

- [aws](./aws.md) · [aws_s3](./aws_s3.md) · [aws_cdn](./aws_cdn.md) · [README](../README.md)
