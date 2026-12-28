# Engineering Architecture（工程架构与系统设计）

> **定位**：面向 `Java 后端（3–4 年）→ AI Agent Systems Engineering` 转型的高级工程架构与系统设计知识库。  
> **与 `csFoundation` 的关系**：与 [`../csFoundation`](../csFoundation/README.md) 并列。`csFoundation` 回答“**底层原理是什么、为什么这样工作**”；`engineeringArchitecture` 回答“**如何利用这些原理设计、构建、治理并运营生产级复杂系统与 Agent 平台**”。本库不重复讲授计算机基础，遇到前置理论时直接链接引用 `csFoundation`。

---

## 一、全局导航

### 核心管理与规划文档
- [架构总览（ARCHITECTURE）](./ARCHITECTURE.md) —— 知识库分层结构、五大模块边界与 `csFoundation` 依赖映射
- [学习路线（LEARNING-ROADMAP）](./LEARNING-ROADMAP.md) —— 跨模块依赖驱动的五阶段学习顺序与里程碑
- [掌握度追踪表（MASTERY-TRACKER）](./MASTERY-TRACKER.md) —— 78 个知识点的 `P0/P1/P2`、`S/A/B` 深度与五态进度追踪
- [综合项目路线（PROJECT-ROADMAP）](./PROJECT-ROADMAP.md) —— 贯穿全流程的「多租户生产级 AI Agent 平台」18 步演进与交付物规划
- [主题文档模板（topic-template）](./_templates/topic-template.md) —— 面向逐章教学与互动验收的标准知识文档模板

### 五大核心知识域 + 综合工程项目

| 编号 | 知识域 | 索引文档 | 章节 / 知识点 | `P0 / P1 / P2` | `S / A / B` | 核心工程目标 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 01 | AI Agent 系统架构与 Runtime | [01-agent-architecture-runtime](./01-agent-architecture-runtime/README.md) | 6 章 / 20 点 | `15 / 5 / 0` | `15 / 5 / 0` | 从调用框架进阶到设计生产级 Agent Runtime 与平台 |
| 02 | LLMOps 与 Agent 质量工程 | [02-llmops-agent-evaluation](./02-llmops-agent-evaluation/README.md) | 6 章 / 15 点 | `10 / 5 / 0` | `10 / 5 / 0` | 解决模型路由、Eval 评测、Tracing 可观测与成本治理 |
| 03 | 高级后端架构与系统设计 | [03-advanced-backend-system-design](./03-advanced-backend-system-design/README.md) | 6 章 / 17 点 | `12 / 5 / 0` | `12 / 5 / 0` | 复杂业务建模、高并发治理、分布式一致性与方法论 |
| 04 | 云原生与生产环境工程 | [04-cloud-native-production-engineering](./04-cloud-native-production-engineering/README.md) | 6 章 / 15 点 | `5 / 8 / 2` | `3 / 10 / 2` | 容器/K8s 部署、CI/CD 灰度、可观测性、压测与排障 |
| 05 | 工程设计与技术决策能力 | [05-engineering-design-decisions](./05-engineering-design-decisions/README.md) | 4 章 / 11 点 | `8 / 3 / 0` | `8 / 3 / 0` | 技术选型、ADR 决策、工程质量门禁与 AI Coding 协作 |
| **合计** | **五大核心知识域** | — | **28 章 / 78 点** | **`50 / 26 / 2`** | **`48 / 28 / 2`** | **形成 Java 后端 + AI Agent 双栈系统设计能力** |
| 项目 | 多租户生产级 AI Agent 平台 | [multi-tenant-agent-platform](./projects/multi-tenant-agent-platform/README.md) | 18 步演进 | — | — | Java Gateway + Python Runtime + PG/Redis + MCP + K8s |

---

## 二、双维度分级体系（优先级 × 掌握深度）

本知识库严格区分 **学习优先级** 与 **掌握深度**，避免平均用力或把框架 API 当成核心能力：

### 1. 学习优先级（投入顺序）
- **`P0`**：必须优先攻克，直接决定系统架构设计、Agent Runtime 落地、生产可靠性与技术决策能力。
- **`P1`**：需要掌握机制与工程应用，支撑完整平台交付与生产运维。
- **`P2`**：低相关或托管基础设施细节，按需了解概念与边界即可。

### 2. 掌握深度（能力要求）
- **`S`（深入掌握）**：底层机制 + 完整工作流程 + 架构设计 + 方案对比 + 异常边界 + 工程案例 + 独立设计能力。
- **`A`（理解并应用）**：核心概念 + 工作原理 + 典型场景 + 常见问题 + 合理选型与配置。
- **`B`（了解即可）**：是什么 + 解决什么问题 + 主要特点 + 适用场景。

---

## 三、渐进式教学与建档规范

1. **按需建档，拒绝空文件**：当前阶段仅建立总览、路线、追踪表与模块索引，**具体知识点 `.md` 文件在进入对应主题学习时再按 [`_templates/topic-template.md`](./_templates/topic-template.md) 创建**。
2. **区分稳定原理与易变实现**：对 LangGraph、MCP、LLM SDK、Kubernetes、OpenTelemetry 等快速演进技术，正文必须拆清“稳定底层原理”与“当前框架/版本实现”。
3. **教学与验收节奏**：每次学习聚焦 1 个知识点或 1 组紧密概念，配合架构图/时序图/Java-Python 职责边界说明，通过互动提问验收理解后再推进并更新 [`MASTERY-TRACKER.md`](./MASTERY-TRACKER.md)。
