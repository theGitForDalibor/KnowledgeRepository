---
title: 6.3 背压、超时控制与断连恢复
domain: 04-计算机网络
priority: P0
status: 已理解 / 待复习
tags: [backpressure, zero-window, netty, watermark, deadline, idempotency, circuit-breaker, bulkhead, sse, reconnection]
updated: 2026-12-07
verified: false
quiz_result: 完成 6.3（6.3.1~6.3.6）全部正式学习与综合场景验收，标为已理解 / 待复习
---

# 6.3 背压、超时控制与断连恢复

> **一句话定位**：构建从内核 TCP 流控（`rwnd`/Zero Window）到应用层 Netty 水位线背压、全链路 Deadline 传播、幂等/退避/熔断/隔离以及长连接断点续传的端到端稳定性闭环。

---

## 1. 6.3.1 TCP 层背压与 Zero Window

- **发送速率的联合上限**：**`min(rwnd, cwnd)`**
  - **`rwnd`（接收窗口，Receive Window）**：接收端通过 TCP 头部通告的**当前内核接收缓冲区剩余可用空间**（流量控制，保护慢接收方）；
  - **`cwnd`（拥塞窗口，Congestion Window）**：发送端根据网络丢包/RTT 估算的**网络链路承载窗口**（拥塞控制，保护中间网络）。
- **Zero Window 与 Zero Window Probe（ZWP）**：
  - 当接收方应用层长期不调用 `read()` 消费，内核接收缓冲区写满后，接收端会向发送端通告 **`rwnd = 0`（Zero Window）**，发送端暂停发送新数据；
  - 为防止后续接收端恢复窗口的 ACK 丢失导致双方死锁，发送端会周期性发送 **Zero Window Probe（窗口探测包）** 查询对端最新 `rwnd`。
- **边界区分**：**TCP 流量控制（`rwnd = 0` 暂停发送）不等于关闭连接**（连接依然存活，只是暂缓数据推进）。

---

## 2. 6.3.2 应用层背压、Netty 水位线与 `autoRead`

### 为什么 TCP 背压无法自动保护 JVM 堆内存？
- **TCP 缓冲区 vs JVM 应用队列**：TCP `rwnd` 只反映**内核 Socket 接收缓冲区**是否已满；只要应用层不断从内核 `read()` 数据并塞入 **JVM 内存中的无界队列（或 Netty 出站写队列）**，内核接收缓冲区就不会满，TCP 背压无从触发，最终导致 **JVM 堆内存持续增长直至 OOM**。

### Netty 写水位线与滞回控制
```java
// 1. 配置高低水位线（滞回区间，防止在单一阈值附近频繁抖动切换）
bootstrap.childOption(ChannelOption.WRITE_BUFFER_WATER_MARK,
    new WriteBufferWaterMark(32 * 1024, 64 * 1024)); // low = 32KB, high = 64KB
```
- **核心机制**：
  - 待发送字节超过 **High Watermark（64KB）** 时，`channel.isWritable()` 变为 **`false`**；
  - 排空并回落到 **Low Watermark（32KB）** 以下时，`channel.isWritable()` 才重新变为 **`true`**（**滞回 Hysteresis** 设计避免频繁震荡）；
  - Netty 触发 **`channelWritabilityChanged`** 事件通知业务处理器。
- **联动上游降速（`autoRead`）与 LLM 流式边界**：
  - 当下游写通道不可写（`!downstream.isWritable()`）时，可对上游读取通道调用 **`upstream.config().setAutoRead(false)`**，暂停向 EventLoop 派发上游读事件，把背压逐级传导回上游甚至 TCP 层；待下游恢复可写后再 `setAutoRead(true)`。
  - **LLM Token 完整性**：面向普通对话的 LLM 流式输出通常不能随意丢弃中间 Token（否则语义破碎）；若下游客户端长期消费过慢且上游无法无限暂存，工程上需设定最大缓冲上限/超时策略并果断断开慢连接（结合 Task 持久化支持重连续传），而不是无限堆积堆内存。

---

## 3. 6.3.3 多层超时预算与 Deadline Propagation

### Timeout vs Deadline
| 概念 | 含义 | 跨跳传递特征 |
| :--- | :--- | :--- |
| **Timeout（相对超时）** | “这一跳最多等 $N$ 秒” | 每跳各自重新计时，容易导致总耗时失控或下游做无用功 |
| **Deadline（绝对截止时间）** | “整个请求必须在某时刻之前结束” | 沿调用链向下传递 **Remaining Timeout（剩余超时预算）** |

### 跨机器时钟与预算嵌套
- **跨机器单调时钟基准不同**：不同物理机/容器的 `System.nanoTime()` 单调时钟起点不同，墙上时钟（Wall Clock）也可能存在 NTP 偏差；因此 **gRPC Deadline** 等跨机协议在网络传输时通常编码为**相对剩余时间（Remaining Timeout）**，到达下游节点后再转换为下游本地时钟的截止时间。
- **多层超时预算嵌套（Java Gateway → Python Agent Runtime → LLM）**：
  - 下游单次超时与重试总耗时预算必须**小于**上游剩余预算（例如：Gateway 总预算 60s → 扣减网络与开销后传给 Python Runtime 55s → Runtime 调 LLM 设 45s 留出工具调用与后处理余量）。
- **Cancellation（取消传播）**：当入口客户端断开或总 Deadline 到期时，应通过 **gRPC Cancellation** 等机制向下游传播取消信号，及时中止 Python Runtime 与 LLM 推理，避免浪费 GPU/Token 算力。
- **关键边界**：**请求超时不等于服务端没有执行成功**（可能执行已落库或已完成扣费，仅响应未及时送达）。

