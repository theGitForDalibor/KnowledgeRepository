---
name: speculative-preloading-workflow
domain: ai-agent
description: "AI Agent 推测性预加载与快路径直答工作流规范。攻克传统多轮 ReAct 模式下 3~4 轮工具串行往返导致 15~18s 极高延迟的顽疾。通过前置轻量意图提取（~200ms）并发预拉取候选数据与卡片，实现双轨执行：数据充足单轮 2s 直出，不足则自动回退多轮 ReAct 兜底；并揭示‘快模型悖论’（轮次减少 >> 单Token生成提速），保障系统极致速度与泛化推理能力兼得。"
version: 1.0.0
tags:
  - speculative-preloading
  - fast-path
  - react-latency-optimization
  - dual-path-workflow
  - fast-model-paradox
  - card-frequency-control
target_stack:
  - Python (FastAPI / Flask / LangGraph / AgentScope)
  - Java / Spring Boot
  - TypeScript (Node.js)
---

# Skill: speculative-preloading-workflow (推测性预加载与快路径直答工作流)

## 一、Skill 基本信息

- **适用场景**：
  面向复杂商户咨询、在线客服、电商导购、多工具集成的智能体系统。尤其适用于**“高频简单问题占比高（>60%），但又必须保留长尾复杂意图多轮推理能力”**的高并发低延迟生产系统。
- **解决的问题**：
  1. **多轮 ReAct 串行往返的延迟雪崩**：对于“推荐两款 15 万 SUV”、“查一下某商品价格”等常见意图，纯 ReAct 智能体需经历 3~4 轮 LLM 推理与工具往返（意图提取 -> 调查询接口 -> 调价格接口 -> 调卡片接口 -> 组织回复），端到端耗时高达 15~18s，用户体验崩溃。
  2. **传统规则硬编码直出的“笨拙与不稳定性”**：若直接用硬编码规则跳过 LLM，一旦用户输入稍有泛化或产生歧义，规则系统便答非所问，完全丧失了大模型的灵活性。
  3. **“快模型替换”引发的反向恶化（快模型悖论）**：为追求速度盲目将推理中枢换成轻量级小模型，因其指令遵循弱、参数理解差，导致 ReAct 轮次由 2 轮反向膨胀至 4 轮，端到端延迟反而暴增 40%~80%。
- **关键词**：`Speculative Preloading`, `Fast-Path Direct Response`, `Dual-Path Architecture`, `Fast-Model Paradox`, `ReAct Round Compression`, `Card Frequency Governance`

---

## 二、核心工程知识

### 1. 破除误区：为什么不要在 ReAct 内部等待工具往返？

在经典的 ReAct（Reasoning + Acting）范式中，Agent 的工具调用是**反应式（Reactive）且串行**的：
```text
[用户提问]
   │
   ▼
[LLM 思考 1] ──> [Tool 1: 搜索商品] ──> 等待网络返回 (500ms)
   │
   ▼
[LLM 思考 2] ──> [Tool 2: 查询报价] ──> 等待网络返回 (500ms)
   │
   ▼
[LLM 思考 3] ──> [Tool 3: 获取卡片] ──> 等待网络返回 (300ms)
   │
   ▼
[LLM 思考 4] ──> [最终生成自然语言回答] (3~5s)
──────────────────────────────────────────────────────────
总耗时 = 4 次 LLM 思考 (~12s) + 3 次网络 I/O (~1.3s) ≈ 15s+
```
生产环境统计表明，**超过 60% 的用户问题属于高频典型意图**（如推荐、报价、库存、优惠）。让大模型每次都从零开始“选工具、发请求、看结果、再选工具”，是对算力与用户耐心的巨大浪费。

### 2. 双轨架构：推测性预加载 (Speculative Preloading)

**核心解法：将数据获取提前至预加载阶段，与模型推理并行或前置推测执行。**

```mermaid
flowchart TD
    In["用户提问进入"] --> Classify["轻量小模型 / 正则提取意图与参数 (~200ms)"]
    
    Classify --> Fetch["推测性并发预加载 (Speculative Parallel Fetch)\n• 搜索候选商品/车源\n• 预备渲染卡片 Payload\n• 提取商户与用户画像"]
    
    Fetch --> Inject["数据注入 Prompt: preloaded_data"]
    
    Inject --> Judge{"LLM 首轮判定: 已有数据是否足够直接回复?"}
    
    Judge -->|"数据充足 (命中快路径: ~60% 场景)"| Direct["LLM 单轮直出回答与卡片占位符\n(0 次额外工具调用, 耗时 ~2.0s)"]
    Judge -->|"数据不足/存在长尾追问"| FullReAct["自动放行进入多轮 ReAct 循环\n(按需补调更深层次工具, 兜底保质)"]
```

