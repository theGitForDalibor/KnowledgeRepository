# AI Engineering Skills 知识库总索引 (Skills Index)

> **版本**：2.4.0  
> **更新时间**：2026-12-31  
> **定位**：面向 Claude Code、Cursor、Codex、Antigravity 等 Coding Agent 的多技术域生产级工程经验技能库（采用「**物理一层扁平 + 按技术域逻辑两级路由**」组织，既兼容全工具自动扫描，又防止跨领域技能误加载串台）。

---

## 一、 两级技术域路由全景导航

Coding Agent 检索技能时，请先匹配**一级技术域**，再根据具体任务特征锁定对应 Skill；对于同时包含智能交互与高并发交易底座的混合系统，可跨技术域联合装载：

```mermaid
flowchart TD
    UserQuery["用户需求 / 编码任务"] --> DomainRouter{"一级技术域路由 (Domain Router)"}

    %% Domain 1: AI Agent 应用域
    DomainRouter -->|"AI Agent / LLM 交互与工具链 (domain: ai-agent)"| AgentRouter{"Agent 场景匹配"}
    AgentRouter -->|"流式卡片 / 图表 / 交互UI"| S1["stream-rich-media-engine<br/>(流式富媒体与FSM解析)"]
    AgentRouter -->|"输出缺陷 / 格式纠错 / 低延迟救回"| S2["agent-self-correction<br/>(单轮无工具极速纠错)"]
    AgentRouter -->|"思考进度 / SSE心跳 / 防气泡倒挂"| S3["pseudo-thinking-stream<br/>(业务级思考状态机)"]
    AgentRouter -->|"既有微服务暴露 MCP / 跨语言鉴权"| S4["enterprise-mcp-integration<br/>(MCP桥接与零信任安全)"]
    AgentRouter -->|"多轮对话记忆 / 实体脱锚 / 填槽 / 转人工"| S5["conversation-state-guard<br/>(多轮会话状态机守卫)"]
    AgentRouter -->|"链路追踪 / 白盒调试 / 幻觉入参对齐"| S6["agent-lifecycle-observability<br/>(全生命周期可观测套件)"]
    AgentRouter -->|"ReAct延迟优化 / 推测预取 / 快路径直答"| S7["speculative-preloading-workflow<br/>(推测预加载与双轨工作流)"]
    AgentRouter -->|"批量回归评测 / TTFT基准 / 防污染隔离"| S8["agent-eval-benchmark<br/>(自动化评测与压测套件)"]
    AgentRouter -->|"MQ事件驱动 / 离线锁分片预计算 / 混合规划"| S11["proactive-event-driven-agent<br/>(事件驱动主动Agent与离线协同)"]
    AgentRouter -->|"推荐语特征缓存 / 1.5s降级 / 抽槽OCR"| S12["high-sla-embedded-llm-service<br/>(严苛SLA嵌入式微能力与批量抽取)"]
    AgentRouter -->|"检索取证校验 / Fail-Closed诊断 / 数字守恒"| S15["grounded-fact-verification<br/>(可信检索取证与Fail-Closed诊断)"]

    %% Domain 2: 分布式后端与交易工程域
    DomainRouter -->|"分布式后端 / 高并发核心交易 (domain: distributed-backend)"| BackendRouter{"后端架构匹配"}
    BackendRouter -->|"下单/支付/审批长事务步进 / 管道编排 / 快照恢复"| S9["persistent-fsm-pipeline-engine<br/>(持久化状态机与管道编排引擎)"]
    BackendRouter -->|"B端多维检索 / ES投影防乱序 / 重试死信队列"| S10["cqrs-async-sync-architecture<br/>(高并发CQRS读写分离与异步投影)"]
    BackendRouter -->|"MyBatis行级Diff / 透明字段加解密"| S16["mybatis-data-interceptors<br/>(零侵入MyBatis数据治理拦截器)"]
    BackendRouter -->|"双寿命令牌 / SSE鉴权AOP / Lua限流"| S17["dual-lifetime-token-auth<br/>(双寿命Redis令牌与SSE鉴权限流)"]

    %% Domain 3: 浏览器扩展与客户端自动化域
    DomainRouter -->|"Chrome MV3 扩展 / Web 自动化 (domain: browser-extension)"| ExtRouter{"扩展工程匹配"}
    ExtRouter -->|"MV3权限CSP / 账号熔断 / Native置顶"| S13["mv3-extension-security-and-lifecycle<br/>(MV3扩展安全边界与生命周期治理)"]
    ExtRouter -->|"不可逆写操作防重发 / 双Epoch门控 / 审批与实例核对"| S14["idempotent-browser-automation-guard<br/>(高风险浏览器自动化防重发与门控)"]

    %% 互斥防串台提示
    S5 -.->|"互斥边界: 后台持久化长事务请选右侧"| S9
    S14 -.->|"互斥边界: 服务端DB长事务请选上方"| S9
```

