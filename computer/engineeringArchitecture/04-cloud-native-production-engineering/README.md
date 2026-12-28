# 04. 云原生与生产环境工程

> **模块定位**：聚焦生产级交付、运行、监控与排障能力。**重点掌握底层机制、资源边界与故障处置思路，不变成单纯背诵 Kubernetes 命令**。  
> **返回总览**：[全局 README](../README.md) | [学习路线](../LEARNING-ROADMAP.md) | [掌握度追踪表](../MASTERY-TRACKER.md) | [项目路线](../PROJECT-ROADMAP.md)

---

## 一、前置依赖（来自 `csFoundation`）

- **容器与虚拟内存底层**：[`03-操作系统` 虚拟内存/OOM 与 Namespace/Cgroups/Seccomp](../csFoundation/03-operating-systems/README.md)、[`X.4` 沙箱隔离](../csFoundation/07-cross-domain/04-agent-sandbox-isolation-and-resource-limits.md)
- **发布与可观测性基础**：[`06-软件工程` CI/CD、灰度回滚与可观测性三支柱](../csFoundation/06-software-engineering/README.md)

---

## 二、模块统计

- **章节数**：6 章
- **知识点总数**：15 个
- **优先级分布**：`P0`: 5 | `P1`: 8 | `P2`: 2
- **掌握深度分布**：`S`: 3 | `A`: 10 | `B`: 2

---

## 三、知识点索引

### 第 1 章 Container

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1.1 | Docker 架构、镜像分层与网络存储 | Docker Architecture、Image Layer、Container Runtime、Docker Networking、Volume | `P1` | `A` | 未学习 | `01-docker-architecture-layers-and-networking.md` |
| 1.2 | 容器安全加固与资源限制 | Container Security、Resource Limits | `P0` | `A` | 未学习 | `02-container-security-and-resource-limits.md` |

### 第 2 章 Kubernetes

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 2.1 | K8s 架构与核心工作负载 | Kubernetes Architecture、Pod、Deployment、Service、Ingress、StatefulSet、Job / CronJob | `P1` | `A` | 未学习 | `03-kubernetes-architecture-and-workloads.md` |
| 2.2 | 配置、探针、调度与弹性扩缩容 | ConfigMap、Secret、HPA、Resource Requests / Limits、Probe、Scheduling、Service Discovery | `P1` | `A` | 未学习 | `04-k8s-config-probes-scheduling-and-hpa.md` |
| 2.3 | 滚动更新与快速回滚 | Rolling Update、Rollback 与优雅下线 | `P1` | `A` | 未学习 | `05-k8s-rolling-update-and-rollback.md` |

### 第 3 章 CI/CD 与工程交付

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 3.1 | CI/CD 流水线、制品与 GitOps | CI Pipeline、CD Pipeline、GitOps、Automated Testing、Build Artifact、Environment Management | `P1` | `A` | 未学习 | `06-cicd-pipelines-artifacts-and-gitops.md` |
| 3.2 | 渐进式发布策略与回滚 | Deployment Strategy、Canary Release、Blue-Green Deployment、Rollback | `P0` | `A` | 未学习 | `07-canary-blue-green-and-rollback.md` |

### 第 4 章 Observability

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 4.1 | OpenTelemetry 与三支柱联动 | OpenTelemetry、Metrics、Logs、Traces 统一采集与关联 | `P0` | `S` | 未学习 | `08-opentelemetry-and-three-pillars.md` |
| 4.2 | Prometheus + Grafana 与告警 | Prometheus、Grafana、Alerting 指标设计与告警收敛 | `P1` | `A` | 未学习 | `09-prometheus-grafana-and-alerting.md` |
| 4.3 | SLI / SLO / SLA 与故障管理 | SLI / SLO / SLA、Error Budget、Incident Management | `P1` | `A` | 未学习 | `10-sli-slo-error-budget-and-incident-mgmt.md` |

### 第 5 章 Production Engineering

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 5.1 | 容量规划、压测与混沌工程 | Capacity Planning、Load Testing、Stress Testing、Chaos Engineering、Fault Injection | `P1` | `A` | 未学习 | `11-capacity-load-testing-and-chaos.md` |
| 5.2 | 性能剖析、资源隔离与调优 | Resource Isolation、OOM Analysis、CPU Profiling、Memory Profiling、Performance Tuning | `P0` | `S` | 未学习 | `12-oom-profiling-and-performance-tuning.md` |
| 5.3 | 生产故障定位与恢复实战 | Production Troubleshooting 标准排障路径与恢复策略 | `P0` | `S` | 未学习 | `13-production-troubleshooting-and-recovery.md` |

### 第 6 章 Cloud Architecture

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 6.1 | 云上网络、计算与托管服务 | 云服务器、VPC、网络安全组、负载均衡、对象存储、云数据库、云缓存、云监控 | `P2` | `B` | 未学习 | `14-cloud-vpc-lb-storage-and-managed-db.md` |
| 6.2 | 云上安全、高可用与成本管理 | 云上安全、高可用部署、云成本管理 | `P2` | `B` | 未学习 | `15-cloud-security-ha-and-finops.md` |
