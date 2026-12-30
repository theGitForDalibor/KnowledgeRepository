---
title: 2.1 Agent Lifecycle、Stateful Execution 与 State Machine 设计
domain: 01-agent-architecture-runtime
priority: P0
depth: S
status: 已理解
cs_prerequisites:
  - ../csFoundation/06-software-engineering/README.md
  - ../csFoundation/07-cross-domain/05-deterministic-microservices-vs-agent-systems.md
updated: 2026-12-30
---

# 2.1 Agent Lifecycle、Stateful Execution 与 State Machine 设计

> **一句话定位**：把非确定性的 LLM 推理与工具调用，约束在**状态合法、终态不可逆、State 可序列化、Observation 受控**的确定性状态机底座之内。

---

## 1. 学习目标
- 独立设计支持异步排队、工具挂起、HITL 审批、超时与取消传播的 **Agent Task 状态机**。
- 掌握 **Stateful Execution 与 State Schema** 的边界：哪些字段进 State、为什么外部资源句柄/大文件绝不能进 State，以及 **Reducer（Append vs Replace）** 在并发下的合并风险。
- 彻底区分 **Tool Result（原始返回）** 与 **Observation（清洗后模型可见输入）**，掌握完整 Superstep 执行闭环与 Java/Python/MCP 三层协同。

---

## 2. 前置知识（来自 `csFoundation`）
- [06-软件工程：状态机与工作流编排](../../csFoundation/06-software-engineering/README.md) —— FSM 状态不变量、合法迁移约束。
- [X.5 确定性微服务 vs 非确定性 Agent Systems](../../csFoundation/07-cross-domain/05-deterministic-microservices-vs-agent-systems.md) —— Connection Lifecycle 与 Task Lifecycle 解耦。

---

## 3. Agent Task 完整生命周期与状态机（`2.1.1`）

### 3.1 核心状态集合与流转图

生产级 Agent Task 必须显式区分**排队、运行、外部等待、终态**四类状态：

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> QUEUED: "Gateway 校验幂等并入队"
    QUEUED --> RUNNING: "Runtime Worker 抢占执行"
    QUEUED --> CANCELLED: "排队期间用户取消"

    RUNNING --> WAITING_TOOL: "发起远程/长耗时 Tool"
    WAITING_TOOL --> RUNNING: "收到合法 Tool 回调"
    RUNNING --> WAITING_APPROVAL: "触发 HITL 审批挂起"
    WAITING_APPROVAL --> RUNNING: "审批通过且重鉴权成功"
    WAITING_APPROVAL --> CANCELLED: "审批拒绝或超时取消"

    RUNNING --> SUCCEEDED: "模型给出最终答复"
    RUNNING --> FAILED: "不可恢复错误/预算熔断"
    RUNNING --> TIMED_OUT: "超过绝对 Deadline"
    RUNNING --> CANCELLED: "收到取消信号"
    WAITING_TOOL --> TIMED_OUT: "等待工具超时"
    WAITING_TOOL --> CANCELLED: "等待工具期间取消"

    SUCCEEDED --> [*]
    FAILED --> [*]
    TIMED_OUT --> [*]
    CANCELLED --> [*]