---

## 二、 分域 Skill 目录与加载时机矩阵

### Domain 1：`ai-agent`（AI Agent 运行时、流式协议与工程治理 · 源码实证级）

| 目录与 Skill 标识 | 核心解决问题 | 关键词 | 推荐加载时机 (Trigger Condition) | 协同关联 Skill |
| :--- | :--- | :--- | :--- | :--- |
| **[`stream-rich-media-engine`](./stream-rich-media-engine/SKILL.md)** | 大模型直接生成复杂 JSON 易坏、流式 Token 跨 Chunk 截断漏判、静态业务数据与动态 AI 导语融合。 | `streaming`, `generative-ui`, `fsm`, `rich-media`, `card-engine`, `token-chunking` | 当任务涉及**“聊天界面下发卡片/表单/图表”**、**“流式解析占位符”**或**“Generative UI 开发”**时加载。 | `pseudo-thinking-stream`, `enterprise-mcp-integration` |
| **[`agent-self-correction`](./agent-self-correction/SKILL.md)** | 模型输出乱码、缺少占位符或包含违规敏感词时，传统全量重新 ReAct 延迟过高（3~5s）且存在接口副作用。 | `agent-runtime`, `self-correction`, `quality-guard`, `react-optimization`, `low-latency` | 当任务涉及**“Agent 响应质量质检”**、**“格式输出稳定性兜底”**或**“Agent 低延迟重试优化”**时加载。 | `stream-rich-media-engine` |
| **[`pseudo-thinking-stream`](./pseudo-thinking-stream/SKILL.md)** | 原生思维链安全性差与泄密风险、长耗时推理连接超时中断、分布式消息乱序导致端上 UI 气泡倒挂。 | `streaming`, `sse`, `thinking-state-machine`, `anti-inversion`, `atomic-protocol` | 当任务涉及**“展示 AI 思考过程”**、**“设计 SSE/WebSocket 状态流”**或**“解决端侧消息乱序倒挂”**时加载。 | `stream-rich-media-engine` |
| **[`enterprise-mcp-integration`](./enterprise-mcp-integration/SKILL.md)** | Java/Spring Boot 微服务低成本接入 MCP 生态、动态 Schema 鉴权凭证剥离防幻觉、双向互调并发死锁防护。 | `mcp`, `model-context-protocol`, `spring-boot`, `zero-trust`, `microservices`, `deadlock-prevention` | 当任务涉及**“既有微服务 MCP 化改造”**、**“大模型调用企业内部接口”**或**“跨语言异构通信架构”**时加载。 | `conversation-state-guard` |
| **[`conversation-state-guard`](./conversation-state-guard/SKILL.md)** | 多轮长对话中实体上下文丢失（脱锚）、高频固定问答无谓消耗 LLM 成本、流程填槽确定性维护及人工接管熔断。 | `conversation-state`, `state-machine`, `slot-filling`, `sticky-context`, `intent-guard`, `human-in-the-loop` | 当任务涉及**“多轮表单填槽”**、**“会话实体记忆维持”**、**“前置规则守卫直出”**或**“转人工接管机制”**时加载。（**互斥**：后台订单/支付持久化状态机请选 `persistent-fsm-pipeline-engine`） | `enterprise-mcp-integration` |
| **[`agent-lifecycle-observability`](./agent-lifecycle-observability/SKILL.md)** | 传统 APM 只见 RPC 不见模型思考、模型幻觉参数误导排查、高频打库压垮 DB 及缺乏内嵌调试评测工作台。 | `observability`, `agent-debugging`, `trace-workbench`, `parallel-grouping`, `ttft-metrics` | 当任务涉及**“构建 Agent 链路追踪”**、**“设计白盒调试/评测工作台”**或**“排查工具调用与流式耗时瓶颈”**时加载。 | `conversation-state-guard`, `enterprise-mcp-integration`, `pseudo-thinking-stream` |
| **[`speculative-preloading-workflow`](./speculative-preloading-workflow/SKILL.md)** | 多轮 ReAct 3~4 轮工具往返导致 15~18s 极高延迟、硬编码直出丧失泛化能力、盲目换小模型导致快模型悖论。 | `speculative-preloading`, `fast-path`, `react-latency-optimization`, `dual-path-workflow`, `fast-model-paradox` | 当任务涉及**“优化 Agent 响应耗时”**、**“设计推测预加载与双轨直答”**或**“排查多轮 ReAct 轮次膨胀”**时加载。 | `conversation-state-guard`, `stream-rich-media-engine`, `enterprise-mcp-integration` |
| **[`agent-eval-benchmark`](./agent-eval-benchmark/SKILL.md)** | 传统手工肉眼点测导致发布退化、流式粗粒度耗时失真、压测污染生产会话数据。 | `agent-evaluation`, `perf-benchmark`, `golden-dataset`, `streaming-metrics`, `ttft-ttfa-ttlt`, `regression-testing` | 当任务涉及**“构建 Agent 自动化评测套件”**、**“压测与基准性能评估”**或**“测试数据防污染隔离”**时加载。 | `agent-lifecycle-observability`, `speculative-preloading-workflow` |
| **[`proactive-event-driven-agent`](./proactive-event-driven-agent/SKILL.md)** | 后台 MQ 事件另起炉灶重写推理循环、开放规划算错法规硬周期、重耗时检索在线超时、任务与交易订单归因断链。 | `proactive-agent`, `event-driven`, `kafka-consumer`, `neuro-symbolic`, `lock-sharded-batch`, `task-attribution` | 当任务涉及**“MQ 事件驱动主动触达 Agent”**、**“多 Pod 锁分片离线搜索+LLM 预计算”**、**“神经符号混合规划”**或**“任务→订单逆向归因”**时加载。（**互斥**：订单/支付持久化长事务状态机请选 `persistent-fsm-pipeline-engine`） | `enterprise-mcp-integration`, `agent-lifecycle-observability`, `persistent-fsm-pipeline-engine` |
| **[`high-sla-embedded-llm-service`](./high-sla-embedded-llm-service/SKILL.md)** | 高并发页面按 `user_id` 缓存命中率极低、模型抖动拖垮主页面渲染、推理模型关闭思考仍吐入 `reasoning_content`、脏表格/自由文本抽取脆弱。 | `embedded-ai`, `feature-tuple-cache`, `strict-sla`, `circuit-breaker`, `schema-extraction`, `multimodal-ocr`, `batch-table-extraction` | 当任务涉及**“列表/详情页 AI 推荐导语”**、**“1.5s 硬超时规则降级”**、**“无副作用表单/表格分批并发抽槽”**或**“多模态票据结构化 OCR”**时加载。 | `speculative-preloading-workflow`, `agent-eval-benchmark`, `grounded-fact-verification` |
| **[`grounded-fact-verification`](./grounded-fact-verification/SKILL.md)** | 联网检索抽取基准易幻觉/过期、主搜索词反复失败、缺数据时用默认值凑结论、LLM 润色擅改数字或丢失富文本标记、空态原因黑盒。 | `grounding`, `fact-verification`, `fail-closed`, `anti-hallucination`, `search-self-healing`, `copy-guard`, `explainable-empty-state` | 当任务涉及**“财务/账单/定价/风控/医疗诊断卡”**、**“外部检索逐字 quote 与中文数字回查”**、**“Fail-Closed 规则优先 + 有界 LLM 预估/润色守恒”**或**“可解释空态自查”**时加载。 | `high-sla-embedded-llm-service`, `agent-self-correction`, `agent-lifecycle-observability` |

