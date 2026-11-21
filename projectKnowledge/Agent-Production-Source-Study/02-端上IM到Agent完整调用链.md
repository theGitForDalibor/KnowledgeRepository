# 02 - 端上 IM 到 Agent 完整调用链深度还原

## 一、调用链全景概览

从终端用户在 IM 界面敲下一句“我想看看这台车落地多少钱”，到系统触发 Python Agent 的流式推理，整个调用链路跨越了外部 IM 平台、Java 接入层、业务编排层、风控安全层以及异构 RPC 通信层。

完整时序调用图如下：

```mermaid
sequenceDiagram
    autonumber
    actor User as 端侧用户 (Client App)
    participant IM as IM 平台核心服务
    participant Ctrl as ImCallbackController
    participant Trace as DialogueRoundTraceService
    participant Orch as CallbackOrchestrator
    participant Parser as DialogueChatReqParser
    participant Spam as TextAntispamClient
    participant Route as MessageRouteOrchestrator
    participant Guard as IntentRouteGuard
    participant ThinkClient as ThinkingStreamChatClient
    participant AgentRoute as Python Agent Route (/im/chat/stream/thinking)

    User->>IM: 发送用户咨询消息
    IM->>Ctrl: POST /api/im/callback (application/x-www-form-urlencoded)
    Note over Ctrl: 规范化 sessionId (sess_{merchantNo}_{fromUserId})
    Ctrl->>Trace: begin(traceId, sessionId, msgId, query...)
    Ctrl->>Orch: orchestrate(ImCallbackRequest)
    
    Orch->>Parser: validateAndParse(request)
    Parser-->>Orch: DialogueChatReq (补全车型、设备、位置元信息)
    
    Orch->>Spam: checkNonAiText(content)
    alt 命中文本风控
        Spam-->>Orch: 违规拦截
        Orch->>Ctrl: 记录风控事件并直接返回固定话术
    end

    Orch->>Route: tryRoute(request, parsed, contextInfo)
    alt 命中第三方业务路由 (如二手车外跳)
        Route-->>Orch: routed = true (已转发)
        Orch->>Ctrl: 返回 success，提前结束
    end

    Orch->>Guard: earlyDecide(parsed, context)
    alt 意图守卫提前决策 (如欢迎语直出 / mock出卡)
        Guard-->>Orch: prefetchResult / directResult
        Note over Orch: 直接下发预置卡片或跳过模型
    else 走智能对话路径
        Guard-->>Orch: 确认走对话 (补充车型兴趣描述)
    end

    Orch->>ThinkClient: streamThinkingAndSendProgress(thinkingRequest, imRequest...)
    Note over ThinkClient: 异步子线程启动，继承主线程 MDC 与 TraceId
    ThinkClient->>AgentRoute: POST /api/im/chat/stream/thinking (Header: X-Trace-Id, Accept: text/event-stream)
    Note over AgentRoute: Python 接收请求并进入 _im_chat_sse_response 异步生成器
```

---

## 二、IM 消息进入系统：入口层与安全生命周期

### 1. 入口定义与表单反序列化
- **源码文件**：`merchant-gateway/src/main/java/com/autohome/skillengine/controller/ImCallbackController.java`
- **入口函数**：`callback(@ModelAttribute ImCallbackRequest request)` (行 40)
- **协议说明**：采用 `consumes = MediaType.APPLICATION_FORM_URLENCODED_VALUE`。IM 平台通常采用标准 Webhook 机制以表单形式回调网关。

### 2. 会话标准化与标识一致性保证 (SessionId 改写)
在分布式多端环境下，端上可能频繁更换会话窗口，但为了保证同一用户在同一家门店下的聊天记忆、卡片状态和风控频次一致，网关在入口执行了强力改写：

```java
// ImCallbackController.java 行 113-146
private TraceMeta normalizeSessionAndResolveMeta(ImCallbackRequest request) {
    TraceMeta meta = new TraceMeta();
    if (request == null || StrUtil.isBlank(request.getMsgContent())) {
        return meta;
    }
    try {
        JSONObject msgContentObj = JSONUtil.parseObj(request.getMsgContent());
        String content = msgContentObj.getStr("content");
        if (StrUtil.isNotBlank(content)) {
            meta.query = content;
        }

        JSONObject extraObj = parseExtraObject(msgContentObj.get("extra"));
        if (extraObj == null) {
            return meta;
        }
        meta.merchantNo = extraObj.getStr("merchantNo");
        meta.sessionId = extraObj.getStr("sessionId");

        Integer fromUserId = request.getFromUserId();
        // 核心改写：统一生成 sess_{merchantNo}_{fromUserId}
        if (StrUtil.isNotBlank(meta.merchantNo) && fromUserId != null) {
            String newSessionId = "sess_" + meta.merchantNo + "_" + fromUserId;
            extraObj.putOpt("sessionId", newSessionId);
            msgContentObj.putOpt("extra", extraObj.toString());
            request.setMsgContent(msgContentObj.toString());
            meta.sessionId = newSessionId;
            log.info("[IM回调] 强制修改sessionId为: {}", newSessionId);
        }
    } catch (Exception e) {
        log.warn("[IM回调] 解析msgContent/追踪元信息失败", e);
    }
    return meta;
}
```