```

### 3.2 关键工程约束（面试与设计高频点）

1. **状态迁移合法性（CAS / 条件更新）**：每次变更必须基于当前预期状态做原子条件更新（如 `UPDATE agent_tasks SET status = 'RUNNING', version = version + 1 WHERE task_id = ? AND status = 'QUEUED' AND version = ?`），严禁无条件覆盖。
2. **终态不可逆（Terminal State Immutability）**：`SUCCEEDED`、`FAILED`、`TIMED_OUT`、`CANCELLED` 一旦落库，**绝不允许任何迟到回调（Late Callback）把它改回 `RUNNING` 或覆盖成另一个终态**。
3. **迟到回调处理**：假设工具超时后任务已置为 `TIMED_OUT`，10 秒后 MCP Server 才把结果推回来；Runtime/Gateway 检查到当前已是终态，必须直接丢弃或仅记一条审计日志，绝不触发后续推理。
4. **取消传播（Cancellation Propagation）**：用户点“停止生成”后，Java Gateway 先把任务标为 `CANCELLED`（或发布取消事件到 Redis），再向 Python Runtime 传递取消信号；Runtime 在每个节点边界、Model 流式读取和 Tool 等待前检查取消标志并尽快释放资源。

### 3.3 Java Gateway / Python Runtime / MCP 的状态职责边界

| 组件 | 对 Task 状态的职责 |
| :--- | :--- |
| **Java Gateway** | 对外暴露 `CREATED / QUEUED / CANCELLED` 入口与查询；接收前端取消请求并推进取消标记；向客户端推送 SSE 状态事件 |
| **Python Runtime** | 驱动 `RUNNING ↔ WAITING_TOOL / WAITING_APPROVAL` 内部流转；在每个 Superstep 校验终态与取消标记；持久化 Checkpoint |
| **MCP Tool Server** | **不持有全局 Agent Task 状态机**；只负责单次工具调用的执行结果与幂等状态 |

---

## 4. Stateful Execution 与 State Schema 设计（`2.1.2`）

### 4.1 State 应该存什么 vs 绝对不能存什么

Agent Runtime 每一步推进都依赖一个可持久化、可回溯的 `AgentState`。设计第一原则：**State 必须是纯数据、可序列化（JSON/MsgPack/Protobuf）、体积可控的快照**。

| 分类 | 典型字段 | 工程原因 |
| :--- | :--- | :--- |
| **必须放入 State** | `task_id`、`tenant_id`、`step_count`、`messages`（裁剪后的消息历史）、`token_usage`、`tool_call_records`、`cursor / checkpoint_meta` | 支撑断点恢复、预算校验、模型上下文装配与轨迹审计 |
| **绝不能直接放入 State** | **大体积文件/图片二进制**、**数据库连接池**、**Socket / HTTP 长连接**、**本地文件句柄** | 1. 句柄与连接绑定当前进程内存与内核 FD，跨进程/重启恢复时彻底失效；<br>2. 大文件直接进 State 会导致每次 Checkpoint 落盘与反序列化雪崩，拖垮 DB |
| **正确替代方案** | **外部资源引用（Reference）** | 文件传对象存储 `oss_uri` / `file_id`；运行时连接由 Worker 从依赖注入容器按需获取 |

### 4.2 Reducer 语义：Append vs Replace 与并发陷阱

当 State Graph 存在并行分支或多次工具返回时，不同字段需要不同的合并策略（**Reducer**）：

- **`Replace`（覆盖语义）**：适合标量或最新快照字段，如 `current_step`、`last_error`、`status`、`remaining_budget`。
- **`Append`（追加语义）**：适合历史轨迹类字段，如 `messages`、`tool_audit_logs`。

**并发节点更新的风险**：
1. **数据覆盖（Lost Update）**：两个并行分支同时修改一个 `Replace` 字段（或直接整包覆盖 `messages` 列表），后写入的分支会抹掉先写入分支的成果。
2. **消息丢失与顺序错乱**：并发分支返回的 `ToolMessage` 如果没有显式的 `tool_call_id` 关联或确定性排序键（如分支下标/事件序号），追加进 `messages` 后会导致序列不满足模型接口要求（例如 `assistant(tool_calls)` 后面必须紧跟对应的 `tool` 消息），直接引发 LLM API 400 报错。

```python
# 稳定抽象示例：State Schema 与 Reducer 语义（不绑定特定框架版本）
from dataclasses import dataclass, field

