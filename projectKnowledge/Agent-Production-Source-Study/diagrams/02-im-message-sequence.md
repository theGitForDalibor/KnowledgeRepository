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
