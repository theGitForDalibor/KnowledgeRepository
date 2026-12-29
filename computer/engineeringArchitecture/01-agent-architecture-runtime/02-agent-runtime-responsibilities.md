---
title: 1.2 Agent Runtime 职责边界与核心抽象关系
domain: 01-agent-architecture-runtime
priority: P0
depth: S
status: 已理解
cs_prerequisites:
  - ../csFoundation/06-software-engineering/README.md
  - ../csFoundation/07-cross-domain/05-deterministic-microservices-vs-agent-systems.md
updated: 2026-12-29
---

# 1.2 Agent Runtime 职责边界与核心抽象关系

## 1. 学习目标
- 清晰界定 **Agent、Workflow、Model、Tool、Memory** 五大核心抽象的定位，消除“Agent = LLM”“Workflow 取代 Agent”等常见混淆。
- 彻底掌握 Agent Runtime 作为**“裁判与执行底座”**的职责边界：什么该管、什么不该管，以及 HITL 挂起恢复的真实机制。
- 建立**稳定架构抽象（State Graph / Reducer / Checkpointer / Interrupt）**与**易变框架 API** 之间的分层认知。

---

## 2. 前置知识（来自 `csFoundation`）
- [X.5 确定性微服务 vs 非确定性 Agent Systems 架构范式](../../csFoundation/07-cross-domain/05-deterministic-microservices-vs-agent-systems.md) —— Stateful Loop、Budget 控制、Task State 与 Checkpoint 的跨层映射。
- [06-软件工程：状态机与工作流编排](../../csFoundation/06-software-engineering/README.md) —— FSM 状态建模、DAG 编排与 HITL 审批节点设计。

---

## 3. 五大核心抽象及其协同关系（`01.2.1`）

在一个生产级 Agent Runtime 中，不能把所有逻辑揉成一团 Prompt + `while True` 循环，而必须拆清五个核心抽象：

| 核心抽象 | 本质定位 | 职责范围 | 常见误区纠偏 |
| :--- | :--- | :--- | :--- |
| **Agent** | **决策主体** | 封装目标、系统策略（Policy）、人设、可用工具范围与行为边界 | **Agent ≠ Model**：Model 只是推理引擎，Agent 是带有状态、策略与工具边界的完整执行体 |
| **Workflow** | **编排骨架** | 确定性或半确定性的 DAG、节点、条件边与可控循环结构 | **Agent 与 Workflow 不是互相替代**：Workflow 负责守住业务硬约束（如“风控前置、审批后置”），Agent 在允许的子节点内动态决策 |
| **Model** | **推理引擎** | 提供**无状态**的文本/结构化推理能力，生成回复或 Tool Call 意图 | Model 本身不保存跨轮记忆，也不直接执行副作用动作 |
| **Tool** | **外部动作与读写边界** | 执行外部查询、API 变更、代码沙箱运行等有副作用或取数的能力 | **Model 提出 Tool Call，Runtime 控制执行，Tool Server 执行实际操作** |
| **Memory** | **状态与记忆体系** | 分为 Working Context、Checkpoint、Long-term Memory 三层 | 三者生命周期、读写频率和一致性要求完全不同，不能混为一谈 |

### 3.1 Memory 三层职责辨析

| 记忆层次 | 生命周期与存储载体 | 核心用途 | 典型问题 |
| :--- | :--- | :--- | :--- |
| **Working Context** | 单次任务/当前上下文窗口（内存装配） | 送给 Model 本轮推理的提示词、近期对话与中间 Observation | 超过 Context Window 会溢出、稀释注意力、推高 Token 成本 |
| **Checkpoint** | 任务级（PostgreSQL / 持久化存储） | 记录每一步执行后的 State 快照，支持暂停、崩溃恢复与 HITL | 缺失会导致故障或人工确认后无法从断点续跑 |
| **Long-term Memory** | 跨任务/跨会话（PG + Vector DB） | 沉淀用户偏好、历史经验、领域知识，供后续任务检索召回 | 存在召回噪音、过期衰减（Decay）与多租户隔离风险 |

---

## 4. Runtime 的“裁判与执行底座”职责边界（`01.2.2`）

### 4.1 核心第一原则

> **Model 决定“下一步想做什么”，Runtime 决定“是否允许做、还能不能做、失败了怎么办”。**

```mermaid
flowchart TD
    S["读取当前 State & Checkpoint"] --> B{"预算 / 循环 / 状态校验"}
    B -- "超限或终止" --> END["安全结束 / 降级返回"]
    B -- "允许继续" --> M["Model 推理 (生成回复或 Tool Call 意图)"]
    M --> D{"是否包含 Tool Call?"}
    D -- "否 (最终答复)" --> CP1["持久化 Checkpoint"] --> OUT["输出最终结果"]
    D -- "是" --> P{"Runtime 校验: 权限 / Schema / 是否需 HITL?"}
    P -- "拒绝 / 非法" --> OBS1["写入拒绝 Observation 反馈给 Model"] --> CP2["持久化 Checkpoint"] --> B
    P -- "需要 HITL 审批" --> INT["触发 Interrupt 挂起任务 & 落盘 Checkpoint"]
    P -- "允许执行" --> EXEC["调用 MCP / Tool Server 执行"]
    EXEC --> OBS2["校验 Tool Result 并写入 State"] --> CP2
```

### 4.2 Runtime 应该负责 vs 不应该负责

