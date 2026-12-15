# cloudflare配置uskg域名

> 一句话：us.kg 系免费域接入 Cloudflare：NS、DNS、SSL、Caddy 与证书 DNS 验证。  
> 状态：实施笔记  
> 密钥：`$CF_ACCOUNT_ID` · DNS 验证值用占位，勿写真实 TXT

## 速览

| 项 | 值 |
|----|-----|
| 注册商示例 | us.kg（免费期约 1 年；到期前 Renew；KYC 可用 GitHub 等） |
| 示例域（笔记） | `oceanfly.us.kg` / `oceanfly.dpdns.org` 等，以你账号为准 |
| Account | `$CF_ACCOUNT_ID`（控制台可见，勿提交） |
| NS 接入 | 把 CF 分配的两个 NS 填回注册商 |
| 记录类型 | A / AAAA / CNAME |
| SSL | CF 通用 SSL（笔记约 3 个月）；加密模式 Full (strict) 或 Flexible |
| 源站 | 可用 Caddy；`caddy-dns/cloudflare` 等模块做 DNS 挑战 |

## 说明

### 接入流程

1. 在 us.kg（或同类）注册域名；记录注册/过期日，到期前续期。Always free 类产品默认约 365 天，剩余不足约 180 天时可续下一年（以注册商说明为准）。  
2. 域名关联到 Cloudflare，拿到两个已分配 NS（形如 `*.ns.cloudflare.com`），填入注册商 Name Server。  
3. 等待激活后添加 DNS：  
   - **A**：域名 → IPv4（多数云主机）  
   - **AAAA**：→ IPv6  
   - **CNAME**：域名 → 另一域名  
   常见：`www` 与根域各一条 A 指向源站 IP。  
4. 申请/启用免费 SSL，绑定域名。加密模式：  
   - 源站已有可信证书（GitHub Pages、Vercel、自有证书等）→ **Full (strict)**  
   - 源站无 SSL → 可先 **Flexible**，并注意只信任来自 CF 的流量（如源站防火墙）  
5. 可创建源服务器证书（指定私钥类型与 CSR）。  
6. 源站用 Caddy 做反代/端口转发时，注意 CF 边缘证书与源站证书信任关系；需要时安装 DNS 模块：

```bash
# 为 Caddy 增加 DNS 挑战支持（示例）
caddy add-package github.com/caddy-dns/cloudflare
caddy add-package github.com/caddy-dns/alidns
```

笔记：配合 CF 自签/源证书时，若客户端不信任可能出现 TLS handshake EOF 一类错误。阿里云免费证书对部分特殊后缀（如笔记中的 `.org`）可能不支持，以当时产品说明为准。

### 为域名申请 SSL（多云）

| 方式 | 要点 |
|------|------|
| AWS ACM | 申请免费证书并绑定域名 |
| 阿里云免费证书 + CF DNS | 阿里云域可走自动 DNS 验证；CF 托管域则**手动**加验证记录 |

手动 DNS 验证示例（值务必替换为控制台当前值）：

```text
# TXT 验证（占位，勿使用历史真实串）
# 主机记录：_dnsauth 或控制台给出的完整主机名
# 记录值：$DNS_AUTH_TXT   # 例如控制台下发的一长串 token

# 注意：子域名场景按控制台提示；有的产品根域用 _dnsauth，不必写成 _dnsauth.example
```

同一域名可申请多张证书，一般不冲突。域名通常只在一家注册商「注册」；可转移。技术上可配多家 DNS，但解析优先级与维护风险上升，生产慎用。

## 部署 / 检测命令

```bash
# 解析是否生效
nslookup your.example.com
dig your.example.com +short

# 路径追踪（Windows）
tracert -d www.example.com
# 路径追踪（类 Unix）
traceroute www.example.com
tracepath -n www.example.com

# 时延 + 丢包（Windows，耗时较长）
pathping -n www.example.com
```

`tracert` / `traceroute`：逐跳 TTL；超时不一定等于全程故障（中间节点可能禁 ICMP）。`pathping` 适合看哪一跳丢包，排查 CDN 路径时有用。

## 排障

| 现象 | 处理 |
|------|------|
| ping CF 指向的 AWS 域名不到公网 IP | 关闭该 DNS 记录的 Proxy（橙云）；并确认安全组放行 ICMP（如 Echo Request `0.0.0.0/0`，按需收紧） |
| Caddy + CF SSL handshake EOF | 核对加密模式与源站证书是否被客户端/边缘信任 |
| 证书 DNS 验证一直失败 | 核对 TXT 主机名是否含多余域名前缀；值是否与控制台一致 |

## 相关

- [cloudflare](./cloudflare.md) · [README](../README.md) · [aws](../aws/aws.md) · [aliyun](../alibaba/aliyun.md)
