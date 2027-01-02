# aws_sms — AWS 短信

> 一句话：SNS / End User Messaging 短信注册与发送备忘  
> 状态：美国免费号码注册流程笔记；中国发送需模板审批

## 速览

| 项 | 值 |
|----|-----|
| 控制台入口 | AWS End User Messaging / SMS → 电话号码 → 请求发起人 |
| 免费号码 | `$SMS_ORIGINATION_NUMBER`（E.164，如 `+1XXXXXXXXXX`） |
| 注册名示例 | `$SMS_REGISTRATION_NAME`（如 TEN-US-…） |
| 审核 | 美运营商要求注册免费号码；提交后最长约 15 个工作日待处理 |
| 中国号码 | SNS 沙盒可能 `DESTINATION_COUNTRY_BLOCKED`；事务性 SMS 需 Support 批模板 |

## 部署 / 配置

### 操作流程（美国免费号码）

1. SMS → 电话号码 → 请求发起人
2. 创建免费号码，记为 `$SMS_ORIGINATION_NUMBER`
3. 按控制台填写注册表（名称可用 `$SMS_REGISTRATION_NAME`）
4. 提交后号码保持「待处理」，直到运营商合作伙伴完成注册（最长约 15 个工作日）
5. 通过后：创建池 → 配置集 → 事件目标 → 发送短信

### 与索引页产品关系

- **SNS**：主题/订阅、简单 SMS；免费档与区域限制见 [aws](./aws.md)
- **Pinpoint / End User Messaging**：模板、分析、大规模触达；中国事务性 SMS 单价与模板审批见索引
- 推送（APN/FCM 等）与 SMS 通道分开配置

## 排障

| 现象 | 处理 |
|------|------|
| 号码一直 Pending | 等运营商审核；核对注册材料是否齐全 |
| `DESTINATION_COUNTRY_BLOCKED` | 目标国未开放或仍在沙盒；中国需出沙盒并注册模板 |
| 已注册仍失败 | 查配置集、事件目标、池与发信号码是否绑定 |

## 说明

- 控制台提交的注册信息会转给运营商合作伙伴，勿在仓库写真实手机号
- Free Tier「每月 SMS 条数」通常不含国际；End User Messaging 短信本身往往不在 Free Tier 内（以账单页为准）

## 相关

- [aws](./aws.md) · [README](../README.md)