---

### Domain 2：`distributed-backend`（分布式后端与高并发交易引擎 · 架构范式级）

| 目录与 Skill 标识 | 核心解决问题 | 关键词 | 推荐加载时机 (Trigger Condition) | 协同关联 Skill |
| :--- | :--- | :--- | :--- | :--- |
| **[`persistent-fsm-pipeline-engine`](./persistent-fsm-pipeline-engine/SKILL.md)** | 单体大事务串联外部 RPC 引发雪崩、内存编排宕机丢任务、步进并发重入脏写、魔数位标难以维护。 | `distributed-backend`, `state-machine`, `pipeline-pattern`, `outbox-pattern`, `idempotency`, `snapshot-checkpoint`, `dag-orchestration` | 当任务涉及**“订单提单/支付清算/履约拆单/审批工作流引擎”**、**“DB 任务表+状态机+管道解耦”**或**“断点可恢复长事务”**时加载。（**互斥**：会话填槽状态机请选 `conversation-state-guard`） | `cqrs-async-sync-architecture`, `enterprise-mcp-integration` |
| **[`cqrs-async-sync-architecture`](./cqrs-async-sync-architecture/SKILL.md)** | B 端多维复杂查询拖垮 OLTP 交易库、同步双写耦合、多路 MQ/Binlog 并发更新 ES 乱序覆盖、消费失败毒丸阻塞队列、ES+向量库双写孤儿残留。 | `distributed-backend`, `cqrs`, `elasticsearch-sync`, `vector-sync`, `cdc-binlog`, `message-ordering`, `retry-queue`, `eventual-consistency` | 当任务涉及**“B端/运营工作台复杂筛选查询隔离”**、**“DB ➔ ES/向量库异步投影与孤儿清理”**、**“独立延迟重试队列与精准确认边界”**或**“外部履约出库回调闭环”**时加载。 | `persistent-fsm-pipeline-engine`, `mybatis-data-interceptors` |
| **[`mybatis-data-interceptors`](./mybatis-data-interceptors/SKILL.md)** | 手工写审计日志/变更事件易漏写、原地改实体命中一级缓存导致 diff 丢失、拦截器循环依赖/自重入、硬编码字段加解密串表或二次加密。 | `distributed-backend`, `mybatis-interceptor`, `audit-changelog`, `row-level-diff`, `field-encryption`, `transaction-synchronization` | 当任务涉及**“MyBatis 零侵入行级 Before/After Diff 审计”**、**“事务提交后异步变更广播”**或**“纯注解 `@EncryptField` 透明加解密+Hash索引列”**时加载。 | `persistent-fsm-pipeline-engine`, `cqrs-async-sync-architecture` |
| **[`dual-lifetime-token-auth`](./dual-lifetime-token-auth/SKILL.md)** | 纯滑动令牌永不过期、并发签发/刷新旧 token 残留、HTTP 401 被网关/CDN/axios 劫持、SSE 流式接口鉴权 AOP 强转崩溃、限流键无 TTL 竞态。 | `distributed-backend`, `token-auth`, `redis-lua`, `sliding-ttl`, `absolute-lifetime`, `rate-limit`, `sse-auth` | 当任务涉及**“Redis 双向 Hash 双寿命令牌”**、**“HTTP 200 细分业务码适配 SSE 鉴权 AOP”**或**“单脚本 Lua 固定窗口限流”**时加载。 | `pseudo-thinking-stream`, `enterprise-mcp-integration` |

