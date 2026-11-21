# 05 - Agent 内部执行机制与 ReAct 决策循环

## 一、Agent 运行时架构与 AgentScope 2.0 集成

在 `merchant-agent-service` 中，Agent 的核心抽象采用了阿里巴巴开源的企业级大模型框架 **AgentScope 2.0**。项目通过对 AgentScope 的 Agent 状态机、工具套件（Toolkit）和中间件（Middleware）体系进行深度工程定制，实现了适配汽车电商多场景的工业级 Agent Runtime。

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
            Scope->>MCP: mcp_tools.py 本地包装函数校验补参后经 AuthInjectingMCPClient 转发
            Note over MCP: 自动注入 X-Auth-Token / userId / merchantNo<br/>业务参数自动补全与出参规则备注注入
            MCP->>JavaMCP: POST /api/tools/mcp (method: tools/call)
            JavaMCP-->>MCP: 返回业务数据 JSON (非卡片)
            MCP-->>Scope: mcp_tools.py 后处理清洗并返回 ToolResultEndEvent
            Note over Scope,Redis: 若调用本地工具 get_card_info：Python 调网关 HTTP /api/cards/getcard，<br/>写入 Redis (key=card:{msg_id}) 并返回 [(card_0:AI营销文案)] 占位符指引
        else 生成最终文本与卡片 (TextBlockDeltaEvent)
            Note over Unified: 模型开始输出最终回复，推入进度事件: "正在梳理资料…"
            Scope->>CardParser: feed(chunk)
            CardParser-->>Unified: 解析出 [text, [(card_0:文案)]]
            Unified->>Redis: 读取 card_0 数据并组装营销文案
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

---

## 二、Agent 工厂与场景分发 (`app.agents.assistant`)

- **源码位置**：`merchant-agent-service/app/agents/assistant.py` (全文 630 行)
- **Agent 构建入口**：`create_agent(ctx: RequestContext)`

### 1. 多助手路由策略
系统根据请求上下文参数，按优先级动态路由到对应助手模块（`assistant.py` 行 539-574 及 `agent.py` 行 1199-1216）：
1. **强制覆盖模块 (`ctx.force_agent_module`)**：如 `/im/chat/stream/car_seller` 强制路由至慧卖车 H5 助手 (`app.agents.huimaiche_h5`)。
2. **业务类型与特殊商户路由 (`_BUSINESS_TYPE_BUILDERS` / `_SPECIAL_MERCHANT_BUILDERS`)**：命中 `businessType=3` 路由至用车助手 (`app.agents.car_usage`)，命中指定商户编号路由至卖车助手 (`app.agents.car_seller`) 等。
3. **默认商户助手 (`app.agents.assistant`)**：常规买车新车/二手车 IM 场景（`ctx.allow_markdown == True`）。
4. **直播专属助手 (`app.agents.livestream_assistant`)**：当 `ctx.allow_markdown == False` 时启用，限制字数、禁用 Markdown 与卡片外显。

### 2. Toolkit 构建与 Skill 动态绑定
> **源码纠偏说明**：当前线上 `Toolkit` **并未启用** `mcps=[_mcp_client]`（`assistant.py` 行 197 处已被注释），所有业务工具均由 `SkillToolLoader` 扫描本地 `.py` 包装函数（`mcp_tools.py`、`my_tools.py`、`baidu_search.py`、`car_agent.py`）封装为 `FunctionTool` 注入，再叠加跨场景共享的 `common_tools`。

