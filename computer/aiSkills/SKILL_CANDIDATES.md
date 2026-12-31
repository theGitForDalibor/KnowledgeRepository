# 候选 AI Engineering Skills 评估与筛选清单 (Skill Candidates)

> **归档位置**：`D:\myKnowledge\aiSkill\SKILL_CANDIDATES.md`  
> **制定日期**：2026-11-03  
> **评估标准**：跨项目复用性、Coding Agent 开发指导性、技术先进性与经验依据真实性

---

## 一、筛选与评估原则

本项目从 `Agent-Production-Source-Study` 的 29 篇生产研究资产中提炼经验。为确保知识库具有长期的工程指导价值，筛选遵循以下三条准则：

1. **升维抽象，拒绝生搬硬套**：原项目中的部分实现是基于特定历史包袱的妥协（如 `Thread.sleep`、单文件 800 行闭包）。提炼必须区分「本质问题」、「现代最佳实现」与「遗留受限妥协」，绝不能把技术债务当作最佳实践推广。
2. **剔除垂直业务，保留工程底座**：坚决剔除汽车领域的特定 SPU/SKU/SpecId 映射、懂车帝/汽车之家等特定垂媒转接规则，只沉淀具有跨行业通用性的 Agent 架构底座。
3. **可落地可验证**：每个入选的 Skill 必须包含完整的架构模式、开箱即用的代码模板、反模式警告与 Coding Agent 执行审查 Checklist。

---

## 二、候选分类评级矩阵

### P0 级（第一批核心生成：工业级 Agent 核心骨架，必须掌握与迁移）

| 候选 Skill 标识 | 核心定位与解决的问题 | 原始知识来源 | 升级改造点（较原项目的升维） |
|---|---|---|---|
| **`stream-rich-media-engine`** | **流式富媒体组件与有限状态机解析引擎**<br/>解决大模型直接生成超长嵌套 JSON 失败率高、流式 Token 跨 Chunk 截断及静态数据与动态营销文案融合问题。 | `05`, `07`, `11`, `12`, `app-02` | 将原项目的 Ad-hoc 简单正则滑动窗口升级为**工业级流式有限状态机（FSM/Lexer）**；对比「占位符模式」与「Tool 直接驱动 Generative UI 模式」的选择边界。 |
| **`agent-self-correction`** | **质量缺陷驱动的单轮无工具极速纠错机制**<br/>解决大模型生成乱码、缺少占位符或触发敏感词时，传统全量重新 ReAct 耗时过长（3~5秒）及产生外部接口副作用的痛点。 | `05`, `11`, `12` | 将原项目深嵌在 800 行大闭包的硬编码逻辑，升维为**状态图（Graph）架构中的条件自省节点（Self-Reflection Node）**；工具状态冻结，`tools=None` 单轮 500ms 快速救回。 |
| **`pseudo-thinking-stream`** | **业务级思考进度状态机与乱序防御流式协议**<br/>解决大模型原生思维链不宜对终端暴露、长耗时容易网络空闲超时中断，以及分布式消息乱序导致端上 UI 气泡倒挂的严重缺陷。 | `02`, `08`, `11`, `12`, `app-02`, `app-04` | 提炼 4 步业务思考状态机与 10s 心跳轮换规范；明确将原项目的 `Thread.sleep(300ms)` 标记为**遗留妥协与反模式**，给出**原子复合消息协议与父子消息树**的现代正向解法。 |
| **`enterprise-mcp-integration`** | **企业微服务 MCP 桥接与零信任工具安全体系**<br/>解决现有企业微服务（Java/Spring Boot）如何以最低成本接入 MCP 生态，以及 Python Agent 客户端鉴权隔离与 Schema 安全治理。 | `03`, `06`, `11`, `12`, `13`, `app-01`, `app-04` | 沉淀 `@McpTool` 注解驱动的 JSON-RPC 2.0 服务端模板；规范客户端零信任鉴权 Header 隔离注入与 Schema 敏感字段剥离；深入剖析**双向互调循环死锁风险**，给出线程池隔离与响应式演进方案。 |
| **`conversation-state-guard`** | **多轮会话状态机、实体粘性锚定与规则路由守卫**<br/>解决复杂对话中用户意图漂移、实体上下文丢失（脱锚）、高频固定问答无谓消耗大模型 Token 与延迟的顽疾。 | `02`, `15`, `app-01` | 将原项目 1500 行臃肿的 `IntentRouteGuard` 过程式代码，重构为**分层槽位状态机（Slot FSM）+ 责任链过滤守卫**；总结实体粘性上下文固化算法（Sticky Anchor）与人工接管熔断规范。 |
| **`agent-lifecycle-observability`** | **AI Agent 全生命周期轻量化可观测与白盒调试套件**<br/>解决传统 APM 只见 RPC 不见模型思考、中间件修正参数后模型幻觉参数误导排查、高频打库压垮 DB 及缺乏内嵌调试工作台。 | `16`, `02`, `03`, `11`, `12` | 升维提炼 5 阶段业务时间轴建模（input -> workflow -> preload -> thinking -> output）；沉淀 `update_last_tool_arguments` 参数真实性对齐；将原工程零散的单线程 `Thread` 升级为全局有界线程池异步落库，补强 Token 成本度量与 TTFT 流式指标基准。 |
| **`speculative-preloading-workflow`** | **推测性预加载与快路径直答工作流**<br/>解决传统多轮 ReAct 3~4 轮工具往返导致 15~18s 极高延迟、硬编码直出丧失泛化能力及盲目换小模型导致快模型悖论。 | `17`, `04`, `11`, `12`, `docs` | 提炼预加载推测拉取与双轨执行模式（数据足够单轮 2s 直出，不足回退 ReAct）；沉淀快模型悖论选型铁律；融入 Redis Lua 出卡频控治理。 |
| **`agent-eval-benchmark`** | **工业级 Agent 自动化评测与流式性能基准评估套件**<br/>解决传统手工肉眼测试发布退化、流式粗粒度耗时失真、压测污染生产会话数据及缺乏客观指标基准的问题。 | `18`, `16`, `app/test/eval` | 提炼基于 Excel 黄金数据集驱动的多轮会话仿真；捕获 TTFT/TTFA/TTLT 三维流式时间戳；实现 TP90/95/99 精确线性插值算法；升级为 `httpx` 纯异步高并发压测并集成专用审计会话自动注销隔离机制。 |

