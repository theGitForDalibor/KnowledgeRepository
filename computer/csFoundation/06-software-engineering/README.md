# 06. 软件工程（Software Engineering）

> **返回总览**：[全局 README](../README.md) | [学习路线](../LEARNING-ROADMAP.md) | [掌握度追踪表](../MASTERY-TRACKER.md)

---

## 1. 课程定位

软件工程决定了系统能否在需求变化和规模增长下保持可控。本课程跳过纯管理学教条，聚焦**复杂性控制、领域与状态抽象、分布式容错、可观测性以及非确定性 AI Agent 系统的测试评测与演进**，帮助将 Java 工程架构经验抽象为跨语言、跨范式的通用设计能力。

## 2. 核心学习目标

1. 掌握控制软件复杂性的第一性原理（模块化、信息隐藏、边界划分与依赖方向）。
2. 熟练运用状态机、管道与工作流抽象，统一建模业务引擎与 Agent Runtime。
3. 掌握分布式与外部依赖场景下的核心容错模式（超时、重试、熔断、幂等、限流）。
4. 建立以 Tracing/Metrics/Logging 为核心的可观测性体系与针对非确定性系统的评测（Eval）思维。
5. 理解重构、技术债管理、架构决策记录（ADR）与系统演进方法。

## 3. 知识体系总览

```text
01. 复杂性控制与模块化 ──▶ 02. 需求与领域建模 ──▶ 03. SOLID 与设计模式
                                                          │
                                                          ▼
06. 重构与技术债 ◀── 05. 测试与 Agent Eval ◀── 04. 架构抽象、容错与契约
         │
         ▼
07. 可观测性、CI/CD 与系统演进
```

## 4. 章节划分与知识点（共 19 个：P0=10, P1=7, P2=2）