在 `_build_toolkit`（`app/agents/assistant.py` 行 170-198）中：
```python
def _build_toolkit(merchant_type: str = "") -> Toolkit:
    # 1. 根据门店类型加载对应子目录 SKILL.md，并从根目录加载 mcp_tools.py / my_tools.py 等 Python 工具
    skill_loader = SkillToolLoader(_SKILLS_DIR, merchant_type=merchant_type)
    tools = list(skill_loader.get_tools())

    # 2. 追加跨 Skill 共享的外部工具 (实体识别/定位/车型列表)
    for func in (_recognize_location, _recognize_entity, _get_specId_by_series):
        tools.append(FunctionTool(
            func=func,
            name=func.__name__,
            description=func.__doc__.split("\n")[0],
            is_read_only=True,
            is_concurrency_safe=True,
        ))

    # 3. 装配至 AgentScope Toolkit（注意：mcps=[_mcp_client] 已注释停用）
    return Toolkit(
        tools=tools,
        skills_or_loaders=[skill_loader, _fallback_skill_loader],
        # mcps=[_mcp_client],
    )
```

---

## 三、动态 Prompt 体系与技能装载 (`SkillToolLoader`)

### 1. Prompt 的模块化组织
Prompt 不采用单一冗长的静态模板，而是采用“**系统级核心原则 + 动态领域技能 (SKILL.md) + 会话上下文元数据**”三层分层结构：
- **Layer 1: 系统核心 Prompt (`app.prompt.system_prompt`)**：定义 AI 销售顾问人设、合规红线、严禁捏造虚假报价等硬性约束。
- **Layer 2: 领域技能指令 (`skills/merchant/<merchant_type>/SKILL.md`)**：
  采用 Markdown + YAML Frontmatter 格式定义：
  ```markdown
  ---
  name: price_consultation
  description: 当用户咨询车辆底价、全款落地价或分期明细时触发
  ---
  ## 指令要求
  1. 调用 `queryBuyCarPrice` 获取官方指导价与当前门店优惠。
  2. 优先为用户呈现全款总览，并在文本合适位置输出占位符 [(card_0:营销文案)]。
  ```
- **Layer 3: 动态上下文信息**：用户所在城市、当前意向车型、门店支持的服务权益（如免费上门试驾）。

### 2. 强制技能调用中间件 (`ForceToolCallMiddleware`)
为了避免大模型在第一轮对话中产生“偷懒”心理（即根据上下文随便泛泛而谈，而不去调用工具查询真实库存），系统定制了中间件（`app/agents/assistant.py` 行 110-167）：
- 当 `cur_iter == 0` 且预加载未命中 `preloaded_cards` 时，临时在最后一条 `user` 消息的 `content` 后追加一个 `TextBlock(text="\n\n使用skill回答")`；
- 在 `finally` 块中移除该临时 `hint_block`，保证提示词仅对当轮推理生效，不污染后续上下文与持久化记忆。

---

## 四、ReAct 推理与事件流式监听机制

AgentScope 的核心执行入口是 `agent.reply_stream(reply_msgs)`。它返回一个异步事件生成器，每产生一个 Token 或触发工具时发射事件：

### 1. 核心事件类型与处理分发表

| 事件类型 (`agentscope.event`) | 业务含义 | `_do_chat_unified` 应对处理策略 |
|---|---|---|
| `TextBlockDeltaEvent` | 模型增量生成文本 Token | 进入 `StreamCardParser` 缓冲区；若未开始工具调用，则记录为中间思考；若处于最终回答，则准备输出。 |
| `ToolCallStartEvent` | 模型决定调用某个工具 | 记录工具名与开始时间；**普通检索工具会清空 `pending_response`**（丢弃前置无用过渡话术），而**终端出卡工具 `get_card_info` 会执行 `_flush_pending()` 保留前置正式正文**；若开启进度流则向 SSE 推送“正在查询…”进度事件。 |
| `ToolCallDeltaEvent` | 工具入参增量流 | 累加当前工具的参数字符串。 |
| `ToolCallEndEvent` | 模型完成工具调用参数输出 | 记录本轮大模型思考阶段的总耗时（用于 Trace 性能分析）。 |
| `ToolResultTextDeltaEvent` | 工具执行结果文本增量 | 累加工具执行结果数据。 |
| `ToolResultEndEvent` | 工具调用彻底执行完成 | 触发 `_finish_tool()`，将工具入参、出参和耗时记录至 Trace；重置输出计时器。 |

