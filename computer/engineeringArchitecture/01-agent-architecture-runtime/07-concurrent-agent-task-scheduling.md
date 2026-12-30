---
title: 2.4 并发 Agent Task 调度与执行器设计
domain: 01-agent-architecture-runtime
priority: P0
depth: S
status: 已理解
cs_prerequisites:
  - ../csFoundation/03-operating-systems/README.md
  - ../csFoundation/07-cross-domain/02-cross-layer-backpressure-and-flow-control.md
updated: 2026-12-30
---

# 2.4 并发 Agent Task 调度与执行器设计

> **一句话定位**：**用 `asyncio` 处理高并发 I/O，用隔离进程/沙箱挡住 CPU 与不可信代码，用有界队列 + 公平调度 + 背压守住多租户稳定性**，并将 Task 执行与 SSE 连接彻底解耦。

---

## 1. 学习目标
- 清晰区分 **Concurrency（并发）** 与 **Parallelism（并行）**，掌握 Python `asyncio` 事件循环在 Agent Runtime 中的适用边界及阻塞陷阱。
- 能够设计 **Java Gateway + Queue/Scheduler + Python Runtime Worker** 的异步执行器架构，理解 `At-least-once` 投递、Lease 续约与 **Redis Stream vs Pub/Sub** 断线重连方案。
- 掌握多租户环境下的 **公平调度（WFQ/DRR、Priority Aging）**、**长短任务隔离**，以及基于有界队列与 `429 / 503` 的过载保护。

---

## 2. 前置知识（来自 `csFoundation`）
- [03-操作系统：Python GIL、`asyncio` 与线程模型](../../csFoundation/03-operating-systems/README.md) —— 单线程事件循环阻塞危害与进程隔离依据。
- [X.2 背压与流控的跨层视角](../../csFoundation/07-cross-domain/02-cross-layer-backpressure-and-flow-control.md) —— 有界队列、背压传导与 `Last-Event-ID` 事件回放。

---

## 3. 并发模型与长任务隔离（`2.4.1`）

### 3.1 Concurrency vs Parallelism 与 `asyncio` 边界
- **Concurrency（并发）**：单核或少数线程在多个等待中的任务间切换推进（适合等待 LLM 首字、等待 MCP HTTP 返回）。
- **Parallelism（并行）**：多核同时执行计算任务（受 Python GIL 限制，纯 Python CPU 计算无法靠单进程多线程并行）。
- **Python Runtime 并发分级治理**：
  1. **I/O 密集型（LLM 流式请求、MCP 远程调用、PG/Redis 异步驱动）**：使用 `asyncio` 协程并发，配合 `asyncio.Semaphore` 限制单 Worker 最大并发协程数。
  2. **同步阻塞调用陷阱**：若在 `async def` 内调用同步 `requests.get()` 或阻塞 DB 驱动，会卡死整个 Event Loop，导致同进程内所有其他租户的 Task 心跳超时与流式卡顿（必须使用异步客户端或卸载到线程池）。
  3. **CPU 密集任务（大文档分块解析、Embedding 预处理、本地重计算）**：交由 `ProcessPool` 或独立专用 Worker 进程处理。
  4. **不可信代码执行**：严禁在 Runtime 进程内 `exec`，必须交由独立 **Sandbox / MicroVM**。

### 3.2 租户配额与长短任务隔离
- **Head-of-Line Blocking（队头阻塞）**：如果 10 个重型深度研究任务（各跑 5 分钟）占满了 Worker，后面 100 个 2 秒即可完成的轻量问答任务会被无限饿死。
- **工程解法**：
  - **两级并发限制**：`全局最大并发上限` + `单租户最大并发配额（Tenant Quota）`，防止大租户挤占全部执行槽位。
  - **长短任务隔离（Worker Pool 分池）**：将快响应交互式 Task 与长耗时后台异步 Task 拆入不同的队列与 Worker Pool，互相隔离。

---

## 4. 任务队列与异步执行器架构（`2.4.2`）

### 4.1 整体分层与生命周期解耦

```mermaid
flowchart LR
    C["Client"] -->|"1. POST /tasks (HTTP)"| G["Java Gateway"]
    G -->|"2. 落库权威状态 QUEUED"| PG[("PostgreSQL (Task 权威状态)")]
    G -->|"3. 入队 task_id"| Q[("Bounded Task Queue")]
    Q -->|"4. At-least-once 拉取"| W["Python Runtime Worker"]
    W <-->|"5. CAS 抢占 / Lease 续约 / ACK"| PG
    W -->|"6. 写入带 sequence_id 的事件"| RS[("Redis Stream (持久化游标)")]
    G -->|"7. 消费/按 cursor 回放"| RS
    G -->|"8. SSE 推送 (id: sequence_id)"| C
```