### 第 1 章：软件工程基本思想与复杂度控制
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 1.1 | [软件的本质复杂性与偶然复杂性（银弹困境）](./16-essential-vs-accidental-complexity.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 1.2 | [模块化、信息隐藏与高内聚低耦合](./01-modularity-information-hiding-and-deep-modules.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |

### 第 2 章：需求分析与建模
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 2.1 | [需求边界识别与非功能性需求（性能/可用性/成本）](./17-requirements-boundaries-and-nfr.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 2.2 | [逻辑建模与领域建模（DDD 限界上下文、实体/值对象直觉）](./02-ddd-bounded-context-and-domain-modeling.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |

### 第 3 章：面向对象与设计原则
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 3.1 | [SOLID 设计原则与依赖倒置（DIP）](./03-solid-principles-and-dependency-inversion.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 3.2 | [核心设计模式（策略、模板方法、责任链、状态、观察者、适配器）](./04-core-design-patterns.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |

### 第 4 章：架构设计与系统抽象
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 4.1 | [分层架构、六边形/整洁架构与依赖方向控制](./05-layered-and-hexagonal-architecture.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 4.2 | [状态机与工作流编排抽象（管道、DAG、人机协同 HITL）](./06-fsm-workflow-dag-and-hitl.md) | `P0` | 编排抽象归属本课程；DAG 算法见 [01-数据结构](../01-data-structures-and-algorithms/README.md) | 已理解 / 待复习 |
| 4.3 | [分布式容错设计（超时、重试、熔断、幂等、限流与降级）](./07-distributed-resilience-and-rate-limiting.md) | `P0` | 模式设计归属本课程；网络层见 [04-网络](../04-computer-networks/README.md) | 已理解 / 待复习 |
| 4.4 | [接口契约设计与演进（向后兼容、Schema 校验与版本管理）](./11-api-contracts-and-schema-evolution.md) | `P1` | 本课程主归属 | 已掌握 |

### 第 5 章：软件测试与非确定性系统评测
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 5.1 | [测试金字塔（单元、集成、契约、端到端测试）](./08-testing-pyramid-and-contract-testing.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 5.2 | [非确定性系统评测（Agent Eval、基准集与 LLM-as-a-Judge）](./12-non-deterministic-agent-eval.md) | `P1` | 本课程主归属 | 已掌握 |

### 第 6 章：代码质量、重构与可维护性
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 6.1 | [代码坏味道识别与安全重构手法](./09-code-smells-and-safe-refactoring.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 6.2 | [技术债管理与架构决策记录（ADR）](./13-technical-debt-and-adr.md) | `P1` | 本课程主归属 | 已掌握 |

### 第 7 章：可观测性、CI/CD 与复杂系统演进
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 7.1 | [可观测性三大支柱（Tracing、Metrics、Logging 与上下文传播）](./10-observability-and-context-propagation.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 7.2 | [CI/CD 流水线、灰度发布与回滚机制](./14-cicd-canary-and-rollback.md) | `P1` | 本课程主归属 | 已掌握 |
| 7.3 | [遗留系统演进（绞杀者模式与防腐层 ACL）](./15-legacy-evolution-strangler-and-acl.md) | `P1` | 本课程主归属 | 已掌握 |
| 7.4 | 团队协作工程规范（Code Review、分支策略与文档即代码） | `P2` | 本课程主归属 | 暂时跳过 |
| 7.5 | 传统软件工程方法论演进（瀑布/敏捷/精益直觉） | `P2` | 本课程主归属 | 暂时跳过 |

## 5. 知识点前置依赖

- `1.2`（模块化）→ `2.2`（领域建模）→ `3.1/3.2`（SOLID 与设计模式）→ `4.1`（六边形/分层架构）。
- `4.1` + [01-数据结构：DAG](../01-data-structures-and-algorithms/README.md) → `4.2`（状态机与工作流编排）。
- [04-网络：超时与背压](../04-computer-networks/README.md) + [05-数据库：事务与幂等](../05-database-systems/README.md) → `4.3`（分布式容错设计）。
- `5.1`（传统确定性测试）→ `5.2`（非确定性 Agent Eval）。

## 6. 工程与架构关联

- **与 Java 后端工程的关联**：订单/支付状态机与管道编排；Spring 生态中依赖倒置与防腐层（隔离第三方支付/网关 SDK 变更）；基于 OpenTelemetry/SkyWalking 的全链路 Trace 排查。
- **与分布式系统的关联**：超时预算、退避抖动重试（Exponential Backoff + Jitter）与幂等键设计；熔断降级保护核心链路；契约测试保证微服务独立演进。
- **与 AI Agent 工程的关联**：将 Agent Runtime 拆分为稳定的核心循环（Core Loop）与可插拔的 Tool/Memory/Model Adapter（六边形架构）；用状态机管理多轮意图与 HITL 审批；用 Trace 观测每次 LLM 调用的 Token、Latency 与 Tool 入参出参；用 Eval 基准集替代传统断言验证 Prompt 与编排改动。

## 7. 推荐学习资料及对应章节

- **《软件设计的哲学》（A Philosophy of Software Design, John Ousterhout）**：全书短小精悍，重点读深模块（Deep Modules）与复杂性来源。
- **《微服务架构设计模式》/《Building Microservices》（Sam Newman）**：服务边界、容错模式与可观测性章节。
- **《重构：改善既有代码的设计》（Martin Fowler）** 第 1–3 章 + **Anthropic《Building Effective Agents》** 工程实践文章。

## 8. 能力验收标准

- [ ] 能用“深模块”与“依赖倒置”原则评审现有代码或 Agent 项目架构，识别出过度抽象或边界泄漏问题。
- [ ] 能针对多步骤状态流转（如订单履约或 Agent Workflow）设计出支持幂等重放与人工介入的状态机模型。
- [ ] 能为一套微服务或 Agent 系统设计完整的容错策略（超时/重试/熔断/限流）与可观测性指标方案。
- [ ] 能说明确定性单元测试与非确定性 Agent Eval 在断言方式、回归指标和 CI 门禁上的本质区别。
