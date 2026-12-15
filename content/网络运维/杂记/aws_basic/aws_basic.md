# AWS

个人 AWS 实施笔记。索引只放地图与产品速览；细节进子页。密钥一律用环境变量 / 占位符，不写入仓库。

## 注册速览

| 站 | 要点 |
|----|------|
| 中国站 | 需提供企业注册证照和网络安全负责人有效身份证件 |
| 海外站 | 个人账户可绑双币 Visa；试用到期前结束试用并清理资源 |
| 访问密钥 | IAM → 安全凭证 → 创建访问密钥；CLI：`export AWS_ACCESS_KEY_ID=…` / `AWS_SECRET_ACCESS_KEY=…`（勿写入仓库） |

## 产品索引

| 产品 | 说明 |
|------|------|
| **EC2** | Free Tier 常见：每月约 750h `t2.micro`、公有 IPv4、EBS 等（额度以控制台为准）。选 Ubuntu 22.04、密钥对、安全组后启动；细节见 [aws_ec2](./aws_ec2.md) |
| **RDS** | 免费档常见：每月约 20GB gp2、备份/快照存储；`db.t3.micro` + MySQL 可快速起。生产建议多可用区；出入站与 VPC 需与 EC2 对齐 |
| **Amplify Hosting** | 全托管 CI/CD，适合前端/全栈；纯静态比 S3+CloudFront 贵、学习成本更高 |
| **ELB** | Free Tier 常见每月约 750h。简单分发/健康检查/SSL 终止够用；URL 重写、限速、细粒度策略时再叠加 Nginx |
| **Route 53** | DNS / 健康检查 / 路由（细节占位，按需补） |
| **SNS** | 消息推送；SMS 免费额度区域受限。沙盒对中国号码可能报 `DESTINATION_COUNTRY_BLOCKED`。见 [aws_sms](./aws_sms.md) |
| **SQS / MQ** | 与 SNS 同属消息收发；选型按队列/主题/代理需求 |
| **Pinpoint / End User Messaging** | 更偏用户参与与大规模短信/推送；中国事务性 SMS 需向 Support 注册模板。见 [aws_sms](./aws_sms.md) |
| **Lightsail** | 简单 VPS 套餐（含 CDN/库等捆绑）；复杂可扩展场景用 EC2 |
| **Lambda** | 无服务器；Free Tier 常见每月约 100 万请求 |
| **IAM** | 用 IAM 用户/角色管资源访问，勿长期用 root；可配合 Control Tower / Identity Center 做多账户 |
| **AMI** | 含 OS、应用与配置的机器镜像 |
| **VPC** | 隔离网络：子网、路由、安全组、IGW/NAT/VPN/对等。组件本身多免费，NAT 等另计费 |
| **S3** | 对象存储；静态站与私有资源见 [aws_s3](./aws_s3.md) |
| **CloudFront** | CDN；见 [aws_cdn](./aws_cdn.md) |
| **税务** | 按所在地填 VAT/税务识别号，避免账单税费偏差 |

### EC2 / RDS 起步备忘

- 注册 → 付款/账单偏好 → IAM → 账单与 Free Tier 提醒 → 启动 EC2（镜像、实例类型、密钥、安全组、存储）
- ENA：Elastic Network Adapter，用于提升实例网络性能
- Free Tier 实例常限特定区域；到期前停止/清理，避免继续计费
- 本机登录示例：`ssh -i "$SSH_KEY.pem" ubuntu@$EC2_PUBLIC_DNS`；需要 root 时在实例内 `sudo passwd root`（密码勿写入仓库）
- EC2 ↔ RDS：同地域、同 VPC，并配置安全组出入站

### SNS / 短信相关（索引）

- SNS 永久免费档含大量 API/HTTP/邮件额度；SMS 免费条数区域受限，国际另计
- Amazon MQ、SQS、SNS 都是消息服务，职责不同
- Pinpoint：分析、模板、用户参与；End User Messaging：短信/彩信/语音/WhatsApp/推送，中国需模板审批
- 推送通道：APN / FCM / Baidu / ADM 等

### VPC 要点

- 每区域有默认 VPC；可自定义 CIDR、子网、路由与安全策略
- 常用组件：Internet 网关、NAT、VPN、Direct Connect、VPC Peering
- 典型：Web 与数据库分属公有/私有子网

## 相关
