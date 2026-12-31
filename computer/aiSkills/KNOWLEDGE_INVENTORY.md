# 知识库全景盘点报告 (Knowledge Inventory)

> **归档位置**：`D:\myKnowledge\aiSkill\KNOWLEDGE_INVENTORY.md`  
> **盘点来源**：`D:\myKnowledge\Agent-Production-Source-Study`  
> **盘点执行人**：AI Agent 架构师 & 知识工程专家  
> **盘点日期**：2026-11-03

---

## 一、盘点概述与知识库背景

本项目知识库源自对企业生产级异构系统——**`merchant-gateway`（Java 21 / Spring Boot 3 网关及工具中枢）** 与 **`merchant-agent-service`（Python 3.10+ / Flask / AgentScope 2.0 智能推理服务）** 的端到端源码深度解构。

知识库记录了从端上 IM 进线、网关前置意图守卫、异步流式建连、Agent 多轮 ReAct 认知循环、反向 MCP 工具调用、富媒体卡片动态构建，到流式思考状态机与消息最终闭环的完整工业级实践，包含大量经受生产高并发考验的设计模式、经验教训与架构反思。

---

## 二、文档清单与结构全景扫描

知识库根目录下共包含 **32 份 Markdown 资产**，分为三层结构：

### 1. 核心技术专题文档 (20 篇)

| 文件名 | 大小 (Bytes) | 核心主题与研究范围 | 知识密度 |
|---|---|---|---|
| `README.md` | 12,519 | 系统全局背景、双工程定位、全局 Mermaid 拓扑图、核心技术亮点提炼 | 高 (总览) |
| `00-完整项目学习指南.md` | 5,634 | 资产价值、目录索引、推荐“总-分-总-践”学习方法论 | 中 (导览) |
| `01-系统整体架构.md` | 11,957 | Java+Python 异构解耦动因、互为 Client/Server 双向拓扑、四阶段全链路剖析 | 高 (架构) |
| `02-端上IM到Agent完整调用链.md` | 12,655 | IM 入口表单接收、SessionId 规范化改写、前置风控与异步长连接建立 | 高 (主链路) |
| `03-Merchant-Gateway源码分析.md` | 10,172 | Java 网关核心全景、`CallbackOrchestrator` 编排中枢、内嵌 MCP Server 实现 | 高 (源码) |
| `04-Python-Agent-Service源码分析.md` | 8,607 | Python 服务分层、WSGI 多线程与 `asyncio` 队列桥接、客户端中断防护 | 高 (源码) |
| `05-Agent内部执行机制.md` | 10,942 | AgentScope 2.0 集成、ReAct 循环、事件分发、单轮无工具极速纠错机制 | 极高 (核心) |
| `06-MCP与Tools完整机制.md` | 9,142 | Java 内嵌 MCP Server、`@McpTool` 注解扫描、Python 零信任 Schema 清洗与鉴权隔离 | 极高 (核心) |
| `07-卡片获取构建与返回机制.md` | 8,716 | 业务卡片模型、占位符语法、滑动窗口流式截断解析算法、Redis 暂存与组装 | 极高 (核心) |
| `08-Thinking与流式响应机制.md` | 9,237 | 业务思考状态机（4阶段）、10s 心跳轮换器、完成态暂存与 300ms 物理防倒挂延迟 | 极高 (核心) |
| `09-Agent最终结果返回与消息闭环.md` | 7,527 | AI 回复二次风控、MySQL/Redis 双层同步、IM 真实 MsgId 回填与全链路 Trace 闭环 | 高 (工程) |
| `10-关键源码与代码阅读索引.md` | 12,016 | 双工程核心类、核心函数行号档案库（类名、行号范围、前后文关系） | 高 (索引) |
| `11-核心架构设计与工程实践.md` | 4,941 | 异构解耦、伪思维链、流式占位符、MDC 上下文拷贝、单轮重试等关键实践提炼 | 极高 (模式) |
| `12-值得学习与迁移的技术实现.md` | 4,824 | 可迁移技术优先级分类（P0/P1/P2）及 Python/Java 核心组件可复用代码模板 | 极高 (复用) |
| `13-技术债务与架构改进建议.md` | 5,829 | 显式 `new Thread` 隐患、双向循环调用死锁风险、800行上帝闭包、300ms 妥协反思 | 极高 (反模式) |
| `14-个人学习路线与阅读优先级.md` | 4,624 | 知识吸收优先级矩阵、三大自检动手实战任务 | 中 (指导) |
| `15-意图识别与会话状态机机制.md` | 14,756 | 三层意图体系（Layer 1~3）、`ConversationContext` 状态机、车辆身份粘性锚定、守卫决策与人工接管 | 极高 (核心) |
| `16-链路追踪与可视化可观测性设计.md` | 13,850 | 双轨可观测架构、五阶段业务时间轴建模、内嵌轻量调试工作台与流式性能指标 (TTFT/TTFA/TTLT) | 极高 (可观测) |
| `17-高阶工程实践与架构演进沉淀.md` | 14,200 | 推测性预加载快路径、快模型悖论选型、Redis Lua 出卡频控与版本降级协商 | 极高 (模式) |
| `18-自动化基准评测与压测工程实践.md` | 12,900 | 黄金数据集驱动、流式三维延迟精确插值、测试会话自动清理与高并发压测套件 | 极高 (评测) |

