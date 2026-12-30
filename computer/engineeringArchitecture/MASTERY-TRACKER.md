# 知识掌握度追踪表（Mastery Tracker）

> **说明**：全局模块、知识点、优先级（`P0/P1/P2`）、目标深度（`S/A/B`）与五态掌握度追踪。  
> **掌握状态**：`未学习` | `学习中` | `已理解` | `已掌握` | `待复习`  
> **目标深度**：`S`（深入掌握）| `A`（理解并应用）| `B`（了解即可）

---

## 统计概览

| 知识域 | 章节数 | 知识点数 | `P0 / P1 / P2` | `S / A / B` | 已完成（已理解/已掌握） |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 01. AI Agent 系统架构与 Runtime | 6 | 20 | `15 / 5 / 0` | `15 / 5 / 0` | 6 |
| 02. LLMOps 与 Agent 质量工程 | 6 | 15 | `10 / 5 / 0` | `10 / 5 / 0` | 0 |
| 03. 高级后端架构与系统设计 | 6 | 17 | `12 / 5 / 0` | `12 / 5 / 0` | 0 |
| 04. 云原生与生产环境工程 | 6 | 15 | `5 / 8 / 2` | `3 / 10 / 2` | 0 |
| 05. 工程设计与技术决策能力 | 4 | 11 | `8 / 3 / 0` | `8 / 3 / 0` | 0 |
| **合计** | **28** | **78** | **`50 / 26 / 2`** | **`48 / 28 / 2`** | **6** |

---

## 01. AI Agent 系统架构与 Runtime（6 章 / 20 点）

