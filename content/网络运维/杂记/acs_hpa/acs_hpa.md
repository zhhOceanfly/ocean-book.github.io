# 阿里云 HPA

> 一句话：HPA 参数、弹性方案选型，以及 ACS / minikube 上 CronHPA、AHPA 实战备忘。  

## 速览

| 项 | 说明 |
|----|------|
| 轮询间隔 | `--horizontal-pod-autoscaler-sync-period`，默认约 15s |
| 容忍值 | `--horizontal-pod-autoscaler-tolerance`，默认 0.1 |
| 缩容稳定窗口 | `--horizontal-pod-autoscaler-downscale-stabilization`，默认 5m |
| 副本公式 | `期望副本数 = ceil[当前副本数 * (当前指标 / 期望指标)]` |
| behavior | v1.18+（v2beta2）可用 `behavior.scaleUp` / `scaleDown` 配置扩缩行为与稳定窗口 |
| 托管集群 | ACS 上 kube-controller-manager 由云厂商托管，用户通常无权限改启动参数 |

## 基本参数

| 参数 | 默认/示例 | 说明 |
|------|-----------|------|
| `--horizontal-pod-autoscaler-sync-period` | 15s | HPA 轮询间隔 |
| `--horizontal-pod-autoscaler-tolerance` | 0.1 | 全局容忍值 |
| `--horizontal-pod-autoscaler-downscale-stabilization` | 5m | 缩容稳定窗口 |
| `--horizontal-pod-autoscaler-initial-readiness-delay` | 30s | Pod 准备时间；此时间内统统视为未就绪 |
| `--horizontal-pod-autoscaler-cpu-initialization-period` | 5m | Pod 初始化时间；此时间内 CPU 度量不采纳 |

### 说明

- 受技术限制，Pod 水平扩缩控制器无法准确知道 Pod 何时就绪，也就无法决定是否暂时搁置该 Pod，因此用上面两个 delay / period 参数规避误判。
- 期望副本数公式：`ceil[当前副本数 * (当前指标 / 期望指标)]`。
- 从 v1.18 开始，v2beta2 API 允许通过 HPA 的 `behavior` 字段配置扩缩行为。其中 `scaleUp` / `scaleDown` 分别指定扩容和缩容；可对两个方向指定稳定窗口，防止副本数抖动。

## 示例：查看版本与 controller-manager 参数

```bash
kubectl version
# Client Version: v1.33.1
# Kustomize Version: v5.6.0
# Server Version: v1.33.1

# 查看 kube-controller-manager Pod 的启动命令（含 HPA 相关参数）
kubectl get pod -n kube-system kube-controller-manager-agones -o yaml | grep -A 20 "command:"
```

启动命令片段示例（minikube）：

```yaml
- command:
  - kube-controller-manager
  - --allocate-node-cidrs=true
  - --authentication-kubeconfig=/etc/kubernetes/controller-manager.conf
  - --authorization-kubeconfig=/etc/kubernetes/controller-manager.conf
  - --bind-address=127.0.0.1
  - --client-ca-file=/var/lib/minikube/certs/ca.crt
  - --cluster-cidr=10.244.0.0/16
  - --cluster-name=mk
  - --cluster-signing-cert-file=/var/lib/minikube/certs/ca.crt
  - --cluster-signing-key-file=/var/lib/minikube/certs/ca.key
  - --controllers=*,bootstrapsigner,tokencleaner
  - --kubeconfig=/etc/kubernetes/controller-manager.conf
  - --leader-elect=false
  - --requestheader-client-ca-file=/var/lib/minikube/certs/front-proxy-ca.crt
  - --root-ca-file=/var/lib/minikube/certs/ca.crt
  - --service-account-private-key-file=/var/lib/minikube/certs/sa.key
  - --service-cluster-ip-range=10.96.0.0/12
  - --use-service-account-credentials=true
image: registry.k8s.io/kube-controller-manager:v1.33.1
imagePullPolicy: IfNotPresent
```

- **阿里云 ACS**：kube-controller-manager 由云厂商托管，用户没有访问权限；云厂商使用自己的默认配置，通常已经过优化。
- **minikube**：可按上面命令自行查看参数。

快速创建 HPA：

```bash
kubectl autoscale deployment php-apache --cpu-percent=90 --min=1 --max=10
kubectl describe hpa php-apache
```