---

### P1 级（第二批扩展生成：提升系统鲁棒性与可观测性）

| 候选 Skill 标识 | 核心定位与解决的问题 | 原始知识来源 | 暂缓生成理由 |
|---|---|---|---|
| **`cross-service-observability`** | **已升维并入 `agent-lifecycle-observability` 核心 Skill** | `02`, `03`, `09`, `11`, `16` | 原计划的基础链路追踪已与五阶段生命周期、参数防幻觉对齐及内嵌白盒调试套件深度融合，提升为核心 P0 级通用 Skill。 |
| **`client-disconnect-resilience`** | **长连接流式中断防护与会话数据纯洁性保障**<br/>解决前端中途断开（`GeneratorExit`）导致残缺回复污染多轮历史及未消费资源泄漏。 | `04`, `11`, `app-04` | 属于流式引擎的高级异常分支，核心防御逻辑已整合至 `stream-rich-media-engine` 与 `pseudo-thinking-stream` 中统一约束。 |
| **`bidirectional-deadlock-prevention`** | **异构双向微服务通信的线程池隔离与响应式改造**<br/>解决服务间既是 Client 又是 Server 时的容器 Worker 线程耗尽死锁。 | `13`, `app-04` | 属于高级基础设施高可用范畴，其关键原则已作为反模式规避指南合入 `enterprise-mcp-integration`。 |
| **`multi-tenant-skill-routing`** | **多业务线 Agent 分发、分层渐进 Skill 装配与调用漏斗治理**<br/>解决单套 Agent 跨多租户/多端渠道硬编码分流混乱、工具指令体积爆炸及缺少技能命中归因的难题。 | `04`, `05`, `assistant.py`, `skill_loader.py`, `skill_invocation_report.py` | 当前已有业务路由与分层 `SKILL.md` 框架落地，待出现更多独立新项目多业务线复用诉求时升维独立成 Skill。 |