#### 架构核心收益：
1. **耗时断崖式下降**：快路径将 4 轮 ReAct 压缩为 **预加载（并发网络 I/O）+ 1 轮 LLM 直答**，首字答案耗时（TTFA）从 7.9s 降低到 **2.0s~2.5s**（降幅达 70%！）。
2. **效果完全不降级**：回复文本仍由主力大模型动态组织，保持极高话术水准；若遇到复杂问题，无缝回退至标准 ReAct，杜绝规则系统的死板生硬。

---

### 3. 生产选型铁律：必须警惕“快模型悖论” (The Fast-Model Paradox)

许多团队在做性能调优时，第一反应是将主力模型（如 DeepSeek-V3 / GPT-4o）替换为便宜快速的小模型（如 Flash / Mini / Haiku / 7B 模型）。真实生产压测数据却揭示了一个深刻的反论：

```text
生产真实压测对比 (相同业务评测集 100 轮对话):
┌─────────────────────────────────┬─────────────────┬──────────────────┐
│ 指标 (Metric)                   │ 主力高智能模型  │ 替换为轻量级快模型 │
├─────────────────────────────────┼─────────────────┼──────────────────┤
│ TTFT (首字思考)                 │ 28ms            │ 29ms (持平)      │
│ TTFA (首字答案平均耗时)          │ 7.91s           │ 11.22s (+42% 恶化)│
│ TTFA (首字答案 TP95 耗时)       │ 15.19s          │ 27.51s (+81% 恶化)│
│ TTLT (流式总耗时)               │ 12.66s          │ 19.82s (+56% 恶化)│
└─────────────────────────────────┴─────────────────┴──────────────────┘
```

#### 为什么单 Token 更快的模型，端到端总延迟反而大幅恶化？
1. **指令遵循（Instruction Following）能力断崖**：
   小模型无法严格执行“将推理隐藏于内部”的指令，频繁将 CoT 思考过程（“*用户想了解价格，但我先分析一下...*”）输出为正文，导致文本生成量翻倍，`TTFA` 严重推迟。
2. **工具参数准确率下降引发“轮次膨胀”**：
   大模型 1 轮命中的工具调用，小模型经常漏传必填参数或臆造字段，导致“工具报错 -> 模型重试 -> 再次报错”，平均 ReAct 轮次由 2 轮攀升至 4 轮。

#### 工程铁律：
$$\mathbf{轮次减少 1 轮} \gg \mathbf{单 Token 生成速度提升 50\%}$$
在自主智能体系统中，**1 轮精准决策的聪明模型，永远打败 3 轮反复重试的快模型**。轻量小模型只允许用于前置阶段的结构化参数抽取，推理中枢必须坚守高指令遵循度的成熟模型。

---

### 4. 配套治理：基于 Redis Lua 的卡片出卡频控 (Frequency Governance)

快路径会让出卡速度大幅提升，若缺乏频控，会导致“用户每说一句话，界面就弹出一张相同卡片”的骚扰灾难。必须在推测预加载与工具网关层建立出卡门限（如基于 Redis Lua 脚本）：
* **特征签名**：剔除 `reqId`、时间戳、地理坐标等噪声，计算规范化卡片摘要 Hash；
* **门限约束**：同一用户对同一商户的相同卡片，至少间隔 1~2 轮对话才允许再次下发；
* **防重试击穿**：单次请求内拦截过的卡片直接打上标记，防止 LLM 自行重试导致计数器虚高放行。

---

## 三、设计原则

1. **职责分离原则 (Separation of Pre-warm and Guarantee)**：
   - Preload Workflow 只负责“高效推测并预热数据”，**绝对不硬编码生成最终回答**；最终回答的组织权和事实校验权永远归属于主力 Agent。
2. **无损回退原则 (Zero-Degradation Fallback)**：
   - 预加载必须设计为非侵入的锦上添花。若小模型参数抽取失败、微服务预取超时或返回空集，系统必须静默放行，无缝回退至标准多轮 ReAct，不影响业务底线。
3. **轮次压缩优先原则 (Round Compression First)**：
   - 优化 Agent 延迟的第一抓手是**减少大模型与外界交互的轮数（Rounds）**，而非盲目扣减 Prompt 字节或降低模型智商。
4. **体验防骚扰原则 (Anti-Spam Frequency Control)**：
   - 伴随富媒体输出能力的提升，必须强制配备会话级出卡频控，严防视觉疲劳与信息刷屏。
