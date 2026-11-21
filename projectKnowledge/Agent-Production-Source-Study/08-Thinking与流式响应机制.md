# 08 - Thinking 与流式响应机制深度剖析

## 一、破除误区：此 Thinking 非模型原生 Chain-of-Thought！

在深入源码之前，必须纠正一个极易产生混淆的概念认知：
**本项目接口 `/api/im/chat/stream/thinking` 中的 “Thinking”，并非 OpenAI o1 或 DeepSeek-R1 那种大语言模型内部深层、未经裁剪的原生思维链（Chain of Thought） Token 输出！**

### 源码事实依据：
从 `merchant-agent-service/app/utils/thinking_status.py` 可以确凿证实：
**系统输出的 Thinking，是一套由业务层驱动的、结构化、进度化的“用户友好交互态状态机”！**
其产生的真正动机是：
1. **消解等待焦虑，提升首字体感**：大模型执行复杂的 ReAct 循环往往需要 4~8 秒，若没有任何即时反馈，用户会认为界面卡死。
2. **向用户解释 AI 在做什么**：将抽象的工具调用，转译为自然语言的执行进度（如“正在查询附近门店报价…”）。
3. **隐藏系统内部技术细节**：绝不能让用户看到模型的原始 Prompt、内部参数、SQL 语句或复杂的 JSON-RPC 数据。

---

## 二、Thinking 状态机的生命周期设计

系统设计了严密的 4 步进度推进与心跳交替模型：

```mermaid
flowchart TD
    Step1["1. 理解阶段 (understand)<br/>文案: '正在理解你的问题…'<br/>状态: status=start (首包直出 ~100ms)"]
    Step2["2. 工具调用阶段 (tool)<br/>根据工具名映射单行文案<br/>例如: '正在获取最新报价…'<br/>状态: status=running"]
    Step3["3. 答案组织阶段 (organize)<br/>模型生成长文本时的 10s 轮换心跳<br/>'正在梳理资料…' ↔ '请耐心等待…'<br/>状态: status=running"]
    Step4["4. 完成阶段 (completed)<br/>文案: '正在整理答案…'<br/>状态: status=completed (暂存，用于持久化落库)"]

    Step1 --> Step2
    Step2 --> Step3
    Step3 --> Step4
```

### 1. 工具到文案的映射表 (`TOOL_STATUS_MAP`)
- **源码文件**：`app/utils/thinking_status.py` (行 41-80)
- 严禁将底层方法名直接展示给用户，而是按业务线统一分类转译：

| 底层工具短名 | 对外展示单行思考文案 | 业务归类 |
|---|---|---|
| `recognize_entity`, `query_product_info` | `正在查询车型信息…` | 车型识别与基本库检索 |
| `query_price_detail`, `queryBuyCarPrice` | `正在获取最新报价…` | 底价与明细核算 |
| `query_subsidy_info`, `simple_query_discount` | `正在查询优惠信息…` | 补贴与权益核对 |
| `calculate_installment_plan` | `正在分析购车成本…` | 金融分期方案测算 |
| `check_inventory` | `正在查询库存信息…` | 4S 店现车匹配 |
| `recognize_location` | `正在获取你的位置…` | 用户同城区域锁定 |

### 2. 答案组织阶段的 10 秒心跳轮换器 (`ThinkingStatusRotator`)
当大模型完成所有工具调用、开始生成较长的最终回复时，往往存在 3~5 秒的思考静默期。
为了避免端上思考进度条僵死，`ThinkingStatusRotator` 会在后台协程中运行（行 187-208）：
- 每隔 10 秒（`ORGANIZE_ROTATION_INTERVAL_MS = 10000`）；
- 自动在 `“正在梳理资料…”` 与 `“请耐心等待…”` 之间轮换推送；
- 一旦最终回答生成完毕，调用 `status_rotator.stop()` 立即销毁轮换任务。

---

## 三、流式 SSE 协议事件全景

