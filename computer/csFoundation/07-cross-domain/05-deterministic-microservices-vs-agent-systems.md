---
title: X.5 确定性微服务 vs 非确定性 Agent Systems 架构范式
domain: 07-跨领域综合知识
priority: P0
status: 已理解 / 待复习
tags: [cross-domain, agent-systems, microservices, java-gateway, python-runtime, hitl, grpc, eval, single-source-of-truth]
updated: 2026-12-28
verified: false
quiz_result: 完成 X.5 三大部分、五大维度与退款 Agent 端到端故障推演，标为已理解 / 待复习
---

# X.5 确定性微服务 vs 非确定性 Agent Systems 架构范式

> **一句话定位**：厘清 Java 后端工程师转向 AI Agent Runtime 设计时“哪些底层工程直觉可直接复用、哪些传统微服务假设必须重构”，并落地到 **Java 确定性控制面 + Python 非确定性推理面** 的混合架构与退款 Agent 端到端实战。

---

## 第一部分：可以直接复用的底层工程直觉

Agent Systems 并非抛弃传统微服务工程底座，而是建立在同样的 OS、网络与数据约束之上：

### 1. OS 与运行时
- **阻塞与非阻塞**：Netty EventLoop 与 Python `asyncio` 都依赖单线程/少线程事件循环，**绝对禁止在事件循环内部执行同步阻塞调用**（如在 `async` 函数内部误调 `time.sleep` 或同步阻塞 DB/HTTP 客户端会直接卡死整个事件循环）。
- **进程、线程、虚拟内存与 OOM 边界**：异步 I/O 只提高并发连接数，**不意味着没有内存与 CPU 约束**；容器依然受 **Cgroups `memory.max`** 硬上限约束，无界队列或过长上下文缓冲照样引发 `OOMKilled`。
- **沙箱隔离**：不可信代码与危险 Tool 必须放入 **Namespace + Cgroups + Seccomp** 隔离沙箱（[X.4 沙箱隔离](./04-agent-sandbox-isolation-and-resource-limits.md)）。

### 2. 网络与协议
- **TCP 流控 vs 应用层背压**：TCP `rwnd` 无法感知应用层无界队列积压，必须结合 Netty `WriteBufferWaterMark`、`autoRead(false)` 与有界队列实现跨层背压（[X.2 跨层背压](./02-cross-layer-backpressure-and-flow-control.md)）。
- **连接池、超时与 Deadline 对齐**：HTTP/2 与 gRPC 复用连接并传递 **Remaining Deadline**。
- **SSE 流式与断点续传边界**：SSE 需关闭代理缓冲（`proxy_buffering off` / `X-Accel-Buffering: no`）并配应用层心跳；**`SSE` 连接恢复（`Last-Event-ID`）不等于 `Agent Task` 恢复**，必须严格区分：
  - **`Task State`**：任务生命周期状态（如 `RUNNING` / `WAITING_APPROVAL` / `COMPLETED`）；
  - **`Event Stream`**：面向前端流式推送的有序事件日志（支撑 `Last-Event-ID` Replay）；
  - **`Checkpoint`**：工作流内部推理节点与恢复上下文快照。

### 3. 数据与分布式
- **ACID / MVCC 与事务边界**：**数据库本地事务无法自动覆盖 LLM、MCP Tool 与第三方支付/外部 API**，跨边界协调仍需 **Outbox / Saga** 与**幂等键（`Idempotency-Key`）**防止重复副作用（[X.3 一致性谱系](./03-consistency-spectrum-and-agent-memory.md)）。
- **稳定性与可观测性**：限流、熔断、舱壁隔离依然是核心护城河；**`Task ID`**（标识一个跨断线、跨审批的长生命周期 Agent 业务任务）与 **`Trace ID`**（标识单次网络调用链路）概念不同，二者需在 Tracing / Metrics / Logging / Audit 中协同关联。

---

## 第二部分：传统微服务假设必须重构的五大维度

