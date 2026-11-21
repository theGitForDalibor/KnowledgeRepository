# 09 - Agent 最终结果返回与消息闭环

## 一、从 Agent 输出到用户界面渲染的全链路闭环

一个完整的智能对话请求，必须在业务维度、数据维度和监控维度形成严密闭环。

完整时序图如下：

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Python Agent (Unified Chat)
    participant JavaClient as ThinkingStreamChatClient
    participant Orch as Java CallbackOrchestrator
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

---

## 二、AI 回复内容安全二次风控 (`checkAiText`)

大语言模型存在幻觉或被越狱诱导输出违规内容的风险。因此，**在将 Agent 产出的文本发送给用户之前，系统在 Java 网关必须再次经过风控拦截**！

- **源码位置**：`CallbackOrchestrator.java` (行 260-279)
- **实现逻辑**：
  ```java
  if (dialogueResult.getRespList() != null) {
      TextAntispamDataDTO aiHitData = null;
      String aiHitText = null;
      for (DialogueChatResp resp : dialogueResult.getRespList()) {
          if (resp != null && resp.getReply() != null) {
              // 触发面向 AI 文本的风控检查
              TextAntispamDataDTO data = textAntispamClient.checkAiText(resp.getReply());
              if (data != null) {
                  aiHitData = data;
                  aiHitText = resp.getReply();
                  break;
              }
          }
      }
      if (aiHitData != null) {
          log.warn("[IM回调] AI回复命中风控，sessionId={}，整体替换为单条固定话术", parsed.getSessionId());
          recordRiskControlEvent(parsed, SessionEventTypeEnum.RISK_CONTROL_AI_HIT, aiHitText, aiHitData);
          // 熔断降级：将回答整体替换为兜底安抚文案
          dialogueResult = buildFixedReplyResult(contextInfo, AI_ANSWER_HIT_REPLY);
      }
  }
  ```
- **核心价值**：即便 Agent 大脑被攻破或失控，网关层的安全过滤器也能坚守最后一道企业级红线。

---

## 三、双层存储同步机制：MySQL 归档与 Redis 缓存

为了支撑多轮对话与离线数据分析，系统采用了双层存储架构：
1. **Redis 会话状态机 (`ConversationStateService`)**：
   - 将本轮由大模型决策更新的 `ConversationContext`（包括最新识别的意图、置信度、用户选车偏好等）存入 Redis，TTL 设为 30 分钟。
   - 下一轮用户发消息时，毫秒级读取前序上下文。
2. **MySQL 会话归档 (`SessionContextManager.syncToMySql`)**：
   - 将当前会话的所有轮次数据、意图演进历史写入 MySQL 关系表，用于 BI 报表统计、对话质量抽检与离线评测。

---

## 四、消息落库与关联 ID 回填 (`ReplyMessageSaver`)

- **源码位置**：`com.autohome.skillengine.callback.executor.ReplyMessageSaver`
在调用底层 IM 发送接口时，IM 平台会在响应中返回由其消息中心统一分配的分布式物理 `msgId` 和精确的服务器授时毫秒时间戳 `msgTimestamp`。

```java
// ReplyMessageSaver.java
public void saveReplyMessage(String sessionId, ImCallbackRequest request, String reply,
                             String merchantNo, ImSendMessageResponse imResponse, ...) {
    ChatMessage msg = new ChatMessage();
    msg.setSessionId(sessionId);
    msg.setSenderType(MessageSenderTypeEnum.AI.getKey()); // 发送者为 AI
    msg.setSenderId(String.valueOf(request.getUserId()));
    msg.setReceiverType(MessageReceiverTypeEnum.CUSTOMER.getKey()); // 接收者为客户
    msg.setReceiverId(String.valueOf(request.getFromUserId()));
    msg.setContent(reply);
    msg.setMerchantNo(merchantNo);
    
    // 关键回填：必须使用 IM 平台分配的真实 msgId 和时间戳！
    if (imResponse != null) {
        msg.setMsgId(imResponse.getMsgId());
        LocalDateTime imMsgTime = toLocalDateTime(imResponse.getMsgTimestamp());
        if (imMsgTime != null) {
            msg.setMsgTime(imMsgTime);
        }
    }
    chatMessageService.saveMessage(msg);
}
```
*回填设计的重要性*：
用户端 IM 界面在展示聊天气泡时，完全以 IM 平台分配的 `msgId` 作为唯一去重键和更新键。通过在本地数据库 `chat_message` 中严格回填该 `msgId`，使得系统在后续需要执行**消息撤回、卡片状态动态更新（如直播看车已结束）**时，能够精准定位目标消息记录。

---