## 阿里云弹性伸缩选型

| 方案 | 要点 | 笔记结论 |
|------|------|----------|
| HPA | 标准水平伸缩 | 无法缩到最小实例数 0，不适合要到 0 的场景 |
| CronHPA | 时间维度定时任务 | 可以缩容为 0 |
| AHPA | 周期性负载；主动预测 + 被动预测兜底 | 支持最小实例数为 0，需实际测试 |
| KEDA | 事件驱动 | 笔记场景不适合 |
| AVPA | 应用启动加速；短期负载变化；不重启动态变配 | 仅支持基于 CPU 的垂直伸缩，暂不支持内存 |
| Knative | 部署方式要变更；主要支持 HTTP / gRPC | 不考虑 |

## minikube 配置阿里云 CronHPA

```bash
git clone https://github.com/AliyunContainerService/kubernetes-cronhpa-controller.git
cd kubernetes-cronhpa-controller
```

1. 安装 CRD：

```bash
kubectl apply -f config/crds/autoscaling.alibabacloud.com_cronhorizontalpodautoscalers.v1.22.yaml
```

2. 安装 RBAC：

```bash
# create ClusterRole
kubectl apply -f config/rbac/rbac_role.yaml
# create ClusterRoleBinding and ServiceAccount
kubectl apply -f config/rbac/rbac_role_binding.yaml
```

3. 部署 controller：

```bash
kubectl apply -f config/deploy/deploy.yaml
```

4. 验证安装：

```bash
kubectl get deploy kubernetes-cronhpa-controller -n kube-system -o wide
```

5. 运行示例：

```bash
kubectl apply -f examples/deployment_cronhpa.yaml
kubectl get deploy nginx-deployment-basic
```

## 阿里云 ACS 配置 HPA

1. Helm 创建 `ack-alibaba-cloud-metrics-adapter` 应用。
2. 在 ARMS 查看阿里云 Prometheus 监测 HTTP API 地址（版本 V2）。
   - **内网免密** / **公网免密** 两种入口；设置对 VPC 免密后，内网查询可免密。
   - 设置免密时响应类似：`{"status":"success","data":{"resultType":"vector","result":[]}}`
   - 未设置则：`unauthorized`
3. 配置 `ack-alibaba-cloud-metrics-adapter` 参数：
   - 核心是 **rules**：告诉适配器如何从 Prometheus 取监控指标，并转成 Kubernetes HPA 可识别的 Custom Metrics。
   - rules 里每一条规则完成一次「Prometheus 查询 → HPA 可用指标」的映射。

Prometheus 查询示例（地址用环境变量，勿写死工作区 ID）：

```bash
# 内网免密
curl -X GET "${PROMETHEUS_INTRANET_URL}/api/v1/query?query=xconn_input_byte_total&time=1775546898&timeout=1000"

# 公网免密
curl -X GET "${PROMETHEUS_PUBLIC_URL}/api/v1/query?query=xconn_input_byte_total&time=1635302655&timeout=1000"
```

常用 PromQL / 标签选择示例：

```promql
{__name__=~"xhttp_input.*_total", namespace=~".*-server-prod", pod=~"cgi.*"}
xconn_input_byte_total{namespace=~".*-server-prod",pod=~"conn.*"}
xhttp_input_query_total{namespace=~".*-server-prod",pod=~"cgi.*"}
```

查询结果示例（结构保留）：

```json
{
  "status": "success",
  "data": {
    "resultType": "vector",
    "result": [
      {
        "metric": {
          "__name__": "xconn_input_byte_total",
          "endpoint": "http-metrics",
          "instance": "172.22.96.230:8081",
          "job": "conn-307",
          "namespace": "raptor-server-prod",
          "pod": "conn-307-0",
          "pod_name": "conn-307-0",
          "service": "conn-307"
        },
        "value": [1775546898, "91372891016"]
      }
    ]
  }
}
```

## 阿里云实战 AHPA

### 关键参数说明

| 参数 | 作用 |
|------|------|
| `stabilizationWindowSeconds`（缩容冷却时间） | 指标下降、满足缩容条件时不立刻缩容，等待指定时间确认无反弹后再缩，避免瞬时波动导致频繁扩缩 |
| `prediction.quantile`（预测分位数） | 控制预测算法保守程度，决定「预测目标值」与「实际指标」的概率关系 |
| `prediction.scaleUpForward`（冷启动时间） | Pod 从启动到真正能处理请求的耗时（镜像拉取、容器启动、应用初始化等） |