### 4.2 执行器核心机制
1. **HTTP 请求生命周期与 Task 生命周期解耦**：`POST /tasks` 只需完成鉴权、幂等、入库与入队即返回 `task_id`（或随后建立 SSE 订阅），Task 推进完全由后台 Worker 驱动。
2. **PostgreSQL 作为 Task 状态权威来源**：队列只传递“待执行信号（`task_id`）”，Worker 拉取后必须回 PG 做条件抢占与 Lease 续约，避免队列消息重复导致多 Worker 同时执行同一任务。
3. **At-least-once 与幂等消费**：消息队列和重试机制天然可能重复投递，Worker 必须通过 PG 状态机条件更新 + `fencing_token` 保证重复投递安全跳过。
4. **重试、退避与死信队列（DLQ）**：区分可重试瞬时故障与不可恢复故障；超过最大重试次数的任务转入 DLQ，供人工排查或补偿，不无限堵死主队列。

### 4.3 Redis Stream vs Pub/Sub（为什么 SSE 断线重连不能只用 Pub/Sub）

| 对比维度 | Redis Pub/Sub | Redis Stream |
| :--- | :--- | :--- |
| **消息持久性** | Fire-and-forget，不存储历史消息 | **持久化有序日志**，支持按 ID/Cursor 范围回放 |
| **断线重连表现** | 断网几秒期间吐出的 Token **永久丢失** | 客户端带 `Last-Event-ID` 重连任意 Gateway 实例，**从游标继续消费不丢消息** |
| **消费模型** | 在线广播 | 支持 Consumer Group、ACK 与多实例平滑读取 |

> **关键设计**：Runtime 每产出一个流式 Chunk 或状态事件，分配单调递增的 `sequence_id` 写入对应 `task_id` 的 Redis Stream（配合合理 TTL）；Gateway 将 `sequence_id` 作为 SSE `id:` 下发，断线重连后基于 `(task_id, last_sequence_id)` 无缝续传。

---

## 5. 调度公平性与过载保护（`2.4.3`）

### 5.1 多租户公平调度算法
如果只用单一全局 FIFO 队列，某租户突发提交 1000 个任务就会把其他租户全部堵死：
- **Tenant-based Queue（按租户分桶队列）**：每个活跃租户拥有独立逻辑队列。
- **公平调度策略**：
  - **Weighted Fair Queuing（WFQ，加权公平队列）** / **Deficit Round Robin（DRR，赤字轮询）**：按租户等级（Free / Pro / Enterprise）分配权重或赤字额度，在各租户队列间轮转取任务，兼顾“高付费优先”与“低优先级不被饿死”。
- **Priority Aging（优先级老化）**：针对低优先级或等待过久的任务，随等待时间增长逐步提升调度权重，彻底消除 **Starvation（饥饿）**。

### 5.2 有界队列、准入控制与背压

```mermaid
flowchart TD
    REQ["新 Task 请求到达 Gateway"] --> CHECK{"准入控制: 队列深度 / 等待时间 / 租户并发是否超阈值?"}
    CHECK -- "租户配额耗尽" --> R429["返回 429 Too Many Requests + Retry-After"]
    CHECK -- "系统全局过载" --> R503["返回 503 Service Unavailable + Retry-After"]
    CHECK -- "准入通过" --> ENQ["写入有界队列 (Bounded Queue)"]
    ENQ --> POOL{"按长短任务分池 + WFQ/DRR 公平调度"}
    POOL --> WORKER["Python Runtime Worker 执行"]
```

- **绝对禁止无界队列**：队列深度必须设硬上限（Bounded Queue），否则突发流量会把内存撑爆，且排在队尾的任务等到执行时早已超过客户端 Deadline。
- **Admission Control（准入控制）**：Gateway 实时观测四个核心指标：
  1. `Queue Depth`（当前排队长度）
  2. `Queue Wait Time`（P95/P99 排队等待耗时）
  3. `Worker Utilization`（并发槽位利用率）
  4. `Retry Rate`（失败重试率，重试率飙升往往意味着下游 LLM/Tool 已拥塞）
- **明确拒收与退避**：触发过载保护时，Gateway 直接返回 `429`（租户限流）或 `503`（系统过载）并附带 `Retry-After` 响应头，引导客户端配合**指数退避 + Jitter** 重试。

---

## 6. 常见错误设计与生产异常
1. **用无界内存队列接所有任务**：导致排队等待时间远超业务 Deadline，Worker 辛辛苦苦跑完的任务，用户端早已超时放弃。
2. **用 Redis Pub/Sub 转发 SSE**：移动端切网络重连时必定丢字，且无法支持多 Gateway 实例平滑接管。
3. **只有全局单队列无租户隔离**：一个客户批量跑批处理脚本，直接拖垮全平台所有在线用户的对话响应。

---

## 7. 自测题
1. 为什么在异步任务执行器架构中，Redis Stream 比 Redis Pub/Sub 更适合承载 Agent SSE 流式事件？需要配合哪几个关键字段实现断线续传？
2. 如果平台同时有“2 秒实时对话”和“5 分钟代码分析”两类任务，而且存在大租户突发批量提交，调度层应如何设计才能同时避免 Head-of-Line Blocking 和小租户 Starvation？
3. 当队列等待时间（`Queue Wait Time`）已经接近甚至超过任务默认 `Deadline` 时，Gateway 为什么应该主动返回 `503 + Retry-After` 拒收新任务，而不是继续硬塞进队列？