---

### P2 级（坚决剔除项：不予提炼为通用 Skill）

1. **垂直汽车领域数据模型**：如 SPU、SKU、SpecId、车系倒排索引、二手车检测报告字段等。属于公司特定业务资产，不具备跨行业迁移价值。
2. **私有企业 IM 协议字段打解包**：如特定的 URL-encoded 表单回调解析与渠道签名。各平台（钉钉、企业微信、飞书、自研 IM）各不相同，由具体适配层负责，不作为通用 Agent 经验。
3. **特定垂媒第三方分流策略**：如针对懂车帝、汽车之家线索分流的特定 if-else 判定。

---

## 三、生成执行计划

* **阶段执行**：立即启动 Phase 3，对 **5 项 P0 候选** 进行逐个高质量独立编写，保证每个 `SKILL.md` 包含标准 8 大模块，提供可直接运行的代码脚手架与可执行审查 Checklist。
* **索引构建**：完成 P0 Skill 生成后，构建全局 `INDEX.md` 与 `README.md`。


---

# Batch 2 候选评估：`Cross-Border-Order-Architecture` (`domain: distributed-backend`)

> **制定日期**：2026-11-19  
> **数据来源**：`projectKnowledge/Cross-Border-Order-Architecture`  
> **证据等级约束**：Batch 2 源于大型跨境电商架构与流程图谱，非源代码仓库，因此筛选标准更加强调**控制流本质通用性**与**对原图缺失边界（锁续期、原子提交、版本号防乱序、DLQ封顶）的工程补全**。

## 一、 Batch 2 候选分类评级矩阵

| 优先级 | 候选 Skill 标识 | 所属技术域 | 核心定位与解决的问题 | 互斥隔离与升维改造点 |
| :---: | :--- | :--- | :--- | :--- |
| **P0** | **`persistent-fsm-pipeline-engine`** | `distributed-backend` | **持久化状态机与管道编排引擎**<br/>解决单体 `@Transactional` 大事务串联外部 RPC 引发雪崩、内存编排宕机丢单、并发重入脏写及步进悬挂难题。 | 1. 与 `conversation-state-guard`（`ai-agent` 域会话填槽）严格互斥隔离；<br/>2. 补强分布式锁 **Owner Token** 防误删、本地单事务原子提交「DONE + nextStep + 快照」、下游 `bizId:stepCode` 幂等键；<br/>3. 明确将魔数数组下标 `flagMap[38]` 标红为反模式，升级为强类型结构化 `OrderFeatureFlags`。 |
| **P1** | **`cqrs-async-sync-architecture`** | `distributed-backend` | **高并发 CQRS 读写分离与多源异步投影架构**<br/>解决 B 端多维复杂查询拖垮 OLTP 交易库、同步双写耦合、多路 MQ/Binlog 并发更新 ES 乱序覆盖，以及失败毒丸阻塞队列难题。 | 1. 在原图 5 路 MQ + Binlog 同步骨架上，补全 **ES `version_type=external` 单调版本防乱序**；<br/>2. 在独立重试队列骨架上补齐 **指数退避 + 最大重试封顶转 DLQ 告警**；<br/>3. 规范外部履约回调“查主库 ➔ 落出库 ➔ 推中间件 ➔ 同步中台 SDK ➔ 广播领域事件”的幂等闭环。 |
| **P2 (剔除)** | 跨境一拆/二拆规则、台账应付实付对账、国际收单通道适配、固定下标位标 `flagMap[38]` | `N/A` | 强业务私有或历史技术债务。 | 业务规则沉淀于 `projectKnowledge`；`flagMap[38]` 在 `persistent-fsm-pipeline-engine` 中作为典型反模式予以警告。 |

## 二、 Batch 2 归档与索引策略

* 保持 `aiSkills/<skill-name>/SKILL.md` 物理一层扁平目录，**不物理拆分多套独立 Skills 仓库**；
* 升级 `INDEX.md` 为 v2.0.0（两级技术域路由：`ai-agent` vs `distributed-backend`），为全部 10 项技能补充 `domain` 字段，防止 Coding Agent 跨领域误加载。


---

