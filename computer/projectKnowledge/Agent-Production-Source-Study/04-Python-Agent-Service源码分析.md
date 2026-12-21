# 04 - Python-Agent-Service 深度源码分析

## 一、Python 项目整体技术选型与模块布局

`merchant-agent-service` 是整个系统面向大模型的智能计算与多轮推理核心。它基于 **Python 3.10+** 开发，核心运行框架基于阿里巴巴开源的 **AgentScope 2.0**，Web 服务层采用轻量且高效的 **Flask** Blueprint（结合异步事件循环桥接）。

### 1. 核心目录与职责划分

| 目录/文件 | 核心职责与设计要点 |
|---|---|
| `app/routes/agent.py` | Web API 路由入口。定义 `/api/im/chat/stream/thinking`，管理请求上下文、多线程桥接及 SSE 生成器。 |
| `app/agents/` | Agent 实例定义层。包含 `assistant.py`（默认买车助手）、`livestream_assistant.py`（直播助手）、`car_seller.py`（卖车助手）、`car_usage.py`（用车助手）、`huimaiche_h5.py`（H5专用）。 |
| `app/skills/` | 技能与工具集。包含 `skill_loader.py`（动态技能加载）、`auth_mcp_client.py`（MCP 客户端）、`common_tools.py`（外部实体/定位/车型工具）及各场景 `mcp_tools.py`/`my_tools.py`。 |
| `app/utils/` | 核心工具类。包含 `stream_card_utils.py`（卡片占位符解析引擎）、`card_tool.py` + `card_types.py`（卡片注册校验与 Redis 缓存）、`ds_model_util.py`（轻量单轮模型封装）、`thinking_status.py`（4步思考状态文案映射与10s轮换器）。 |
| `app/context.py` | 请求上下文模型 `RequestContext`。基于 Python `contextvars` 实现协程与线程隔离的上下文传递。 |
| `app/services/` | 基础支撑服务。包含 `redis_client.py`（卡片与会话缓存）、`chat_message_service.py`（异步落库）、`card_freq_control.py`（卡片频控）。 |
| `app/observability.py` | 可观测性模块。OpenTelemetry Trace 链路集成、大模型输入输出捕获中间件。 |

### 2. 全链路模型分层与外部 AI 依赖

Python 服务并非只使用单一模型，而是按任务复杂度划分为两层直连 LLM + 多项外部垂类 AI 接口：

| 类别 | 模型 / 服务 | 源码位置 | 实际职责与启用状态 |
|---|---|---|---|
| **主对话大模型** | **`qwen3.7-max`**<br>(支持 `ctx.model` 覆盖) | `app/config/__init__.py`、`app/agents/assistant.py` (`_build_model`) | 全部 5 类主对话 Agent 的 ReAct 推理、工具编排及单轮质检兜底重试（默认 `enable_thinking: False`，128K 上下文）。 |
| **轻量生成模型** | **`deepseek-v4-flash`** | `app/utils/ds_model_util.py` (`deepseek_v4`) | **线上实际在用**：`/robot/used-car/live-script` 直播三段式文案生成（`robot_live_script.py`）。<br>**未启用/已废弃**：`welcome_workflow.py`（已在 `workflow_dispatcher.py` 注释停用）、`card_ai_description.py`（已改由主模型在占位符中直接生成营销文案）。 |
| **外部 AI / NLP 接口** | `llm-ner-ai` / `MainLocationRecog` / `car_agent` | `app/skills/common_tools.py`、`app/skills/merchant/car_agent.py` | 分别承担车系车型实体标准化、省市编码识别、主站多车对比/用车体验委托（旧版实体预加载 `entity_client.py` 已在 `_parallel_preload` 中注释停用）。 |

---

## 二、核心入口：`/api/im/chat/stream/thinking` 全流程

- **源码位置**：`merchant-agent-service/app/routes/agent.py` (行 838-853)
- 接口定义：
  ```python
  @bp.route("/im/chat/stream/thinking", methods=["POST"])
  def im_chat_stream_thinking():
      """思维链简化流式对话接口。
      
      正常结束顺序：think* -> think(completed) -> response/card (整包) -> [DONE]
      """
      return _im_chat_sse_response(
          emit_thinking_progress=True,
          entry_url="/api/im/chat/stream/thinking",
          log_tag="im_chat_stream_thinking",
          batch_final_response=True,
      )
  ```

