---
title: 1.1 Agent 系统整体架构与平台化设计
domain: 01-agent-architecture-runtime
priority: P0
depth: S
status: 已理解
cs_prerequisites:
  - ../csFoundation/07-cross-domain/01-request-to-agent-tool-call-lifecycle.md
  - ../csFoundation/07-cross-domain/05-deterministic-microservices-vs-agent-systems.md
updated: 2026-12-29
---

# 1.1 Agent 系统整体架构与平台化设计

## 1. 学习目标
- 讲清 Agent 系统与传统微服务在控制流、状态生命周期和失败模式上的本质差异，不再把 Agent 误解为“传统 Controller 里多调一次 LLM”。
- 能够独立划分生产级 AI Agent 平台的三层拓扑（Java Gateway / Python Runtime / MCP Tool Server）与各自不可逾越的职责边界。
- 掌握从单业务脚本向多租户、可配置 Agent Platform 演进时的通信选型（HTTP/SSE vs gRPC/Protobuf）与上下文传播原则。

---

## 2. 前置知识（来自 `csFoundation`）
- [X.1 一次网络请求到 Agent Tool Call 的全链路资源拆解](../../csFoundation/07-cross-domain/01-request-to-agent-tool-call-lifecycle.md) —— Java Netty EventLoop 与 Python `asyncio` 进程隔离、序列化通信与资源边界。
- [X.5 确定性微服务 vs 非确定性 Agent Systems 架构范式](../../csFoundation/07-cross-domain/05-deterministic-microservices-vs-agent-systems.md) —— 控制流、耗时模型与连接/任务解耦的底层依据。

---

## 3. 核心概念与本质差异（`01.1.1`）

### 3.1 为什么不能把 Agent 理解为“Service 中多调一次 LLM”
在传统 Spring Boot 微服务中，一条典型请求是 `Controller → Service → Repository`：路径在编译期基本确定，单次请求通常在几十毫秒内完成，状态由数据库事务在一次调用内收口。

如果把 Agent 硬塞进传统同步 Service 链路，会立即撞上四重冲突：
1. **请求-响应短链路 vs 有状态长循环（Stateful Reasoning Loop）**：Agent 往往需要经历多轮 `推理 → 调工具 → 观察结果 → 再推理`，单次任务可能持续数十秒甚至跨分钟，不能长期占用普通 HTTP 同步工作线程。
2. **确定性分支编排 vs 模型驱动动态控制流**：传统 `if/else` 或固定 DAG 由开发者写死；Agent 的下一步调用哪个工具、何时结束，由模型在运行时根据上下文动态决策（且具有非确定性）。
3. **Task 生命周期与连接生命周期分离**：用户刷新页面、切后台、网络闪断都会导致 HTTP/SSE 连接断开，但后台 Agent Task 往往仍需继续推进或安全挂起；反之，连接一直挂着也不代表任务可以无限跑下去。
4. **Checkpoint 对长任务恢复的决定性意义**：传统请求失败直接返回错误重试即可；Agent 跑到第 7 步时如果遇到进程重启、HITL 人工审批等待或下游限流，没有持久化 Checkpoint 就只能从第 1 步重跑，既浪费 Token 成本，又可能重复触发前面已执行的外部副作用。

| 对比维度 | 传统微服务系统 | 生产级 Agent 系统 | 架构影响 |
| :--- | :--- | :--- | :--- |
| **执行路径** | 编译期确定的分支 / 静态 DAG | 模型动态决策的 Stateful Loop | 必须由 Runtime 施加步数/预算硬约束 |
| **耗时特征** | 毫秒级短请求 | 秒级～分钟级长任务（流式输出） | 需要 SSE 异步流 + 连接/任务生命周期解耦 |
| **状态恢复** | 单次请求失败即整体回滚或重放 | 基于 **Checkpoint** 断点暂停与恢复 | 必须显式持久化每步 State 与执行游标 |
| **安全边界** | 校验用户输入参数即可 | 需防范模型幻觉与间接 Prompt 注入 | 模型输出参数不可直接当作可信身份/权限 |