### 3. 全链路会话生命周期与降级保护
- `dialogueRoundTraceService.begin(...)` 在入口初始化全链路跟踪，将请求入参、SessionId、MsgId、MerchantNo 写入 Trace 上下文。
- 入口层使用严格的 `try ... catch ... finally` 块包裹，即便 Trace 记录或数据库落库发生异常，降级仅打印告警日志，绝不抛出异常阻断正常 IM 回调，保证对端收到的始终是 HTTP 200。

---

## 三、网关内部核心决策流水线 (`CallbackOrchestrator`)

- **源码位置**：`merchant-gateway/src/main/java/com/autohome/skillengine/callback/CallbackOrchestrator.java`
- **核心编排方法**：`orchestrate(ImCallbackRequest request)` (行 130-290)

编排器将一系列复杂判定按严格流水线执行：

### 1. 过滤与忽略检查 (`SourceIgnoreChecker`)
检查消息发送人来源。如果发现是系统自动发送的消息、自己发送给自己的回执或者处于黑名单的测试渠道，直接返回 `ImCallbackResult.notSendButSuccess()`，不向下继续调用。

### 2. 结构标准化解析 (`DialogueChatReqParser`)
将非结构化的 `ImCallbackRequest` 解析为系统内部标准强类型对象 `DialogueChatReq`：
- 解析用户的经纬度（`longitude`, `latitude`）。
- 解析设备与版本号（`deviceId`, `deviceType`, `version`）。
- 提取消息体 payload 中包含的业务标识（`spuId`, `skuId`, `specId`, `orderId` 等）。

### 3. 用户文本安全风控 (`TextAntispamClient`)
在调用大模型之前，先经过非 AI 业务风控检测（行 150-159）：
```java
TextAntispamDataDTO userHitData = textAntispamClient.checkNonAiText(parsed.getContent());
if (userHitData != null) {
    log.warn("[IM回调] 用户提问命中风控，sessionId={}，直接返回固定话术", parsed.getSessionId());
    recordRiskControlEvent(parsed, SessionEventTypeEnum.RISK_CONTROL_USER_HIT, parsed.getContent(), userHitData);
    DialogueResult hitResult = buildFixedReplyResult(contextInfo, USER_QUESTION_HIT_REPLY);
    sessionContextManager.syncToMySql(parsed.getSessionId(), hitResult.getContext());
    replyDispatcher.dispatchReply(request, parsed, contextInfo, hitResult);
    return ImCallbackResult.notSendButSuccess();
}
```
*风控机制说明*：如果用户输入涉政、涉黄、辱骂等敏感词，立即在网关层短路拦截，记录违规审计日志，直接返回固定安抚话术，**完全不向 Python Agent 发起请求，保护模型免受有害输入污染，节省算力**。

### 4. 第三方多渠道路由分发 (`MessageRouteOrchestrator`)
系统支持多渠道分流策略（如部分二手车业务直接外跳至特定垂媒运营后台）。如果命中转发路由（`routeResult.isRouted()`），则将消息派发至对应第三方平台，并提前返回。

### 5. 意图守卫与上下文补充 (`IntentRouteGuard`)
如果确认需要由 AI 处理，系统进行意图提前判定：
- **场景一：首访进线 / 欢迎卡直出**：如果用户首次进线，直接出预置欢迎卡，跳过模型推理。
- **场景二：车型兴趣文案自动丰富 (`enrichDefaultVehicleInterestContent`)**：
  若端上发送的默认文案为“我对这辆车感兴趣，给我介绍一下”，而用户携带了 `spuId` 或 `specId`，网关会自动将文案改写补齐为：
  `我对【2026款 尊贵版】这辆车感兴趣，给我介绍一下`。
  **这一设计极其关键，解决了大语言模型因缺乏上下文而询问“您问的是哪款车”的尴尬体验。**

---

## 四、Java 网关调用 Python Agent 的传输实现

