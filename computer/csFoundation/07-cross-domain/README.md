# 07. 跨领域综合知识（Cross-Domain Synthesis）

> **域定位**：打破单门课程的孤岛，专门沉淀**跨越多个计算机基础域的综合性原理与系统级问题**。避免同一内容在多个课程目录重复记录。  
> **返回总览**：[全局 README](../README.md) | [学习路线](../LEARNING-ROADMAP.md) | [掌握度追踪表](../MASTERY-TRACKER.md)

---

## 核心主题索引

| 建议文件名 | 主题 | 涉及知识域 | 核心问题 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| [`01-request-to-agent-tool-call-lifecycle.md`](./01-request-to-agent-tool-call-lifecycle.md) | 一次网络请求到 Agent Tool Call 的全链路资源拆解 | 网络 + OS + 组成原理 | 从客户端发起请求到服务端线程/协程调度、LLM 流式返回与 MCP Tool 执行，CPU/内存/IO/网络各发生了什么？ | 已理解 / 待复习 |
| [`02-cross-layer-backpressure-and-flow-control.md`](./02-cross-layer-backpressure-and-flow-control.md) | 背压（Backpressure）与流控的跨层视角 | 网络 + OS + 软件工程 | TCP 滑动窗口、内核 Socket 缓冲区、Reactor、SSE 流式输出与令牌桶限流如何协同防雪崩？ | 已理解 / 待复习 |
| [`03-consistency-spectrum-and-agent-memory.md`](./03-consistency-spectrum-and-agent-memory.md) | 一致性谱系：单机事务、分布式缓存与 Agent Memory | 数据库 + 数据结构 + 软件工程 | 从强一致事务到最终一致缓存，再到 Agent 长短期记忆与 RAG 索引更新的工程权衡 | 已理解 / 待复习 |
| [`04-agent-sandbox-isolation-and-resource-limits.md`](./04-agent-sandbox-isolation-and-resource-limits.md) | Agent 执行沙箱的底层隔离与资源控制 | OS + 网络 + 软件工程 | Coding Agent 执行不可信代码时，如何通过 Namespace/Cgroups/网络策略构建安全边界？ | 已理解 / 待复习 |
| [`05-deterministic-microservices-vs-agent-systems.md`](./05-deterministic-microservices-vs-agent-systems.md) | 确定性微服务 vs 非确定性 Agent Systems 架构范式 | 软件工程 + 全部基础域 | Java 后端工程师在转向 Agent Runtime 设计时，哪些底层直觉可直接复用，哪些必须重构？ | 已理解 / 待复习 |

---

## 收录准则
- 只有当某个主题**同时横跨 2 个及以上一级知识域**，且拆开写会割裂完整因果链时，才放入本目录。
- 本目录文档应通过双向链接引用各基础域的具体原理文档，**不重复抄写基础概念**。