### 1. 执行路径与控制流
- **静态预设分支/DAG → 模型动态决策**：传统微服务由代码写死调用路径；Agent 采用 **`Stateful Loop`（`State → Reasoning → Action → Observation`）**，由模型动态决定下一步调用什么工具。
- **必须引入硬性运行护栏**：由于循环步数不可预先确定，Runtime 必须强制配置 **`Max Steps`、`Token Budget`、`Time Budget`、`Tool Call Budget`、`Loop Detection`（死循环检测）与 `Termination Condition`**。
- **权责红线**：**模型决定“建议下一步做什么”，Runtime 决定“是否允许执行”**——绝不能把模型输出的 Tool Call 直接等同于系统授权。

### 2. 耗时与连接模型
- **毫秒级短请求 → 秒级至分钟级长任务**：Agent 关注 **`TTFT`（首字延迟）与 `TPOT`（每 Token 耗时）**。
- **连接与任务解耦**：必须将 **`Connection Lifecycle`（前端 SSE/WebSocket 连接）与 `Task Lifecycle`（后台 Agent 任务）彻底解耦**，依靠 **`Task ID` + 持久化 `Task State` + `Event Stream` + `Checkpoint`** 支撑断线续传与跨实例恢复，并通过 **Cancellation 传播**在用户主动取消或 Deadline 到期时及时中止上游推理。

### 3. 测试与质量保障
- **确定性单元测试 → 分层评测体系**：
  | 测试 / 评测类型 | 职责分工 |
  | :--- | :--- |
  | **Unit Test** | 验证确定性代码逻辑、状态机合法跃迁、权限/参数校验与护栏规则 |
  | **Integration Test** | 验证与真实 MySQL、Redis、MQ、gRPC 及外部协议的集成协作 |
  | **Agent Eval** | 评估非确定性智能体表现：**`Final Answer`、`Trajectory`（工具路径）、`Safety`、`Cost/Latency`** |
  | **Regression Eval** | 基于线上 Bad Case 沉淀 **`Golden Dataset`**，在改 Prompt、换模型或调 RAG 参数时回归对比 |
- **LLM-as-a-Judge 边界**：存在长度偏见、位置偏见与自身非确定性，**必须结合程序化断言与人工抽检校准**（详见 [5.2 Agent Eval](../06-software-engineering/12-non-deterministic-agent-eval.md)）。

### 4. 资源与成本模型
- **Token 成为一级资源约束**：不仅看 QPS/CPU，还必须管控 **Token Input / Output 与 `TPM`**。
- **区分 `Context Window` 与 `Task Token Budget`**：`Context Window` 是模型单次推理能容纳的上下文长度物理上限，而 `Task Token Budget` 是整个多轮任务允许消耗的总费用/Token 配额上限。
- **降本增效策略**：**小模型路由**、**语义缓存**（注意严格隔离租户/用户**权限**、合理 **TTL** 与**实时数据不可缓存边界**），以及长对话下的**上下文裁剪、摘要、压缩与降级**。

### 5. 安全与信任边界
- **默认不可信原则**：面对 **Prompt Injection** 与幻觉，**模型输出与生成参数均不可信**。
- **纵深控制**：必须执行服务端 **Tool 权限校验**、高危工具运行在 **Ephemeral Sandbox**，关键写操作强制触发 **HITL 审批（绑定具体操作与参数，并在执行前再次校验）**。
- **重要边界**：**`Cancellation`（取消传播）只中止尚未执行或进行中的推理/请求，绝对不等于数据库/业务事务回滚**（已产生的外部副作用仍需幂等或业务补偿）。

---

## 第三部分：Java Gateway + Python Agent Runtime 混合架构

### 1. 职责分工与跨语言边界