### 2. 规范手册与技术附录 (4 篇)

| 文件名 | 大小 (Bytes) | 核心内容与契约范围 |
|---|---|---|
| `appendices/01-api-and-data-schema.md` | 8,763 | 跨工程 API 请求/响应字段对照表、MCP JSON-RPC 契约报文样例 |
| `appendices/02-event-protocol-reference.md` | 5,780 | SSE 流式事件协议完全规范（think/response/card）、状态机流转图 |
| `appendices/03-glossary.md` | 4,438 | 核心术语与领域概念速查表（SPU/SKU、ReAct、MCP、Trace 等） |
| `appendices/04-unresolved-questions.md` | 4,780 | 外部黑盒依赖边界、源码存疑点与下一代响应式重构演进设想 |

### 3. Mermaid 架构与时序图表 (8 篇)

| 文件名 | 大小 (Bytes) | 图表类型与呈现内容 |
|---|---|---|
| `diagrams/01-overall-architecture.md` | 4,772 | 系统端到端整体物理与逻辑架构拓扑图 |
| `diagrams/02-im-message-sequence.md` | 2,180 | IM 消息从端侧接收到网关编排时序图 |
| `diagrams/03-agent-execution-sequence.md` | 2,911 | AgentScope 内部 ReAct 推理与事件监听时序图 |
| `diagrams/04-mcp-tool-sequence.md` | 2,668 | Java 网关 MCP 服务端与 Python 客户端交互时序图 |
| `diagrams/05-card-generation-sequence.md` | 2,674 | 富媒体卡片生成、占位符解析与端上组装时序图 |
| `diagrams/06-thinking-stream-sequence.md` | 3,359 | 业务级 Thinking 流式推送与 10s 心跳时序图 |
| `diagrams/07-final-response-sequence.md` | 2,828 | 最终回答闭环、时序防倒挂与全链路追踪时序图 |
| `diagrams/08-module-dependencies.md` | 2,489 | 双工程核心类与模块依赖拓扑图 |

---

## 三、知识主题聚类与提炼价值分析

通过深入阅读与交叉比对，识别出以下 **7 大核心工程技术主题**：

### 主题 1：异构双服务协作架构与拓扑解耦 (Heterogeneous Service Architecture)
- **知识来源**：`01`, `03`, `04`, `11`, `13`, `appendices/01`
- **实践事实**：Java（稳定业务、风控、高并发、微服务集成）+ Python（敏捷 Agent、Prompt 工程、ReAct 循环）；双向互为 Client/Server（Java 调用 Python SSE，Python 反向通过 MCP 调用 Java）。
- **提炼价值**：**极高**。这是当前大模型赋能既有微服务体系的标准工业演进范式，彻底规避了用 Python 重写业务底座的巨大代价。
- **风险与边界**：存在双向依赖导致的线程池耗尽死锁风险；需严格进行端口与线程资源物理隔离。