# Batch 3 候选评估：四态协同智能体演进 (`domain: ai-agent`)

> **制定日期**：2026-12-21  
> **数据来源**：`Agent-Production-Source-Study` 第 `19` 章及 `04/07/16/17` 增量章节（方案 A 执行归档）

## 一、Batch 3 候选评级与原位升级矩阵

| 处理方式 | 标识 | 所属技术域 | 核心定位与较原项目的升维改造点 |
| :---: | :--- | :--- | :--- |
| **新建 P0** | **`proactive-event-driven-agent`** | `ai-agent` | **事件驱动主动式 Agent、锁分片离线预计算与 O2O 逆向归因**。升维改造：将原工程每消息直接 `threading.Thread().start()` 旁路上报标红为反模式，升级为全局有界 `ThreadPoolExecutor`；彻底泛化事件模型与规划字段。 |
| **新建 P0** | **`high-sla-embedded-llm-service`** | `ai-agent` | **高并发严苛 SLA 嵌入式 AI 微能力与特征级缓存**。抽象离散特征元组 MD5 跨用户缓存、冷热双轨与 1.5s 硬超时规则瞬时降级（不脏写缓存）、`reasoning_content` 双字段兼容防御及只读置信度抽槽。 |
| **升级 v1.1.0** | **`stream-rich-media-engine`** | `ai-agent` | 增量补强网关直出 SSE 双向帧序、同源 `cardData` 分析 Markdown、多源并发扇出与“壳卡”保底、双层 AOP 埋点兜底及云端热更新容器版本豁免。 |
| **升级 v1.1.0** | **`pseudo-thinking-stream`** | `ai-agent` | 增量补强 Spring `ContentCachingResponseWrapper` 吞流避坑、异步写流 `ThreadLocal` 缓存显式边界与 Python `loop.shutdown_asyncgens()` 流句柄回收。 |
| **升级 v1.1.0** | **`agent-lifecycle-observability`** | `ai-agent` | 增量补强自定义登录态 Cookie 正则脱敏、流式入口免打原始 Body 与追踪 Filter 豁免 SSE 流端点规范。 |
| **P2 (剔除)** | standalone Redis 跨库连接克隆、垂直业务公式/定制同步 | `N/A` | 属特定基础设施微调或行业私有业务逻辑，留存项目知识库，不进入通用 `aiSkills`。 |

## 二、Batch 3 归档策略
- 保持 `<root>/<skill-name>/SKILL.md` 物理一层扁平目录，`INDEX.md` 升级至 **v2.1.0**（总计 **12 项核心技能**：`ai-agent` 10 项 + `distributed-backend` 2 项）。


---

# Batch 4 候选评估：Chrome MV3 扩展与浏览器自动化 (`domain: browser-extension`)

> **制定日期**：2026-12-29  
> **数据来源**：`Automated-Deployment-Extension-Study`（`01` ~ `06`）

## 一、Batch 4 候选评级矩阵

| 处理方式 | 标识 | 所属技术域 | 核心定位与较原项目的升维改造点 |
| :---: | :--- | :--- | :--- |
| **新建 P0** | **`mv3-extension-security-and-lifecycle`** | `browser-extension` | **MV3 扩展安全边界与生命周期治理**。将零依赖 ESM 架构、`TRUSTED_CONTEXTS` 隔离、`trustedUi`/`trustedInjectedPage` 鉴权、`cleanError` 脱敏、`fenceAccountChange` 同步熔断、预加载弹窗与跨平台 Native Messaging（含 macOS JXA `NSPanel`）提炼为通用扩展安全与体验标准。 |
| **新建 P0** | **`idempotent-browser-automation-guard`** | `browser-extension` | **高风险浏览器自动化防重发与门控规范**。提炼写请求 `intent` 隔离、双 Epoch + `beforeFetch`/`canSendNow` 门控、重启 `attention` 降级、并发池+单资源串行锁、表单注入一致性守卫、实例级终态校验与超时兜底预警；明确与 `persistent-fsm-pipeline-engine` 的前后端互斥边界。 |
| **P2 (剔除)** | A-One/BPM/OA 私有域名与接口字段、特定审批节点名 | `N/A` | 属企业内部特定平台耦合逻辑，完整留存 `projectKnowledge/Automated-Deployment-Extension-Study/`，不进入通用 `aiSkills`。 |

