# 附录 03：系统核心术语表 (Glossary)

本术语表汇集了在阅读与分析 `merchant-gateway` 及 `merchant-agent-service` 时高频出现的技术术语、架构概念与业务缩写，方便在后续复盘和迁移时建立统一的语义认知。

---

## 一、架构与协议术语

| 术语 | 英文全称 | 核心含义与系统实现 |
|---|---|---|
| **MCP** | Model Context Protocol | 由 Anthropic 提出的标准化上下文与工具调用协议。在本项目中，Java 网关充当 MCP Server，暴露 `/api/tools/mcp`；Python 端作为 MCP Client，通过 JSON-RPC 2.0 动态发现和调用业务工具。 |
| **SSE** | Server-Sent Events | 基于 HTTP 的轻量级单向长连接流式协议。本项目在 `/api/im/chat/stream/thinking` 中使用 SSE 传递阶段化事件（`think`, `response`, `card`）。 |
| **JSON-RPC 2.0** | JSON Remote Procedure Call | 无状态、轻量级的远程过程调用协议。网关 MCP Server 严格遵循该规范，支持 `initialize`, `tools/list`, `tools/call` 方法。 |
| **ReAct** | Reasoning + Acting | 协同推理与行动的 Agent 架构模式。Agent 接收用户问题后，交替进行思考（Reasoning）与工具调用（Acting），直到得出最终答案。 |
| **TTFT** | Time to First Token | 客户端从发送请求到接收到首个响应字符/事件的耗时。本项目通过首包直出 `正在理解你的问题…`，将首个事件感知耗时压缩至 100ms 级别。 |
| **MDC** | Mapped Diagnostic Context | SLF4J 提供的线程绑定诊断上下文。本项目在异步启动 `thinking-stream` 子线程时，显式将主线程的 MDC 与 `traceId` 拷贝传递，确保跨线程日志串联。 |

---

## 二、项目业务与组件术语

| 术语 | 所属工程 | 核心职责与源码位置 |
|---|---|---|
| **CallbackOrchestrator** | `merchant-gateway` | IM 回调总流程编排器。组合免打扰、风控、意图守卫、第三方分发、思维链流式调用与消息调度，不包含具体底层细节。 |
| **IntentRouteGuard** | `merchant-gateway` | 意图路由守卫。在进入大模型前执行前置规则拦截（例如意向问候直出、预取欢迎卡后继续讲解、mock 关键词出卡等）。 |
| **DialogueChatReqParser** | `merchant-gateway` | 请求标准化解析器。负责解析原始 IM 表单数据，回填商户信息、设备信息、车型 ID 并构建会话标识。 |
| **ThinkingStreamChatClient** | `merchant-gateway` | 思维链流式 HTTP 客户端。负责发起长连接、消费上游 SSE、过滤重复进度心跳，并暂存完成态思考以保证端上时序。 |
| **ReplyDispatcher** | `merchant-gateway` | 消息下发调度器。将 AI 生成的复合结果组装为 IM 支持的多阶段图文消息，调用底层平台并记录审计事件。 |
| **SkillToolLoader** | `merchant-agent-service` | 动态技能与工具加载器。扫描 `skills/` 目录，根据商户所属类型（新车/二手车/混合门店）加载专属的 `SKILL.md` 与 Python 工具。 |
| **AuthInjectingMCPClient** | `merchant-agent-service` | 鉴权注入 MCP 客户端。继承自 AgentScope `MCPClient`，在运行时向 HTTP Header 注入 `X-Auth-Token`，并在 Schema 中对模型隐藏敏感鉴权字段。 |
| **StreamCardParser** | `merchant-agent-service` | 流式卡片占位符解析器。基于滑动窗口正则表达式实时捕获模型输出中的 `[(card_0:营销文案)]` 占位符并替换为真实结构化卡片。 |
| **ThinkingStatusRotator** | `merchant-agent-service` | 思考状态轮换器。在模型进入最终生成阶段时，每 10 秒交替推送等待文案，缓解端上用户的等待焦虑。 |

---

## 三、车辆与商品模型术语

| 术语 | 英文含义 | 业务层级解释 |
|---|---|---|
| **SPU** | Standard Product Unit | 标准产品单元。代表一种具体的汽车商品（如“某品牌 2026款 某车型”）。 |
| **SKU** | Stock Keeping Unit | 库存量元。代表具体配置、颜色、库存维度的可售汽车单元。 |
| **SpecId** | Specification ID | 汽车之家车系/车型库核心主键，代表具体年款配置车型。 |
| **SeriesId** | Series ID | 车系 ID，代表某一车型家族（如奔驰 C 级、秦 PLUS）。 |
| **Card Placeholder** | 卡片占位符 | 模型回答中的标记格式，如 `[(card_0:超高性价比现车)]`，用于在生成文本中精确定位卡片插入点。 |
