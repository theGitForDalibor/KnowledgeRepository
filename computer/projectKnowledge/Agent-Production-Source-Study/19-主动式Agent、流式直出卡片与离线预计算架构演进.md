# 19 - 主动式 Agent、流式直出卡片与离线预计算架构演进

> **源码审计区间**：`2026-10-28` ~ `2026-12-10`（涵盖 `personal_butler`、`proactive-service`、`usecar-task`、`sell-car-trend` 等核心演进分支）  
> **核心定位**：记录双工程如何从单一的「**被动式 IM 问答客服（Reactive Chat Agent）**」，演进为兼顾主动触达、低延迟直出、重耗时离线预计算与高并发嵌入微能力的「**四态协同生产级智能体平台**」。

---

## 一、架构范式跃迁总览：四态协同智能体

早期版本的所有能力均围绕用户主动发消息的单一 IM 链路展开。随着业务复杂度上升，团队面临四类截然不同的延迟与触发诉求，架构由此分化为**四种协同运行形态**：

| 运行形态 | 触发方式 | 是否依赖在线 LLM ReAct | 延迟目标 / 特征 | 核心代表模块 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 被动式对话 Agent**（既有主链路） | 用户发 IM 消息 | 是（多轮工具 + 伪思考流） | TTFT ≤ 800ms / TTFA ≤ 2.5s | `_do_chat_unified`、5 套场景 Agent |
| **2. 事件驱动主动式 Agent**（新增） | Kafka 领域事件推送 | 是（非流式单轮/多轮推理） | 分钟/秒级异步触达 | `price_drop_consumer.py`、`personal_butler.py` |
| **3. 网关确定性流式直出**（新增） | 端上表单提交 / 按钮点击 | **否（绕过 LLM）** | 1~3s 首屏出卡 + 同源分析文 | `CardStreamController`、`UsedCarValuationResultCardServiceImpl` |
| **4. 离线预计算 & 嵌入式微能力**（新增） | 定时批处理 / 页面高并发直调 | 离线多轮 Search+LLM / 在线单次短推理 | 离线天级 / 在线 **1.5s 硬超时** | `city_job_runner.py`、`recommend_reason.py`、`ds_extract_service.py` |

```mermaid
flowchart TD
    subgraph S1 ["1. 事件驱动主动式 Agent (Proactive)"]
        Kafka["Kafka 盯价事件 Topic<br/>(car_spec_price_drop_notice_*)"] --> Consumer["price_drop_consumer.py<br/>(守护消费线程)"]
        DebugAPI["HTTP 调试端点<br/>(/api/debug/*)"] --> Adapter
        Consumer --> Adapter["RequestContext.from_price_drop_message<br/>(Event-to-Query 适配器)"]
        Adapter --> Unified["_do_chat_unified(is_streaming=False)<br/>100% 复用在线引擎与 Trace"]
        Unified --> Butler["personal_butler.py<br/>(独立 Prompt + Skill)"]
        Butler --> Report["report_spec_price_change()<br/>异步旁路上报 /api/spec/pricechange"]
    end

    subgraph S2 ["2. 网关确定性流式直出卡片 (Direct Card SSE)"]
        Client["端上表单 / 按钮请求"] --> StreamCtrl["CardStreamController<br/>(/api/cards/stream)"]
        StreamCtrl --> StreamSvc["CardStreamServiceImpl<br/>(isCardBeforeText 双向帧序)"]
        StreamSvc --> Fanout["UsedCarValuationResultCardServiceImpl<br/>(6 路 CompletableFuture 扇出 + 壳卡保底)"]
        Fanout --> SameSource["ValuationAnalysisMarkdownBuilder<br/>(同源 cardData 生成分析 Markdown)"]
    end

    subgraph S3 ["3. 跨语言离线情报预计算 (Offline Batch)"]
        PyPods["Python 多 Pod (run_job.py)"] --> RedisLock["Redis 分布式锁分片<br/>(job:lock:name:date:city_id)"]
        RedisLock --> SearchLLM["5 组联网搜索 + LLM 提取<br/>+ 实体对齐 + 销量榜补全"]
        SearchLLM --> RedisJob[("Redis 逻辑库<br/>job:daily_city_job")]
        RedisJob --> JavaReader["DailyCityJobRedisReader<br/>(独立 LettuceConnectionFactory 跨库只读)"]
    end

    subgraph S4 ["4. 嵌入式微能力 & O2O 任务闭环"]
        Recommend["recommend_reason.py<br/>(特征级 MD5 缓存 + 1.5s 硬超时降级)"]
        Extract["ds_extract_service.py / ocr_service.py<br/>(thinking=disabled + reasoning_content 兜底)"]
        Planning["vehicle_planning_service.py<br/>(LLM 规划 + 年检法规代码覆写)"]
        OrderMQ["CarUsageOrderServiceImpl<br/>(MQ 订单落库 -> 回传任务 COMPLETED)"]
        Planning -.->|"创建引导任务 useCarTaskId"| OrderMQ
    end
```

