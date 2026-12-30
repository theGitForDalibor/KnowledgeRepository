# 01. AI Agent 系统架构与 Runtime

> **模块定位**：本知识库**第一优先级核心模块**。目标是从“会用 LangChain / LangGraph / LangChain4j 调 API”，进阶到能够独立设计、实现和治理生产级 **Agent Runtime 与 Agent Platform**。  
> **返回总览**：[全局 README](../README.md) | [学习路线](../LEARNING-ROADMAP.md) | [掌握度追踪表](../MASTERY-TRACKER.md) | [项目路线](../PROJECT-ROADMAP.md)

---

## 一、前置依赖（来自 `csFoundation`）

- **状态机与工作流编排**：[`01-数据结构与算法` DAG/拓扑排序](../csFoundation/01-data-structures-and-algorithms/README.md)、[`06-软件工程` 状态机与 HITL](../csFoundation/06-software-engineering/README.md)
- **运行时并发与隔离**：[`03-操作系统` 进程/协程/GIL/`asyncio`](../csFoundation/03-operating-systems/README.md)、[`X.4` Agent 执行沙箱隔离](../csFoundation/07-cross-domain/04-agent-sandbox-isolation-and-resource-limits.md)
- **全链路通信与一致性**：[`X.1` 全链路资源拆解](../csFoundation/07-cross-domain/01-request-to-agent-tool-call-lifecycle.md)、[`X.2` 跨层背压](../csFoundation/07-cross-domain/02-cross-layer-backpressure-and-flow-control.md)、[`X.3` 一致性谱系与 Agent Memory](../csFoundation/07-cross-domain/03-consistency-spectrum-and-agent-memory.md)、[`X.5` 微服务 vs Agent Systems](../csFoundation/07-cross-domain/05-deterministic-microservices-vs-agent-systems.md)

---

## 二、模块统计

- **章节数**：6 章
- **知识点总数**：20 个
- **已完成（已理解/已掌握）**：6 / 20（`1.1`、`1.2`、`2.1`、`2.2`、`2.3`、`2.4`；第 2 章 `P0` 主干已全完成）
- **优先级分布**：`P0`: 15 | `P1`: 5 | `P2`: 0
- **掌握深度分布**：`S`: 15 | `A`: 5 | `B`: 0

---

## 三、知识点索引

### 第 1 章 Agent Architecture

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 1.1 | Agent 系统整体架构与平台化设计 | Agent 系统整体架构、Agent vs 传统微服务、Agent 平台化设计、Agent Gateway / Runtime / Tool Server 职责划分 | `P0` | `S` | 已理解 | [01-agent-platform-architecture.md](./01-agent-platform-architecture.md) |
| 1.2 | Agent Runtime 职责边界与核心抽象 | Agent Runtime 职责边界；Agent、Workflow、Tool、Model、Memory 的关系与协同 | `P0` | `S` | 已理解 | [02-agent-runtime-responsibilities.md](./02-agent-runtime-responsibilities.md) |
| 1.3 | 单 Agent 与 Multi-Agent 架构演进 | 单 Agent 与 Multi-Agent 架构对比、演进触发条件与平台化接入 | `P1` | `A` | 未学习 | `03-single-vs-multi-agent-architecture.md` |

### 第 2 章 Agent Runtime 内部机制

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 2.1 | Agent Lifecycle 与 State Machine | Agent Lifecycle、Stateful Execution、Agent State Machine、Reasoning Loop、Tool Calling 生命周期、Tool Result 与 Observation | `P0` | `S` | 已理解 | [04-agent-lifecycle-and-state-machine.md](./04-agent-lifecycle-and-state-machine.md) |
| 2.2 | 执行预算与失控防护 | Max Steps、Token Budget、Time Budget、Loop Detection、Planning / Replanning 边界 | `P0` | `S` | 已理解 | [05-execution-budgets-and-loop-detection.md](./05-execution-budgets-and-loop-detection.md) |
| 2.3 | Checkpoint 与恢复控制 | Checkpoint 与 Resume、Pause / Resume / Cancel、Runtime Crash Recovery | `P0` | `S` | 已理解 | [06-checkpoint-resume-and-crash-recovery.md](./06-checkpoint-resume-and-crash-recovery.md) |
| 2.4 | 并发 Agent Task 调度与执行器 | 并发 Agent Task 调度、任务队列与执行器设计、Java Gateway + Python Runtime 异步协同 | `P0` | `S` | 已理解 | [07-concurrent-agent-task-scheduling.md](./07-concurrent-agent-task-scheduling.md) |
| 2.5 | Runtime 隔离与资源治理 | 租户/任务级 Runtime 隔离、内存/CPU/并发治理与背压传导 | `P1` | `A` | 未学习 | `08-runtime-isolation-and-resource-governance.md` |

