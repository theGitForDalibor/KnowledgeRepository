# 附录 04：未确认问题、外部依赖边界与架构演进设想

在本次纯静态源码研究中，受限于代码库只读权限、无生产运行环境调试以及外部依赖服务的黑盒特性，部分跨系统交互与底层平台实现无法直接通过当前代码 100% 确认。本篇文档明确记录这些**事实边界、推断依据及后续建议确认项**。

---

## 一、外部黑盒依赖边界

### 1. 外部 IM 平台服务内部实现
- **已证实事实**：
  - IM 服务通过 HTTP POST 表单方式调用 `ImCallbackController.callback`，数据格式为 `application/x-www-form-urlencoded`。
  - Java 网关通过 `ImMessageClient.sendMessage` 向 IM 平台下发消息，请求体为包含 `fromUserId`, `userId`, `msgType`, `msgContent`, `isPersisted` 的 JSON。
- **外部黑盒边界**：
  - 端上 App 与企业 IM 核心服务之间通过何种私有长连接协议（WebSocket / TCP 私有二进制 / gRPC）通信，源码中无体现。
  - IM 核心服务对于 `isPersisted=0` 的临时进度消息是如何在分布式集群中广播并确保在线端侧展示的，属于外部系统内部逻辑。

### 2. 底层大模型提供商与 API 网关
- **已证实事实**：
  - Python 端使用 `ObservableOpenAIChatModel`（基于 OpenAI Chat 兼容协议）调用底层大模型。
  - 请求参数包括 `messages`, `tools`, `stream=True/False`, `temperature` 等。
- **外部黑盒边界**：
  - 底层大模型的具体型号（如 Qwen2.5-72B / DeepSeek-V2.5 / 自研模型）通过配置中心动态下发，具体参数权重与推理微调部署拓扑无法在业务源码中看到。

---

## 二、源码中的关键存疑与待确认点

### 1. 异步子线程与容器资源竞争
- **代码位置**：`merchant-gateway/src/main/java/com/autohome/skillengine/callback/CallbackOrchestrator.java` (行 788)
- **现象**：
  ```java
  Thread thinkingThread = new Thread(() -> { ... }, "thinking-stream-" + parsed.getMsgId());
  thinkingThread.start();
  ```
- **存疑点**：
  系统在处理每个 IM 回调请求时，直接通过 `new Thread(...)` 显式创建并启动新线程，而没有使用统一管理的受控线程池（如 `ThreadPoolTaskExecutor`）。
- **待确认风险**：
  在生产高并发流量冲击下，频繁创建未经限流的物理线程可能导致 JVM 内存消耗激增，甚至引发系统 OOM（`OutOfMemoryError: unable to create new native thread`）。需要确认生产网关的容器 CPU/内存配额以及前置是否有 API 网关做严格的单机并发控制。

### 2. 双向调用时的潜在循环与死锁依赖
- **现象**：
  Java 网关调用 Python Agent（`/stream/thinking`），Python Agent 在执行过程中又反向通过 MCP 调用 Java 网关（`/api/tools/mcp`）。
- **待确认点**：
  若 Java 网关在等待 Python Agent 返回的线程中占有了某些连接资源（如 Servlet 容器 Worker 线程），而 Python Agent 发起的 MCP 请求又打到了同一个 Java 网关实例，当并发达到容器最大线程上限时，可能造成“Java 等待 Python，Python 等待 Java 空闲 Worker”的分布式线程死锁。需要确认生产环境两者的负载均衡与实例扩容策略。

### 3. Redis 中卡片数据的生命周期与清理机制
- **代码位置**：`merchant-agent-service/app/routes/agent.py` (行 1845 `clear_card(ctx.msg_id)`)
- **存疑点**：
  在 SSE 正常结束时，代码显式调用了 `clear_card(ctx.msg_id)` 清理 Redis 中的卡片数据。但如果客户端在流式传输中途异常断开连接（触发 `GeneratorExit`），此时是否能保证 Redis 中的卡片数据被完全清理？是否有兜底的 Redis TTL 过期策略？

---

## 三、下一代架构演进设想

基于当前生产架构的深读，如果未来从零重构或深度迭代该系统，可重点考虑以下演进路线：

1. **从短轮询/线程阻塞升级为完全响应式（Reactive）**：
   Java 网关从传统 Spring MVC 同步阻塞调用模式全面迁移至 Spring WebFlux，利用 Project Reactor 建立端到端的非阻塞背压数据流，彻底消除 `new Thread` 显式创建与 `Thread.sleep(300ms)` 的线程挂起。

2. **工具调用本地化或解耦为独立 MCP Server 集群**：
   将 MCP Server 从 Java 网关中剥离，形成专门的 Tool Agent 网关微服务，避免网关既作为调用方又作为被调用方的循环拓扑。

3. **双向 WebSocket 替代 HTTP SSE + POST**：
   在 Java 网关与 Python Agent 之间引入双向全双工的长连接（如 WebSocket 或 gRPC 流式通道），单连接复用，不仅降低高频建连的 TCP/TLS 握手开销，而且天然支持心跳检测与客户端断开时的即时反向取消（Cancellation Token）。