---

### Domain 3：`browser-extension`（Chrome MV3 扩展安全与浏览器自动化 · 源码实证级）

| 目录与 Skill 标识                                                                                  | 核心解决问题                                          | 关键词                                                                                                                    | 推荐加载时机 (Trigger Condition)                                                                                                  | 协同关联 Skill                             |
| :-------------------------------------------------------------------------------------------- | :---------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------- | :------------------------------------- |
| **[`mv3-extension-security-and-lifecycle`](./mv3-extension-security-and-lifecycle/SKILL.md)** | 扩展权限过大、跨上下文消息伪造、账号切换旧任务误发、日志泄露凭证、SW 休眠与全屏弹窗遮挡。  | `chrome-extension`, `manifest-v3`, `security`, `service-worker`, `native-messaging`, `zero-dependency`                 | 当任务涉及**“Chrome MV3 插件架构”**、**“网页注入/RPC 鉴权隔离”**、**“SW 休眠恢复”**或**“Native Messaging 跨平台置顶弹窗”**时加载。                             | `idempotent-browser-automation-guard`  |
| **[`idempotent-browser-automation-guard`](./idempotent-browser-automation-guard/SKILL.md)**   | 浏览器端不可逆写操作超时/重启重复触发、同资源并发覆盖、只看 HTTP 200 误判部署就绪。 | `browser-automation`, `idempotency`, `state-machine`, `anti-duplicate-submit`, `approval-gate`, `rollout-verification` | 当任务涉及**“浏览器批量构建/发布/提单自动化”**、**“表单注入提交防重发”**或**“多级审批与容器实例就绪核对”**时加载。（**互斥**：服务端 DB 事务状态机请选 `persistent-fsm-pipeline-engine`） | `mv3-extension-security-and-lifecycle` |