---

## 4. 生产级 Agent 平台三层核心拓扑与职责划分（`01.1.2`）

在 Java 后端 + Python AI 生态的双栈工程体系下，生产级 Agent 平台通常拆分为**接入网关层、运行时编排层、工具能力层**三层协同：

```mermaid
flowchart LR
    Client["Client (Web / CLI)"] -->|"HTTP / SSE (Token, Idempotency-Key, Last-Event-ID)"| GW["Agent Gateway (Java / Spring Boot / Netty)"]
    GW -->|"鉴权 / 限流 / 幂等 / Task 入口"| PG[("PostgreSQL (Task / Checkpoint / 账务)")]
    GW -->|"事件流缓冲 / 锁 / 限流计数"| Redis[("Redis")]
    GW -->|"REST / gRPC (TraceId, TaskId, TenantId, Deadline)"| RT["Agent Runtime (Python / FastAPI / asyncio / LangGraph)"]
    RT -->|"状态机 / Loop / 预算 / Context / Model Routing"| LLM["LLM Provider"]
    RT -->|"Schema 校验后的受控工具调用"| MCP["Tool Server (MCP Server / Sandbox)"]
    RT -->|"持久化 Checkpoint"| PG
```

### 4.1 三层职责边界

| 层次 | 推荐技术栈 | 核心职责 | 严禁越界承担的职责 |
| :--- | :--- | :--- | :--- |
| **Agent Gateway** | Java / Spring Boot / Netty | 身份鉴权、多租户上下文注入、入口限流与跨层背压、幂等防重（`Idempotency-Key`）、SSE 长连接托管与断点续传、Task 生命周期入口管理 | 不直接承载复杂 Reasoning Loop、Prompt 组装与模型 SDK 编排 |
| **Agent Runtime** | Python / FastAPI / `asyncio` / LangGraph | 状态机驱动、Reasoning Loop 执行、Step / Token / Time 预算硬控制、Checkpoint 持久化、Context 装配、Model Routing | 不负责用户登录认证本身、不直接暴露公网连接保活、不写订单/账务等核心业务规则 |
| **Tool Server** | MCP Server / 业务微服务 / Sandbox | 工具注册与发现、入参 Schema 校验、权限隔离、超时与幂等执行、不可信代码执行沙箱 | 不直接信任模型拼出来的身份字段，不绕过业务权限校验 |

### 4.2 必须守住的五条架构红线

1. **Gateway 连接生命周期 ≠ Agent Task 生命周期**：SSE 断开时，Gateway 不应简单粗暴地强杀 Runtime 正在执行的核心 Task，而应把状态交给持久化层与事件游标（`Last-Event-ID`），支持重连回放。
2. **Tool Call 只是“执行意图”**：模型吐出 `tool_calls` JSON 仅表示“模型想这么做”，**不代表已经执行、也不代表允许执行**，必须经过 Runtime 拦截、校验、鉴权后才发往 Tool Server。
3. **MCP 协议 ≠ 安全沙箱**：MCP（Model Context Protocol）解决的是**能力发现与标准化接口通信问题**，本身不提供进程/内核/网络隔离；高危工具或代码执行仍需配合容器、`Namespace` / `Cgroups` / `Seccomp` 或 MicroVM 沙箱。
4. **Schema 校验 ≠ 权限校验**：JSON Schema 通过只说明参数类型、必填项格式合法（例如 `order_id` 是字符串），完全不代表当前用户或租户**有权**查询或修改这笔订单。
5. **可信上下文绝不轻信模型参数**：`TenantId`、`UserId`、角色权限等可信上下文必须由 Gateway 验签后从请求链路元信息透传到 Runtime 与 Tool Server，**绝不能让模型在 Tool 参数里自己填 `tenant_id` 并直接采信**（防止越权和 Prompt 注入篡改）。

---

## 5. 平台化演进与跨语言通信选型（`01.1.3`）

