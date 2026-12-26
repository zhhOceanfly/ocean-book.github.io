# dapr

> 归属：[框架](./框架.md)

## 速览 · 架构

| 项 | 说明 |
|----|------|
| daprd | 应用的本地基础设施 sidecar，**不是**入口网关 |
| Envoy vs Dapr | 两条平行体系，不串、不拦、不代理；Envoy 管入口 + RPC，Dapr 管事件 / 中间件 / 定时 |
| K8s 控制面 | Operator / Injector / Sentry / Placement |
| K8s 数据面 | daprd（N 个 sidecar） |
| 调用协议 | sidecar 间 gRPC；应用 ↔ sidecar 可用 HTTP 或 gRPC |

## 速览 · 使用场景

| 能力 | 适用 |
|------|------|
| 服务调用 | 同步请求响应，实时服务间通信 |
| 发布和订阅 | 异步消息，松耦合，事件驱动 |
| 工作流 | 多服务协同执行复杂流程 |
| Actor | 长期状态的单一实体 |

## 说明 · 基本概念

- **daprd** 是应用的本地基础设施代理，不是入口网关。
- **Envoy 和 Dapr 是两条「平行体系」**，不是一条链：Envoy 继续干入口 + RPC；Dapr 只干「事件 / 中间件 / 定时」的事；两者不串、不拦、不代理。
- Dapr 在 K8s 里 = 4 个控制面组件 + N 个数据面 sidecar（daprd）：
  - 控制面：Operator / Injector / Sentry / Placement
  - 数据面：daprd
- 所有 Dapr sidecar 之间的调用都通过 gRPC 以提高性能；只有服务与 Dapr sidecar 之间的调用可以是 HTTP 或 gRPC。

## CLI 安装与基本命令

```bash
dapr -h
dapr init
dapr --version
```

Linux 安装 dapr CLI：

```bash
wget -q https://raw.githubusercontent.com/dapr/cli/master/install/install.sh -O - | /bin/bash
wget https://github.com/dapr/cli/releases/download/v1.17.0/dapr_linux_amd64.tar.gz
tar -xzf dapr_linux_amd64.tar.gz
sudo mv dapr /usr/local/bin/
dapr --version
```

## Windows 本地运行

```bash
dapr init
dapr uninstall
```

工作目录：`%USERPROFILE%\.dapr`

hello-world 示例：

```bash
npm install
dapr run --app-id nodeapp --app-port 3000 --dapr-http-port 3500 node app.js
dapr invoke --app-id nodeapp --method neworder --data-file sample.json
curl -XPOST -d @sample.json -H Content-Type:application/json http://localhost:3500/v1.0/invoke/nodeapp/method/neworder
pip3 install requests
dapr run --app-id pythonapp python app.py
dapr dashboard -p 9999
```

本地开发模式端口：

| 类型 | 端口 |
|------|------|
| HTTP API | 3500 |
| gRPC API | 3502 |

## K8s 部署

### dapr CLI 安装

```bash
dapr init -k --dev
dapr status -k
```

### Helm 安装

```bash
# 添加官方 Dapr Helm chart
helm repo add dapr https://dapr.github.io/helm-charts/
# 或私有 chart
helm repo add dapr http://helm.custom-domain.com/dapr/dapr/ \
   --username=xxx --password=xxx
helm repo update
helm search repo dapr --devel --versions
helm repo list
```

配置 dhcr.io，WSL 重启 `containerd.service` 后：

```bash
helm upgrade --install dapr dapr/dapr \
  --version=1.16 \
  --namespace dapr-system \
  --create-namespace \
  --wait
```

高可用模式追加：

```bash
  --set global.ha.enabled=true \
  --set dapr_scheduler.ha=true \
  --set dapr_placement.ha=true
```

卸载：

```bash
helm uninstall dapr --namespace dapr-system
helm repo remove dapr
kubectl delete pods --all -n dapr-system --force --grace-period=0
```

### 速览 · K8s 端口

| 端口 | 用途 |
|------|------|
| 50001 | gRPC API（核心） |
| 3500（有时） | HTTP API |
| 50002 | Dapr internal / metrics / control |
| 9090 | metrics（Prometheus） |
| 80 | service 统一入口（有时映射） |

Dapr Internal gRPC：Sidecar 对外通信端口，向 mDNS 注册用于服务发现。

| 端口 | 组件 | 说明 |
|------|------|------|
| 6060 | Scheduler | 调度器（Actor、Reminder 等） |
| 6050 | Placement | Actor 放置服务（禁用 Actor 时未使用） |

### Dapr 仪表板

```bash
helm install dapr-dashboard dapr/dapr-dashboard --namespace dapr-system
dapr dashboard -k
dapr dashboard -k -p 9999 --address 0.0.0.0   # 访问 192.168.31.65:9999
```

后台 port-forward：

```bash
nohup kubectl port-forward --namespace dapr-system service/dapr-dashboard 9999:8080 --address 0.0.0.0 > /dev/null 2>&1 &
ps aux | grep port-forward
kubectl -n dapr-system patch svc dapr-dashboard -p '{"spec":{"type":"NodePort","ports":[{"port":8080,"targetPort":8080,"nodePort":30001}]}}'
```

## K8s 安装 Redis（Bitnami）

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm install redis bitnami/redis --set image.tag=6.2
# 单副本
helm install redis bitnami/redis --set image.tag=6.2 --set architecture=standalone
```

```bash
kubectl get pods
# NAME             READY   STATUS    RESTARTS   AGE
# redis-master-0   1/1     Running   0          69s
# redis-replicas-0 1/1     Running   0          69s
# redis-replicas-1 1/1     Running   0          22s
```

预览渲染 YAML：

```bash
helm template redis bitnami/redis --set image.tag=6.2
```
