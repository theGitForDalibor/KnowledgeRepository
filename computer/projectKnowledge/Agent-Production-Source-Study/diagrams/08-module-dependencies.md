```mermaid
flowchart LR
    %% Java 网关核心依赖结构
    subgraph Gateway_Deps ["merchant-gateway 核心模块依赖"]
        direction TB
        G_Ctrl["controller/<br/>ImCallbackController"]
        G_Orch["callback/CallbackOrchestrator<br/>(业务流程编排总线)"]
        G_Exec["callback/executor/<br/>DialogueChatReqParser<br/>DialogueExecutor<br/>ReplyDispatcher<br/>AiReplyMessageBuilder"]
        G_Check["callback/checker/<br/>EarlyExitChecker<br/>SourceIgnoreChecker"]
        G_Guard["intent/<br/>IntentRouteGuard<br/>ConversationContext"]
        G_Third["thirdparty/client/<br/>ThinkingStreamChatClient<br/>ImSyncChatRequest/Response"]
        G_McpSvc["service/ToolMcpService<br/>(MCP 协议引擎)"]
        G_McpCtrl["controller/tool/<br/>ToolMcpController<br/>StorePriceToolController"]
        G_Client["client/<br/>ImMessageClient<br/>TextAntispamClient"]
        G_State["callback/context/<br/>SessionContextManager<br/>ConversationStateService"]
        
        G_Ctrl --> G_Orch
        G_Orch --> G_Exec
        G_Orch --> G_Check
        G_Orch --> G_Guard
        G_Orch --> G_Third
        G_Orch --> G_Client
        G_Orch --> G_State
        G_McpCtrl --> G_McpSvc
        G_McpSvc --> G_McpCtrl
    end

    %% Python Agent 核心依赖结构
    subgraph Agent_Deps ["merchant-agent-service 核心模块依赖"]
        direction TB
        P_Route["routes/agent.py<br/>(Flask/FastAPI 路由入口)"]
        P_Context["context.py<br/>RequestContext (请求上下文)"]
        P_Agents["agents/<br/>assistant.py<br/>car_seller.py<br/>huimaiche_h5.py"]
        P_Skills["skills/<br/>skill_loader.py<br/>auth_mcp_client.py<br/>common_tools.py"]
        P_Utils["utils/<br/>stream_card_utils.py<br/>thinking_status.py"]
        P_Services["services/<br/>chat_message_service.py<br/>redis_client.py<br/>card_freq_control.py"]
        
        P_Route --> P_Context
        P_Route --> P_Utils
        P_Route --> P_Agents
        P_Route --> P_Services
        P_Agents --> P_Skills
        P_Agents --> P_Context
        P_Skills --> P_Utils
    end

    %% 跨工程依赖与网络调用
    G_Third ==>|"HTTP POST SSE<br/>(/api/im/chat/stream/thinking)"| P_Route
    P_Skills ==>|"HTTP POST JSON-RPC<br/>(/api/tools/mcp)"| G_McpCtrl
    
    P_Services -.->|"读写暂存卡片 & 上下文"| Common_Redis[("共享 Redis 集群")]
    G_State -.->|"读写会话上下文"| Common_Redis
```