---

## 二、事件驱动的主动式智能体（Kafka 盯价消费 → PersonalButler → 异步上报）

### 1. 源码定位
- Kafka 消费与启停编排：[price_drop_consumer.py](file:///D:/myProject/Merchant-agent-service/app/services/price_drop_consumer.py)
- 统一上下文适配器：[context.py#L744-L813](file:///D:/myProject/Merchant-agent-service/app/context.py#L744-L813)（`RequestContext.from_price_drop_message`）
- 独立管家 Agent 定义：[personal_butler.py](file:///D:/myProject/Merchant-agent-service/app/agents/personal_butler.py)
- 专属 MCP 工具与旁路上报：[mcp_tools.py#L112-L269](file:///D:/myProject/Merchant-agent-service/app/skills/personal_butler/mcp_tools.py#L112-L269)（`report_spec_price_change`、`query_store_product_prices_by_spec`）

### 2. 四项关键工程机制

#### (1) 异构事件转统一上下文适配器（Event-to-Query Adapter）
系统没有为后台 Kafka 事件另写一套脆弱的 Agent 执行循环，而是将事件 payload 标准化为在线对话引擎原生识别的 `RequestContext`：

```python
ctx = cls(
    msg_id=msg_id,
    msg_type="price_drop_notice",
    msg_content=query,                                  # 由 build_price_drop_query(price_drop) 合成自然语言指令
    source="kafka_price_drop",
    session_id=f"price_drop:{msg_id}",
    spec_id=spec_id,
    city_id=city_id,
    price_drop=price_drop,                              # 完整结构化明细写入上下文供 Prompt 与工具共享
    force_agent_module="app.agents.personal_butler",    # 强制路由到个人管家 Agent，隔离买卖/用车会话
    enable_memory=False,
    history_msgs=[],
    allow_markdown=True,
    allow_card_recommend=False,
)
ctx.trace.entry_url = "kafka://price_drop"
```

随后 `handle_price_drop_message()` 直接调用 `asyncio.run(_do_chat_unified(ctx, is_streaming=False))`，**100% 复用了在线引擎的中间件、工具调用追踪与 `ctx.trace.flush()` 落库闭环**。

#### (2) Kafka 消费与本地 HTTP 调试端点同源复用
[price_drop_consumer.py#L29-L76](file:///D:/myProject/Merchant-agent-service/app/services/price_drop_consumer.py#L29-L76) 将单条消息处理函数 `handle_price_drop_message(payload)` 抽离为无 Kafka 依赖的纯函数，同时被两处复用：
- 线上：`create_app()` 拉起的 `price-drop-kafka-consumer` 守护线程（轮询 `car_spec_price_drop_notice_*`）；
- 本地/联调：HTTP 调试接口（`app/routes/debug.py`）直接传入 JSON payload 触发同一执行路径，彻底解决本地开发环境无法直连内网 Kafka 集群的复现难题。

#### (3) 消费线程抗抖动容错
在 `_consume_loop()` 中，对 `consumer.poll(timeout_ms=1000, max_records=20)` 单独包一层 `try/except`，即便遭遇如缺少 `lz4` 解压库等异常，也仅记录日志并等待 2 秒重试，避免单次反序列化或网络抖动导致整条守护消费线程静默退出。

#### (4) 独立领域隔离与工具内异步旁路上报
- `personal_butler.py` 拥有独立的 `SkillToolLoader`（扫描 `skills/personal_butler/`）与专属 System Prompt（注入 `ctx.price_drop`），避免污染默认买车/用车路由；
- 当模型调用 `query_store_product_prices_by_spec` 拉取全城门店在售价格（强制 `limit = max(15, limit)` 保障比价样本量）且 `returncode == 0` 时，函数内部自动调用 `report_spec_price_change(spec_id, city_id, data)`：
  - 提取最低价门店、涨跌类型（`DOWN / UP / UNCHANGED`）、变动金额与前 3 家代表门店；
  - 启动独立守护线程 `POST /api/spec/pricechange`（携带 `X-Api-Key`，超时 5s），**上报失败仅记 error 日志，绝不阻断工具返回与后续模型推理**。

---

## 三、网关直出 SSE 流式卡片引擎、双向帧序控制与两大 Spring 生产避坑

### 1. 源码定位
- 流式入口：[CardStreamController.java](file:///D:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/controller/tool/CardStreamController.java)（`POST /api/cards/stream`）
- 策略扩展接口：[IStreamCardService.java](file:///D:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/service/IStreamCardService.java)
- 核心流式编排：[CardStreamServiceImpl.java](file:///D:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/service/impl/CardStreamServiceImpl.java)
- 六路扇出结果卡实现：[UsedCarValuationResultCardServiceImpl.java](file:///D:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/service/impl/UsedCarValuationResultCardServiceImpl.java)
- 过滤器豁免：[DialogueRoundToolTraceFilter.java#L37-L45](file:///D:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/trace/DialogueRoundToolTraceFilter.java#L37-L45)

### 2. 双向帧序控制与卡文同源防幻觉

对于表单提交后的结果卡等**强确定性场景**，如果仍绕经 Python 大模型生成，既浪费 3~5s 延迟，又容易出现“卡片写 15.8 万、AI 文字却写成 16.2 万”的数据冲突。网关为此提供了**直接复用 `getCard` 策略工厂的 SSE 直出通道**（响应头强制 `Cache-Control: no-cache` + `X-Accel-Buffering: no` 禁用 Nginx 缓冲），并兼容上游对话包络（`cardInfo[0].payload`）与扁平请求格式。

```mermaid
sequenceDiagram
    autonumber
    participant Client as 客户端 / 上游编排
    participant Filter as DialogueRoundToolTraceFilter
    participant Ctrl as CardStreamController
    participant Svc as CardStreamServiceImpl
    participant Strategy as IStreamCardService 实现

    Client->>Filter: POST /api/cards/stream
    Note over Filter: shouldNotFilter() 命中流式路径<br/>跳过 ContentCachingResponseWrapper 包装
    Filter->>Ctrl: 放行原始 HttpServletResponse
    Ctrl-->>Client: 返回 200 text/event-stream (X-Accel-Buffering: no)
    Ctrl->>Svc: 异步线程执行 writeStream(request, outputStream)
    Note over Svc: beginRequestCache() 开启线程级缓存
    Svc->>Strategy: queryCard() (如六路并发扇出取数)
    Strategy-->>Svc: 返回 cardResult (cardData)
    Note over Svc: finally: clearRequestCache() 防止脏数据串号
    alt isCardBeforeText() == false (默认：引导/表单卡)
        Svc-->>Client: data: stage="response" (引导文案帧)
        Svc-->>Client: data: stage="card" (卡片 JSON 帧)
    else isCardBeforeText() == true (结果卡：先卡后文)
        Svc->>Strategy: getStreamText(cardData) 同源生成分析 Markdown
        Svc-->>Client: data: stage="card" (卡片帧优先抢占首屏)
        Svc-->>Client: data: stage="response" (同源分析文字帧)
    end
    Svc-->>Client: data: [DONE]
```

### 3. 六路并发扇出编排与“壳卡（Skeleton Card）”保底

在 [UsedCarValuationResultCardServiceImpl.java#L116-L320](file:///D:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/service/impl/UsedCarValuationResultCardServiceImpl.java#L116-L320) 中，一次估值结果卡需聚合 7 个下游数据源：
1. **前置身份反查 + 壳卡降级**：先按 `specId` 反查车辆身份（`carSpecItemsClient`），获取 `seriesId`；若失败或为空，不抛错白屏，而是直接走**“壳卡路径”**（展示基础兜底字段）。
2. **独立隔离线程池 + 六路并行扇出**：注入专属 `@Qualifier("valuationResultExecutor") Executor`，通过 `CompletableFuture.supplyAsync` 并行拉取：**车系 Logo、估值详情、车系名次、车系车龄占比、车系热度、车300季度估值**。
3. **三层弹性容错**：
   - 单次型下游封装 `withRetryOnce`（失败自动重试 1 次，仍失败返回 `null`）；
   - 捕获 `RejectedExecutionException` 与异步异常，单源局部置空，绝不拖垮整张卡片；
   - `CompletableFuture.allOf(futures).get(3000ms)` 总超时后，调用 `future.cancel(false)` 并通过 `future.getNow(null)` 收割已完成数据源结果，保证**3 秒内稳定出卡**。
4. **卡文同源渲染**：覆写 `isCardBeforeText() -> true` 与 `getStreamText(Object cardData)`，直接将 `cardData` 传入 `ValuationAnalysisMarkdownBuilder.build(cardDataMap)` 生成分析 Markdown，杜绝数字打架。

### 4. 两大致命 Spring Web 流式生产踩坑

> [!CAUTION]
> **避坑 1：`ContentCachingResponseWrapper` 吞噬异步 SSE 流**  
> 在 Servlet Filter 中常用的 `ContentCachingResponseWrapper` 会拦截响应输出流并将字节缓存在内存。对于 `StreamingResponseBody` 这类**在异步线程逐帧写出、无同步返回后统一调用 `copyBodyToResponse()`** 的接口，所有 SSE 帧会被彻底吞噬，客户端永远收不到任何字节。因此必须在 `DialogueRoundToolTraceFilter.shouldNotFilter()` 中显式豁免 `/api/cards/stream`。

> [!WARNING]
> **避坑 2：异步写流线程丢失并泄漏 `ThreadLocal` 缓存**  
> `StreamingResponseBody` 的回调运行在 Spring MVC 异步任务线程而非原始 HTTP 入口线程。若仅在入口拦截器初始化 `ThreadLocal` 请求级缓存，异步线程内会完全失效，甚至在线程池复用时污染下一个请求。必须在 [CardStreamServiceImpl.java#L78-L89](file:///D:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/service/impl/CardStreamServiceImpl.java#L78-L89) 的异步写流代码内显式包裹 `agentMerchantService.beginRequestCache()` 与 `finally { agentMerchantService.clearRequestCache(); }`。

---

## 四、跨语言离线情报预计算管线（多 Pod 锁竞争分片 → Redis → Java 独立连接池跨库只读）

### 1. 源码定位
- 分布式城市任务调度器：[city_job_runner.py](file:///D:/myProject/Merchant-agent-service/app/jobs/city_job_runner.py)
- Redis 分布式锁（Lua 安全释放）：[distributed_lock.py](file:///D:/myProject/Merchant-agent-service/app/jobs/distributed_lock.py)
- 城市热销二手车情报任务：[daily_city_job.py](file:///D:/myProject/Merchant-agent-service/app/jobs/daily_city_job.py)
- 独立启动入口：[run_job.py](file:///D:/myProject/Merchant-agent-service/run_job.py)（全国任务挂在 `run.py` 守护线程）
- Java 跨库只读消费端：[DailyCityJobRedisReader.java](file:///D:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/redis/DailyCityJobRedisReader.java)

### 2. 核心设计亮点

#### (1) 为什么下沉为离线预计算？
单个城市的热销二手车情报需要执行：**5 组关键词联网交叉搜索**（`multi_search`）→ **LLM 结构化归纳收车周转/价差/风险与来源链接** → **逐车系调用实体识别对齐 `seriesId`**。单城耗时数十秒且依赖公网检索波动，完全不适合在线实时会话，因此下沉为每日凌晨 01:00 的异步预计算任务，结果以 `job:daily_city_job` 前缀写入 Redis（TTL 7 天）。

#### (2) 无中心多 Pod 锁竞争自动分片（Lock-based Sharding）
系统未引入 XXL-Job 或 Celery 等重型调度中心，而是让所有 K8s Pod 运行相同的 `run_job.py` 脚本，靠 Redis 实现轻量级去中心化分片：
- **锁 Key 设计**：`job:lock:{job_name}:{yyyyMMdd}:{city_id}`（按天与城市隔离锁空间）；
- **互斥与防误删**：`SET key "{pod_id}:{token}" NX EX 7200` 抢占；释放时通过 Lua 脚本校验 token 一致性后才 `DEL`；
- **三大生产韧性设计**：
  1. **Pod 重启补偿（`run_on_startup=True`）**：启动后立即扫描当日批次，已处理的城市锁存在则自动跳过；
  2. **城市间节流冷却（`city_interval=60s`）**：相邻城市执行间隔 60 秒，保护上游搜索 API 与 LLM 并发额度；
  3. **稀疏数据补全（`_supplement_with_sales_rank`）**：当联网搜索提取不足 20 条时，自动融合销量榜缓存补齐，确保下游卡片始终饱满。

#### (3) Java 跨 Redis 逻辑库零污染只读隔离
当离线任务所在的 Redis `database` 与 Java 网关主业务库不一致时，[DailyCityJobRedisReader.java#L33-L66](file:///D:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/redis/DailyCityJobRedisReader.java#L33-L66) 严禁在全局共享的 `StringRedisTemplate` 连接上切换 DB，而是克隆 `RedisStandaloneConfiguration` 构造专属的 `LettuceConnectionFactory`（仅支持 standalone 模式，Cluster/Sentinel 启动时 Fail-Fast 报错），并通过 `InitializingBean / DisposableBean` 优雅托管连接生命周期。

---

## 五、嵌入式 AI 微能力矩阵与神经符号混合 O2O 规划闭环

### 1. 特征级语义缓存与 1.5s 硬超时双轨降级 (`recommend_reason.py`)
- **源码定位**：[recommend_reason.py](file:///D:/myProject/Merchant-agent-service/app/services/recommend_reason.py)
- **核心设计**：
  1. **按离散特征组合而非按 `userId` 缓存**：先从用户画像提取偏好标签字典 `tags`（价格区间、细分级别、能源类型、Top 车系及衍生标签 `preferHighSale`），再按 `md5(json.dumps({"tags": tags, "spec": spec_info}, sort_keys=True))` 缓存 **7 天**。只要两位用户命中相同画像特征组合且浏览同一车型，即可跨用户共享同一条 LLM 推荐语，缓存命中率大幅高于按用户维度缓存；
  2. **P0 标签冷热双轨 Prompt**：拥有 `price / subLevel / subEnergy / seriesPref` 任一 P0 标签走个性化切入模板，否则自动切换冷启动模板并借力销量榜 Top20 背书；
  3. **1.5s 硬超时瞬时降级与卖点高亮解析**：强制 `_LLM_TIMEOUT = 1.5`，超时或返回空立即回退确定性规则模板（`build_rule_fallback`）；正常输出用正则 `\*\*(.+?)\*\*` 提取高亮标签，返回 `{"desc": 去星号正文, "light": [亮点...]}` 供前端气泡直接渲染。

### 2. 无副作用 Schema 抽槽与国产推理模型 `reasoning_content` 防御
- **源码定位**：[ds_extract_service.py#L139-L178](file:///D:/myProject/Merchant-agent-service/app/services/ds_extract_service.py#L139-L178)、[ocr_service.py](file:///D:/myProject/Merchant-agent-service/app/services/ocr_service.py)
- **核心设计**：
  1. **只读抽槽 + 置信度契约**：根据 `scene` 动态加载字段 Schema，严守“**只抽取返回、绝不直接写库**”的安全边界；每个字段返回 `confidence`（`已识别` / `待确认`），交由前端或调用方确认后再入库；
  2. **压榨延迟 + `reasoning_content` 空正文兼容兜底**：请求显式携带 `"thinking": {"type": "disabled"}` 关闭推理思考链；但针对 `deepseek-v4` 偶发仍将最终 JSON 塞进 `reasoning_content` 导致 `content` 为空的线上怪癖，做了双字段自动回退读取：
     ```python
     content = (result.get("choices", [{}])[0].get("message", {}) or {}).get("content", "") or ""
     # deepseek-v4 偶发把正文放在 reasoning_content
     if not content.strip():
         content = (result.get("choices", [{}])[0].get("message", {}) or {}).get("reasoning_content", "") or ""
     ```
  3. **多模态票据/报告结构化 OCR**：`ocr_service.py` 复用同一套视觉模型契约支持 `bill`（保养/维修/加油票据）与 `inspection`（年检报告）两类场景 Prompt 与绝对值/日期标准化。

### 3. 神经符号混合规划与跨系统 O2O 任务交易闭环
- **源码定位**：
  - Python 规划编排：[vehicle_planning_service.py#L150-L260](file:///D:/myProject/Merchant-agent-service/app/services/vehicle_planning_service.py#L150-L260)
  - Java 订单 MQ 回传：[CarUsageOrderServiceImpl.java](file:///D:/myProject/merchant-gateway/src/main/java/com/autohome/skillengine/service/impl/CarUsageOrderServiceImpl.java)（提交 `8567afc0`）
- **核心设计**：
  1. **LLM 弹性规划 + 法定硬规则确定性覆写（Neuro-Symbolic）**：在 `generate_vehicle_planning()` 中，保养与保险续保结合 Web Search 与 LLM 生成弹性建议；但对于涉及严格国家法规周期、大模型极易算错日期的**年检规划**，Step 4b 会**硬性剔除 LLM 产出的年检项，统一改由纯确定性代码 `_calculate_inspection_plan(reg_date)` 计算覆写**。
  2. **重副任务 Fire-and-Forget 异步剥离**：将非首屏阻塞的“养车成本测算”（`trigger_maintenance_cost_update`）与“最佳卖车出手时机建议”（`trigger_sell_timing_advice`）剥离为后台异步任务，显著缩短规划主接口响应耗时。
  3. **AI 任务 → 交易订单逆向归因闭环**：规划提交任务中心生成 `jobId / useCarTaskId`；当用户在端上完成洗车/充电/保养下单后，Java 网关 `CarUsageOrderServiceImpl` 消费订单 MQ，在本地入库事务提交成功后调用 `CarServiceTaskClient.changeStatus()` 将任务状态更新为 `COMPLETED` 并绑定 `orderId`。且在**重复消费但订单状态未变化分支**内仍幂等补调一次任务回传，防止“订单落库成功但外部 RPC 瞬断”造成任务永久悬空。