---

## 4. 6.3.4 幂等重试、指数退避、Jitter、熔断与隔离

### 幂等与重试风暴防护
- **重试前置前提**：因为“超时 ≠ 失败”，写操作重试必须依赖**业务幂等性与 `Idempotency-Key`**；不同失败类型应区别对待：
  - `400` 参数错误 / `401` / `403` 等确定性客户端错误：**不应重试**；
  - 瞬时网络抖动、`503`、`ConnectTimeout`、幂等读请求（或带 `Idempotency-Key` 的写请求）：**可有限重试**。
- **指数退避（Exponential Backoff）+ Full Jitter**：
  - 单纯固定间隔或纯指数退避会让大量失败客户端在同一时刻齐刷刷重发，引发 **Retry Storm（重试风暴）** 压垮正在恢复的服务；
  - 加入 **Full Jitter**（在 `[0, base * 2^attempt]` 区间随机取等待时间）可将重试流量打散。
- **重试次数、Deadline 与取消的关系**：一旦总 **Deadline 到期**或收到 **Cancellation** 信号，即使尚未用完最大重试次数，也**必须立即停止继续重试**。

### 熔断器（Circuit Breaker）与舱壁隔离（Bulkhead）
- **Circuit Breaker 三态**：
  - **`Closed`（闭合）**：正常放行请求，统计失败率/慢调用率；
  - **`Open`（断开）**：错误率超阈值后直接快速失败（Fail Fast），不向故障下游发请求，避免线程和连接耗尽；
  - **`Half-Open`（半开）**：冷却时间后放行少量探测请求，成功则恢复 `Closed`，失败则退回 `Open`。
- **Bulkhead（舱壁隔离）**：通过**独立线程池、信号量、连接池上限与并发度限制**，将不同下游依赖（如非核心推荐服务 vs 核心支付/主模型）的资源隔离，防止单个慢依赖拖垮整个 Gateway 进程。

---

## 5. 6.3.5 `FIN`/`RST`、半死连接、重连、心跳与断点续传

### `FIN` vs `RST` 与半关闭 / 半死连接
| 概念 | 含义与行为 |
| :--- | :--- |
| **`FIN`（正常挥手）** | 优雅关闭方向，允许 **TCP Half-Close（半关闭）**：一端发 `FIN` 表示不再发送数据，但仍可继续接收对端未发完的数据 |
| **`RST`（异常重置）** | 强制立即销毁连接，丢弃未读/未发缓冲区数据，对端通常会收到 `Connection reset` |
| **Half-Open Connection（半开/半死连接）** | 一端机器断电、进程崩溃或网络闪断未发出 `FIN`/`RST`，另一端仍误以为连接处于 `ESTABLISHED` 状态 |

### 保活对比与多协议重连策略
- **TCP Keepalive vs 应用层心跳**：TCP Keepalive 默认空闲探测间隔通常在数小时级别，且可能受中间代理影响；长连接服务必须设计**应用层心跳**（如 SSE 注释行、WebSocket Ping/Pong、gRPC Keepalive）及时发现死连接与防止 NAT/Nginx 空闲掐断。
- **SSE / WebSocket / gRPC Streaming 重连恢复**：
  - **SSE `Last-Event-ID` 必须配合事件持久化**：仅靠浏览器自动重连携带 `Last-Event-ID` 不能自动恢复业务状态；服务端必须将事件按 `taskId` 与单调事件游标持久化（如 Redis / DB / Event Stream）。
- **连接生命周期与 Agent Task 生命周期分离**：
  - **核心架构原则**：前端 SSE/WebSocket 连接断开（如手机切后台、网络切换）**不应直接等同于用户取消 Agent 任务**；
  - **不同处理策略**：
    - **网络意外断开**：保持 Agent Task 在后台继续执行并持续写入持久化事件日志，客户端携带 `taskId` 与 `Last-Event-ID` 重连后从断点续传；
    - **用户主动取消**：显式调用取消接口，触发 **Cancellation 传播**中止 Runtime 与 LLM 生成。

---

## 6. 6.3.6 全链路综合场景架构要点

在 **`浏览器 (SSE) ↔ Java Gateway (Netty + OkHttp/gRPC) ↔ Python Agent Runtime ↔ LLM`** 典型生产链路中，各层稳定性机制协同如下：
1. **防慢消费者 OOM**：TCP 层 `rwnd = 0` 无法自动保护 JVM 堆内存。必须依靠 Netty `WriteBufferWaterMark` + `channelWritabilityChanged` + `autoRead(false)` 将背压传导至上游，并为慢客户端设置不可恢复断开阈值，防止无界队列打爆内存。
2. **防算力空转与雪崩**：入口 Gateway 设定总超时预算并通过 Remaining Timeout 向下传递 **gRPC Deadline**；超时或用户主动取消时立即触发 **Cancellation 传播**停止 LLM 推理。
3. **防重试风暴与级联故障**：仅对幂等操作或携带 `Idempotency-Key` 的写请求执行**有限重试 + 指数退避 + Full Jitter**，同时受总 Deadline 约束；结合 **Circuit Breaker**（三态快速失败）与 **Bulkhead**（连接池/并发/信号量隔离）保护核心服务。
4. **保活与无损重连恢复**：区分 `FIN`/`RST` 与半开连接，全链路统一应用层心跳与代理超时；将 **Agent Task 生命周期与前端连接生命周期解耦**，通过 **`taskId` + 持久化事件记录 + SSE `Last-Event-ID`** 支持跨断线甚至跨 Gateway 实例的无缝续传。