---

## 三、 Skill 协同拓扑关系

### 1. `ai-agent` 域闭环协作网络

```text
    ┌────────────────────────────────────────────────────────────────────────┐
    │                     agent-lifecycle-observability                      │
    │                         agent-eval-benchmark                           │
    │   (持续质量与基准评估环：黄金数据集回归、流式三维延迟度量、会话防污染自动注销)   │
    └───────────────────────────────────┬────────────────────────────────────┘
                                        │ 持续回归评估与基线断言
                                        ▼
                        ┌─────────────────────────────────────┐
                        │      conversation-state-guard       │
                        │ (前置过滤高频请求，锁定上下文核心实体) │
                        └──────────────────┬──────────────────┘
                                           │ 放行复杂请求
                                           ▼
                        ┌─────────────────────────────────────┐
                        │   speculative-preloading-workflow   │
                        │ (前置推测预取数据，充足则单轮2s直答)  │
                        └──────────────────┬──────────────────┘
                                           │ 数据不足回退完整ReAct
                                           ▼
┌──────────────────────────────────┐               ┌──────────────────────────────────┐
│   enterprise-mcp-integration     │               │      pseudo-thinking-stream      │
│ (提供底层安全隔离的业务工具RPC)    │ <───────────> │  (实时推进业务思考进度与心跳保活)  │
└────────────────┬─────────────────┘               └────────────────┬─────────────────┘
                 │ 产生结构化数据/卡片                               │ 最终回答阶段
                 ▼                                                  ▼
┌──────────────────────────────────┐               ┌──────────────────────────────────┐
│    stream-rich-media-engine      │ <───────────> │      agent-self-correction       │
│  (FSM解析 / 双向帧序直出与壳卡)    │ (质检卡片输出) │  (若遗漏占位符，500ms无工具自愈救回)│
└──────────────────────────────────┘               └──────────────────────────────────┘

  [非聊天框与主动触达扩展面]
  ├─ proactive-event-driven-agent   (Kafka事件适配复用 _do_chat_unified / 多Pod锁分片离线预计算 / 神经符号规划与MQ归因)
  ├─ high-sla-embedded-llm-service  (离散特征元组跨用户缓存 / 1.5s硬超时降级 / 表格分批并发抽槽与OCR加固)
  └─ grounded-fact-verification     (检索逐字quote与中文数字回查 / 换词自愈固化 / Fail-Closed规则与数字守恒护栏)
```