5. **阅后即焚式临时推理引导原则 (Ephemeral Reasoning Hint Middleware)**：
   - 当入口未能预加载到核心数据（例如预加载候选为空）且需要确保首轮走工具检索时，应在推理中间件的 `on_reasoning` 阶段且仅限首轮（`iter == 0`），临时向当轮用户消息追加工具使用提示块，并在 `try...finally` 块中即时卸载移除，保证引导文案只作用于本轮模型认知、绝不污染对话历史与长期记忆。

---

## 四、推荐实现方式

### 1. 架构执行时序

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端 / 网关
    participant W as FastWorkflowRouter (轻量路由)
    participant S as 内部微服务 (RPC/MCP)
    participant A as AgentRuntime (主力模型)

    C->>W: POST /chat (用户输入 Query)
    Note over W: 1. 快速抽取意图与参数 (~200ms)
    alt 命中可预加载的高频意图 (推荐/查价/配置)
        par 并发推测拉取
            W->>S: 异步拉取推荐实体 (Top-K)
            W->>S: 异步拉取预置卡片 Payload
        end
        S-->>W: 返回候选数据集合
        W->>A: 组装 Prompt，注入 preloaded_context<br/>(提示模型: 数据已齐备，优先直接回复)
    else 长尾/复杂意图
        W->>A: 仅注入基础会话上下文
    end
    
    Note over A: 2. 主力模型首轮生成
    alt 数据足以回答
        A-->>C: 单轮直出流式回复 + 卡片占位符 (耗时 ~2.0s)
    else 数据不足 / 深入追问
        A->>S: 发起标准 Tool Call
        S-->>A: 返回结果
        A-->>C: 多轮 ReAct 兜底回复
    end
```

---

### 2. 生产级 Python 实现模板

以下为具备**推测性并发预加载、双轨决策引导与 Redis 出卡频控**的完整可运行脚手架：

```python
"""
SpeculativePreloadingWorkflow: 生产级 Agent 推测性预加载与双轨直答引擎
适用栈: Python (FastAPI / AgentScope / LangGraph)
"""

from __future__ import annotations

import asyncio
import hashlib
import json
import logging
import time
from typing import Any, Dict, List, Optional, Tuple

logger = logging.getLogger("agent.speculative")


# ==================== 1. 轻量参数抽取器 ====================

class FastIntentClassifier:
    """利用轻量模型或规则快速识别意图并提取结构化参数 (~100-200ms)"""

    @staticmethod
    async def extract_parameters(query: str) -> Optional[Dict[str, Any]]:
        # 实际生产中可调用微调的小模型 (如 Qwen-1.5B/DeepSeek-Lite)
        # 此处模拟提取高频搜索参数
        q = query.lower()
        if any(kw in q for kw in ["推荐", "买车", "有什么车", "suv", "轿车"]):
            return {
                "intent": "recommendation",
                "budget_max": 200000 if "20万" in q else 150000,
                "category": "SUV" if "suv" in q else "ALL",
            }
        return None


# ==================== 2. 出卡频控器 (Redis Lua 门限) ====================

class CardFrequencyGovernor:
    """出卡频控治理：防止模型频繁输出相同卡片刷屏"""

    def __init__(self, redis_client: Any) -> None:
        self.redis = redis_client
        self._blocked_in_turn: set = set()

    def check_and_mark_card(self, user_id: str, tenant_id: str, card_type: str, card_data: dict) -> bool:
        """检查卡片是否被频控拦截 (返回 True 表示允许出卡，False 表示拦截)"""
        # 提取确定性卡片指纹 (排除噪声字段)
        clean_data = {k: v for k, v in card_data.items() if k not in ["reqId", "timestamp", "lat", "lon"]}
        card_hash = hashlib.md5(f"{card_type}:{json.dumps(clean_data, sort_keys=True)}".encode()).hexdigest()

        if card_hash in self._blocked_in_turn:
            return False

        # 模拟频控阈值检查 (生产环境使用 Lua 脚本保证 HINCRBY 与 EXPIRE 的原子性)
        key = f"card_freq:{user_id}:{tenant_id}"
        # 若需要放行则返回 True，若过于频繁则加入 _blocked_in_turn 并返回 False
        return True


# ==================== 3. 推测性预加载与双轨调度核心 ====================