### 主题 2：企业级 MCP 工具网关与零信任安全 (Enterprise MCP Integration & Zero Trust)
- **知识来源**：`03`, `06`, `11`, `12`, `appendices/01`
- **实践事实**：Java 端基于 `@McpTool` 注解与 Javadoc 源码读取动态暴露 JSON-RPC 2.0 服务端；Python 端通过 `AuthInjectingMCPClient` 自动注入鉴权 Header，并在提供给大模型的 Schema 中动态剥离敏感字段；支持按业务场景分组隔离工具。
- **提炼价值**：**极高**。可直接沉淀为通用微服务 MCP 化改造模式与 Agent 客户端安全中间件。

### 主题 3：轻量占位符与滑动窗口流式富媒体解析 (Stream Card Parser & Sliding Window)
- **知识来源**：`05`, `07`, `11`, `12`, `appendices/02`
- **实践事实**：大模型生成大段复杂嵌套 JSON 失败率高，系统约定轻量占位符 `[(card_0:营销文案)]`；重度卡片保存在 Redis；流式接收时通过滑动窗口状态机解决 `[(` 跨 Chunk 截断难题，完成静态卡片数据与动态营销语义的融合。
- **提炼价值**：**极高**。解决了所有聊天界面中 AI 流式生成富媒体卡片/图表的工程痛点，成功率接近 100%。

### 主题 4：业务级 Thinking 状态机与物理防倒挂时延 (Pseudo-Thinking & Anti-Inversion)
- **知识来源**：`02`, `08`, `11`, `12`, `appendices/02`, `appendices/04`
- **实践事实**：不暴露底层原生 CoT，转译为 4 步业务进度（理解、工具、梳理、整理）；10s 心跳轮换保活；消费端指纹去重；思考完成态暂存，回答前持久化下发并引入 300ms 显式延迟，防止移动端 UI 气泡倒挂。
- **提炼价值**：**极高**。彻底解决用户等待焦虑、连接超时中断以及分布式乱序造成的 UI 视觉灾难。

### 主题 5：质量缺陷驱动的单轮无工具极速纠错 (Quality Guard & Fast Single-Round Retry)
- **知识来源**：`05`, `11`, `12`
- **实践事实**：当模型出现文本过短、缺少卡片、技术敏感词泄漏时，不重新执行耗时繁重的 ReAct 循环，而是深拷贝保留已执行完毕的工具调用与结果，注入针对性纠错 Prompt，强行设置 `tools=None`，仅重试单轮生成。
- **提炼价值**：**极高**。将纠错延迟从 3~5 秒压降至 500ms~1s，零副作用挽救缺陷会话。

### 主题 6：多轮会话状态机、实体粘性锚定与规则守卫 (Stateful Context & Guard)
- **知识来源**：`02`, `15`
- **实践事实**：三层意图架构（业务域 -> 分类 -> 微意图）；`ConversationContext` 维护当前业务阶段与待补全槽位（`isInProgress`）；首轮识别车型后固化为粘性实体上下文；`IntentRouteGuard` 前置决策：静默、规则直出、意图改写、放行。
- **提炼价值**：**极高**。解决对话“脱锚”、意图漂移、无意义 LLM 调用及多轮填槽业务闭环难题。

### 主题 7：端到端可观测性、中断防护与技术债务演进 (Observability & Anti-Patterns)
- **知识来源**：`03`, `04`, `09`, `10`, `13`, `appendices/04`
- **实践事实**：MDC 跨线程/异步子线程全量拷贝确保 TraceId 不丢失；`GeneratorExit` 捕获拦截脏回复落库；客观反思 `new Thread` 显式创建带来的 OOM 隐患、上帝闭包高圈复杂度、300ms 线程挂起妥协。
- **提炼价值**：**高**。不仅指导正确做法，更明确列出了需要规避的反模式与重构演进方向。