### 5.1 从单业务脚本到可配置 Agent Platform
早期用 Python 写一个面向单一场景的脚本非常快，但业务一旦增加到多个租户、多类 Agent、多模型供应商时，单脚本模式会暴露出三大瓶颈：
- 每个业务重复造轮子（各写一遍鉴权、限流、日志、重试、Checkpoint），质量参差不齐。
- 模型供应商切换、Prompt 调整、工具接入需要改代码重新发版。
- 缺少跨租户的统一 Tracing、Token 成本归因与预算隔离。

**平台化演进的核心原则**：**业务差异尽量配置化（Agent 定义、Prompt 模板、绑定工具集、预算配额），执行机制尽量平台化（统一 Gateway、Runtime 引擎、MCP 接入、观测与计费）。**

### 5.2 Java Gateway ↔ Python Runtime 通信选型与演进原则

| 通信分段 | 推荐协议 | 选型理由与演进策略 |
| :--- | :--- | :--- |
| **Browser → Gateway** | **HTTP + SSE** | 天然穿透浏览器与代理，适合服务端单向流式吐 Token 与控制事件；客户端指令通过普通 HTTP POST 下发 |
| **Gateway → Runtime（早期/中小规模）** | **REST / HTTP Streaming** | 调试直观、生态成熟、契约改动门槛低；**不为了追求技术先进而提前引入不必要复杂度** |
| **Gateway → Runtime（规模化/高吞吐）** | **gRPC / Protobuf** | 强契约（`.proto`）、二进制高效序列化、HTTP/2 多路复用、原生支持双向流与超时传播 |

### 5.3 跨服务上下文传播（Context Propagation）
无论内部采用 REST 还是 gRPC，Java Gateway 调用 Python Runtime 时必须在 Header / Metadata 中显式传播四类核心上下文：
- **`TraceId`**：串联单次技术请求链路（Gateway → Runtime → Tool/LLM）的排障依据。
- **`TaskId`**：绑定跨越多次请求、HITL 暂停或断线重连的持久业务长任务。
- **`TenantId`（及已鉴权 `UserId`）**：作为数据隔离、权限校验与 Token 成本归因的**唯一可信身份依据**。
- **剩余 `Deadline`**：逐跳传递剩余超时预算，防止上游早已超时返回，下游 Runtime 和 LLM 还在空转烧 Token。

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Java Gateway
    participant R as Python Runtime
    participant T as MCP Tool Server

    C->>G: POST /tasks (JWT, Idempotency-Key)
    Note over G: 验签提取 TenantId/UserId<br/>生成 TaskId / TraceId，计算 Deadline
    G->>R: StartTask (TraceId, TaskId, TenantId, Remaining Deadline)
    R-->>G: Stream Events (Token / ToolStatus)
    G-->>C: SSE (id: event_id, data: ...)
    Note over R,T: Runtime 剥离不可信参数<br/>注入可信 TenantId 调用工具
    R->>T: CallTool (args + trusted TenantId)
    T-->>R: Tool Result
```

---

## 6. 生产异常边界与设计注意事项
1. **Gateway 重试导致重复创建 Agent Task**：客户端超时重发时，若无 `Idempotency-Key` 与数据库唯一约束兜底，会同时拉起两个长任务烧双倍成本。
2. **Runtime 忽略剩余 `Deadline`**：Gateway 已经 504 断开了内部调用，Runtime 还在继续跑后面 5 轮 Tool Call。
3. **跨租户越权读取**：未在 Runtime/Tool 层强制绑定可信 `TenantId`，模型被诱导传入其他租户的资源 ID 造成越权。

---

## 7. 自测题
1. 为什么不能让模型直接在 Tool Call 参数中生成 `tenant_id` 并直接作为 Tool Server 查询数据库的过滤条件？
2. 在平台初期，Java Gateway 到 Python Runtime 之间如果团队规模较小、接口还在快速迭代，应该直接上 gRPC 还是先用 REST，为什么？
3. 为什么说“Schema 校验通过”和“MCP 协议接入”都不能等价于工具调用是安全的？