| 章节 | 编号 | 知识点 | 优先级 | 目标深度 | 状态 | 建议文档 | 最近更新 |
| :--- | :---: | :--- | :---: | :---: | :---: | :--- | :---: |
| 1. Agent Architecture | 1.1 | Agent 系统整体架构与平台化设计（Gateway / Runtime / Tool Server 边界） | `P0` | `S` | 已理解 | [01-agent-platform-architecture.md](./01-agent-architecture-runtime/01-agent-platform-architecture.md) | 2026-12-29 |
| 1. Agent Architecture | 1.2 | Agent Runtime 职责边界与核心抽象关系（Agent/Workflow/Tool/Model/Memory） | `P0` | `S` | 已理解 | [02-agent-runtime-responsibilities.md](./01-agent-architecture-runtime/02-agent-runtime-responsibilities.md) | 2026-12-29 |
| 1. Agent Architecture | 1.3 | 单 Agent 与 Multi-Agent 架构演进与边界 | `P1` | `A` | 未学习 | `03-single-vs-multi-agent-architecture.md` | - |
| 2. Agent Runtime 内部机制 | 2.1 | Agent Lifecycle、Stateful Execution 与 State Machine 设计 | `P0` | `S` | 已理解 | [04-agent-lifecycle-and-state-machine.md](./01-agent-architecture-runtime/04-agent-lifecycle-and-state-machine.md) | 2026-12-30 |
| 2. Agent Runtime 内部机制 | 2.2 | 执行预算与失控防护（Max Steps/Token/Time Budget、Loop Detection、Replanning） | `P0` | `S` | 已理解 | [05-execution-budgets-and-loop-detection.md](./01-agent-architecture-runtime/05-execution-budgets-and-loop-detection.md) | 2026-12-30 |
| 2. Agent Runtime 内部机制 | 2.3 | Checkpoint、状态持久化与恢复控制（Pause/Resume/Cancel、Crash Recovery） | `P0` | `S` | 已理解 | [06-checkpoint-resume-and-crash-recovery.md](./01-agent-architecture-runtime/06-checkpoint-resume-and-crash-recovery.md) | 2026-12-30 |
| 2. Agent Runtime 内部机制 | 2.4 | 并发 Agent Task 调度与执行器设计（任务队列、异步执行器） | `P0` | `S` | 已理解 | [07-concurrent-agent-task-scheduling.md](./01-agent-architecture-runtime/07-concurrent-agent-task-scheduling.md) | 2026-12-30 |
| 2. Agent Runtime 内部机制 | 2.5 | Runtime 隔离与资源治理（配额、隔离、背压传导） | `P1` | `A` | 未学习 | `08-runtime-isolation-and-resource-governance.md` | - |
| 3. Planning 与多 Agent | 3.1 | 核心推理与规划模式（ReAct、Plan-and-Execute、Reflection） | `P0` | `S` | 未学习 | `09-planning-patterns-react-plan-execute-reflection.md` | - |
| 3. Planning 与多 Agent | 3.2 | 高级规划模式与工程取舍（Tree of Thoughts、Hierarchical Planning） | `P1` | `A` | 未学习 | `10-advanced-planning-tot-and-hierarchical.md` | - |
| 3. Planning 与多 Agent | 3.3 | Multi-Agent 协作架构与故障处理（Supervisor/Worker、Handoff、适用边界） | `P1` | `A` | 未学习 | `11-multi-agent-collaboration-and-tradeoffs.md` | - |
| 4. Context Engineering | 4.1 | Context Window 管理、装配与压缩（Short-term / Working Memory） | `P0` | `S` | 未学习 | `12-context-window-assembly-and-compression.md` | - |
| 4. Context Engineering | 4.2 | Long-term Memory 架构与治理（Retrieval、Write Policy、Consistency、Decay） | `P0` | `S` | 未学习 | `13-long-term-memory-architecture-and-governance.md` | - |
| 4. Context Engineering | 4.3 | 多租户 Context Isolation 与注入安全边界 | `P0` | `S` | 未学习 | `14-multi-tenant-context-isolation-and-security.md` | - |
| 5. Tool Engineering | 5.1 | Tool Schema、Registry、Discovery 与调用生命周期（校验与可观测性） | `P0` | `S` | 未学习 | `15-tool-schema-registry-and-lifecycle.md` | - |
| 5. Tool Engineering | 5.2 | MCP 协议架构与工程落地（MCP Client / Server） | `P0` | `S` | 未学习 | `16-mcp-architecture-and-engineering.md` | - |
| 5. Tool Engineering | 5.3 | Tool 可靠性与人机协同控制（权限、幂等、超时、重试、Sandbox、HITL） | `P0` | `S` | 未学习 | `17-tool-reliability-sandbox-and-hitl.md` | - |
| 6. Agent Security | 6.1 | Prompt Injection 与间接注入防御（Untrusted Tool Output 隔离） | `P0` | `S` | 未学习 | `18-prompt-injection-and-untrusted-output.md` | - |
| 6. Agent Security | 6.2 | 零信任工具权限、最小权限与敏感数据保护（Tenant Isolation、HITL Approval） | `P0` | `S` | 未学习 | `19-agent-zero-trust-least-privilege-and-dlp.md` | - |
| 6. Agent Security | 6.3 | Agent 执行沙箱、安全审计与安全评测 | `P1` | `A` | 未学习 | `20-agent-sandbox-audit-and-security-eval.md` | - |

---

## 02. LLMOps 与 Agent 质量工程（6 章 / 15 点）