### 第 3 章 Planning 与多 Agent

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 3.1 | 核心推理与规划模式 | ReAct、Plan-and-Execute、Reflection 内部执行机制、适用场景、延迟/Token 成本与工程取舍 | `P0` | `S` | 未学习 | `09-planning-patterns-react-plan-execute-reflection.md` |
| 3.2 | 高级规划模式与工程取舍 | Tree of Thoughts、Hierarchical Planning 执行机制、剪枝预算与工程落地边界 | `P1` | `A` | 未学习 | `10-advanced-planning-tot-and-hierarchical.md` |
| 3.3 | Multi-Agent 协作与适用边界 | Multi-Agent Collaboration、Supervisor / Worker、Agent Handoff、Agent Communication、State Management、Failure Handling、何时需要与何时不需要 Multi-Agent | `P1` | `A` | 未学习 | `11-multi-agent-collaboration-and-tradeoffs.md` |

### 第 4 章 Context Engineering

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 4.1 | Context Window 管理与装配 | Context Window 管理、Context Assembly、Context Compression、Conversation History、Short-term Memory、Working Memory | `P0` | `S` | 未学习 | `12-context-window-assembly-and-compression.md` |
| 4.2 | Long-term Memory 架构与治理 | Long-term Memory、Memory Retrieval、Memory Write Policy、Memory Consistency、Memory Decay | `P0` | `S` | 未学习 | `13-long-term-memory-architecture-and-governance.md` |
| 4.3 | 多租户 Context 隔离与安全 | Context Isolation、多租户上下文隔离、Context Injection 与安全边界 | `P0` | `S` | 未学习 | `14-multi-tenant-context-isolation-and-security.md` |

### 第 5 章 Tool Engineering

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 5.1 | Tool Schema、Registry 与生命周期 | Tool Schema 设计、Tool Registry、Tool Discovery、Tool Calling、Tool Result Validation、Tool Lifecycle、Tool Observability | `P0` | `S` | 未学习 | `15-tool-schema-registry-and-lifecycle.md` |
| 5.2 | MCP 协议架构与工程落地 | MCP Architecture、MCP Client / Server、能力协商与跨进程调用边界 | `P0` | `S` | 未学习 | `16-mcp-architecture-and-engineering.md` |
| 5.3 | Tool 可靠性与 HITL 控制 | Tool Permission、Tool Idempotency、Tool Timeout、Tool Retry、Tool Execution Sandbox、HITL | `P0` | `S` | 未学习 | `17-tool-reliability-sandbox-and-hitl.md` |

### 第 6 章 Agent Security

| 编号 | 知识点 | 覆盖核心内容 | 优先级 | 深度 | 状态 | 建议文件名 |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 6.1 | Prompt Injection 与非信任输出隔离 | Prompt Injection、Indirect Prompt Injection、Untrusted Tool Output 隔离处理 | `P0` | `S` | 未学习 | `18-prompt-injection-and-untrusted-output.md` |
| 6.2 | 零信任工具权限与敏感数据保护 | Tool Permission Boundary、Least Privilege、Zero Trust、Tenant Isolation、Sensitive Data Protection、HITL Approval | `P0` | `S` | 未学习 | `19-agent-zero-trust-least-privilege-and-dlp.md` |
| 6.3 | 执行沙箱、安全审计与安全评测 | Sandbox、Agent Audit、Agent Security Evaluation | `P1` | `A` | 未学习 | `20-agent-sandbox-audit-and-security-eval.md` |