---

## 四、冗余与信息边界识别

### 1. 跨文档冗余识别
- **架构总览与时序图重复**：`01`、`02`、`03`、`04` 及 `diagrams/` 中多次重复展示相同的架构拓扑与四阶段调用链。提炼 Skill 时需收敛为统一模式，不重复画图。
- **核心模式双重总结**：`11`（核心架构设计）与 `12`（可迁移实现）对“滑动窗口卡片”、“单轮极速纠错”、“Java MCP Server”进行了重复提炼。编写 Skill 时应以通用工程实践和代码模板为准，合并同类项。
- **代码片段索引**：`10` 属于行号索引文件，主要是针对原工程特定版本的索引，不应作为独立通用知识，但可作为 Skill 来源依据支撑。

### 2. 外部黑盒与信息边界（缺乏依据，暂不提炼为独立 Skill）
根据 `appendices/04-unresolved-questions.md`，以下知识点属于外部黑盒或缺少代码实证，**坚决不无依据生成 Skill**：
1. **外部 IM 平台私有长连接与离线消息推送内部机制**：代码仅体现 HTTP 回调与 HTTP 下发，底层长连接协议未知。
2. **底层大模型权重与微调部署架构**：通过 OpenAI 兼容接口调用，底层模型具体型号、推理加速卡与量化参数不在业务代码范围内。
3. **极端异常中断下的 Redis 卡片 TTL 兜底**：正常链路有 `clear_card`，但进程被 `kill -9` 时的清理策略未在代码中体现，列为待验证建议。
4. **企业私有汽车业务字典逻辑**：专有车型 SPU/SKU/SpecId 映射逻辑偏业务事实，不具备跨领域复用价值，予以剔除。

---

## 五、Phase 1 盘点结论与后续规划

1. **扫描文档**：29 份 Markdown 文档全部扫描分析完毕，无未覆盖文件。
2. **知识主题**：归纳提炼出 7 大核心工程技术主题。
3. **经验质量**：整体代码事实充分，包含正向模式、落地模板、技术债务与存疑边界，具备极高的 Engineering Skill 提炼价值。
4. **下一步行动**：进入 **Phase 2（价值筛选）**，制定 `SKILL_CANDIDATES.md` 明确候选 Skill 优先级（P0/P1/P2），并由用户确认后开始 Phase 3 代码化生成。


---

# Batch 2 增量盘点：大型分布式微服务跨境电商核心交易架构 (`Cross-Border-Order-Architecture`)

> **盘点来源**：`D:\myProject\myObsRepository\myKnowledge\projectKnowledge\Cross-Border-Order-Architecture`  
> **盘点日期**：2026-11-19  
> **证据等级**：**架构范式级（Architecture Pattern）**（源自 3 组脱敏泛化架构图谱，无源码仓库与库表 DDL，已标注事实边界与信息缺口）  
> **技术域归属**：`distributed-backend`

## 一、Batch 2 知识文档清单扫描