### 1. 异步解耦与 MDC 上下文传递
网关不会在主 Servlet Worker 线程中同步等待 SSE 流式响应，而是开启异步独立线程（行 780-830）：

```java
// CallbackOrchestrator.java 行 780-829
private CompletableFuture<ImSyncChatResponse> callThinkingStreamAsync(
        ImCallbackRequest request, DialogueChatReq parsed) {
    // 捕获主线程的 MDC 上下文（含 traceId），用于异步线程传递
    final java.util.Map<String, String> parentMdc = org.slf4j.MDC.getCopyOfContextMap();
    final String parentTraceId = TraceIdContext.getTraceId();
    final CompletableFuture<ImSyncChatResponse> thinkingFuture = new CompletableFuture<>();

    Thread thinkingThread = new Thread(() -> {
        try {
            // 在异步线程中恢复主线程的 MDC 上下文，保证日志 traceId 一致
            if (parentMdc != null) {
                org.slf4j.MDC.setContextMap(parentMdc);
            }
            if (parentTraceId != null) {
                TraceIdContext.setTraceId(parentTraceId);
            }
            
            ImSyncChatRequest thinkingRequest = buildThinkingRequest(request, parsed);
            ImSyncChatResponse response = thinkingStreamChatClient.streamThinkingAndSendProgress(
                    thinkingRequest, request, parsed.getMerchantNo(), parsed.getSessionId());
            
            thinkingFuture.complete(response);
        } catch (Exception e) {
            thinkingFuture.completeExceptionally(e);
        } finally {
            org.slf4j.MDC.clear();
            TraceIdContext.clear();
        }
    }, "thinking-stream-" + parsed.getMsgId());
    
    thinkingThread.start();
    return thinkingFuture;
}
```

### 2. 长连接建立与 SSE 消费客户端 (`ThinkingStreamChatClient`)
- **源码文件**：`merchant-gateway/src/main/java/com/autohome/skillengine/thirdparty/client/ThinkingStreamChatClient.java`
- **通信客户端**：基于 Spring 6 的 `RestClient`，底层配置 `ClientHttpRequestFactory`，读超时设置为 120 秒（适配大模型长推理耗时）。
- **请求配置**：
  ```java
  restClient.post()
      .uri(url) // ${im-sync-chat.base-url} + /api/im/chat/stream/thinking
      .header("X-Trace-Id", traceId)
      .contentType(MediaType.APPLICATION_JSON)
      .accept(MediaType.TEXT_EVENT_STREAM)
      .body(request)
      .exchange((clientRequest, clientResponse) -> {
          return processThinkingStream(clientResponse.getBody(), imRequest, conversationId, merchantNo, sessionId);
      });
  ```

---

## 五、Python Agent 接口接收全解析

- **源码位置**：`merchant-agent-service/app/routes/agent.py`
- **路由函数**：
  ```python
  @bp.route("/im/chat/stream/thinking", methods=["POST"])
  def im_chat_stream_thinking():
      return _im_chat_sse_response(
          emit_thinking_progress=True,
          entry_url="/api/im/chat/stream/thinking",
          log_tag="im_chat_stream_thinking",
          batch_final_response=True,
      )
  ```

### 1. 参数校验与 RequestContext 初始化
在 `_im_chat_sse_response` (行 429-505) 中：
1. `_parse_request_context()` 读取并校验 JSON 请求体，检查 `msg_content` 是否非空。
2. 构建当前请求的执行上下文 `ctx: RequestContext`。
3. 提取全局 Trace ID，记录开始时间与客户端调用方 IP。
4. 调用 `set_current_context(ctx)`，利用 Python `contextvars` 在当前协程/线程上下文中安全绑定请求对象。

### 2. 多线程与异步事件队列桥接机制
由于 Flask 是传统 WSGI 同步模型，而 AgentScope 2.0 运行于 `asyncio` 异步事件驱动模型，Python 端设计了精巧的线程与队列桥接方案（行 616-685）：
- 创建线程安全队列：`q: queue.Queue = queue.Queue()`。
- 启动异步后台工作线程：
  ```python
  def run_async():
      loop = asyncio.new_event_loop()
      asyncio.set_event_loop(loop)
      # 立即产生首包思考状态
      q.put(progress_sse(STATUS_INITIAL, msg_id=ctx.msg_id, status="start"))
      # 驱动统一对话智能流
      loop.run_until_complete(_do_chat_unified(ctx, is_streaming=True, q=q, ...))
  ```
- 主线程生成器函数 `generate()` 从 `q.get()` 中消费 SSE 行数据并立即 `yield` 给 HTTP 客户端，实现极高吞吐量与极低延迟的流式桥接。