### 2. `distributed-backend` 域核心交易与读写分离协同网络

```text
  [入口请求: 预分配业务主键 bizId]
                 │
                 ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │                 persistent-fsm-pipeline-engine                       │
  │  (同库事务写主表 + Outbox任务 ➔ 定时兜底 + 锁Token ➔ DAG管道原子步进)  │
  └──────────────┬───────────────────────────────────────┬───────────────┘
                 │ 产出领域事件 (MQ) / 状态快照            │ 写入核心 OLTP 库
                 ▼                                       ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │                  cqrs-async-sync-architecture                        │
  │  (多路MQ + CDC Binlog ➔ 聚合组装 + 单调Version防乱序 ➔ ES宽表检索)    │
  │  (消费/回调失败 ➔ 指数退避独立重试队列 ➔ 封顶转DLQ告警)               │
  └──────────────────────────────────────────────────────────────────────┘
                 ▲
                 │ (混合项目场景下，通过 enterprise-mcp-integration 将查询/动作暴露给上层 Agent)
```

### 3. `browser-extension` 域自动化扩展协同网络

```text
  [扩展后台调度 / 安全沙箱: mv3-extension-security-and-lifecycle]
    ├─ TRUSTED_CONTEXTS 存储隔离 + trustedUi/trustedInjectedPage 来源校验 + cleanError 脱敏
    ├─ 账号切换同步熔断 (fenceAccountChange) + 0.5min alarms 休眠唤醒
    └─ 非活动标签页预加载 + Native Messaging (Windows EXE / macOS JXA NSPanel) 强置顶提醒
                 │
                 ▼
  [不可逆操作编排引擎: idempotent-browser-automation-guard]
    ├─ 并发池 + 同资源串行锁 + 双 Epoch 同步取消 + beforeFetch/canSendNow 二次门控
    ├─ 写操作超时/重启锁定 attention 人工核对（绝不自动重发）
    └─ MAIN world 表单防误判刷新 + 多级审批边界校验 + Pod 实例就绪与超时预警
```

---

## 四、 配套工程管理与质检资产

- **[`KNOWLEDGE_INVENTORY.md`](./KNOWLEDGE_INVENTORY.md)**：跨项目原始知识全景盘点报告（包含 Batch 1 智能体项目与 Batch 2 跨境交易架构图）。
- **[`SKILL_CANDIDATES.md`](./SKILL_CANDIDATES.md)**：分批次候选 P0/P1/P2 评级、筛选标准、互斥隔离说明与排除理由。
- **[`QUALITY_REVIEW.md`](./QUALITY_REVIEW.md)**：依据 8 大严苛维度对所有 Skill 的质量审查审计报告（客观标注 `Source-Verified` 源码实证与 `Architecture Pattern` 架构范式两类证据等级）。

---

## 五、 Coding Agent 加载与使用指导

1. **自动感知与防串台装载**：
   - 收到编码/架构任务时，先核对本 `INDEX.md` 第一节的**一级技术域路由**，切勿跨技术域错配（如用会话状态机写订单持久层，或用订单状态机管聊天填槽）；
   - 匹配目标 Skill 后，读取对应 `<skill-name>/SKILL.md`，严格执行其 **【推荐实现方式】**、**【常见反模式】** 与 **【Coding Agent 执行指导】**。
2. **代码交付前自检**：
   - 在交付代码前，读取对应 Skill 的 **【验证清单 (Verification Checklist)】** 逐项验证，杜绝并发重入资损、乱序覆盖、线程阻塞、Token 泄露等已知生产事故隐患。