| 章节 | 编号 | 知识点 | 优先级 | 目标深度 | 状态 | 建议文档 | 最近更新 |
| :--- | :---: | :--- | :---: | :---: | :---: | :--- | :---: |
| 1. Model Engineering | 1.1 | 模型抽象层与多供应商适配（版本管理、能力差异建模） | `P0` | `S` | 未学习 | `01-model-abstraction-and-provider-adaptation.md` | - |
| 1. Model Engineering | 1.2 | Model Routing 与大小模型分层路由 | `P0` | `S` | 未学习 | `02-model-routing-and-tiered-models.md` | - |
| 1. Model Engineering | 1.3 | 模型调用稳定性策略（Fallback、Retry、Timeout、Rate Limit、成本分析） | `P0` | `S` | 未学习 | `03-model-resilience-fallback-and-rate-limit.md` | - |
| 2. Prompt Engineering 与版本管理 | 2.1 | Prompt Template、版本控制与配置管理 | `P1` | `A` | 未学习 | `04-prompt-versioning-and-config-management.md` | - |
| 2. Prompt Engineering 与版本管理 | 2.2 | Prompt 实验、回归测试、A/B Test 与安全门禁 | `P1` | `A` | 未学习 | `05-prompt-experiments-regression-and-security.md` | - |
| 3. Agent Evaluation | 3.1 | Agent Evaluation 框架与 Golden Dataset 建设 | `P0` | `S` | 未学习 | `06-agent-eval-framework-and-golden-dataset.md` | - |
| 3. Agent Evaluation | 3.2 | 多维评测指标体系（Final Answer、Trajectory、Tool Accuracy、RAG、Safety） | `P0` | `S` | 未学习 | `07-agent-eval-metrics-trajectory-and-safety.md` | - |
| 3. Agent Evaluation | 3.3 | 评测方法与一致性校准（LLM-as-a-Judge、Human Eval、Consistency） | `P0` | `S` | 未学习 | `08-llm-as-a-judge-and-human-calibration.md` | - |
| 4. Agent Observability | 4.1 | LLM Tracing 与全链路轨迹关联（Trajectory、Tool Call、Task ID vs Trace ID） | `P0` | `S` | 未学习 | `09-llm-tracing-and-trajectory-correlation.md` | - |
| 4. Agent Observability | 4.2 | 核心性能与成本指标体系（TTFT、TPOT、Cost per Task、Step/Window Usage） | `P0` | `S` | 未学习 | `10-agent-metrics-ttft-tpot-and-cost.md` | - |
| 5. Cost Optimization | 5.1 | Token 成本控制与预算治理（Budget、Forecasting、Cost Attribution、租户隔离） | `P0` | `S` | 未学习 | `11-token-budget-attribution-and-tenant-isolation.md` | - |
| 5. Cost Optimization | 5.2 | 上下文压缩、Prompt Cache 与 Semantic Cache | `P1` | `A` | 未学习 | `12-prompt-cache-semantic-cache-and-compression.md` | - |
| 5. Cost Optimization | 5.3 | 路由降级与批处理优化（Batch Processing、Degradation Strategy） | `P1` | `A` | 未学习 | `13-cost-routing-batching-and-degradation.md` | - |
| 6. Agent Reliability | 6.1 | Agent 故障分类与运行时韧性策略（Retry/Timeout/Circuit Breaker/Partial Failure） | `P0` | `S` | 未学习 | `14-agent-failure-classification-and-resilience.md` | - |
| 6. Agent Reliability | 6.2 | 评估驱动改进与生产质量监控闭环 | `P1` | `A` | 未学习 | `15-eval-driven-improvement-and-monitoring.md` | - |

---

## 03. 高级后端架构与系统设计（6 章 / 17 点）

