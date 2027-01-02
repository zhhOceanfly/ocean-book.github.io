# aws_ec2 — Amazon EC2

> 一句话：弹性计算实例的部署架构、网络概念与 Ubuntu 排障  
> 状态：笔记可用；Free Tier 额度与区域以控制台为准

## 速览

| 项 | 值 |
|----|-----|
| 典型 Free Tier | `t2.micro` · Ubuntu Server 22.04 LTS · 密钥对 + 安全组 |
| 登录 | `ssh -i "$SSH_KEY.pem" ubuntu@$EC2_PUBLIC_DNS` |
| 编排 | 向导 / CloudFormation / ECS + Auto Scaling + ELB |
| 排障工具 | Reachability Analyzer |

## 部署 / 配置

### 部署架构

- 部署 EC2 实例
  - EC2 实例向导
  - AWS CloudFormation
  - Amazon Elastic Container Service (ECS)
- 使用 Amazon EC2 Auto Scaling 在多个可用区中部署服务器
- 使用 Elastic Load Balancing 在服务器之间均衡分配流量；将负载均衡器附加到自动扩缩组
- 数据库可用 EC2 自建，或改用 RDS 等托管库（见 [aws](./aws.md) RDS 索引）
- 使用 Reachability Analyzer 帮助排查连通性问题

### 网络概念

- **子网**：VPC 内的网络片段，各分配一段 IP 范围
- **ENI**：VPC 中的逻辑网卡，提供实例网络连接
- **路由表**：定义子网内外流量路径；每个子网关联一张路由表
- 若实例需跨多子网通信，可附加多个 ENI，分别接入不同子网

## 排障

| 现象 | 处理 |
|------|------|
| Ubuntu 总提示 Newer kernel available | 见下方内核更新流程；或关自动升级 |
| 外网连不上端口 | 查安全组、本机 `netstat`/`ss`、是否只绑了私网 |
| 与 RDS 不通 | 同地域/同 VPC，放行安全组出入站 |

### Ubuntu 内核更新

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
sudo reboot
sudo apt-get install unattended-upgrades   # 安装自动更新组件
sudo dpkg-reconfigure unattended-upgrades  # 配置是否自动升级
```

禁用自动内核更新（按需）：编辑 `/etc/apt/apt.conf.d/20auto-upgrades`

```
APT::Periodic::Unattended-Upgrade "0";
```

## 说明

- ENA（Elastic Network Adapter）用于提升实例网络性能；选镜像时注意是否支持
- Free Tier 实例常限美国等特定区域；到期前停止实例并清理弹性 IP / EBS，避免继续计费
- root 密码仅在实例内设置，勿写入笔记仓库；密钥文件 `$SSH_KEY.pem` 本地保管

## 相关

- [aws](./aws.md) · [aws_s3](./aws_s3.md) · [aws_cdn](./aws_cdn.md) · [README](../README.md)
