# 阿里云 ACS

> 一句话：ACS 集群用公网 kubeconfig（或绑 EIP）做 kubectl / Helm；与 ACR、控制台 Helm 的边界备忘。  
> 状态：运维备忘

## 速览

| 项 | 值 |
|----|-----|
| 产品 | 阿里云容器计算服务 / 容器集群（笔记简称 ACS） |
| 本机工具 | kubectl · Helm |
| kubeconfig | 家目录 `$HOME/.kube/config` |
| 公网访问 | 给 API Server 绑公网 IP，或集群侧绑 EIP 后用 Cloud Shell / 本地 kubeconfig |
| 控制台 Helm | 需企业版基础版及以上；笔记称只支持 Chart 仓库，不支持 OCI |
| Workbench | 内网环境，常访问不到 ACR 公网及 VPC 地址 |
| 镜像仓库 | 见 [aliyun_acr](./aliyun_acr.md) |

## 部署 / 用法

### Helm 更新（本机 kubectl + kubeconfig）

```text
0，安装一下kubectl 命令行软件：https://kubernetes.io/zh-cn/docs/tasks/tools/install-kubectl-linux/
1，在您登录机器的用户家目录下创建一个文件.kube/config
2，给ACS集群apiserver绑定一个公网IP，然后生成公网的kubeconfig文件
3，把kubeconfig文件复制到 $HOME/.kube/config
4，执行kubectl get node  验证
5，helm upgrade
```

要点：

- kubeconfig 含集群凭证，按密钥保管，**不要**提交进 Git
- Windows 下对应路径多为 `%USERPROFILE%\.kube\config`
- `helm upgrade` 的 release / chart / values 按项目替换；本笔记只固定「能连上集群」这条路径

### ACS 与 ACR（沟通结论）

笔记侧结论：**Helm 管理仍更倾向本机 / Cloud Shell + kubeconfig**，而不是只依赖 ACS 控制台里的 Helm。

| 路径 | 限制 / 做法 |
|------|-------------|
| ACS「应用 → Helm」 | 需企业版基础版及以上；只支持 Chart 仓库，**不支持 OCI 仓库**（笔记） |
| ACS Workbench | 内网环境，访问不到 ACR 的公网地址，也常到不了 ACR 的 VPC 内网地址 |
| 可行做法 | ACS 绑定 EIP，通过 Cloud Shell 或本地配置 kubeconfig 管理（`kubectl` / `helm`） |

## 排障

| 现象 | 处理 |
|------|------|
| `kubectl get node` 超时 | API Server 是否有公网入口；本地 kubeconfig server 地址是否对应公网；安全组是否放行 |
| Workbench 拉 ACR 失败 | 预期内：改用绑 EIP 后的外网链路，或保证集群与 ACR 同 VPC 且网络策略放通（按账号实际架构） |
| 控制台 Helm 找不到 OCI | 换本机 Helm 指向可用 Chart 源，或上满足版本要求的企业版并改用支持的仓库类型 |
| kubeconfig 权限过大 | 使用 RAM 子账号最小权限导出；定期轮换 |

## 相关