| 章节 | 编号 | 知识点 | 优先级 | 目标深度 | 状态 | 建议文档 | 最近更新 |
| :--- | :---: | :--- | :---: | :---: | :---: | :--- | :---: |
| 1. Architecture Design | 1.1 | 分层架构、六边形架构与 Clean Architecture 工程落地 | `P0` | `S` | 未学习 | `01-layered-hexagonal-clean-architecture.md` | - |
| 1. Architecture Design | 1.2 | DDD 领域建模、聚合、领域事件与 CQRS | `P0` | `S` | 未学习 | `02-ddd-modeling-aggregates-and-cqrs.md` | - |
| 1. Architecture Design | 1.3 | 模块化单体与微服务拆分演进（服务边界与演进） | `P1` | `A` | 未学习 | `03-modular-monolith-and-microservices-evolution.md` | - |
| 2. 高并发系统设计 | 2.1 | 高并发入口治理（API Gateway、负载均衡、限流、熔断、舱壁隔离、降级） | `P0` | `S` | 未学习 | `04-high-concurrency-gateway-and-resilience.md` | - |
| 2. 高并发系统设计 | 2.2 | 缓存架构与热点数据治理 | `P0` | `S` | 未学习 | `05-caching-architecture-and-hotspot-handling.md` | - |
| 2. 高并发系统设计 | 2.3 | 异步化、削峰填谷、背压与容量规划（MQ、水平扩展） | `P0` | `S` | 未学习 | `06-async-mq-backpressure-and-capacity.md` | - |
| 3. 分布式系统设计 | 3.1 | 分布式事务、最终一致性与数据补偿（Saga、Outbox、分布式状态管理） | `P0` | `S` | 未学习 | `07-distributed-transactions-saga-outbox.md` | - |
| 3. 分布式系统设计 | 3.2 | 幂等设计、分布式锁与分布式任务调度 | `P0` | `S` | 未学习 | `08-idempotency-distributed-locks-and-scheduling.md` | - |
| 3. 分布式系统设计 | 3.3 | 服务治理基础（服务发现、配置管理、故障隔离与恢复） | `P1` | `A` | 未学习 | `09-service-discovery-config-and-fault-isolation.md` | - |
| 4. 业务系统架构 | 4.1 | 交易核心链路架构（订单、支付、退款、库存与业务状态机） | `P0` | `S` | 未学习 | `10-order-payment-refund-inventory-architecture.md` | - |
| 4. 业务系统架构 | 4.2 | 账户体系、账务一致性、复杂流程编排与业务审计 | `P0` | `S` | 未学习 | `11-account-ledger-consistency-and-audit.md` | - |
| 4. 业务系统架构 | 4.3 | 多租户 SaaS、权限与营销系统设计 | `P1` | `A` | 未学习 | `12-multi-tenant-saas-auth-and-marketing.md` | - |
| 5. API 与服务治理 | 5.1 | RESTful API 与 gRPC / Protobuf 跨服务接口设计 | `P0` | `S` | 未学习 | `13-rest-grpc-protobuf-interface-design.md` | - |
| 5. API 与服务治理 | 5.2 | API 版本演进、向后兼容与契约测试 | `P1` | `A` | 未学习 | `14-api-versioning-compatibility-and-contracts.md` | - |
| 5. API 与服务治理 | 5.3 | Deadline/Cancellation 传播与 Service Mesh 治理 | `P1` | `A` | 未学习 | `15-deadline-cancellation-and-service-mesh.md` | - |
| 6. 系统设计方法论 | 6.1 | 需求分析、容量估算与数据/接口/模块设计闭环 | `P0` | `S` | 未学习 | `16-system-design-requirements-capacity-modeling.md` | - |
| 6. 系统设计方法论 | 6.2 | 方案对比、Trade-off 风险分析、ADR 与技术债管理 | `P0` | `S` | 未学习 | `17-tradeoff-analysis-risk-and-adr.md` | - |

---

## 04. 云原生与生产环境工程（6 章 / 15 点）

| 章节 | 编号 | 知识点 | 优先级 | 目标深度 | 状态 | 建议文档 | 最近更新 |
| :--- | :---: | :--- | :---: | :---: | :---: | :--- | :---: |
| 1. Container | 1.1 | Docker 架构、镜像分层、网络与数据卷 | `P1` | `A` | 未学习 | `01-docker-architecture-layers-and-networking.md` | - |
| 1. Container | 1.2 | 容器安全加固与资源限制 | `P0` | `A` | 未学习 | `02-container-security-and-resource-limits.md` | - |
| 2. Kubernetes | 2.1 | Kubernetes 核心架构与工作负载抽象（Pod/Deployment/StatefulSet/Service/Ingress） | `P1` | `A` | 未学习 | `03-kubernetes-architecture-and-workloads.md` | - |
| 2. Kubernetes | 2.2 | K8s 配置、探针、调度与 HPA 弹性扩缩容 | `P1` | `A` | 未学习 | `04-k8s-config-probes-scheduling-and-hpa.md` | - |
| 2. Kubernetes | 2.3 | K8s 滚动更新与快速回滚机制 | `P1` | `A` | 未学习 | `05-k8s-rolling-update-and-rollback.md` | - |
| 3. CI/CD 与工程交付 | 3.1 | CI/CD 流水线、制品管理、GitOps 与环境治理 | `P1` | `A` | 未学习 | `06-cicd-pipelines-artifacts-and-gitops.md` | - |
| 3. CI/CD 与工程交付 | 3.2 | 渐进式发布策略（Canary、Blue-Green）与回滚 | `P0` | `A` | 未学习 | `07-canary-blue-green-and-rollback.md` | - |
| 4. Observability | 4.1 | OpenTelemetry 统一采集与 Metrics/Logs/Traces 联动 | `P0` | `S` | 未学习 | `08-opentelemetry-and-three-pillars.md` | - |
| 4. Observability | 4.2 | Prometheus + Grafana 监控与告警体系 | `P1` | `A` | 未学习 | `09-prometheus-grafana-and-alerting.md` | - |
| 4. Observability | 4.3 | SLI / SLO / SLA、Error Budget 与故障响应 | `P1` | `A` | 未学习 | `10-sli-slo-error-budget-and-incident-mgmt.md` | - |
| 5. Production Engineering | 5.1 | 容量规划、压测（Load/Stress）与混沌工程 | `P1` | `A` | 未学习 | `11-capacity-load-testing-and-chaos.md` | - |
| 5. Production Engineering | 5.2 | 线上性能剖析与调优（OOM、CPU/Memory Profiling、资源隔离） | `P0` | `S` | 未学习 | `12-oom-profiling-and-performance-tuning.md` | - |
| 5. Production Engineering | 5.3 | 生产环境故障定位与恢复实战（Troubleshooting） | `P0` | `S` | 未学习 | `13-production-troubleshooting-and-recovery.md` | - |
| 6. Cloud Architecture | 6.1 | 云上基础设施架构（VPC、安全组、LB、OSS、云数据库/缓存） | `P2` | `B` | 未学习 | `14-cloud-vpc-lb-storage-and-managed-db.md` | - |
| 6. Cloud Architecture | 6.2 | 云上安全、高可用部署与云成本管理（FinOps） | `P2` | `B` | 未学习 | `15-cloud-security-ha-and-finops.md` | - |

