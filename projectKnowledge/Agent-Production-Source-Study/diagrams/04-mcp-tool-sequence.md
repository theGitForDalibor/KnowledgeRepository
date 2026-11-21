```mermaid
sequenceDiagram
    autonumber
    participant Agent as Python Agent (Toolkit 注册 Python 包装函数)
    participant AuthClient as AuthInjectingMCPClient & McpAuthMiddleware
    participant McpCtrl as Java ToolMcpController (/api/tools/mcp)
    participant McpSvc as Java ToolMcpService
    participant Scanner as JavaSourceCommentReader & Reflection
    participant BizTool as 业务 Tool Controller (如 StorePrice/CarConfig)

    Note over McpSvc,Scanner: 服务启动阶段：反射扫描带有 @McpTool 注解的方法，<br/>解析方法参数/返回值，读取源码 Javadoc 构建 Input/Output Schema

    rect rgb(240, 248, 255)
        Note over Agent,McpCtrl: 阶段一：本地包装注册与 MCP 按需发现 (主流程已注释 mcps=[_mcp_client])
        Note over Agent: Toolkit 直接注册 SkillToolLoader 加载的 Python 包装函数 + SKILL.md 供模型选工具
        Agent->>AuthClient: 首次执行包装函数触发 get_tool(name) 缓存未命中
        AuthClient->>McpCtrl: POST {"jsonrpc":"2.0","method":"initialize"}
        McpCtrl->>McpSvc: initialize()
        McpSvc-->>McpCtrl: 返回 protocolVersion="2025-06-18", capabilities
        McpCtrl-->>AuthClient: InitializeResult

        AuthClient->>McpCtrl: POST {"jsonrpc":"2.0","method":"tools/list"} (Header: X-Auth-Token, X-Mcp-Group)
        McpCtrl->>McpSvc: listTools(activeGroup)
        McpSvc-->>McpCtrl: 返回 Tool 列表及其 inputSchema / outputSchema
        McpCtrl-->>AuthClient: Tool List (客户端缓存，供 get_tool 复用)
        Note over AuthClient: 剥离 _HIDDEN_FIELDS 隐藏鉴权字段；<br/>挂载 McpAuthMiddleware 并设置 _skip_validate_tool_result 旁路校验
    end

    rect rgb(255, 250, 240)
        Note over Agent,BizTool: 阶段二：运行时包装预处理与 MCP 工具执行 (Tools Call)
        Note over Agent: Python 包装函数执行参数校验/补全与防幻觉规则前置检查
        Agent->>AuthClient: call_mcp_tool -> get_tool(name)(**kwargs)
        Note over AuthClient: McpAuthMiddleware 自动注入鉴权上下文并剔除隐藏字段
        AuthClient->>McpCtrl: POST {"jsonrpc":"2.0","method":"tools/call","params":{"name":"...","arguments":{...}}}
        
        McpCtrl->>McpSvc: callTool(id, name, arguments, token, group)
        Note over McpSvc: 参数类型转换 (Jackson) + JSR-303 参数校验 (Validator)
        McpSvc->>BizTool: 动态反射调用目标 Controller 方法
        BizTool-->>McpSvc: 返回 Result<DTO>
        Note over McpSvc: 格式化为 MCP 标准 CallToolResult (content 数组)
        McpSvc-->>McpCtrl: McpResponse.success(content)
        McpCtrl-->>AuthClient: JSON-RPC Result
        Note over AuthClient: Workaround: 客户端 _skip_validate_tool_result 放行 outputSchema 校验
        AuthClient-->>Agent: 返回工具原始结果
        Note over Agent: 包装函数执行 _transform_response 等后处理/脱敏后喂回模型
    end
```