class SpeculativePreloadEngine:
    """推测性预加载中枢"""

    def __init__(self, mcp_client: Any, card_governor: CardFrequencyGovernor) -> None:
        self.mcp_client = mcp_client
        self.card_governor = card_governor

    async def speculative_fetch(self, query: str, user_id: str, tenant_id: str) -> Dict[str, Any]:
        """前置推测预取候选数据"""
        params = await FastIntentClassifier.extract_parameters(query)
        if not params:
            return {}

        start_ts = time.time()
        preloaded_context = {}

        try:
            # 并发推测拉取：同时查询实体与卡片
            if params["intent"] == "recommendation":
                cars_task = self.mcp_client.search_items(
                    category=params.get("category"),
                    max_price=params.get("budget_max"),
                    limit=3,
                )
                store_task = self.mcp_client.query_store_info(tenant_id=tenant_id)

                cars, store_info = await asyncio.gather(cars_task, store_task, return_exceptions=True)

                if isinstance(cars, list) and cars:
                    preloaded_context["candidate_items"] = cars
                    # 预备候选卡片
                    cards = []
                    for item in cars:
                        card_payload = {"cardType": "item_summary", "itemId": item.get("id"), "title": item.get("name")}
                        if self.card_governor.check_and_mark_card(user_id, tenant_id, "item_summary", card_payload):
                            cards.append(card_payload)
                    preloaded_context["preloaded_cards"] = cards

                if isinstance(store_info, dict):
                    preloaded_context["store_info"] = store_info

            duration_ms = int((time.time() - start_ts) * 1000)
            logger.info(f"[speculative] preloaded in {duration_ms}ms, keys={list(preloaded_context.keys())}")
        except Exception as e:
            logger.warning(f"[speculative] prefetch failed (fail-open): {e}")

        return preloaded_context


# ==================== 4. 双轨 Agent 执行包装 ====================

class DualPathAgentRunner:
    """双轨 Agent 驱动器：具备快路径直出与标准 ReAct 兜底能力"""

    def __init__(self, llm_client: Any, preload_engine: SpeculativePreloadEngine) -> None:
        self.llm = llm_client
        self.preload_engine = preload_engine

    def _build_prompt_with_preloaded(self, query: str, preloaded_data: dict) -> str:
        """组装带有预置数据和直答引导的系统 Prompt"""
        if not preloaded_data:
            return "你是一名专业顾问。请根据用户需求自主思考并调用工具回答。"

        candidates = preloaded_data.get("candidate_items", [])
        cards = preloaded_data.get("preloaded_cards", [])

        prompt = f"""你是一名专业顾问。系统已为你提前预热查询了部分匹配数据：
【预加载候选实体】: {json.dumps(candidates, ensure_ascii=False)}
【预加载卡片占位符】: {json.dumps(cards, ensure_ascii=False)}

【决策指令】:
1. 优先检查上述预加载数据是否已足够解答用户的提问；
2. 若数据已足够，严禁发起无谓的额外工具调用，请直接组织流畅自然的话术输出，并在合适位置插入卡片占位符；
3. 仅当用户提问超出了预加载数据范围（如询问特定技术参数或未包含的细节），才允许调用更深度的工具。"""
        return prompt

    async def run_chat(self, query: str, user_id: str, tenant_id: str):
        # 1. 前置推测预加载 (~200ms)
        preloaded_data = await self.preload_engine.speculative_fetch(query, user_id, tenant_id)

        # 2. 组装 Prompt
        system_prompt = self._build_prompt_with_preloaded(query, preloaded_data)

        # 3. 启动 LLM 推理
        # 若 preloaded_data 充足，成熟的主力大模型将感知到直答指令，单轮输出；
        # 若不足，依然可以触发底层 registered_tools 走多轮 ReAct，实现高可用安全兜底。
        response_stream = await self.llm.chat_stream(
            query=query,
            system_prompt=system_prompt,
            tools=self.llm.get_available_tools(),
        )
        return response_stream
