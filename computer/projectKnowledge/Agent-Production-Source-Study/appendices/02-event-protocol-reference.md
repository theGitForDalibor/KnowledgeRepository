# 附录 02：流式 SSE 事件协议完全参考手册

本手册基于 `merchant-agent-service` 的 `app.utils.thinking_status`、`app.utils.stream_card_utils` 与 `merchant-gateway` 的 `ThinkingStreamChatClient` 真实通信逻辑编写，详述在 `/api/im/chat/stream/thinking` 接口中传输的 Server-Sent Events (SSE) 协议规范。

---

## 一、协议整体传输规范

1. **传输媒介**：HTTP/1.1 长连接，`Content-Type: text/event-stream`。
2. **编码标准**：UTF-8，每条消息以 `data: ` 开头，以连续两个换行符 `\n\n` 结尾。
3. **结束标记**：单行文本 `data: [DONE]\n\n`。
4. **生命周期全序**：
   ```text
   think (start) 
     → think* (running，工具或模型思考) 
     → [think* (running 心跳轮换)] 
     → think (completed) 
     → response (整包文本答案) 
     → card* (结构化卡片数据) 
     → [DONE]
   ```

---

## 二、事件分类与数据模型

### 1. 思维链进度事件 (`stage: think`)

#### A. 阶段起始事件 (首包直出)
- **触发时机**：Agent 接收到请求，开始解析语义前立即发出，确保首字感知时间（TTFT）在 100ms 左右。
- **源码依据**：`app.utils.thinking_status.STATUS_INITIAL`
```text
data: {"stage": "think", "content": [{"type": "step", "msg": "{\"msgType\":\"markdown\",\"text\":\"正在理解你的问题…\",\"id\":\"msg_893247891234\",\"title\":\"正在理解你的问题…\",\"status\":\"start\"}"}]}

```

#### B. 工具调用执行事件
- **触发时机**：模型发出 `ToolCallStartEvent` 时，根据工具名称动态映射为可读业务文案。
- **源码依据**：`app.utils.thinking_status.resolve_status_for_tool`
```text
data: {"stage": "think", "content": [{"type": "step", "msg": "{\"msgType\":\"markdown\",\"text\":\"正在获取最新报价…\",\"id\":\"msg_893247891234\",\"title\":\"正在获取最新报价…\",\"status\":\"running\"}"}]}

```

#### C. 模型整理/长耗时等待心跳事件
- **触发时机**：模型完成工具调用开始组织回复（首个 `TextBlockDelta`）或进入长时间文本生成时，由 `ThinkingStatusRotator` 每 10 秒交替推送。
- **源码依据**：`ORGANIZE_ROTATION_TEXTS = ["正在梳理资料…", "请耐心等待…"]`
```text
data: {"stage": "think", "content": [{"type": "step", "msg": "{\"msgType\":\"markdown\",\"text\":\"正在梳理资料…\",\"id\":\"msg_893247891234\",\"title\":\"正在梳理资料…\",\"status\":\"running\"}"}]}

```
*10 秒后交替推送：*
```text
data: {"stage": "think", "content": [{"type": "step", "msg": "{\"msgType\":\"markdown\",\"text\":\"请耐心等待…\",\"id\":\"msg_893247891234\",\"title\":\"请耐心等待…\",\"status\":\"running\"}"}]}

```

#### D. 思考完成态事件
- **触发时机**：模型推理及工具执行全部结束，产出最终答案之前。
- **特殊处理**：Java 端网关收到后**不立即发送**，而是暂存至变量中；待正式回答发送前持久化发送，避免端上乱序显示。
- **源码依据**：`app.utils.thinking_status.done_sse`
```text
data: {"stage": "think", "content": [{"type": "step", "msg": "{\"msgType\":\"markdown\",\"text\":\"正在整理答案…\",\"id\":\"msg_893247891234\",\"status\":\"completed\"}"}]}

```

---

### 2. 正式文本回复事件 (`stage: response`)

- **触发时机**：模型完成思考后，返回最终面向用户的解答内容。
- **模式差异**：
  - 在 `/api/im/chat/stream/thinking`（`batch_final_response=True`）模式下：**整包一次性下发**。
  - 在普通 `/api/im/chat/stream` 模式下：按 Token 逐 chunk 增量下发。
```text
data: {"stage": "response", "content": [{"type": "text", "data": "您好！为您核算到该车型的最新落地报价为 21.90 万元，详情可参考下方卡片："}]}

```

---

### 3. 卡片结构化事件 (`stage: card`)

- **触发时机**：`StreamCardParser` 识别出模型文本中的占位符（如 `[(card_0:限时直降2.5万)]`），从 Redis 读取卡片数据并完成动态营销文案注入后输出。
- **源码依据**：`app.utils.stream_card_utils._resolve_card_msg`
```text
data: {"stage": "card", "content": {"cardType": "buy_car_price_card", "cardData": {"specId": 45120, "specName": "2026款 尊贵版", "guidePrice": "21.98万", "floorPrice": "19.48万", "aiDesc": "限时直降2.5万"}}}

```

---

### 4. 传输完成事件 (`[DONE]`)

- **触发时机**：所有思考过程、文本回复与卡片全部推流完毕。
```text
data: [DONE]

```

---

## 三、Java 网关端消费状态机

Java 端 `ThinkingStreamChatClient.processThinkingStream` 内嵌的状态机逻辑如下：

```mermaid
stateDiagram-v2
    [*] --> ReadLine: 建立 SSE 连接并读取流
    ReadLine --> ParseEvent: 行匹配 "data: "
    ParseEvent --> CheckDone: 检查是否 "[DONE]"
    CheckDone --> [*]: 关闭流并返回响应 DTO
    
    CheckDone --> InspectStage: JSON 解析提取 stage
    
    state InspectStage {
        [*] --> ThinkStage: stage == "think"
        [*] --> ResponseStage: stage == "response"
        [*] --> CardStage: stage == "card"
        
        ThinkStage --> CheckCompleted: 判断 status 是否 "completed"
        CheckCompleted --> BufferCompleted: 是 -> 暂存 lastCompletedEventData (不发IM)
        CheckCompleted --> FingerprintFilter: 否 -> 计算 id|status|text 指纹
        FingerprintFilter --> DiscardDuplicate: 指纹相同 -> 丢弃重复心跳
        FingerprintFilter --> PushProgressIM: 指纹不同 -> 立即发 IM (isPersisted=0)
        
        ResponseStage --> AppendText: 累加到最终回复文本列表
        CardStage --> AppendCard: 添加到卡片对象列表
    }
    
    InspectStage --> ReadLine: 继续读取下一行
```