弹性伸缩模式（默认 `observer`）：

| 模式 | 说明 |
|------|------|
| `auto` | 由 AHPA 负责扩缩容 |
| `observer` | 只观察，不真正伸缩；用于观察是否符合预期 |
| `scalingUpOnly` | 只扩容不缩容 |
| `proactive` | 只生效主动预测 |
| `reactive` | 只生效被动预测 |

```bash
kubectl apply -f nginx.yaml
```

### 自定义指标与 PromQL

示例指标：`custom_server_requests_total{server_id="111"} 1`

| 意图 | 表达式 | 说明 |
|------|--------|------|
| 最近 1 分钟是否有新请求 | `rate(custom_server_requests_total[1m]) > 0` | rate 算每秒增长率，大于 0 说明有请求 |
| 最近 1 分钟请求总数 | `increase(custom_server_requests_total[1m])` | 直接看 1 分钟内增量 |

### 验证 metrics API

```bash
kubectl get apiservice | grep metrics.k8s.io
```

| API | 说明 |
|-----|------|
| `external.metrics.k8s.io` | 与集群资源无直接关联的外部指标 |
| `custom.metrics.k8s.io/v1beta1` | 与集群内部资源相关的自定义指标 |

配置 / 探测指标采集：

```bash
kubectl get --raw "/apis/metrics.k8s.io/v1beta1"
kubectl get --raw "/apis/external.metrics.k8s.io/v1beta1"
kubectl get --raw "/apis/custom.metrics.k8s.io/v1beta1"
kubectl get --raw "/apis/custom.metrics.k8s.io/v1beta1/namespaces/dinosaur-server-prod/pods/*/xhttp_input_query_rate"
# 示例返回 value: "120m" → 120m = 0.12

curl -X GET "${PROMETHEUS_INTRANET_URL}/api/v1/query?query=xhttp_input_query_total&time=1775546898&timeout=1000"
curl -X GET "${PROMETHEUS_INTRANET_URL}/api/v1/query?query=xhttp_input_query_rate&time=1775546898&timeout=1000"
```

写入指标后查看：

```bash
kubectl get ahpa
```

### AHPA / HPA 指标类型与 target

**type 取值**

| type | 支持的指标（name） | 说明 |
|------|-------------------|------|
| Resource | cpu, memory | 基于 Pod 基础资源，数据来自 `metrics.k8s.io` |
| Pods | 自定义（如 requests_per_second） | 同命名空间下所有 Pod 求平均，数据来自 `custom.metrics.k8s.io` |
| Object | 自定义（如 requests_per_second） | 基于特定对象（Ingress、Service 等），数据来自 `custom.metrics.k8s.io` |
| External | 外部指标（如消息队列长度） | 与 K8s 对象无直接关联，数据来自 `external.metrics.k8s.io` |

**target 取值**

| target | 含义 | 字段 | 典型用法 |
|--------|------|------|----------|
| Utilization | 使用率（相对 requests 的百分比） | `averageUtilization` | CPU/内存使用率（如 CPU > 50% 扩容），最常见 |
| AverageValue | 所有 Pod 指标的平均值与阈值比较 | `averageValue` | QPS、HTTP 请求数（如每 Pod 平均 QPS > 10） |
| Value | 原始绝对值（较少用） | `value` | 特殊绝对值，如某个队列长度 |

### 跑阿里云示例

```bash
kubectl get --raw "/apis/external.metrics.k8s.io/v1beta1/namespaces/default/requests_per_second_sum"
kubectl get --raw "/apis/external.metrics.k8s.io/v1beta1/namespaces/default/promhttp_metric_handler_requests_500"
```

Prometheus 计数器示例：

```promql
promhttp_metric_handler_requests_total{code="200"} 34
promhttp_metric_handler_requests_total{code="500"} 0
promhttp_metric_handler_requests_total{code="503"} 0
```

```bash
kubectl get --raw "/apis/custom.metrics.k8s.io/v1beta1/namespaces/default/pods/*/promhttp_metric_handler_requests_500"
# 返回 MetricValueList；无数据时 items 可能为空
```

## 相关