---

## 05. 工程设计与技术决策能力（4 章 / 11 点）

| 章节 | 编号 | 知识点 | 优先级 | 目标深度 | 状态 | 建议文档 | 最近更新 |
| :--- | :---: | :--- | :---: | :---: | :---: | :--- | :---: |
| 1. Engineering Design | 1.1 | 复杂需求拆解与技术方案设计（模块边界、契约与数据模型） | `P0` | `S` | 未学习 | `01-complex-requirements-and-technical-design.md` | - |
| 1. Engineering Design | 1.2 | 设计模式在复杂系统中的合理与克制使用 | `P1` | `A` | 未学习 | `02-pragmatic-design-patterns-in-systems.md` | - |
| 1. Engineering Design | 1.3 | 可扩展性、可维护性与可测试性架构设计 | `P0` | `S` | 未学习 | `03-extensibility-maintainability-testability.md` | - |
| 2. Technical Decision | 2.1 | 技术选型与多维 Trade-off 分析（性能/成本/一致性/自建 vs 第三方） | `P0` | `S` | 未学习 | `04-tech-selection-and-tradeoff-analysis.md` | - |
| 2. Technical Decision | 2.2 | 技术债量化评估与架构风险管理 | `P1` | `A` | 未学习 | `05-technical-debt-and-risk-management.md` | - |
| 2. Technical Decision | 2.3 | ADR 编写规范与架构评审实战 | `P0` | `S` | 未学习 | `06-adr-and-architecture-review.md` | - |
| 3. Engineering Quality | 3.1 | 高质量 Code Review 与安全重构实践 | `P1` | `A` | 未学习 | `07-code-review-and-safe-refactoring.md` | - |
| 3. Engineering Quality | 3.2 | 分层测试策略与回归质量门禁（Unit/Integration/Contract/E2E） | `P0` | `S` | 未学习 | `08-layered-test-strategy-and-quality-gates.md` | - |
| 4. AI Coding Engineering | 4.1 | AI Coding Agent 工作机制与代码上下文工程（Context for Coding） | `P0` | `S` | 未学习 | `09-ai-coding-agent-and-context-engineering.md` | - |
| 4. AI Coding Engineering | 4.2 | AI 辅助架构设计、测试、重构与调试实战 | `P0` | `S` | 未学习 | `10-ai-assisted-design-testing-and-debugging.md` | - |
| 4. AI Coding Engineering | 4.3 | AI Coding 安全边界、HITL Code Review 与多 Agent 开发协作 | `P0` | `S` | 未学习 | `11-ai-coding-security-hitl-and-multi-agent.md` | - |
