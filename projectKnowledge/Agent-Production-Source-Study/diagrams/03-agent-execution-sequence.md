```mermaid
sequenceDiagram
    autonumber
    participant Client as Java ThinkingStreamChatClient
    participant Route as agent.py (_im_chat_sse_response)
    participant Unified as _do_chat_unified
    participant Scope as AgentScope Agent (ReAct)
    participant Skill as SkillToolLoader
    participant LLM as 大语言模型 (OpenAI Chat API)
    participant MCP as AuthInjectingMCPClient
    participant JavaMCP as Java Gateway MCP Server (/api/tools/mcp)
    participant Redis as Redis (Card & Context Cache)
    participant CardParser as StreamCardParser

    Client->>Route: POST /api/im/chat/stream/thinking
    Route->>Unified: 启动后台异步任务 loop.run_until_complete(_do_chat_unified)
    Note over Route,Unified: 首个事件：推入 q.put(progress_sse(STATUS_INITIAL, "正在理解你的问题…"))
    
    Unified->>Skill: 根据 merchant_type 加载 SKILL.md 与 Tools
    Unified->>Scope: agent.reply_stream(reply_msgs)
    
    loop ReAct 循环 (多轮推理与工具调用)
        Scope->>LLM: POST /chat/completions (带 Prompt + Tools Schema)
        LLM-->>Scope: 返回 TextBlockDelta / ToolCallStartEvent
        
        alt 触发工具调用 (ToolCallStartEvent)
            Note over Unified: 丢弃前置中间过渡文本 (get_card_info 除外)<br/>推入进度事件: "正在查询车型信息…"
            Scope->>MCP: 调用 Python 工具包装 (mcp_tools / my_tools / common_tools)
            Note over MCP: 包装层参数预处理 + McpAuthMiddleware<br/>注入 X-Auth-Token Header 并清洗 Schema 隐藏字段
            MCP->>JavaMCP: POST /api/tools/mcp (tools/call) 或 /api/cards/getcard
            JavaMCP-->>MCP: 返回业务数据 / 原始卡片 JSON
            Note over MCP,Redis: Python 出参裁剪脱敏；卡片由 Python 写入 Redis (card:{msg_id}) 并返回占位符 [(card_0:AI描述)]
            MCP-->>Scope: ToolResultEndEvent (包装处理后结果)
        else 生成最终文本与卡片 (TextBlockDeltaEvent)
            Note over Unified: 模型开始输出最终回复，推入进度事件: "正在梳理资料…"
            Scope->>CardParser: feed(chunk)
            CardParser-->>Unified: 解析出 [text, [(card_0:文案)]]
            Unified->>Redis: 从 card:{msg_id} 读取 card_0 并注入 aiReply
            Note over Unified: 暂存至 accumulated_response 缓冲区
        end
    end

    alt 质量检测与单轮纠错 (_check_reply_quality)
        Note over Unified: 检测回复过短/缺少卡片/乱码/敏感技术词
        alt 质量不合格
            Note over Unified: 跳过工具调用！仅注入纠错Prompt，直接调用 agent.model 快速重试单轮生成
        end
    end

    Unified-->>Route: 推送 done_sse("正在整理答案…", status="completed")
    Unified-->>Route: 一次性整包推送 accumulated_response (response & card)
    Unified-->>Route: 推送 data: [DONE]
    Route-->>Client: 通过 SSE 流式逐行返回给 Java 网关
```