整个请求处理可划分为以下几个关键阶段：

```mermaid
flowchart TD
    Req["POST /api/im/chat/stream/thinking"] --> ParseCtx["1. _parse_request_context()<br/>解析 JSON 入参为 RequestContext"]
    ParseCtx --> CheckWF["2. check_workflow(ctx)<br/>检查是否命中确定性工作流 (如报价器/金融计算器)"]
    
    CheckWF -->|命中工作流| WFFlow["生成确定性卡片，推送 progress/done 与 card，结束"]
    CheckWF -->|未命中| GenFunc["3. 进入 generate() 生成器函数"]
    
    GenFunc --> SaveUser["4. save_user_message_async()<br/>先异步持久化用户问题"]
    SaveUser --> ThreadBridge["5. 启动后台线程 run_async()<br/>创建 asyncio 事件循环"]
    
    ThreadBridge --> EmitInit["6. 首包直出: q.put(正在理解你的问题…)"]
    EmitInit --> DoChat["7. loop.run_until_complete(_do_chat_unified)"]
    
    subgraph MainThreadStream ["主线程 SSE 消费流 (HTTP Response)"]
        PopQueue["从 q.get() 消费 SSE 事件块"]
        YieldSSE["yield sse_line 给客户端"]
        PopQueue --> YieldSSE
    end
    
    DoChat -.->|异步事件推入队列| PopQueue
    DoChat --> FinishSSE["8. 推送完成态 thinking、整包 response/card 与 [DONE]"]
    FinishSSE --> SaveAI["9. 正常结束异步持久化 AI 回复"]
```

---

## 三、多线程与异步事件队列的桥接架构

在生产环境中，**Web 框架的并发连接管理**与**大模型异步推理驱动**之间往往存在天然的范式冲突：Flask 依赖 WSGI 同步调用生成器返回流，而 AgentScope 2.0 及底层大模型 SDK 依赖 Python 的 `asyncio` 异步循环。

本项目通过 **`queue.Queue` + 后台专用线程 + `asyncio.new_event_loop()`** 实现了优雅解耦：

### 1. 生产者-消费者模式实现代码剖析
```python
# app/routes/agent.py 行 616-685 (精简核心)
def generate():
    q: queue.Queue = queue.Queue()
    SENTINEL = object()

    # 1. 流式落库设计：先记用户消息，防止前端中断导致提问丢失
    save_user_message_async(ctx, user_content=ctx.msg_content or "")

    def run_async():
        # 为当前工作线程绑定独立的 asyncio 事件循环
        loop = asyncio.new_event_loop()
        asyncio.set_event_loop(loop)
        try:
            set_current_context(ctx)

            # 首包直出：在进入重量级模型推理前，先推入理解提示
            if emit_thinking_progress:
                q.put(progress_sse(STATUS_INITIAL, msg_id=ctx.msg_id, status="start"))

            # 驱动统一对话处理
            loop.run_until_complete(
                _do_chat_unified(
                    ctx,
                    is_streaming=True,
                    q=q,
                    emit_thinking_progress=emit_thinking_progress,
                    batch_final_response=batch_final_response,
                    skip_initial_think=True,
                )
            )
        finally:
            q.put(SENTINEL) # 放入哨兵对象，通知消费者结束
            loop.close()

    # 在独立守护线程中启动异步任务
    t = threading.Thread(target=run_async, name=f"chat-async-{ctx.req_id}")
    t.start()

    # 主线程通过 generator 逐步从队列取出内容下发
    while True:
        item = q.get()
        if item is SENTINEL:
            break
        yield item
```