- **Runtime 必须负责（平台级执行控制）**：
  1. **状态流转驱动**：严格按 State Machine 推进节点与条件边，拒绝非法状态跳转。
  2. **硬预算拦截**：强制执行 `Max Steps`、`Token Budget`、`Time Budget`，防止无限循环或失控刷账单。
  3. **Checkpoint 落盘**：每完成关键步或发生 Interrupt 前持久化状态，保障 Crash Recovery。
  4. **Tool 校验与审计**：拦截模型发出的 Tool Call，做参数校验、权限核验、调用计数与审计日志记录。
  5. **HITL 挂起与恢复**：真正释放执行线程/协程并将状态持久化，等待外部批准信号后再恢复运行。

- **Runtime 不应该负责（越界耦合反模式）**：
  1. **核心业务域规则**：如订单定价、账务清结算、风控授信计算——这些必须由业务微服务或 Tool Server 内部保障，不能指望靠 Runtime 的 Prompt 或编排代码维护资金正确性。
  2. **前端连接保活**：如 SSE 心跳帧、连接断线重连细节——应由 Java Gateway 托管。
  3. **用户登录认证本身**：Token 验签与身份解析应在 Gateway 完成，Runtime 只接收可信身份上下文。

### 4.3 HITL（Human-in-the-Loop）的工程本质
**HITL 绝对不是在 Prompt 里写一句“高危操作前请先问一下用户”**（模型随时可能忽略或被注入绕过），而是 Runtime 层面的**确定性中断与恢复机制**：

```mermaid
sequenceDiagram
    participant U as User / Approver
    participant G as Java Gateway
    participant R as Python Runtime
    participant DB as PostgreSQL (Checkpoint)

    R->>R: Model 请求调用高危 Tool (如退款/删库)
    R->>DB: 保存当前 State + 待审批 Tool 信息 (状态=WAITING_APPROVAL)
    R-->>G: 返回 Interrupt 事件 (释放协程资源)
    G-->>U: SSE 推送审批卡片 (含 action_id)
    Note over U,G: 人工等待数分钟甚至数小时...
    U->>G: POST /tasks/{id}/approve (批准)
    G->>R: ResumeTask (TaskId, TenantId, ApproverId)
    Note over R,DB: 恢复前必须重新校验:<br/>1. 审批人权限与租户匹配<br/>2. Task 是否仍有效/未超时<br/>3. 剩余 Budget 是否充足
    R->>DB: 加载 Checkpoint 恢复 State
    R->>R: 执行被批准的 Tool 并继续 Reasoning Loop
```

---

## 5. 稳定原理 vs 易变框架实现（`01.2.3`）

AI Agent 框架迭代极快（如 LangGraph、LangChain4j 等），工程设计必须区分**长期稳定的架构抽象**与**随版本演进的框架实现**：

| 抽象概念 | 稳定架构本质（长期不变） | 框架实现层（版本敏感，如 LangGraph / LangChain4j） |
| :--- | :--- | :--- |
| **State Graph** | 将 Agent 执行建模为“共享状态 + 节点处理函数 + 条件路由边”的有向图 | 具体类与构建 API（如 `StateGraph`、`add_node`、`add_conditional_edges`） |
| **Reducer** | 定义多个节点或并发分支更新同一状态字段时的合并语义（覆盖 vs 追加） | Python `Annotated[list, operator.add]` 或特定框架消息累加器 |
| **Checkpointer** | 在每个 Superstep 边界将状态快照与执行游标原子持久化，支撑恢复与回溯 | `PostgresSaver` / `MemorySaver` 等具体持久化适配器接口 |
| **Interrupt** | 在执行流特定节点前/中暂停运行、交出控制权并等待外部输入再 `Resume` | 框架提供的 `interrupt()` 函数或 `interrupt_before` 配置参数 |

> **版本边界提示**：上述框架类名和签名随 LangGraph / LangChain4j 小版本升级可能调整，设计自研 Runtime 或封装层时，**应针对“State / Reducer / Checkpointer / Interrupt”四类稳定职责定义内部抽象接口，避免业务代码直接强绑定某个框架的当前版本 API**。

---

## 6. 生产异常边界与常见误区
1. **HITL 恢复时不重新鉴权与检查预算**：任务挂起 2 小时后审批通过，期间用户权限已被收回或任务已超过最大有效期，恢复时若直接放行执行工具，会酿成越权事故。
2. **把 Checkpoint 当成 Long-term Memory 使用**：把几十轮完整工具原始 JSON 日志一直塞进 Checkpoint 并原封不动喂给模型，导致后续每一步 Token 成本指数级膨胀。
3. **误以为“用了 Workflow 框架就不需要 Runtime 硬约束”**：即便用了 Graph 编排，只要图中存在动态循环边（Agent 节点 ↔ Tool 节点），没有 `Max Steps` 和 `Loop Detection` 依然会无限死循环。

---

## 7. 自测题
1. 为什么说 “Agent 与 Workflow 不是互相替代的关系”，在企业生产系统中两者通常如何配合？
2. 当一个 HITL 审批请求在 3 小时后被用户点击“同意”恢复执行时，Runtime 在加载 Checkpoint 之后、执行 Tool 之前必须重新校验哪些边界条件？
3. 在评估 LangGraph 或 LangChain4j 时，哪些设计概念属于跨框架长期稳定的核心抽象，哪些属于应该被隔离的易变实现？