| 层次 / 边界 | 核心职责 |
| :--- | :--- |
| **Java 确定性控制面**（Gateway / Core） | • **Authentication / Authorization** 与 **多租户隔离**<br>• **RPM / TPM / 并发 / 单任务预算** 限流管控<br>• **幂等防重** 与 **Task 生命周期管理**<br>• **SSE 长连接与 `Last-Event-ID` 续传**<br>• **HITL 状态机**与审批参数复核<br>• **业务数据库与账务事务强一致**（Single Source of Truth）<br>• 全链路 Tracing / Metrics / Logging / Audit |
| **Python 非确定性推理面**（Agent Runtime） | • LLM SDK 与多模型适配层<br>• **`asyncio` 并发与流式处理**（仍受连接池/队列/内存上限约束）<br>• **Stateful Loop / Tree-of-Thoughts** 规划<br>• **MCP Tool 编排**与 **RAG 混合检索**<br>• **红线**：**Tool 权限绝不能由模型自行决定** |
| **跨语言边界** | • **gRPC / Protobuf** 强契约接口（注意：**使用 gRPC 不自动解决跨库一致性问题**）<br>• **Remaining Deadline** 与 **Cancellation 传播**<br>• **Redis / PostgreSQL** 外置共享状态 |

### 2. 三态分离与单一事实源（避免 Dual Source of Truth）
- **`Task State`**（控制面任务状态）与 **`Business State`**（如订单状态、退款单状态）**必须以 Java 控制面与核心业务 DB 为唯一事实源（Single Source of Truth）**；
- **`Agent State`**（推理中间记忆、Loop 步数、Tool 轨迹与 Checkpoint）由 Agent Runtime 围绕外置共享存储管理；
- **严禁让 Java 和 Python 同时独立维护并裁决同一份业务状态**，避免出现难以调和的 **Dual Source of Truth（双重事实源）** 分叉。

---

## 3. 端到端案例：退款 Agent Task 与七类故障推演

**正常主链路**：
`用户请求 → Java Gateway (鉴权/限流/幂等建 Task) → gRPC → Python Runtime (Agent Loop) → MCP Tool (订单查询) → 触发高风险动作 HITL 审批 → 用户确认并校验参数 → Java 业务服务执行退款 (DB 事务 + 幂等键) → 事件写入持久化流并 SSE 推送 → Task 完成`

### 常见故障推演与工程对策
| 故障场景 | 正确处理机制与边界 |
| :--- | :--- |
| **1. SSE 断开** | 仅前端连接中断，**后台 Task 不取消**；Event Stream 持续记录，重连后携带 `Last-Event-ID` 补发续传 |
| **2. 重复提交** | Gateway 依据用户请求 **`Idempotency-Key`** 拦截，直接返回已创建的 `taskId` 或已有结果（不同参数则拒绝冲突），避免重复发起 Agent Task |
| **3. Runtime 崩溃** | Gateway 感知 gRPC 断连；新实例或恢复任务读取外置 **Checkpoint + 已持久化的 Tool 执行记录（`task_id + step_id + idempotency_key`）** 恢复，防止已执行 Tool 重复触发 |
| **4. LLM 超时** | 受 Remaining Deadline 约束，触发重试（指数退避+Jitter，若仍超总 Deadline 则停止）或**降级备用模型 / 标记 Task 超时失败**，并释放资源 |
| **5. 人工拒绝（HITL Reject）** | HITL 状态机流转为拒绝，Runtime 收到明确拒绝 Observation 后终止危险调用并生成解释响应，Task 正常收尾 |
| **6. 退款响应丢失** | 超时不等于退款失败！业务服务依赖**退款单唯一约束 / 渠道 `Idempotency-Key`** 防止重复扣款，通过状态查询或异步对账确认真实结果后再更新 `Business State` |
| **7. 用户主动取消** | 用户调用取消接口 → Gateway 标记 Task 取消并向下游传播 **gRPC Cancellation** 中止模型推理；**若退款已发生外部副作用，Cancellation 不会自动回滚已提交事务**，需按业务状态走显式退款逆向/核对流程 |
