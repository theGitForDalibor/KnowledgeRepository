# 个人 AI Engineering Skills 知识库 (myKnowledge / aiSkills)

> **一份专为 Coding Agent（Claude Code、Cursor、Codex、Antigravity 等）打造的个人生产级全栈工程技能库。**  
> **拒绝空洞概念百科，只记录经过真实生产或大厂核心架构验证的设计原则、反模式预警、工业级代码模板与可验证审查清单。**

---

## 一、 知识库定位与核心理念

本技能库采用**“统一根入口 + 物理一层扁平 + 按技术域逻辑分层”**的组织架构，当前汇集来自三大生产级工程项目的跨领域沉淀：
1. **Batch 1 / 3 / 5（源码实证级 · `domain: ai-agent`）**：源自 Java 21 网关 + Python Agent 运行时跨工程源码深度解构，覆盖流式交互、MCP 安全、会话状态、可观测、评测基准、可信检索取证 Fail-Closed 诊断与批量结构化抽取。
2. **Batch 2 & Batch 6（架构范式 + 源码实证 · `domain: distributed-backend`）**：源自大型分布式微服务跨境电商核心交易中台架构图谱及 4 个周边生产支撑微服务源码审计，覆盖持久化状态机管道编排、CQRS/ES+向量库双写异步投影、零侵入 MyBatis 数据治理拦截器与双寿命 Redis 令牌/SSE 鉴权限流。
3. **Batch 4（源码实证级 · `domain: browser-extension`）**：源自企业级 Chrome MV3 自动化部署插件源码深度解构，覆盖 MV3 安全边界、账号熔断、浏览器端防重发状态机及跨平台 Native Messaging 强置顶提醒。

### 核心提炼原则：
1. **经验可执行化 (Actionable Knowledge)**：不堆砌概念百科，每一项 Skill 均配备清晰的架构边界、推荐实现代码模板、常见反模式警示及可落地的测试验证清单（Checklist）。
2. **升维抽象与去业务化 (Architectural Elevation)**：
   - 彻底剥离垂直业务（如汽车车型映射、特定电商促销与外部私有网关名），沉淀跨行业通用模式；
   - 将原工程中的历史妥协或技术债务（如 `Thread.sleep`、上帝闭包、固定位下标数组 `flagMap[38]`）明确标红为**反模式**，给出**现代更优解法**。
3. **事实边界严谨 (Traceable & Grounded)**：
   - 严格区分**源码实证（Source-Verified）**与**架构范式（Architecture Pattern）**两类证据等级，对架构图未体现的锁续期、事务边界、幂等键等缺失细节诚实标明工程补强边界，杜绝凭空臆测。

---

## 二、 目录组织架构

> **兼容性约定**：所有 Skill 物理上保持 `<root>/<skill-name>/SKILL.md` 一层扁平目录，确保兼容所有主流 Coding Agent 的自动技能发现机制；逻辑上在 `INDEX.md` 与 YAML `domain` 字段中做域隔离。

```text
aiSkills/
├── README.md                                # 知识库总览、理念与使用指南 (本文档)
├── INDEX.md                                 # 两级技术域路由总索引、加载时机与协同拓扑
├── KNOWLEDGE_INVENTORY.md                   # 分批次原始项目知识全景盘点报告
├── SKILL_CANDIDATES.md                      # 分批次候选 Skill 价值评估与评级清单
├── QUALITY_REVIEW.md                        # 全局 8 维质量审查与证据等级审计报告
│
│   ── [Domain: ai-agent] AI Agent 工程域 (Batch 1 + Batch 3 + Batch 5 · 11 项) ──
├── stream-rich-media-engine/SKILL.md        # [P0] 流式富媒体组件、FSM 解析与确定性双向帧序直出引擎 (v1.1.0)
├── agent-self-correction/SKILL.md           # [P0] 质量缺陷驱动的单轮无工具极速纠错机制
├── pseudo-thinking-stream/SKILL.md          # [P0] 业务级思考进度状态机、防倒挂与异步裸流防吞规范 (v1.1.0)
├── enterprise-mcp-integration/SKILL.md      # [P0] 企业微服务 MCP 桥接与零信任工具安全体系
├── conversation-state-guard/SKILL.md        # [P0] 多轮会话状态机、实体粘性锚定与规则路由守卫
├── agent-lifecycle-observability/SKILL.md   # [P0] AI Agent 全生命周期轻量化可观测与白盒调试套件 (v1.1.0)
├── speculative-preloading-workflow/SKILL.md # [P0] 推测性预加载与快路径直答工作流
├── agent-eval-benchmark/SKILL.md            # [P0] 工业级 AI Agent 自动化评测与流式性能基准评估套件
├── proactive-event-driven-agent/SKILL.md    # [P0] 事件驱动主动式 Agent、锁分片离线预计算与 O2O 逆向归因
├── high-sla-embedded-llm-service/SKILL.md   # [P0] 高并发严苛 SLA 嵌入式 AI 微能力、特征缓存与批量表格抽取 (v1.1.0)
├── grounded-fact-verification/SKILL.md      # [P0] 可信检索取证、Fail-Closed 诊断与数字/标记守恒护栏
│
│   ── [Domain: distributed-backend] 分布式后端与交易工程域 (Batch 2 + Batch 6 · 4 项) ──
├── persistent-fsm-pipeline-engine/SKILL.md  # [P0] 持久化状态机与管道编排引擎
├── cqrs-async-sync-architecture/SKILL.md    # [P1] 高并发 CQRS 读写分离、ES/向量库双写与异步投影架构 (v1.1.0)
├── mybatis-data-interceptors/SKILL.md       # [P0] 零侵入 MyBatis 行级 Diff 与注解透明加解密拦截器
└── dual-lifetime-token-auth/SKILL.md        # [P1] 双寿命 Redis 令牌、SSE 鉴权 AOP 与 Lua 固定窗口限流
│
│   ── [Domain: browser-extension] 浏览器扩展与自动化工程域 (Batch 4 · 2 项) ──
├── mv3-extension-security-and-lifecycle/SKILL.md  # [P0] MV3 扩展安全边界、账号熔断与跨平台强置顶通知
└── idempotent-browser-automation-guard/SKILL.md   # [P0] 高风险浏览器自动化防重发、审批门控与实例校验
```

