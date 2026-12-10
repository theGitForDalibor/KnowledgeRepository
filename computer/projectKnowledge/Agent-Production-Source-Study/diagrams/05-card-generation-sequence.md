```mermaid
sequenceDiagram
    autonumber
    participant LLM as 大语言模型 (LLM)
    participant Agent as Python Agent Runtime & card_tool
    participant JavaTool as Java 卡片构建接口 (/api/cards/getcard)
    participant Redis as Redis 集群
    participant CardParser as StreamCardParser
    participant JavaSSE as Java ThinkingStreamChatClient
    participant Orch as Java CallbackOrchestrator
    participant Builder as AiReplyMessageBuilder
    participant IM as IM 消息核心服务
    participant Client as 端上 IM 渲染引擎

    Note over LLM,Redis: 1. 卡片数据生成与缓存阶段（Python 本地工具调用 Java HTTP 接口）
    LLM->>Agent: 模型发起 get_card_info 工具调用 (card_type, ids...)
    Agent->>JavaTool: Python card_tool 校验并请求 POST /api/cards/getcard
    JavaTool->>JavaTool: 组装结构化卡片原始数据
    JavaTool-->>Agent: 返回卡片 JSON 数据（Java 接口本身不直接写 Redis）
    Agent->>Redis: Python 调用 save_card 写入 Redis Hash (Key: card:{msg_id}, Field: card_0)
    Agent-->>LLM: 返回占位符格式说明: "请在回答中合适位置输出 [(card_0:AI营销文案)]"

    Note over LLM,CardParser: 2. 模型占位符输出与流式解析阶段
    LLM->>Agent: 流式生成文本片段: "为您推荐这台车：[(card_0:超高性价比现车)]，欢迎到店试驾"
    Agent->>CardParser: feed(chunk)
    Note over CardParser: 滑动窗口缓冲：防止 `[(` 跨 chunk 截断导致匹配失败
    CardParser-->>Agent: 识别出 Text: "为您推荐这台车："
    CardParser-->>Agent: 识别出 Marker: id="card_0", ai_desc="超高性价比现车"
    CardParser-->>Agent: 识别出 Text: "，欢迎到店试驾"

    Note over Agent,Redis: 3. 动态融合与卡片序列化
    Agent->>Redis: 从 Redis Hash card:{msg_id} 读取 card_0 原始 JSON 数据
    Agent->>Agent: _resolve_card_msg + _replace_ai_reply 将 ai_desc 注入 aiReply 字段
    Agent->>Agent: 暂存至 accumulated_response 作为 stage=card 消息块

    Note over Agent,JavaSSE: 4. SSE 事件流传输
    Agent->>JavaSSE: data: {"stage":"card", "content":{"cardType":"buy_car_card", "cardData":{...}}}
    JavaSSE->>JavaSSE: collectResponseItems 收集卡片节点并暂存

    Note over JavaSSE,Client: 5. 组装与端上渲染
    JavaSSE-->>Orch: 流结束，返回完整 DialogueChatResp (包含 ChatCardDTO)
    Orch->>Builder: buildAiReplyMsg(dialogueChatRespList)
    Note over Builder: 组装为多阶段消息 AiReplyMsg (Stage=response 文本 + Stage=card 卡片 JSON 串)
    Builder-->>Orch: AiReplyMsg (携带 ReplySource: AI销售标签)
    Orch->>IM: sendMessage(msgType=CommonConstants.MSG_TYPE_BUY_CAR_TEXT_CARD)
    IM->>Client: 下发多 Stage 复合消息包
    Client->>Client: 客户端组件识别 stage=card，调用原生/Flutter 卡片组件渲染真实卡片
```