| 文档路径 | 核心研究范围 | 证据基础 |
|---|---|---|
| `Cross-Border-Order-Architecture/README.md` | 三层全景概况、视觉图例语义规范、泛化命名映射表 | 架构图总览 |
| `Cross-Border-Order-Architecture/01-订单中台与全生命周期架构.md` | 订单中台读写拆分、结算前置预发号、管道五路扇出、两阶段拆单、任务服务化及支付/台账双路改单 | 宏观拓扑架构图 |
| `Cross-Border-Order-Architecture/02-B端商家订单CQRS与履约出库架构.md` | B端 ES 读写分离、5路 MQ + CDC Binlog 数据同步、独立重试队列与 4.1~4.8 跨境履约出库闭环 | 商家端架构图 |
| `Cross-Border-Order-Architecture/03-交易引擎底层-接单状态机与管道编排.md` | `order.intake` 落库与缓存、`engine.order` 主循环与 WorkStep 树、`pipe.order` 9大子流程与 Handler 链（含原图笔误修正） | 底层微观流程图 |
| `Cross-Border-Order-Architecture/04-核心架构模式与工程权衡复盘.md` | 五大核心通用模式提炼与三大历史技术债务反思 | 跨图横向分析 |
| `Cross-Border-Order-Architecture/appendices/01-fact-boundaries-and-gaps.md` | 已证实骨架、3处原图复制笔误审校记录、7项缺失边界（锁续期/本地单事务边界/幂等键/分片键/重试DLQ上限/乱序防护） | 审图核对日志 |
| `Cross-Border-Order-Architecture/diagrams/01~04` | 四张脱敏标准化 Mermaid 全景图与状态机循环图源文件 | 架构图可视化 |

## 二、Batch 2 主题聚类与通用蒸馏价值

1. **主题 8：持久化状态机步进与无状态管道解耦 (`persistent-fsm-pipeline-engine`)**：
   - 将巨型同步下单拆解为“预发号防重 ➔ 同库落业务与 Outbox 任务 ➔ 分布式锁 + 定时兜底 + 变更快照 + `nextStep` 迭代步进 ➔ 管道 Handler 链”。具备极强的跨行业通用复用价值（订单、支付、清算、长周期审批流），定为 **P0 候选**。
2. **主题 9：B 端 CQRS 读写分离、多源异步投影与重试治理 (`cqrs-async-sync-architecture`)**：
   - 隔离 OLTP 主库与 Elasticsearch 多维查询宽表，结合领域 MQ + Binlog 双轨汇入、聚合转换回查及独立延迟重试队列。通用性极高，但受限于原图缺少乱序版本控制与 DLQ 上限定义，定为 **P1 候选并补全工业级防御边界**。
3. **不予蒸馏的垂直与债务项**：
   - **跨境业务私有逻辑**：两阶段拆单业务规则、国际电子钱包/BNPL 支付渠道接入、台账应付/实付核销口径，留存项目知识库不进通用 `aiSkills`。
   - **历史位标反模式**：原图使用数字下标数组（如 `[38]`、`[19]`、`[23]`）存储订单特性，列为反模式警示，严禁在通用技能中推广。


---

# Batch 3 增量盘点：`Agent-Production-Source-Study` 四态协同演进（2026-10-28 ~ 2026-12-10 代码更新）

> **盘点来源**：`D:\myProject\myObsRepository\KnowledgeRepository\computer\projectKnowledge\Agent-Production-Source-Study`（新增第 `19` 章，同步增量更新 `04`、`07`、`16`、`17`、`00`、`README`）  
> **盘点日期**：2026-12-21  
> **证据等级**：**源码实证级（Source-Verified）**  
> **技术域归属**：`ai-agent`

## 一、Batch 3 新增知识文档与主题聚类