---

## 三、 如何供 Coding Agent 使用？

### 1. 作为 Agent Context 规则全局挂载
在任意项目中使用 Cursor、Claude Code、Codex 或 Antigravity 时，只需在系统指令或 `.cursorrules` / `AGENT.md` 中统一引用唯一的 `INDEX.md` 即可按需路由：

```markdown
# 全局工程技能引用规范
在开展架构设计或编写核心业务逻辑前，请先检索 `D:\myProject\myObsRepository\KnowledgeRepository\computer\aiSkills\INDEX.md`，按一级技术域匹配并加载对应 Skill：

【若涉及 AI Agent / LLM 应用开发 (`domain: ai-agent`)】
- 流式富媒体/卡片输出与网关直出双向帧序 -> `stream-rich-media-engine/SKILL.md`
- 输出质检与低延迟自愈 -> `agent-self-correction/SKILL.md`
- 思考进度、防消息倒挂与异步 SSE 防吞流 -> `pseudo-thinking-stream/SKILL.md`
- 微服务接入 MCP 与零信任鉴权 -> `enterprise-mcp-integration/SKILL.md`
- 多轮会话记忆、填槽与转人工 -> `conversation-state-guard/SKILL.md`
- 白盒调试与全链路观测 -> `agent-lifecycle-observability/SKILL.md`
- 推测预取与快路径延迟优化 -> `speculative-preloading-workflow/SKILL.md`
- 自动化回归评测与压测基准 -> `agent-eval-benchmark/SKILL.md`
- MQ 事件驱动主动 Agent、锁分片离线预计算与混合规划 -> `proactive-event-driven-agent/SKILL.md`
- 高并发推荐语特征缓存、1.5s 硬超时降级与只读表单/表格抽槽 OCR -> `high-sla-embedded-llm-service/SKILL.md`
- 外部检索取证校验、Fail-Closed 严肃诊断与文案数字/标记守恒 -> `grounded-fact-verification/SKILL.md`

【若涉及高并发分布式后端 / 核心交易系统 (`domain: distributed-backend`)】
- 订单/支付/履约/审批长事务状态机与管道编排 -> `persistent-fsm-pipeline-engine/SKILL.md`
- B端复杂查询 ES/向量库读写分离、多源防乱序同步与重试队列 -> `cqrs-async-sync-architecture/SKILL.md`
- 零侵入 MyBatis 行级 Before/After Diff 与 `@EncryptField` 透明加解密 -> `mybatis-data-interceptors/SKILL.md`
- 双寿命 Redis 令牌、HTTP 200 SSE 鉴权 AOP 与 Lua 固定窗口限流 -> `dual-lifetime-token-auth/SKILL.md`

【若涉及 Chrome MV3 扩展 / 浏览器自动化工具 (`domain: browser-extension`)】
- MV3 权限 CSP、跨上下文消息鉴权、账号熔断与 Native Messaging 强置顶 -> `mv3-extension-security-and-lifecycle/SKILL.md`
- 浏览器端不可逆写操作防重发、双 Epoch 门控与多级审批/实例就绪校验 -> `idempotent-browser-automation-guard/SKILL.md`

在交付代码前，必须对照相应 Skill 的【验证清单】完成逐项自检。
```

### 2. 代码审查与架构评审助手 (Code Review)
在审查 PR 或重构既有工程时，让 Coding Agent 读取目标 Skill 的 **【常见反模式】** 与 **【验证清单】**，自动排查：
- **Agent 系统**：`Thread.sleep` 阻塞、双向互调线程池死锁、直吐大 JSON、未剥离 Token 的 MCP Schema；
- **分布式后端**：单一大事务串联外部 RPC、任务完结与 `nextStep` 分离提交、`flagMap[38]` 魔数位标、无版本号覆盖 ES 宽表、MQ 原地无限阻塞重试毒丸。

---

## 四、 知识库维护与演进指南

1. **新增 Skill 标准流程**：
   - 先归档原项目的深度研究至 `projectKnowledge/<Project-Name>/`；
   - 核验跨项目复用价值并明确所属 `domain`，按标准 8 大章节编写 `SKILL.md` 并如实标注证据等级；
   - 同步更新 `INDEX.md`、`KNOWLEDGE_INVENTORY.md`、`SKILL_CANDIDATES.md` 与 `QUALITY_REVIEW.md`。
2. **纯 Markdown，轻量零负担**：
   - 保持物理一层扁平目录与纯 Markdown + Mermaid 载体，零外部服务依赖。
