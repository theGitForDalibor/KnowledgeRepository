# 02. LLMOps 与 Agent 质量工程

> **模块定位**：解决非确定性 Agent 系统在生产环境中**稳不稳定、怎么客观评测质量、如何控制 Token 成本**的核心工程问题。  
> **返回总览**：[全局 README](../README.md) | [学习路线](../LEARNING-ROADMAP.md) | [掌握度追踪表](../MASTERY-TRACKER.md) | [项目路线](../PROJECT-ROADMAP.md)

---

## 一、前置依赖（来自 `csFoundation`）

- **非确定性评测与韧性基础**：[`06-软件工程` 分布式容错与非确定性系统评测](../csFoundation/06-software-engineering/README.md)、[`X.5` 微服务 vs Agent Systems](../csFoundation/07-cross-domain/05-deterministic-microservices-vs-agent-systems.md)
- **流式传输与观测基础**：[`04-计算机网络` SSE 与多级超时](../csFoundation/04-computer-networks/README.md)、[`06-软件工程` 可观测性三支柱](../csFoundation/06-software-engineering/README.md)

---

## 二、模块统计

- **章节数**：6 章
- **知识点总数**：15 个
- **优先级分布**：`P0`: 10 | `P1`: 5 | `P2`: 0
- **掌握深度分布**：`S`: 10 | `A`: 5 | `B`: 0

---

## 三、知识点索引

### 第 1 章 Model Engineering

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1.1 | 模型抽象与多供应商适配 | 模型供应商适配、Model Abstraction、模型版本管理、模型能力差异 | `P0` | `S` | 未学习 | `01-model-abstraction-and-provider-adaptation.md` |
| 1.2 | Model Routing 与分层路由 | Model Routing、Small Model / Large Model Routing 路由策略与质量/成本权衡 | `P0` | `S` | 未学习 | `02-model-routing-and-tiered-models.md` |
| 1.3 | 模型调用稳定性与成本分析 | Model Fallback、Model Retry、Model Timeout、Model Rate Limit、模型成本分析 | `P0` | `S` | 未学习 | `03-model-resilience-fallback-and-rate-limit.md` |

### 第 2 章 Prompt Engineering 与版本管理

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 2.1 | Prompt 模板与版本配置治理 | Prompt Template、Prompt Versioning、Prompt Configuration Management | `P1` | `A` | 未学习 | `04-prompt-versioning-and-config-management.md` |
| 2.2 | Prompt 实验、回归与安全 | Prompt Experiment、Prompt Regression、Prompt A/B Test、Prompt Security | `P1` | `A` | 未学习 | `05-prompt-experiments-regression-and-security.md` |

### 第 3 章 Agent Evaluation

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 3.1 | Eval 框架与 Golden Dataset | Agent Evaluation Framework、Golden Dataset、Dataset Construction、Regression Evaluation | `P0` | `S` | 未学习 | `06-agent-eval-framework-and-golden-dataset.md` |
| 3.2 | 多维评测指标体系 | Final Answer Evaluation、Trajectory Evaluation、Tool Selection/Argument Accuracy、Context Retrieval Evaluation、Safety Evaluation | `P0` | `S` | 未学习 | `07-agent-eval-metrics-trajectory-and-safety.md` |
| 3.3 | 评测方法与一致性校准 | LLM-as-a-Judge、Human Evaluation、Evaluation Consistency | `P0` | `S` | 未学习 | `08-llm-as-a-judge-and-human-calibration.md` |

### 第 4 章 Agent Observability

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 4.1 | LLM Tracing 与全链路关联 | LLM Tracing、Agent Trajectory、Tool Call Tracing、Distributed Tracing、Trace Correlation、Task ID 与 Trace ID | `P0` | `S` | 未学习 | `09-llm-tracing-and-trajectory-correlation.md` |
| 4.2 | Agent 性能与成本指标 | TTFT、TPOT、Token Usage、Cost per Task、Tool Success Rate、Agent Step Count、Runtime Failure Rate、Context Window Usage | `P0` | `S` | 未学习 | `10-agent-metrics-ttft-tpot-and-cost.md` |

### 第 5 章 Cost Optimization

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 5.1 | Token 预算与租户成本治理 | Token Budget、Token Usage Forecasting、Cost Attribution、Tenant Cost Isolation | `P0` | `S` | 未学习 | `11-token-budget-attribution-and-tenant-isolation.md` |
| 5.2 | 上下文压缩与多级缓存 | Context Compression、Prompt Cache、Semantic Cache（含权限与 TTL 边界） | `P1` | `A` | 未学习 | `12-prompt-cache-semantic-cache-and-compression.md` |
| 5.3 | 路由降级与批处理优化 | Model Routing、Batch Processing、Degradation Strategy | `P1` | `A` | 未学习 | `13-cost-routing-batching-and-degradation.md` |

### 第 6 章 Agent Reliability

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 6.1 | 故障分类与运行时韧性策略 | Agent Failure Classification、Retry Strategy、Timeout Strategy、Circuit Breaker、Fallback、Partial Failure | `P0` | `S` | 未学习 | `14-agent-failure-classification-and-resilience.md` |
| 6.2 | 评估驱动改进与线上质量闭环 | Evaluation-driven Improvement、Production Quality Monitoring | `P1` | `A` | 未学习 | `15-eval-driven-improvement-and-monitoring.md` |