## 五、全链路可观测性与 Trace 闭环 (`DialogueRoundTraceService`)

在整个 IM 回调流程结束时，入口切面和控制器会调用 `dialogueRoundTraceService.success(result)` 或 `dialogueRoundTraceService.fail(e)`：
- 计算整轮会话端到端总耗时；
- 记录网关各阶段耗时（风控耗时、第三方转发判断耗时、思维链流式耗时、下发耗时）；
- 归档大模型消耗的 Prompt Tokens、Completion Tokens；
- 将单次交互的完整轨迹落库至 `dialogue_round_trace` 表，形成从用户进线到数据闭环的完整可观测资产。

---

## 六、高阶生产实践：大模型商业价格承诺事件账本与法律履约对齐

在汽车、房产等大宗商品和高端消费品领域，智能客服不仅仅是“闲聊问答”，其生成的内容直接涉及真实的**商业报价与交易承诺**。

### 1. 核心痛点：大模型“报价漂移”与法律客诉风险

大模型本身具有概率生成属性与多轮记忆丢失风险。当 AI 在第 1 轮对话中根据优惠策略对用户承诺：*“针对这辆奥迪 A6L，本店今日特批直降 5000 元，16.3 万即可落地”*，这句话在商业和法律层面构成了**不可撤回的要约邀请/销售承诺**。

如果用户在 2 小时后重新进线追问：*“你们刚才说能少 5000 块钱，算下来首付多少？”*，若系统仅依赖大模型自身脆弱的上下文记忆，模型极易产生**“报价漂移（Price Drifting）”**——要么矢口否认给过优惠，要么重新报出 16.8 万指导价，引发极严重的客户客诉甚至虚假宣传欺诈诉讼。

### 2. 价格承诺事件账本实现 (`PriceCommitmentEventRecorder`)

系统在 Java 网关层建立了专门的**业务事实事件账本（Business Event Ledger）**机制，位于 [`PriceCommitmentEventRecorder.java`](file:///d:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/callback/context/event/PriceCommitmentEventRecorder.java)：

```java
@Component
public class PriceCommitmentEventRecorder {
    private final AgentSessionEventService eventService;

    // 1. 承诺发生时：原子落库业务事实事件
    public void recordPriceCommitment(String sessionId, String userId, String merchantNo,
                                      Integer eventRound, Long spuId, BigDecimal commitmentPrice) {
        PriceCommitmentEventData data = PriceCommitmentEventData.builder()
                .spuId(spuId)
                .commitmentPrice(commitmentPrice)
                .build();
        // 归档事件类型为 USED_CAR_PRICE_COMMITMENT
        eventService.recordEvent(sessionId, userId, merchantNo,
                SessionEventTypeEnum.USED_CAR_PRICE_COMMITMENT.getCode(), eventRound,
                JSON.toJSONString(data), EventSourceEnum.SYSTEM.getCode(), null,
                SessionActionEnum.EVENT.getCode(), null, spuId, null);
    }

    // 2. 多轮追问时：24 小时法定有效期内强校验读取
    public PriceCommitmentEventData getLatestPriceCommitment(String userId, String merchantNo, Long spuId) {
        if (StrUtil.isBlank(userId) || StrUtil.isBlank(merchantNo) || spuId == null) {
            return null;
        }
        // 严格锁定 24 小时法定有效期
        LocalDateTime sinceTime = LocalDateTime.now().minus(Duration.ofHours(24));
        List<AgentSessionEvent> events = eventService.listByUserIdMerchantNoAndType(
                userId, merchantNo, SessionEventTypeEnum.USED_CAR_PRICE_COMMITMENT.getCode(), sinceTime);
        return getPriceCommitmentEventData(spuId, events);
    }
}
```

### 3. 前后端与线下销售工作台的“强履约闭环”

这套机制构筑了“网关 -> Agent -> 真人销售”的三位一体闭环：
1. **网关固化注入**：用户后续针对该车型提问时，网关在前置阶段通过 `getLatestPriceCommitment()` 查出该用户 24 小时内获得的承诺底价，作为**不可违背的硬性上下文事实（Hard Fact）**注入给 Python Agent，强行锁定大模型报价；
2. **销售工作台 BFF 核验**：在 [`SalesWorkspaceController.java#L116`](file:///d:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/controller/SalesWorkspaceController.java#L116) 中，提供专门的 `/api/workspace/price-commitments` 接口。当客户最终前往线下门店提车签署合同时，现场的人工销售顾问打开工作台，能一眼查阅到 AI 顾问在 24 小时内对该客户承诺的所有优惠金额与 SPU 编号，确保线上 AI 承诺与线下交易履约 100% 对齐。
