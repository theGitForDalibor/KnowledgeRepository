```mermaid
sequenceDiagram
    autonumber
    participant Agent as Python Agent (Unified Chat)
    participant JavaClient as ThinkingStreamChatClient
    participant Orch as CallbackOrchestrator
    participant Spam as TextAntispamClient (AI回复风控)
    participant State as SessionContextManager & Redis/MySQL
    participant Dispatcher as ReplyDispatcher
    participant Builder as AiReplyMessageBuilder
    participant IMClient as ImMessageClient
    participant IMPlatform as IM 核心平台
    participant Saver as ReplyMessageSaver
    participant Trace as DialogueRoundTraceService

    Agent-->>JavaClient: 传输完毕 (完成态 thinking + 文本 response + 卡片 card + [DONE])
    JavaClient-->>Orch: ImSyncChatResponse (封装聚合好的文本和卡片列表)

    Note over Orch,Spam: 1. AI 回复内容安全二次风控检测
    Orch->>Spam: checkAiText(resp.getReply())
    alt 命中文本敏感风控
        Spam-->>Orch: 违规拦截
        Note over Orch: 记录 RISK_CONTROL_AI_HIT 审计事件，<br/>整体替换为单条固定话术："抱歉，这个问题暂时无法回复..."
    end

    Note over Orch,State: 2. 会话状态归档与一致性同步
    Orch->>State: syncToMySql(sessionId, context) & conversationStateService.save(context)
    Note over State: 将本轮对话上下文写入 MySQL 并刷新 Redis 缓存

    Note over Orch,IMClient: 3. 严格时序发送「完成思考」与「最终回答」
    Orch->>JavaClient: sendPersistedCompletedThink()
    JavaClient->>IMClient: sendMessage(MSG_TYPE_THINK_PROGRESS, isPersisted=1)
    IMClient->>IMPlatform: 推送已完成思考
    
    Note over Orch: 休眠 300ms (thinkingCompletedBeforeReplyDelayMs)，避免分布式乱序
    
    Orch->>Dispatcher: dispatchReply(request, parsed, contextInfo, dialogueResult)
    Dispatcher->>Builder: buildAiReplyMsg(dialogueResult.getRespList())
    Builder-->>Dispatcher: AiReplyMsg (Stage 列表 + ReplySource 标签)
    Dispatcher->>IMClient: sendMessage(MSG_TYPE_BUY_CAR_TEXT_CARD, msgContent)
    IMClient->>IMPlatform: 下发最终回答与卡片消息 (isPersisted=1)
    IMPlatform-->>IMClient: ImSendMessageResponse (含平台分配的 msgId, timestamp)

    Note over Dispatcher,Trace: 4. 持久化记录与闭环追踪
    Dispatcher->>Saver: saveReplyMessage(..., imResponse.getMsgId(), imResponse.getMsgTimestamp())
    Note over Saver: 回填 IM 消息 ID，落库至 chat_message 数据库表
    Dispatcher->>Dispatcher: 记录订单卡片关联与机器人直播状态 (robotCardStatusRecord)
    Dispatcher->>Dispatcher: recordCardSendEvents 记录卡片下发指标事件
    
    Orch-->>Trace: finishTraceSafely(result, null, traceStarted)
    Trace->>Trace: dialogueRoundTraceService.success(result)
```