### 2. 工具包装层出参治理与 AB 回答范式注入
在工具结果交回 ReAct 上下文之前，`mcp_tools.py` 还会执行一层基于业务规则与实验状态的确定性后处理（`app/skills/merchant/mcp_tools.py` 行 691-801）：
- **预售价格防幻觉脱敏（`_sanitize_presale_price_data`）**：当 `salesState == "预售"` 时强行置空税费/保险/裸车/分期等估算字段，并注入 `data["备注"]` 禁止模型输出明细表；
- **AB 实验驱动的销售回答范式注入（`_inject_answer_paradigm`）**：读取 `RequestContext` 预加载的 `abtest_result`（比对实验 `ABTEST_ANSWER_PARADIGM_TEST_ID` 命中目标实验组版本如 `"B1"` 时），向返回字典注入 `data["回答范式"]` 或 `result["回答范式"]`，实现销售话术风格的实验灰度控制。

---

## 五、单轮极速纠错机制：`_check_reply_quality`

在生产环境中，大模型有时会出现少见但严重的生成缺陷：
- **缺陷 1：回复过短或乱码**（如只回了几个标点）。
- **缺陷 2：文本中提到了“卡片”但未输出占位符**（如文本说“请看下方底价卡片”，但没有生成 `[(card_0)]`）。
- **缺陷 3：占位符格式错误**（输出了合法的卡片类型名 `[card_xxx]` 而非约定的 `[(card_0)]`）。
- **缺陷 4：使用了技术性表述**（如在回复中说“接口返回错误”、“数据库未查到”等）。

### 1. 传统做法的缺陷
传统的重试机制是让整个 Agent 重新执行一遍 ReAct 循环。但这意味着：
1. 前面耗时巨大的工具（查底价、查配置）要重新调用一次；
2. 带来额外的 3~5 秒延迟；
3. 可能引起工具接口的重复扣费或副作用。

### 2. 本项目的极致优化：跳过工具、单轮纠错！
源码实现位于 `app/routes/agent.py` (行 1632-1750)：

```python
# app/routes/agent.py 行 1685-1746 核心逻辑
# 1. 提取第一轮中已经执行好的上下文（保留 ToolCallBlock 和 ToolResultBlock）
retry_context = copy.deepcopy(agent.state.context)
# 移除第一轮最后生成的错误文本，保留工具调用及工具返回的数据！
if retry_context and retry_context[-1].role == "assistant":
    retry_context[-1].content = [
        block for block in retry_context[-1].content if not isinstance(block, TextBlock)
    ]

# 2. 针对性注入精准纠错指令
if _retry_reason == "missing_card_placeholder":
    retry_content = "你上一轮的回复存在未正确展示卡片的问题，请基于已有的工具调用结果重新生成回复，严格按照格式输出占位符！"
elif _retry_reason == "technical_terms":
    retry_content = "严禁使用技术性表述（如'接口'、'字段'、'未返回'、'数据库'），请改用用户友好的表达方式！"

# 3. 核心大招：关闭 tools，直接调用底层 agent.model，跳过整个 ReAct 循环！
retry_messages = [
    SystemMsg(name="system", content=sys_prompt),
    *retry_context,
    UserMsg(name="user", content=retry_content),
]
# 阻止大模型再次调用工具，仅重试最后一次自然语言生成！
model_result = await agent.model(messages=retry_messages, tools=None)
```

### 3. 工程价值总结
- **延迟极低**：跳过了耗时最长的网络 I/O 工具阶段，仅仅多耗费一次大模型 Completion 生成时间（约 500ms~1s）。
- **成功率极高**：因为工具返回的真实数据（价格、车型）依然在上下文 Context 中，模型只需重新组织措辞，极易纠正格式与语气问题。
- **天然防死锁与幂等**：不重新调用底层服务，保护了后端业务接口的稳定性。