## 二、Batch 4 归档策略
- 保持 `<root>/<skill-name>/SKILL.md` 物理一层扁平目录，`INDEX.md` 升级至 **v2.2.0**（总计 **14 项核心技能**：`ai-agent` 10 项 + `distributed-backend` 2 项 + `browser-extension` 2 项）。


---

# Batch 5 候选评估：可信检索取证诊断与批量结构化抽取 (`domain: ai-agent`)

> **制定日期**：2026-12-31  
> **数据来源**：`Agent-Production-Source-Study` 第 `20` 章（方案 A 执行归档）

## 一、Batch 5 候选评级与原位升级矩阵

| 处理方式 | 标识 | 所属技术域 | 核心定位与较原项目的升维改造点 |
| :---: | :--- | :--- | :--- |
| **新建 P0** | **`grounded-fact-verification`** | `ai-agent` | **可信检索取证与 Fail-Closed 诊断分析管线**。抽象三重防幻觉校验（逐字 `quote` + 中文数字模糊区间 + URL 归属）、失败反馈重抽、换词自愈与成功词固化 30d、有界数值预估、数字/标记集合守恒（否定式豁免）及可解释空态结构。警示避免 4,000+ 行单文件耦合。 |
| **升级 v1.1.0** | **`high-sla-embedded-llm-service`** | `ai-agent` | 增量融入脏表格智能表头定位、CSV 双编码回退、有界分批并发抽取（升维补充 `failed_batches` 局部降级回报）、重复字符折叠 DoS 防御、`Decimal` 金额清洗与退款语义防误杀。 |
| **P2 (剔除)** | 22 条垂直账单规则阈值与 HTML 推送样式 | `N/A` | 属垂直汽车养护业务口径，不进入通用 `aiSkills`。 |

## 二、Batch 5 归档策略
- 保持 `<root>/<skill-name>/SKILL.md` 物理一层扁平目录，`INDEX.md` 升级至 **v2.3.0**（总计 **15 项核心技能**：`ai-agent` 11 项 + `distributed-backend` 2 项 + `browser-extension` 2 项）。


---

# Batch 6 候选评估：外围支撑服务通用基础设施 (`domain: distributed-backend`)

> **制定日期**：2026-12-31  
> **数据来源**：`Agent-Production-Source-Study` 第 `21` 章（4 项目横向审计 · 方案 A）

## 一、Batch 6 候选评级与原位升级矩阵

| 处理方式 | 标识 | 所属技术域 | 核心定位与提炼价值 |
| :---: | :--- | :--- | :--- |
| **新建 P0** | **`mybatis-data-interceptors`** | `distributed-backend` | 合并零侵入行级 Before/After Diff 审计快照与纯注解 `@EncryptField` 透明加解密/Hash 列，补齐一级缓存脏读清理、`ObjectProvider` 延迟注入与 `ThreadLocal` 隔离防坑。 |
| **新建 P1** | **`dual-lifetime-token-auth`** | `distributed-backend` | 沉淀双向 Redis Hash 双寿命令牌、SSE 自适应 HTTP 200（`4010~4014`）鉴权 AOP 与单脚本 Lua 固定窗口限流（Fail-Open）。 |
| **升级 v1.1.0** | **`cqrs-async-sync-architecture`** | `distributed-backend` | 补充 ES+向量库双写并行投影、跨页 Embedding 去重缓存、小规模孤儿清理及 MQ `ACK_BUSINESS_SKIP` vs `NACK` 精准确认边界。 |
| **P2 (剔除)** | 业务 BFF Feign 适配、10 渠道路由、Vue 管理页面 CRUD | `N/A` | 属常规垂直业务胶水，不进入项目全景研究与通用 `aiSkills`。 |

## 二、Batch 6 归档策略
- 保持 `<root>/<skill-name>/SKILL.md` 物理一层扁平目录，`INDEX.md` 升级至 **v2.4.0**（总计 **17 项核心技能**：`ai-agent` 11 项 + `distributed-backend` 4 项 + `browser-extension` 2 项）。
