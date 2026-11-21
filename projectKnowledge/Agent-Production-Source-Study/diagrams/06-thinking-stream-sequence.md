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
    PythonSSE->>JavaClient: data: {"stage":"think", "content":[{"type":"step","msg":"{"status":"start","text":"正在理解你的问题…"}"}]}
    JavaClient->>IM: sendMessage(msgType=MSG_TYPE_THINK_PROGRESS, isPersisted=0)
    IM->>Client: 实时在线推送 (客户端展示动态思考动画)

    Note over Agent,Rotator: 阶段二：工具调用过程映射
    Agent->>PythonSSE: resolve_status_for_tool("queryBuyCarPrice") -> "正在获取最新报价…"
    PythonSSE->>JavaClient: data: {"stage":"think", "content":[{"type":"step","msg":"{"status":"running","text":"正在获取最新报价…"}"}]}
    JavaClient->>JavaClient: 指纹去重 (id|status|text)，避免连续重复心跳刷屏
    JavaClient->>IM: sendMessage(msgType=MSG_TYPE_THINK_PROGRESS, isPersisted=0)
    IM->>Client: 动态切换思考文案为："正在获取最新报价…"

    Note over Agent,Rotator: 阶段三：模型生成长耗时等待 (10s 心跳轮换)
    Agent->>Rotator: 进入 organize 阶段，启动协程轮换
    loop 每隔 10 秒交替
        Rotator->>PythonSSE: yield progress_sse("正在梳理资料…") / ("请耐心等待…")
        PythonSSE->>JavaClient: data: {"stage":"think", "content":[{"type":"step","msg":"{"status":"running","text":"..."}"}]}
        JavaClient->>IM: sendMessage(isPersisted=0)
        IM->>Client: 更新文案，提示用户等待
    end

    Note over Agent,JavaClient: 阶段四：思考完成与回答整包下发
    Rotator->>Rotator: stop() 停止心跳
    Agent->>PythonSSE: yield done_sse("正在整理答案…", status="completed")
    Agent->>PythonSSE: yield response / card (最终答案整包)
    Agent->>PythonSSE: yield data: [DONE]
    
    PythonSSE->>JavaClient: data: {"stage":"think", "content":[{"type":"step","msg":"{"status":"completed",...}"}]}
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
