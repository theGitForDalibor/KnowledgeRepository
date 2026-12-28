# 03. 高级后端架构与系统设计

> **模块定位**：结合 3–4 年 Java 后端经验，向复杂业务系统建模、高并发网关治理、分布式一致性以及系统设计方法论跃迁，为 Agent 平台底座与大型互联网业务提供坚实架构支撑。  
> **返回总览**：[全局 README](../README.md) | [学习路线](../LEARNING-ROADMAP.md) | [掌握度追踪表](../MASTERY-TRACKER.md) | [项目路线](../PROJECT-ROADMAP.md)

---

## 一、前置依赖（来自 `csFoundation`）

- **数据库与一致性基石**：[`05-database-systems` 索引/MVCC/锁/WAL/Raft/分布式事务](../csFoundation/05-database-systems/README.md)、[`X.3` 一致性谱系](../csFoundation/07-cross-domain/03-consistency-spectrum-and-agent-memory.md)
- **网络、背压与软件工程**：[`04-计算机网络` 负载均衡/RPC/背压](../csFoundation/04-computer-networks/README.md)、[`06-软件工程` DDD/SOLID/六边形/接口契约](../csFoundation/06-software-engineering/README.md)

---

## 二、模块统计

- **章节数**：6 章
- **知识点总数**：17 个
- **优先级分布**：`P0`: 12 | `P1`: 5 | `P2`: 0
- **掌握深度分布**：`S`: 12 | `A`: 5 | `B`: 0

---

## 三、知识点索引

### 第 1 章 Architecture Design

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1.1 | 分层、六边形与 Clean Architecture | 分层架构、六边形架构、Clean Architecture 工程边界与依赖控制 | `P0` | `S` | 未学习 | `01-layered-hexagonal-clean-architecture.md` |
| 1.2 | DDD 领域建模与 CQRS | DDD、Domain Modeling、Bounded Context、Aggregate、Domain Event、CQRS | `P0` | `S` | 未学习 | `02-ddd-modeling-aggregates-and-cqrs.md` |
| 1.3 | 模块化单体与微服务演进 | 模块化单体、微服务拆分原则、服务边界、架构演进路径 | `P1` | `A` | 未学习 | `03-modular-monolith-and-microservices-evolution.md` |

### 第 2 章 高并发系统设计

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 2.1 | 高并发入口治理 | 高并发入口设计、API Gateway、负载均衡、限流、熔断、舱壁隔离、降级策略 | `P0` | `S` | 未学习 | `04-high-concurrency-gateway-and-resilience.md` |
| 2.2 | 缓存架构与热点数据治理 | 缓存架构、热点数据识别与多级防护 | `P0` | `S` | 未学习 | `05-caching-architecture-and-hotspot-handling.md` |
| 2.3 | 异步化、削峰填谷与背压规划 | 异步化、消息队列、削峰填谷、背压、容量规划、水平扩展 | `P0` | `S` | 未学习 | `06-async-mq-backpressure-and-capacity.md` |

### 第 3 章 分布式系统设计

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 3.1 | 分布式事务与最终一致性 | 分布式事务、最终一致性、Saga、Outbox、分布式状态管理、数据补偿 | `P0` | `S` | 未学习 | `07-distributed-transactions-saga-outbox.md` |
| 3.2 | 幂等、分布式锁与任务调度 | 幂等设计、分布式锁、分布式任务调度 | `P0` | `S` | 未学习 | `08-idempotency-distributed-locks-and-scheduling.md` |
| 3.3 | 服务治理与故障恢复 | 数据一致性协调、服务发现、配置管理、故障隔离、故障恢复 | `P1` | `A` | 未学习 | `09-service-discovery-config-and-fault-isolation.md` |

### 第 4 章 业务系统架构

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 4.1 | 交易核心链路与业务状态机 | 订单系统、支付系统、退款系统、库存系统、业务状态机 | `P0` | `S` | 未学习 | `10-order-payment-refund-inventory-architecture.md` |
| 4.2 | 账户、账务一致性与流程编排 | 账户系统、账务一致性、复杂业务流程编排、业务审计 | `P0` | `S` | 未学习 | `11-account-ledger-consistency-and-audit.md` |
| 4.3 | 多租户 SaaS、权限与营销系统 | 多租户 SaaS 系统、权限系统、营销系统 | `P1` | `A` | 未学习 | `12-multi-tenant-saas-auth-and-marketing.md` |

### 第 5 章 API 与服务治理

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 5.1 | RESTful API 与 gRPC / Protobuf | RESTful API Design、gRPC、Protobuf 跨语言服务契约 | `P0` | `S` | 未学习 | `13-rest-grpc-protobuf-interface-design.md` |
| 5.2 | API 演进与契约测试 | API Versioning、API Compatibility、Contract Testing、Backward Compatibility | `P1` | `A` | 未学习 | `14-api-versioning-compatibility-and-contracts.md` |
| 5.3 | 超时取消传播与 Service Mesh | Deadline Propagation、Cancellation Propagation、Service Mesh、Service Governance | `P1` | `A` | 未学习 | `15-deadline-cancellation-and-service-mesh.md` |

### 第 6 章 系统设计方法论

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 6.1 | 需求拆解、容量估算与建模闭环 | 需求分析、非功能性需求、架构约束识别、容量估算、数据模型设计、接口设计、模块拆分 | `P0` | `S` | 未学习 | `16-system-design-requirements-capacity-modeling.md` |
| 6.2 | 方案对比、风险分析与 ADR | 方案对比、Trade-off Analysis、架构风险分析、ADR、架构评审、技术债管理 | `P0` | `S` | 未学习 | `17-tradeoff-analysis-risk-and-adr.md` |