在 `/api/im/chat/stream/thinking` 中，服务端通过标准 SSE 协议逐行下发。

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Python Agent Unified Chat
    participant Rotator as ThinkingStatusRotator (10s心跳)
    participant PythonSSE as Python SSE Generator
    participant JavaClient as Java ThinkingStreamChatClient
    participant Orch as Java CallbackOrchestrator
    participant IM as IM 平台消息服务
    participant Client as 端上 App (IM 会话界面)

    Note over Agent,PythonSSE: 阶段一：首包直出 (降低用户首字等待焦虑)
    Agent->>PythonSSE: yield progress_sse("正在理解你的问题…", status="start", phase="understand")
    PythonSSE->>JavaClient: data: {"stage":"think", "content":[{"type":"step","msg":"{\"status\":\"start\",\"text\":\"正在理解你的问题…\"}"}]}
    JavaClient->>IM: sendMessage(msgType=MSG_TYPE_THINK_PROGRESS, isPersisted=0)
    IM->>Client: 实时在线推送 (客户端展示动态思考动画)

    Note over Agent,Rotator: 阶段二：工具调用过程映射
    Agent->>PythonSSE: resolve_status_for_tool("queryBuyCarPrice") -> "正在获取最新报价…"
    PythonSSE->>JavaClient: data: {"stage":"think", "content":[{"type":"step","msg":"{\"status\":\"running\",\"text\":\"正在获取最新报价…\"}"}]}
    JavaClient->>JavaClient: 指纹去重 (id|status|text)，避免连续重复心跳刷屏
    JavaClient->>IM: sendMessage(msgType=MSG_TYPE_THINK_PROGRESS, isPersisted=0)
    IM->>Client: 动态切换思考文案为："正在获取最新报价…"

    Note over Agent,Rotator: 阶段三：模型生成长耗时等待 (10s 心跳轮换)
    Agent->>Rotator: 进入 organize 阶段，启动协程轮换
    loop 每隔 10 秒交替
        Rotator->>PythonSSE: yield progress_sse("正在梳理资料…") / ("请耐心等待…")
        PythonSSE->>JavaClient: data: {"stage":"think", "content":[{"type":"step","msg":"{\"status\":\"running\",\"text\":\"...\"}"}]}
        JavaClient->>IM: sendMessage(isPersisted=0)
        IM->>Client: 更新文案，提示用户等待
    end

    Note over Agent,JavaClient: 阶段四：思考完成与回答整包下发
    Rotator->>Rotator: stop() 停止心跳
    Agent->>PythonSSE: yield done_sse("正在整理答案…", status="completed")
    Agent->>PythonSSE: yield response / card (最终答案整包)
    Agent->>PythonSSE: yield data: [DONE]
    
    PythonSSE->>JavaClient: data: {"stage":"think", "content":[{"type":"step","msg":"{\"status\":\"completed\",...}"}]}
    Note over JavaClient: 极其关键！识别 status=completed，不立即下发，暂存至 lastCompletedEventData！
    PythonSSE->>JavaClient: data: {"stage":"response", ...}
    PythonSSE->>JavaClient: data: [DONE]
    JavaClient-->>Orch: 流结束，返回 ImSyncChatResponse (携带 pendingCompleted)

    Note over Orch,Client: 阶段五：严密时序控制 (保证完成态在回答上方)
    Orch->>JavaClient: sendPersistedCompletedThink(lastCompletedEventData)
    JavaClient->>IM: sendMessage(msgType=MSG_TYPE_THINK_PROGRESS, isPersisted=1)
    IM->>Client: 状态变更为持久化的「已完成思考」
    Note over Orch: 休眠 300ms 留出 IM 服务授时与数据库落库时间窗口！
    Orch->>IM: sendMessage(msgType=MSG_TYPE_BUY_CAR_TEXT_CARD, 最终回答与卡片)
    IM->>Client: 最终回答展示在「已完成思考」正下方！
```

---

## 四、生产级时序控制与防倒挂设计

在生产环境中，**思考进度消息与最终回答消息在端侧界面的呈现顺序**是一个极易被忽视但极其致命的细节问题。

### 1. 致命缺陷：分布式乱序导致思考与回答倒挂
如果按照通常做法：
1. Python 发送 `completed`，网关立即转发给 IM；
2. Python 发送 `response`，网关紧接着发送最终回答给 IM；
由于移动端网络抖动、分布式 MQ 消费先后顺序差异以及数据库微秒级时间戳误差，经常出现：
**用户的 IM 界面上，先看到了最终回答气泡，过了 1 秒，上方或下方突然蹦出一个“已完成思考”的小气泡！** 甚至“已完成思考”直接盖在回答的底部，形成灾难性的视觉 Bug。

### 2. 工业级解决方案：暂存 + 持久化 + 显式时延 (300ms)
Java 网关采用了极为严密的物理时序控制方案：
```java
// CallbackOrchestrator.java 行 736-754
private void sendCompletedThinkBeforeReply(
        ImCallbackRequest request,
        DialogueChatReq parsed,
        ImSyncChatResponse thinkingResponse) {
    if (thinkingResponse == null || StringUtils.isBlank(thinkingResponse.getPendingCompletedThinkData())) {
        return;
    }
    // 1. 发送持久化的已完成思考 (isPersisted=1)
    doSendPersistedCompleted(request, parsed, thinkingResponse);
    
    // 2. 关键设计：显式休眠延迟 300ms！
    long delayMs = Math.max(thinkingCompletedBeforeReplyDelayMs, 0L); // 默认 300ms
    if (delayMs > 0) {
        log.info("[IM回调] 已完成思考已发送，延迟后再发最终回答, sessionId={}, msgId={}, delayMs={}",
                parsed.getSessionId(), parsed.getMsgId(), delayMs);
        sleepQuietly(delayMs);
    }
}
```
*原理解释*：
1. 在流式消费中，**绝对不向 IM 推送 `completed`**，仅保存在内存变量 `pendingCompletedThinkData` 中。
2. 流式结束后，编排器先向 IM 发送带有持久化标记（`isPersisted=1`）的完成思考消息。
3. **调用 `Thread.sleep(300)` 显式阻塞主线程 300 毫秒**。这 300ms 留出了让 IM 分布式服务生成递增消息 ID、写入消息库并推送到端侧的时间安全窗口。
4. 随后再调用 `replyDispatcher.dispatchReply` 下发正式回答，**从根本上彻底解决了端上乱序倒挂的顽疾**！
