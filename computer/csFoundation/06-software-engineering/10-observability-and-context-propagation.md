---
title: 7.1 可观测性三大支柱（Tracing、Metrics、Logging 与上下文传播）
domain: 06-软件工程
priority: P0
status: 已理解 / 待复习
tags: [observability, metrics, tracing, logging, context-propagation, traceparent, contextvars]
updated: 2026-12-21
verified: false
quiz_result: 完成 7.1 正式学习与验收，标为已理解 / 待复习
---

# 7.1 可观测性三大支柱（Tracing、Metrics、Logging 与上下文传播）

> **一句话定位**：掌握 Metrics（发现问题）、Tracing（定位卡点）与 Logging（解释根因）三大支柱的分工互补，以及跨线程、跨协程与跨进程边界的上下文传播机制。

## 1. 可观测性三大支柱对比

| 支柱 | 核心采集内容与工程特征 | 排障核心分工 |
| :--- | :--- | :--- |
| **Metrics（指标）** | 可聚合数值时间序列：**QPS、P95/P99 延迟、错误率、连接池使用率、LLM Token 生成速率** | **趋势监控与实时告警**（快速发现“系统出问题了、哪项指标异常”） |
| **Tracing（链路追踪）** | 通过 **`TraceId`、`SpanId`、`Parent Span`** 还原单次请求的跨服务调用树 | **定位瓶颈所在位置**（精确拆解 Gateway → Agent Runtime → LLM → Tool Call 各跳耗时分布） |
| **Logging（日志）** | **结构化 JSON 日志**，控制合理日志级别，记录关键业务状态与**异常堆栈** | **解释具体为什么出错**；**必须对敏感信息脱敏**，且**严禁在热路径刷屏记录大 Payload**（如完整 Prompt/响应体） |

---

## 2. 上下文传播（Context Propagation）

要把孤立的指标、调用链与离散日志串成可一键关联排查的闭环，必须在**异步边界**与**网络边界**完整传递 `TraceId`、`SpanId` 与业务 `TaskId`：

| 边界类型 | 典型传播机制与注意点 |
| :--- | :--- |
| **Java 跨线程边界** | 普通 `ThreadLocal` / MDC 在线程池切换、异步编排时会丢失；需显式捕获并传递上下文（如包装 `Runnable`/`Callable` 或使用上下文传播库） |
| **Python `asyncio` 协程边界** | 使用标准库 **`contextvars`**（按协程上下文自动隔离与传递，避免并发协程串号） |
| **HTTP 跨进程边界** | 标准 W3C **`traceparent`** 请求头（及自定义 `X-Task-Id` 等） |
| **gRPC 跨进程边界** | 通过 **gRPC Metadata** 携带追踪与任务标识 |
| **MQ 异步消息边界** | 通过 **MQ Message Header** 注入并在消费端恢复上下文，衔接异步链路追踪 |