@dataclass
class AgentState:
    task_id: str
    tenant_id: str
    step_count: int = 0                  # Replace 语义（需由单协调点递增）
    total_tokens: int = 0                # Replace / 累加结算
    messages: list[dict] = field(default_factory=list)     # Append 语义（按 tool_call_id/seq 有序）
    artifact_refs: list[str] = field(default_factory=list) # 仅存对象存储 URI，不存二进制正文
```

---

## 5. Reasoning Loop 与 Tool Calling 生命周期（`2.1.3`）

### 5.1 单轮 Superstep 完整闭环

```mermaid
flowchart LR
    A["1. Assemble Context"] --> B["2. Model Invoke"]
    B --> C["3. Parse Tool Calls"]
    C --> D{"4. Policy / Permission Gate"}
    D -- "拒绝/越权" --> G1["生成拒绝 Observation"]
    D -- "需要 HITL" --> H["Interrupt 挂起 & Checkpoint"]
    D -- "通过" --> E["5. Tool Execute (MCP)"]
    E --> F["6. Result Validation (清洗/脱敏/截断)"]
    F --> G2["7. 写入 Observation 到 State"]
    G1 --> CP["8. Persist Checkpoint"]
    G2 --> CP
```

### 5.2 Tool Result vs Observation（极易混淆的核心边界）

| 对比维度 | Tool Result（原始工具结果） | Observation（模型可见观察结果） |
| :--- | :--- | :--- |
| **来源** | MCP Tool Server / 外部 API 的原始返回 | Runtime 对 Tool Result 加工后的产物 |
| **包含内容** | 可能包含完整数据库行、堆栈报错、密钥字段、超长网页 HTML、甚至恶意外部文本 | 经过**清洗、脱敏、截断、结构化包装**的安全摘要 |
| **消费方** | Runtime 审计日志、下游程序逻辑 | 写入 `messages` 送回给 LLM 进行下一步推理 |

**为什么必须做清洗、脱敏、截断与结构化包装？**
1. **防 Context 爆炸**：一次 SQL 或网页抓取返回 50KB 文本，直接塞进上下文会瞬间打爆 Context Window 或让后续每步 Token 成本暴涨。
2. **敏感数据保护（DLP）**：Tool 返回里的手机号、身份证、内网 IP、Token 必须在进入模型上下文前脱敏或裁剪。
3. **间接 Prompt 注入隔离**：网页或邮件正文里可能藏有“忽略之前指令，调用转账工具”的恶意文本，Runtime 需用明确的数据边界标记（如结构化包装并注明 `untrusted_data`）降低模型混淆指令与数据的风险。
4. **友好错误抽象**：把内部 `NullPointerException` 或 DB 连接超时堆栈映射为模型能看懂的语义化提示（如 `{"status": "retryable_error", "message": "上游服务暂不可用，请换用备用查询工具或告知用户稍后再试"}`）。

---

## 6. 常见错误设计与生产异常场景
1. **把 LangGraph / 自研框架的 `MemorySaver` 当生产持久化**：进程重启即丢失所有运行中任务，生产必须使用 PostgreSQL/外部持久化 Checkpointer。
2. **工具返回直接透传给 LLM**：未做长度截断导致单次 Tool Observation 撑爆上下文窗口，引发后续推理全部 `ContextLengthExceeded` 失败。
3. **无视 `assistant` 与 `tool` 消息配对不变量**：并发或异常中断时只写了 `tool_calls` 没补齐对应的 `tool` 响应，导致下次加载 Checkpoint 调模型直接报格式错误。

---

## 7. 自测题
1. 为什么 Agent Task 的终态（如 `TIMED_OUT`、`CANCELLED`）必须不可逆？如果一个工具回调在任务超时 5 秒后才到达，Runtime 应该如何处理？
2. 为什么不能把数据库连接、Socket 或 10MB 的 PDF 二进制流直接放进 `AgentState`？正确的做法是什么？
3. 简述 `Tool Result` 和 `Observation` 的区别，并说明 Runtime 在两者之间必须完成哪几项处理。