```

---

## 五、常见反模式

| 序号 | 常见反模式 | 严重后果 | 推荐正向实践 |
| :---: | :--- | :--- | :--- |
| **1** | **用纯 Hardcode 规则跳过 LLM 强行直出** | 一旦用户输入稍带转折（如“我不想要 SUV，推荐两款别的”），规则系统直接命中错误推荐，答非所问。 | **Workflow 只预热数据，回答生成依然交由 LLM 决策**。 |
| **2** | **盲目换用小模型导致“快模型悖论”** | 单 Token 生成速度加快，但指令遵循下降导致思考内容外泄，工具调用不准导致 ReAct 轮次翻倍，总延迟暴增 80%。 | **轮次优先于生成速度**；坚持主力高智能模型，小模型仅用于前置意图提取。 |
| **3** | **预加载强依赖网络且无超时熔断** | 预加载微服务偶尔抖动延迟 3 秒，导致原本不需要预加载的请求全量被拖慢。 | **Fail-Open 快速放弃**：预加载必须设置极短超时（如 300ms），超时未返回直接放行走 ReAct。 |
| **4** | **出卡无频控，轮轮甩大卡** | 用户在同一个会话内连续发问，界面连续弹出 5 张一模一样的车辆卡片，造成视觉污染与差评。 | **Redis Lua 出卡指纹治理**：严格约束相同卡片的会话轮次间隔（门限 ≥ 2）。 |
| **5** | **将首轮强制工具提示永久写入会话历史** | 每次为了防止模型未预加载时偷懒直答而拼接“请调用技能工具”提示并落入历史消息，导致后续多轮推理与记忆被无意义系统提示污染。 | **阅后即焚中间件（Ephemeral Hint）**：仅在 `iter == 0` 且无预加载命中时临时注入提示块，并在 `try...finally` 内立刻卸载清除。 |

---

## 六、Coding Agent 执行指导

当用户要求你为智能体系统**优化端到端响应延迟、降低工具调用轮次或实现秒级快路径**时，请按如下规约执行：

1. **坚持推测并发而非串行感知**：
   在进入核心 Agent 循环前，设计一个快速的 `SpeculativePreloadEngine`，并发拉取高频候选集。
2. **在 System Prompt 中注入条件决策分支**：
   明确告知大模型：*“若预加载数据已充足，请直接输出回复，切勿再次调用同类搜索工具；若不足方可调用”*。
3. **配置未命中时的单轮防偷懒引导中间件**：
   若入口预加载未命中候选数据，可在 `on_reasoning` 且 `cur_iter == 0` 时临时追加轻量工具引导提示块，并在 `finally` 块中移除，确保不污染历史记忆。
4. **切勿轻易建议更换低参数推理模型**：
   除非业务是极为简单的单轮抽取，否则在 Multi-Turn ReAct 场景中，严禁为了速度随意换用小型 Flash 模型，必须向用户阐明“快模型悖论”与“轮次膨胀”的风险。

---

## 七、验证清单 (Verification Checklist)

交付推测性预加载与双轨 Agent 代码前，必须对照自检：

- [ ] **Fail-Open 容错**：预加载失败、报错或超时（建议上限 300ms）时，系统是否能优雅降级，静默放行至常规 ReAct？
- [ ] **单轮直答生效**：针对标准典型 Query，主力 LLM 是否能够在第一轮直接利用预加载数据完成回答（0 工具往返）？
- [ ] **长尾泛化保障**：当用户提出超纲或歧义问题时，Agent 是否仍能自主决策调用工具，未发生死板直出？
- [ ] **临时推理引导清理**：未命中预加载时在首轮注入了引导提示，断言第二轮思考与持久化对话历史中不再残留该临时提示块？
- [ ] **出卡频控保护**：连续多轮输入相同意图时，重复卡片是否被正确拦截，避免刷屏？
- [ ] **指令遵循检测**：测试模型是否在回复正文中泄露了内部思维链（如输出“用户意图是...”），确保面向客户的纯净度？

---

## 八、来源与依据

- **原工程深度经验源起**：
  - 推测性预加载 PRD：[docs/quick_workflow_prd.md](file:///d:/myProject/Merchant-agent-service/docs/quick_workflow_prd.md)
  - 参配与卡片预加载设计：[docs/preload_design.html](file:///d:/myProject/Merchant-agent-service/docs/preload_design.html)
  - 性能优化实测与快模型悖论复盘：[docs/performance_optimization_report_v3.html](file:///d:/myProject/Merchant-agent-service/docs/performance_optimization_report_v3.html) (Section 2.3)
  - 出卡频控 Lua 实现：[app/services/card_freq_control.py](file:///d:/myProject/Merchant-agent-service/app/services/card_freq_control.py)
- **相较原工程的升维与提炼**：
  1. **跨业务通用化**：将原工程的汽车、二手车特定业务逻辑，升维为通用多场景的 `candidate_items` 与 `preloaded_context` 范式。
  2. **提炼快模型悖论理论**：将原工程的一份局部测试报告，升华为可指导所有 Coding Agent 避免踩坑的 Agent 选型理论模型。
  3. **模块解耦**：将原工程交织在 `agent.py` 路由与 `context.py` 中的过程代码，解耦为可插拔的 `SpeculativePreloadEngine` 与 `DualPathAgentRunner` 模式。
