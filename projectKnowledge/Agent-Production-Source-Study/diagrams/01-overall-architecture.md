```mermaid
flowchart TD
    %% 端侧与IM服务层
    subgraph Client_And_IM ["端侧与 IM 平台接入层"]
        ClientApp["端上 App / H5 客户端"]
        IMPlatform["企业 IM 核心服务"]
    end

    %% Java 业务网关系统
    subgraph Merchant_Gateway ["merchant-gateway (Java 业务网关 & MCP Server)"]
        direction TB
        ImCallbackCtrl["ImCallbackController<br/>/api/im/callback (表单接收)"]
        TraceSvc["DialogueRoundTraceService<br/>全链路会话生命周期追踪"]
        CallbackOrch["CallbackOrchestrator<br/>核心回调编排器"]
        
        subgraph Gateway_Submodules ["网关核心子组件"]
            EarlyChecker["EarlyExitChecker & SourceIgnoreChecker<br/>免打扰/忽略/接管拦截"]
            Antispam["TextAntispamClient<br/>内容安全风控拦截"]
            MsgRouter["MessageRouteOrchestrator<br/>第三方/自营多渠道路由分发"]
            IntentGuard["IntentRouteGuard<br/>意图路由守卫 & 预取决策"]
            ThinkClient["ThinkingStreamChatClient<br/>异步 SSE 流式客户端"]
            ReplyDisp["ReplyDispatcher<br/>IM 消息与卡片下发调度器"]
            StateMgr["SessionContextManager & ConversationState<br/>MySQL 归档 + Redis 会话缓存"]
        end

        subgraph MCP_Server_Subsystem ["内嵌 MCP Server & 卡片 HTTP 接口"]
            ToolMcpCtrl["ToolMcpController (/api/tools/mcp)<br/>JSON-RPC 2.0 协议入口 & /api/cards/getcard"]
            ToolMcpSvc["ToolMcpService<br/>动态扫描 @McpTool 注册工具与参数 Schema"]
            BizToolCtrls["业务工具与卡片实现 (ToolController / Card / StorePrice)"]
        end
    end

    %% Python Agent 智能服务
    subgraph Agent_Service ["merchant-agent-service (Python Agent 运行时)"]
        direction TB
        AgentRoute["FastAPI/Flask API 路由 (/api/im/chat/stream/thinking)"]
        UnifiedChat["_do_chat_unified & SSE 生成器 (多线程+异步队列)"]
        AgentRuntime["AgentScope 2.0 Agent 运行时 (ReAct 循环)"]
        
        subgraph Agent_Internal ["Agent 内部核心机制"]
            SkillToolLoader["SkillToolLoader<br/>加载 SKILL.md 与 Python 工具包装层 (mcp_tools/my_tools)"]
            AuthMCPClient["AuthInjectingMCPClient & McpAuthMiddleware<br/>按需 get_tool + Header 鉴权 + 校验旁路与清洗"]
            StreamCardEngine["StreamCardParser & card_tool<br/>Python 写入 card:{msg_id} 并替换 [(card_N)] 占位符"]
            ThinkingRotator["ThinkingStatusRotator<br/>4步业务状态文案与10s等待心跳"]
            QualityGuard["_check_reply_quality & 快速单轮重试<br/>(跳过工具执行，仅修正LLM回复)"]
        end
    end

    %% 基础设施与中间件
    subgraph Infrastructure ["数据与模型基础设施"]
        RedisStorage[("Redis 集群<br/>(卡片数据暂存、会话状态缓存)")]
        MySQLStorage[("MySQL 数据库<br/>(chat_message, round_trace, events)")]
        LLMCluster["大语言模型服务 (LLM API Cluster)"]
    end

    %% 交互调用链连线
    ClientApp -->|"1. 用户发送消息"| IMPlatform
    IMPlatform -->|"2. POST 表单回调"| ImCallbackCtrl
    ImCallbackCtrl --> TraceSvc
    ImCallbackCtrl --> CallbackOrch
    
    CallbackOrch --> EarlyChecker
    CallbackOrch --> Antispam
    CallbackOrch --> MsgRouter
    CallbackOrch --> IntentGuard
    
    CallbackOrch -->|"3. 异步启动思维链流"| ThinkClient
    ThinkClient -->|"4. POST SSE 请求 (携带 Context)"| AgentRoute
    
    AgentRoute --> UnifiedChat
    UnifiedChat --> AgentRuntime
    AgentRuntime --> SkillToolLoader
    AgentRuntime -->|"5. LLM 推理循环"| LLMCluster
    AgentRuntime -->|"6. Python 工具包装调用 (mcp_tools/card_tool)"| AuthMCPClient
    
    AuthMCPClient -->|"7. POST /api/tools/mcp 或 /api/cards/getcard"| ToolMcpCtrl
    ToolMcpCtrl --> ToolMcpSvc
    ToolMcpSvc --> BizToolCtrls
    BizToolCtrls -->|"8. 返回业务数据 / 原始卡片 JSON"| AgentRuntime
    StreamCardEngine -.->|"9. Python save_card 写入 card:{msg_id}"| RedisStorage
    
    UnifiedChat --> StreamCardEngine
    StreamCardEngine -.->|"10. 读取 card:{msg_id} 并注入 aiReply"| RedisStorage
    UnifiedChat --> ThinkingRotator
    UnifiedChat --> QualityGuard
    
    UnifiedChat -->|"11. SSE 流式事件 (think/response/card)"| ThinkClient
    ThinkClient -->|"12. 暂存 completed，过滤进度心跳推送 IM"| IMPlatform
    ThinkClient -->|"13. 流结束返回完整 response 给编排器"| CallbackOrch
    
    CallbackOrch --> ReplyDisp
    CallbackOrch -.->|"14. 归档上下文与事件"| MySQLStorage
    CallbackOrch -.-> StateMgr
    StateMgr -.-> RedisStorage
    
    ReplyDisp -->|"15. 下发持久化完成思考与最终回答/卡片"| IMPlatform
    IMPlatform -->|"16. 推送消息渲染"| ClientApp
```