### 2. 客户端断开连接防护 (`GeneratorExit`) 与流式拆分落库
当移动端用户突然关闭页面或断网时，WSGI 容器会在主线程生成器上抛出 `GeneratorExit`。
为此，[agent.py](file:///d:/myProject/Merchant-agent-service/app/routes/agent.py#L620-L626) 将用户提问与 AI 回复拆分为两阶段异步持久化：
1. **入口先落库用户提问**：进入生成器后第一时间调用 `save_user_message_async`，确保即使用户后续断开，原始问题与上下文也能保留；
2. **仅正常收敛才落库 AI 回复**：仅当完整流正常推送 `[DONE]` 且将 `ai_save_allowed` 置为 `True` 后才异步持久化 AI 回复；若捕获到 `GeneratorExit`（行 569-575 等流收尾判断），则跳过 AI 落库：
```python
except GeneratorExit:
    if not ai_save_allowed:
        service_logger.info(f"[{log_tag}] client disconnected, skip AI save, req_id={ctx.req_id}")
    raise
```
*工程价值*：如果用户中途离开，**严禁向数据库保存未写完的半截 AI 回复**，防止后续轮次读取到破损的历史上下文；同时后台线程能正常感知结束，防止内存泄露。

### 3. 异步流式底层生成器句柄回收 (`loop.shutdown_asyncgens()`)
在客户端中途断开 SSE 连接时，异步任务虽然退出了，但底层尚未迭代耗尽的异步生成器（如 `httpx` 流式响应的 `aiter_bytes`）若不显式清理，会在事件循环关闭时抛出 `"coroutine method 'aclose' ... was never awaited"` 告警并引发底层连接句柄泄漏。
为此，[agent.py](file:///D:/myProject/Merchant-agent-service/app/routes/agent.py#L716-L722) 在 `finally` 阶段关闭事件循环前显式执行回收：
```python
try:
    # 关闭未耗尽的异步生成器（如 httpx 流式响应的 aiter_bytes），
    # 避免 "coroutine method 'aclose' ... was never awaited"
    loop.run_until_complete(loop.shutdown_asyncgens())
except Exception:
    pass
```

---

## 四、请求上下文模型：`RequestContext`

- **源码位置**：`merchant-agent-service/app/context.py`
`RequestContext` 是贯穿整个 Python 服务的上下文总线对象，封装了：
1. **身份与标识**：`req_id`, `session_id`, `user_id`, `merchant_no`, `msg_id`。
2. **场景与特征**：`merchant_type`（门店类型）、`vehicle_type`（新车/二手车）、`allow_markdown`（是否允许富文本）、`max_text_length`（限制输出长度，如直播场景要求短句）。
3. **对话历史管理**：`messages`（多轮历史记录列表）、`history_msgs`。
4. **业务透传参数**：`spu_id`, `sku_id`, `spec_id`, `city_id` 以及金融分期结果。
5. **Trace 追踪器**：内嵌 `DialogueTrace`，记录思考阶段耗时、工具调用明细及输出 Tokens。

通过 `contextvars.ContextVar`，`RequestContext` 可以在深层次函数、动态加载的 Tool 中无感获取，无需层层显式传递函数参数。

---

## 五、统一对话流处理核心：`_do_chat_unified`

`_do_chat_unified`（行 1086-1900）是 Python 项目最复杂、技术密度最高的函数。它统一承载了**普通流式、思维链流式以及非流式同步对话**三种业务场景。

### 核心处理逻辑要点：
1. **前置响应缓冲区设计 (`pending_response`)**：
   大语言模型在 ReAct 循环中，调用工具前往往会输出一些自我思考的碎碎念（如“好的，我来帮您查一下底价”）。这些文本不是正式回复。
   - 系统将这些碎片先存入 `pending_response`。
   - 若紧接着触发了 `ToolCallStartEvent`，且不是终态卡片工具（`get_card_info`），**直接清空缓冲区，彻底丢弃前置无用话术！**
   - 只有在模型完成所有工具调用、生成最终回答时，才将文本输出。
2. **卡片占位符实时截获**：
   流式接收到每一个 `TextBlockDeltaEvent` 时，送入 `StreamCardParser` 进行滑动窗口检测。检测到 `[(card_0:营销文案)]` 时，立刻提取并组装卡片。
3. **整包汇聚与下发**：
   在 thinking 模式下（`batch_final_response=True`），流式执行期间只对外产生 `think` 进度事件；最终的文本和卡片暂存在 `accumulated_response` 中，流结束时由 `iter_sse_from_content_list` 一次性推送，完美配合网关的接收需求。

---

## 六、多业务线 Agent 动态路由、分层 Skill 装配与轻量化会话缓存

随着业务线从单一买车导购向卖车、用车服务与 H5 渠道拓展，Python 服务演化出了一套“**三级动态路由 + 分层 Skill 装配 + Agent 侧自主轻量会话缓存**”的架构底座：

### 1. 多业务线 Agent 动态路由策略
在 [assistant.py](file:///d:/myProject/Merchant-agent-service/app/agents/assistant.py#L511-L574) 与 [agent.py](file:///d:/myProject/Merchant-agent-service/app/routes/agent.py#L1199-L1216) 中，请求会按严格优先级分发给 6 套独立 Agent 模块之一：
1. **入口强制覆盖（`ctx.force_agent_module`）**：如专用 H5 对话路由直接指定 `app.agents.huimaiche_h5`；新增的个人服务管家路由（`/api/im/chat/stream/personal_butler`）及盯价 Kafka 主动消费链路均强制指定 `app.agents.personal_butler`（详见第 19 章）。
2. **业务类型路由（`BUSINESS_TYPE_BUILDERS`）**：优先按 `ctx.business_type` 分流（例如 `businessType=3` 路由至用车助手 `app.agents.car_usage`）。
3. **特殊商户路由（`SPECIAL_MERCHANT_BUILDERS`）**：按 `ctx.merchant_no` 白名单映射，例如卖车业务路由至 `app.agents.car_seller`。
4. **默认助手 vs 直播助手（`ctx.allow_markdown`）**：富文本常规导购走 `assistant.py`，限制字数且禁止卡片外显的直播场景走 `livestream_assistant.py`。

### 2. 分层 `SKILL.md` 动态装配与兜底
[SkillToolLoader](file:///d:/myProject/Merchant-agent-service/app/skills/skill_loader.py#L18-L140) 采用“**工具目录共享 + 门店/意图双层场景指令隔离**”的设计：
- **根目录共享工具**：始终扫描 `<directory>` 根目录下的 `.py` 工具函数（`mcp_tools.py`、`my_tools.py` 等），配合类级 `_cache[(directory, merchant_type)]` 避免重复导入；
- **子场景 `SKILL.md` 动态加载**：优先加载 `<directory>/<merchant_type>/<intent>/SKILL.md` 子目录指令集（如电商新车、电商二手车、之家新车、之家二手车、用车洗车/充电各自拥有独立的推荐/查价/订单/兜底子技能），不存在时才回退根目录 `SKILL.md`；
- **全局兜底策略（`_fallback_skill_loader`）**：额外挂载 `skills/fallback-policy/SKILL.md`（仅指令无工具），统一规范未匹配或无结果场景下的话术底线。

### 3. Agent 侧轻量化会话锚定与搜索结果缓存
在不改动 Java 网关传输契约的前提下，Python 侧利用 Redis 为多轮追问补充了两大状态加速缓存：
- **Agent 侧自主会话门店锚定**（[use_car_session_anchor.py](file:///d:/myProject/Merchant-agent-service/app/services/use_car_session_anchor.py)）：当入参携带 `stationId` 时写入 Redis（Key: `usecar:station_anchor:{ENV}:{session_id}`，TTL 24 小时，fail-open）；后续同会话追问若未再传 `stationId`，由 Agent 自动读回并透传给 MCP；读取时强制校验 `cached_merchant == current_merchant`，不一致则丢弃以防止跨店串单，且锚定信息绝不写入可见 SSE 正文。
- **Session 级车源搜索缓存**（[mcp_tools.py#L804-L875](file:///d:/myProject/Merchant-agent-service/app/skills/merchant/mcp_tools.py#L804-L875)）：`_cache_car_sources` 在 `search_new_cars` / `query_store_new_cars` 返回后，通过 Redis `HSET` 逐条原子写入精简车源摘要（Key: `carsrc:{ENV}:{session_id}`，Field 为 `specId` 或 `spuId`，包含 `businessType` 等，TTL 30 分钟），供下一轮 `RequestContext` 预加载直接注入 System Prompt，减少重复搜车。