| 文档路径 | 核心演进内容 | 提炼归宿 |
|---|---|---|
| `19-主动式Agent、流式直出卡片与离线预计算架构演进.md`（§二、§四、§五.3） | Kafka 盯价消费 → `Event-to-Query` 适配器 → 个人管家隔离与旁路上报；无中心多 Pod Redis 锁分片离线搜索+LLM 预计算；神经符号混合规划（法规周期确定性覆写）与 MQ 订单逆向归因 | **新建 P0 Skill**：`proactive-event-driven-agent` |
| `19-主动式Agent、流式直出卡片与离线预计算架构演进.md`（§五.1~2） | 离散特征元组跨用户 MD5 缓存、冷热双轨 Prompt、`1.5s` 硬超时规则降级、关闭 `thinking` 与 `reasoning_content` 空正文兼容防御、只读置信度抽槽与多模态票据 OCR | **新建 P0 Skill**：`high-sla-embedded-llm-service` |
| `19`（§三）+ `07`（§七）+ `17`（§五.4） | 网关直出 SSE 双向帧序（`isCardBeforeText` + 同源分析 Markdown）、六路并发扇出壳卡保底、双层 AOP 序列化埋点兜底、云端热更新小程序版本校验豁免 | **原位升级 v1.1.0**：`stream-rich-media-engine` |
| `04`（§三.3）+ `19`（§三.4） | Spring `ContentCachingResponseWrapper` 吞噬 `StreamingResponseBody` 异步 SSE 避坑、异步写流线程 `ThreadLocal` 缓存边界、Python `loop.shutdown_asyncgens()` 流句柄回收 | **原位升级 v1.1.0**：`pseudo-thinking-stream` |
| `16`（§7） | 业务自定义登录态 Cookie 正则擦除、流式入口免打原始请求体与追踪 Filter 豁免 SSE 响应包装 | **原位升级 v1.1.0**：`agent-lifecycle-observability` |

## 二、Batch 3 明确剔除项
- 跨 Redis 逻辑库连接池克隆细节（特定 standalone 基础设施适配，普适性不足）；
- 垂直汽车领域业务公式（年检法定周期具体计算）、外部特定商户聊天同步与优惠券/估值私有字段映射。


---

# Batch 4 增量盘点：`Automated-Deployment-Extension-Study`（Chrome MV3 自动化发布插件）

> **盘点来源**：`D:\myProject\myObsRepository\KnowledgeRepository\computer\projectKnowledge\Automated-Deployment-Extension-Study`  
> **盘点日期**：2026-12-29  
> **证据等级**：**源码实证级（Source-Verified）**  
> **技术域归属**：`browser-extension`

## 一、Batch 4 知识文档清单扫描

| 文档路径 | 核心研究范围 | 提炼归宿 |
|---|---|---|
| `Automated-Deployment-Extension-Study/01-MV3扩展架构与会话安全边界.md` | 零依赖 ESM、CSP、`TRUSTED_CONTEXTS`、`trustedUi`/`trustedForm` 鉴权、`cleanError` 脱敏、`fenceAccountChange` 账号熔断 | **新建 P0 Skill**：`mv3-extension-security-and-lifecycle` |
| `Automated-Deployment-Extension-Study/05-跨平台NativeMessaging强置顶通知架构.md` | 非活动标签页预加载防白屏、`getContexts` 核对 `tabId`、Windows EXE 与 macOS JXA (`Cocoa NSPanel`) 置顶 | **并入 P0 Skill**：`mv3-extension-security-and-lifecycle` |
| `Automated-Deployment-Extension-Study/02-多应用并发引擎与防重发状态机.md` | 10 并发池 + `lockKey` 串行锁、双 Epoch 授权、`beforeFetch`/`canSendNow` 门控、重启 `attention` 人工核对 | **新建 P0 Skill**：`idempotent-browser-automation-guard` |
| `Automated-Deployment-Extension-Study/03-A-One与K8s双活Pod就绪校验机制.md` | 部署记录绑定、K8s 容器 `ready` 校验、虚拟集群双活基线、10 分钟 Pending 超时预警 | **抽象通用部分并入**：`idempotent-browser-automation-guard`（业务细节留存项目库） |
| `Automated-Deployment-Extension-Study/04-BPM生产预填与OA多级审批流集成.md` | `MAIN` world 表单注入、`claimed` 提交锁、分页选择器、审批流后置边界校验与无效占位过滤 | **抽象通用部分并入**：`idempotent-browser-automation-guard`（业务细节留存项目库） |

## 二、Batch 4 明确剔除项
- A-One / AppCenter / Ayena / BPM / OA 私有接口路径与内网域名（`corpautohome.com`）；
- 特定审批流节点中文名称（`上线成功确认`）与内部组织架构字段。


---

# Batch 5 增量盘点：`Agent-Production-Source-Study` 第 20 章（2026-12-10 ~ 2026-12-24 代码更新）

> **盘点来源**：`D:\myProject\myObsRepository\KnowledgeRepository\computer\projectKnowledge\Agent-Production-Source-Study`（新增第 `20` 章，同步更新 `00`、`13`、`README`）  
> **盘点日期**：2026-12-31  
> **证据等级**：**源码实证级（Source-Verified）**  
> **技术域归属**：`ai-agent`

## 一、Batch 5 新增知识文档与主题聚类

| 文档路径 | 核心演进内容 | 提炼归宿 |
|---|---|---|
| `20-Fail-Closed诊断分析卡与批量结构化抽取实践.md`（§二~§四） | 检索时效门控（18 个月）、逐字 `quote` / 中文数字模糊区间 / URL 三重防幻觉校验、失败反馈重抽与 3 轮换词自愈、成功搜索词固化（30d）、Fail-Closed 规则优先、有界 LLM 数值预估、文案润色数字/标记守恒（否定式禁词豁免）、可解释空态诊断 | **新建 P0 Skill**：`grounded-fact-verification` |
| `20-Fail-Closed诊断分析卡与批量结构化抽取实践.md`（§五） | 脏表格智能表头定位、CSV `UTF-8-SIG/GB18030` 双编码回退、有界分批并发抽取（`≤200行 / 8行一批 / ≤4线程`）、重复字符折叠 DoS 防御、`Decimal` 清洗与全额退款防误杀 | **原位升级 v1.1.0**：`high-sla-embedded-llm-service` |

## 二、Batch 5 明确剔除项
- 22 条垂直汽车账单诊断规则的具体业务阈值、示例话术与内部推送 HTML 样式颜色值。


---

# Batch 6 增量盘点：4 个外围支撑微服务横向审计 (`distributed-backend`)

> **盘点来源**：`mall-car-business`、`mall-agent-business`、`mall-agent`、`platform-agent`（摘要归档于 `Agent-Production-Source-Study/21-外围支撑服务核心工程实践汇总.md`）  
> **盘点日期**：2026-12-31  
> **证据等级**：**源码实证级（Source-Verified）**

## 一、Batch 6 新增知识主题与提炼归宿

| 源码来源 | 核心通用机制 | 提炼归宿 |
|---|---|---|
| `mall-car-business` (`BizRowChangeInterceptor` / `CarArchiveChangeInterceptor`) + `platform-agent` (`FieldEncryptInterceptor`) | 零侵入 MyBatis 行级 Before/After Diff（含 `clearLocalCache()` 防脏读、`ObjectProvider` 破循环依赖、`maxRows+1` 降级 summary、自循环抑制）；纯 `@EncryptField` 透明加解密与确定性 Hash 索引列 | **新建 P0 Skill**：`mybatis-data-interceptors` |
| `mall-agent` (`AuthTokenServiceImpl` / `RequireTokenAspect` / `RedisRateLimiter`) | Redis 双向 Hash 双寿命令牌（滑动 TTL + 绝对寿命 `maxLifetime` + 双检查锁刷新清旧 key）、适配 SSE 的 HTTP 200（`4010~4014`）鉴权切面与原子 Lua 限流 | **新建 P1 Skill**：`dual-lifetime-token-auth` |
| `mall-agent-business` (`UsedCarGoodsSyncHandler`) + `platform-agent` (`TouchDispatchExecuteListener`) | ES + Milvus 双路并行同步、跨页 Embedding 去重缓存、万级以下孤儿文档清理；MQ `ACK_BUSINESS_SKIP` vs `NACK` 精准确认与安全日志 | **原位升级 v1.1.0**：`cqrs-async-sync-architecture` |

## 二、Batch 6 明确剔除项
- 洗车/加油/充电/电子券上游 Feign 字段映射、渠道路由 Handler、Vue 管理后台 CRUD 与事务提交后发 MQ（已被 `persistent-fsm-pipeline-engine` 覆盖）。
