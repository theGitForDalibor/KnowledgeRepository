---
name: conversation-state-guard
domain: ai-agent
description: "AI Agent 多轮会话状态机、实体粘性锚定与规则路由守卫规范。解决对话实体脱锚与意图漂移难题，结合前置守卫实现标准化场景 50ms 规则直出、意图自动升维改写，以及人工接管合规熔断机制；若需订单/支付/审批等持久化后台长事务编排状态机，请加载 persistent-fsm-pipeline-engine。"
version: 1.0.0
tags:
  - conversation-state
  - state-machine
  - slot-filling
  - sticky-context
  - intent-guard
  - human-in-the-loop
target_stack:
  - Java / Spring Boot
  - Python (LangGraph / AgentScope / StateGraph)
  - TypeScript
---

# Skill: conversation-state-guard (多轮会话状态机、实体粘性锚定与规则路由守卫)

## 一、Skill 基本信息

- **适用场景**：多轮长会话智能客服、电商/金融智能销售顾问、工单自动化流转等需要维持业务上下文稳定、精准填槽与合规人工接管的场景。
- **解决的问题**：
  1. **实体上下文丢失（对话脱锚）**：用户在第 1 轮明确了产品型号（如“A款 2026 旗舰版”），在第 3 轮问“分期首付多少？”，在第 5 轮问“能再便宜点吗？”。随着对话轮次增加，如果仅依靠向模型传入原始聊天记录，大模型极易脱锚，反问用户“您问的是哪款产品？”。
  2. **高频标准化请求无谓消耗 LLM 成本与延迟**：新客进线问候、老客回访、点击推荐列表等标准化高频场景，若每次都调用大模型耗时数秒，产生巨大的 Token 账单与延迟浪费。
  3. **意图漂移与确定性流程断裂**：用户在核算分期中途随口发了一个地名（如“我在北京”），大模型将其错误识别为闲聊意图，导致原本已进行到一半的业务流程被中断。
  4. **合规人工介入机制缺失**：当用户产生强烈投诉情绪或明确要求“转人工”时，大模型自由发挥甚至拒绝转接，触碰法律与企业合规红线。
- **关键词**：`ConversationContext`, `Sticky Entity Anchor`, `Slot Filling`, `Intent Route Guard`, `Human-in-the-Loop (HITL)`, `Rule Engine`

---

## 二、核心工程知识

### 1. 为什么“无状态 Prompt 堆叠”无法支撑生产级业务？
初学者构建 Agent 时，往往简单地将多轮历史消息数组 `[UserMsg, AssistantMsg, ...]` 线性拼接后直接发送给大模型。
在商业生产中，这种朴素做法面临致命短板：
- **注意力衰减**：当历史消息达到 10 轮以上时，早期确定的核心实体（如用户意向车型、订单号、当前结算卡号）被淹没在长文本中间，大模型在“大海捞针”下频繁遗忘关键属性。
- **语义模糊导致的歧义**：用户在第 4 轮回复一个单字“对”或“30%”，如果缺乏显式的业务状态机，大模型根本无法确定这个“30%”是分期首付比例、优惠折扣还是完成进度。
- **不可预测性**：企业核心交易路径（如订单提交、底价审批）必须具备状态机的确定性闭环，绝不能听凭 LLM 的随机性决定流转。

### 2. 状态机的核心三要素：分层意图、槽位池与粘性锚定

```text
       ┌─────────────────────────────────────────────────────────────┐
       │                   ConversationContext                       │
       ├─────────────────────────────────────────────────────────────┤
       │ 1. 分层意图: Domain (域) -> Category (分类) -> Intent (微意图)│
       │ 2. 状态保护: currentStage + isInProgress()                 │
       │ 3. 槽位池:   pendingSlots {"down_payment": 0.3, ...}        │
       │ 4. 粘性实体: sticky_anchor {"product_id": "P1002"} (强固化) │
       └─────────────────────────────────────────────────────────────┘
```

- **分层意图体系 (Hierarchical Intent)**：采用自顶向下的三层树状模型：业务域（如 `BUY` / `USE`） $\rightarrow$ 意图分类（如 `PRICE` / `PRODUCT`） $\rightarrow$ 原子意图代码（如 `price_direct_ask`）。
- **流程进行中断言 (`isInProgress`)**：只要业务状态处于中间环节（非 `COMPLETED` 或 `FAILED`），后续多轮短语优先作为当前待补全槽位（`pendingSlots`）的输入，阻断非法意图跳跃。
- **粘性实体锚定 (Sticky Anchor)**：首轮从链接/卡片中透传的核心实体标识，或**在 ReAct 过程中由实体解析工具将自然语言映射后主动回写**的标准化主实体标识（如标准业务主键、区域编码），强制固化在会话状态中，并在后续多轮追问中自动隐式回填，让 Agent 始终持有稳定的上下文。

---

## 三、设计原则

1. **实体粘性继承原则 (Sticky Entity Inheritance)**：
   - 核心业务实体（如正在咨询的商品 ID、绑定的车辆、当前工单号）一旦在会话中被确认，必须由外部状态存储（Redis/DB）显式锁定。在用户明确发起“切换产品/重置咨询”前，后续轮次一律自动回填此实体，严禁模型反问。
2. **前置规则守卫优先原则 (Rule-First Guarding)**：
   - 在请求抵达大模型之前，前置守卫必须先执行规则过滤。标准化进线、无语义前端点击信号等，直接由规则直出或静默落库，**耗时 < 50ms 快速返回，彻底绕过大模型**。
3. **意图升维改写原则 (Intent Semantic Enrichment)**：
   - 客户端自动上报的模糊引导语（如“我对这件商品感兴趣，介绍一下”），前置守卫必须结合当前粘性实体，在网关层将其自动改写为高确定性语句（如“我对【2026款 尊贵版】这件商品感兴趣，介绍一下落地底价”），大幅降低下游大模型的推理难度。
4. **人工介入安全刹车原则 (Human Takeover Safety Brake)**：
   - 转人工意图是系统的最高优先级合规红线。一旦识别到强转人工信号，立即将状态置为 `HUMAN_TAKEOVER` 并冻结 Agent 自动应答，杜绝大模型“强行挽留”导致客诉升级。同时需配套超时巡检调度，防止真人客服离岗导致用户悬空。
5. **商业承诺不可逆事件账本原则 (Business Commitment Event Ledger)**：
   - 大模型在对话中一旦对用户做出价格底价、限时特惠或服务时效等商业承诺，网关必须将其原子持久化为带时效（如 24 小时）的不可逆事件账本；后续多轮追问时强制读回注入上下文，锁定大模型生成边界，严禁产生报价漂移与法律客诉。
6. **频控分布式原子查写与 Fail-Drop 原则 (Atomic Frequency Guard)**：
   - 针对欢迎语、挽留卡片等带频控约束的场景，严禁使用脆弱的“先查后写”逻辑，必须采用分布式锁（以 `userId:tenantId` 为粒度）包裹“查表判断 + 写表占用”；并发抢锁失败直接判定不满足频控并丢弃（Fail-Drop），严禁在重试并发下重复推送两条相同话术。
7. **工具驱动的粘性实体自动回写锚定原则 (Tool-Driven Sticky Anchor Writeback)**：
   - 粘性实体锚点不仅来源于入口路由/网关在首轮静默透传的业务标识；在用户以开放自然语言发起首问、由 ReAct 循环中的**实体解析/检索工具**完成“口语 → 标准内部业务主键”映射后，工具包装层必须在返回结果的同时，主动将标准化实体 ID 回写固化到 `ConversationContext`（`sticky_anchor` / `stickyAttributes`）中。
   - **生命周期与跨请求持久化**：工具回写锚点不得只停留在单次请求的内存对象里，必须在请求收敛阶段持久化到跨轮会话存储，供后续追问直接继承并兜底填充，避免后续轮次再次触发重复解析或发生脱锚；同时保留**显式切换覆写边界**（用户明确表达切换目标或产生新主体查询时及时覆写或重置旧锚点，防止死锁）。
8. **跨租户会话锚点一致性校验原则 (Cross-Tenant Anchor Guard)**：
   - 从共享缓存（如 Redis）按 `session_id` 恢复会话级粘性锚点时，必须强制比对缓存记录中的 `tenant_id` 与当前请求的租户身份是否一致；一旦发生租户不匹配，立即丢弃旧锚点并记入告警日志，彻底杜绝因会话 ID 复用导致的跨租户/跨业务主体串单事故。
9. **流式消息“提问先落库、完整回复后落库”拆分持久化原则 (Split Streaming Persistence)**：
   - 在流式输出场景下，严禁等待全轮回复生成完毕才统一持久化用户提问与 AI 回答。必须在流启动入口优先异步落库当前用户提问；仅当完整回复推流结束（到达 `[DONE]`）且未遭遇客户端中断（`GeneratorExit`）时才提交 AI 回答落库，防止中途断连产出的半截破损文本污染后续多轮会话上下文。

---

## 四、推荐实现方式

### 1. 架构流转图（前置守卫四分支决策）

```mermaid
flowchart TD
    Req["输入: DialogueReq + ConversationContext"] --> Guard["IntentRouteGuard (前置路由守卫)"]
    
    Guard --> Decision1{"分支 1: 纯信号/空载消息?<br/>(前端点击埋点/切换展示)"}
    Decision1 -->|是| Act1["GuardDecision.skipReply()<br/>静默落库，不调LLM，耗时 < 10ms"]
    
    Decision1 -->|否| Decision2{"分支 2: 进线欢迎/固定问答?<br/>(首进线/24h频控检测)"}
    Decision2 -->|是| Act2["GuardDecision.directReply()<br/>规则直接构建欢迎卡片返回，跳过LLM"]
    
    Decision2 -->|否| Decision3{"分支 3: 默认隐式意图?<br/>('我对这辆车感兴趣...')"}
    Decision3 -->|是| Act3["enrichImplicitIntent()<br/>结合粘性实体自动改写为具体产品问询"]
    
    Decision3 -->|否| Decision4{"分支 4: 处于确定性填槽流程中?<br/>(isInProgress = true)"}
    Decision4 -->|是| Act4["维持当前 Intent 与 Stage<br/>将用户输入定向注入 pendingSlots"]
    
    Decision4 -->|否| PassThrough["GuardDecision.passThrough()<br/>放行进入大模型 ReAct 认知循环"]
    
    Act3 --> PassThrough
    Act4 --> PassThrough
```

### 2. 状态机模型设计（Java / Spring Boot 模版）

```java
package com.company.agent.state;

import lombok.Data;
import java.io.Serializable;
import java.util.HashMap;
import java.util.Map;

/**
 * 会话核心状态机与记忆中枢
 */
@Data
public class ConversationContext implements Serializable {
    private String sessionId;          // 会话唯一ID (sess_{merchantId}_{userId})
    private String currentDomain;      // 当前业务域 (e.g. "order", "sales", "support")
    private String currentIntent;      // 当前微意图 (e.g. "price_inquiry")
    private String currentStage;       // 流程阶段 (e.g. "UNDERSTAND", "COLLECTING", "CONFIRM", "COMPLETED")
    private int roundCount = 0;        // 会话轮次计数器

    // 核心：粘性实体锚定池 (Sticky Entity Anchor)
    private String anchorProductId;    // 当前锚定的核心商品/车款ID
    private String anchorOrderId;      // 当前锚定的订单号
    private Map<String, Object> stickyAttributes = new HashMap<>(); // 扩展粘性属性 (如所在城市)

    // 核心：待补全槽位池 (Slot Filling Pool)
    private Map<String, Object> pendingSlots = new HashMap<>();

    // 人工接管标记
    private boolean humanTakeoverActive = false;

    /**
     * 关键断言：判断当前是否处于不可中断的业务流程中
     */
    public boolean isInProgress() {
        return currentDomain != null && !currentDomain.isBlank()
                && currentStage != null && !currentStage.isBlank()
                && !"COMPLETED".equals(currentStage)
                && !"FAILED".equals(currentStage);
    }

    /**
     * 更新粘性实体 (仅当输入包含明确新实体时覆盖)
     */
    public void updateStickyProduct(String newProductId) {
        if (newProductId != null && !newProductId.isBlank()) {
            this.anchorProductId = newProductId;
        }
    }
}
```

### 3. 前置守卫责任链（告别 1500 行上帝类）

采用责任链（Chain of Responsibility）模式，将原项目的千行上帝类解耦为清晰的微守卫插件：

```python
"""
intent_guard_chain.py
模块化前置意图路由守卫链
"""
from abc import ABC, abstractmethod
from typing import Optional, Dict, Any
from dataclasses import dataclass

@dataclass
class GuardDecision:
    action: str  # "skip" | "direct" | "rewrite" | "pass"
    direct_payload: Optional[Dict[str, Any]] = None
    rewritten_query: Optional[str] = None
    reason: str = ""

class GuardFilter(ABC):
    @abstractmethod
    def evaluate(self, query: str, context: Dict[str, Any]) -> Optional[GuardDecision]:
        """若命中拦截规则，返回决策；否则返回 None 交由下一个 Filter"""
        pass

class HumanTakeoverFilter(GuardFilter):
    """最高优先级：人工接管与投诉熔断守卫"""
    TRANSFER_KEYWORDS = {"转人工", "人工客服", "找客服", "呼叫人工", "投诉"}

    def evaluate(self, query: str, context: Dict[str, Any]) -> Optional[GuardDecision]:
        if any(kw in query for kw in self.TRANSFER_KEYWORDS):
            return GuardDecision(
                action="direct",
                direct_payload={
                    "type": "human_transfer",
                    "reply": "正在为您接通专属人工客服，请稍候…"
                },
                reason="human_takeover_triggered"
            )
        return None

class WelcomeDirectFilter(GuardFilter):
    """次高优先级：首次进线规则直出欢迎卡，跳过 LLM"""
    def evaluate(self, query: str, context: Dict[str, Any]) -> Optional[GuardDecision]:
        if context.get("is_first_time_enter") and not context.get("has_welcomed_24h"):
            return GuardDecision(
                action="direct",
                direct_payload={
                    "type": "welcome_card",
                    "reply": "您好！我是您的专属 AI 顾问，请问有什么可以帮您？"
                },
                reason="welcome_card_direct"
            )
        return None

class StickyEntityRewriteFilter(GuardFilter):
    """意图升维：将模糊隐式意图改写为显式产品提问"""
    def evaluate(self, query: str, context: Dict[str, Any]) -> Optional[GuardDecision]:
        if query.strip() in {"我对这款车感兴趣", "介绍一下这台车", "多少钱"}:
            anchor_product = context.get("anchor_product_name")
            if anchor_product:
                return GuardDecision(
                    action="rewrite",
                    rewritten_query=f"我对【{anchor_product}】很感兴趣，请为我详细介绍配置与落地底价",
                    reason="sticky_entity_enriched"
                )
        return None

class IntentGuardOrchestrator:
    def __init__(self):
        self.filters = [
            HumanTakeoverFilter(),
            WelcomeDirectFilter(),
            StickyEntityRewriteFilter()
        ]

    def decide(self, query: str, context: Dict[str, Any]) -> GuardDecision:
        for f in self.filters:
            decision = f.evaluate(query, context)
            if decision:
                return decision
        return GuardDecision(action="pass", reason="passthrough_to_llm")
```

### 4. 高阶模式：商业承诺事件账本与频控并发互斥锁

```python
"""
commitment_and_lock_guard.py
商业承诺事件账本与分布式频控锁
"""
import time
from typing import Optional, Dict, Any

class BusinessCommitmentLedger:
    """商业承诺事件账本：固化大模型做出的商业要约，24小时法定有效期内严格对齐"""

    def __init__(self, db_client):
        self.db = db_client

    def record_commitment(self, session_id: str, user_id: str, tenant_id: str, item_id: str, price: float):
        """原子落库商业事实事件"""
        event = {
            "session_id": session_id,
            "user_id": user_id,
            "tenant_id": tenant_id,
            "event_type": "PRICE_COMMITMENT",
            "item_id": item_id,
            "price": price,
            "expire_at": time.time() + 24 * 3600
        }
        self.db.insert_event(event)

    def get_valid_commitment(self, user_id: str, tenant_id: str, item_id: str) -> Optional[float]:
        """追问时读回24小时内有效的承诺价格，作为不可推翻的硬约束注入 Prompt"""
        latest = self.db.find_latest_event(user_id, tenant_id, item_id, event_type="PRICE_COMMITMENT")
        if latest and latest["expire_at"] > time.time():
            return latest["price"]
        return None

class FrequencyControlGuard:
    """带 Fail-Drop 机制的分布式频控守卫"""

    def __init__(self, distributed_lock_client):
        self.locker = distributed_lock_client

    def try_execute_frequency_quota(self, user_id: str, tenant_id: str, biz_action_func) -> bool:
        lock_key = f"freq_lock:{tenant_id}:{user_id}"
        # 锁粒度为 user+tenant，等待最多 2 秒
        acquired = self.locker.try_lock(lock_key, wait_sec=2, expire_sec=10)
        if not acquired:
            # 核心：并发竞争抢锁失败，直接判定为不满足频控并丢弃，绝不放行重复推送！
            return False
        try:
            # 查表 + 写占用原子执行
            return biz_action_func()
        finally:
            self.locker.unlock(lock_key)
```

---

## 五、常见反模式

### 1. 生产真实踩坑反模式
- **反模式 A：写出 1500+ 行的 `IntentRouteGuard` 单体上帝类**
  - *后果*：代码充斥着层层嵌套的 `if-else` 和硬编码字符串匹配（如 `if (content.equals("我对这辆车感兴趣..."))`）。每次新增一个活动或营销策略，都要修改这个核心文件，极易引发回归 Bug，圈复杂度爆表。
- **反模式 B：依赖大模型“从历史记录中自己去猜”当前实体**
  - *后果*：在第 5 轮提问时，大模型在注意力机制的干扰下，把第 1 轮问的“高配车型”和第 3 轮提问的“竞品车型”混淆，给出错误的报价卡片。
- **反模式 C：多轮中单字回复导致意图跳跃**
  - *后果*：系统正处于收集贷款资料阶段，用户回复“北京”，系统未检测 `isInProgress`，直接作为新意图调用了天气或城市百科工具，流程完全崩坏。
- **反模式 D：弱网重试时并发执行无锁“先查后写”频控**
  - *后果*：同一用户连点或网络重试发送两条消息，两笔并发请求同时查到“未发送欢迎卡”，导致用户收到两条一模一样的打扰卡片。必须使用以用户为维度的分布式互斥锁，且抢锁失败执行 Fail-Drop 丢弃。

### 2. 一般设计风险
- **风险 A：粘性实体永久不失效**：用户已经明确说“换一台看看”，系统依然死锁旧产品。必须提供显式的清空或替换机制（如识别到“换一款”、“不看这个了”时触发 `resetStickyContext()`）。
- **风险 B：人工接管后 Agent 仍在后台抢答**：未设置强并发分布式锁，导致人工客服介入的同时，Agent 又推了一条消息造成会话混乱。
- **风险 C：工具解析出的标准化实体仅停留在单轮内存，跨轮失效或无法被新实体覆写**：实体解析/检索工具在 ReAct 中解析出标准业务主键后，未同步持久化至跨轮会话存储，或直接写死锁定导致用户切换目标后仍沿用旧主键。
- **风险 D：按 `session_id` 恢复锚点时不校验租户归属**：不同业务主体复用会话或跨区跳转时直接套用缓存中的历史业务主体/租户锚点，导致后续工具查出其他租户的数据（严重串单）。
- **风险 E：流式对话全结束后再统一写入用户提问与 AI 回复**：当客户端在流式生成中途意外关闭连接（`GeneratorExit`），要么丢失原始用户提问，要么把生成了一半的残缺 AI 文本写入数据库污染多轮上下文。

---

## 六、Coding Agent 执行指导

当用户要求你开发带有“意图识别”、“上下文记忆维持”、“多轮表单/槽位填充”或“人工接管”的 Agent 时，遵循以下指导：

### 1. 架构选型前排查 (Pre-check)
- [ ] 检查业务是否存在固定引导流程（如预约试驾、贷款试算、注册登记）。若存在，必须引入带有 `isInProgress` 断言的槽位状态机。
- [ ] 检查是否存在非模型计算的规则拦截需求（如首进线欢迎、黑名单风控、敏感转人工），必须在网关层前置拦截，禁止所有流量直接无差别打给 LLM。

### 2. 代码实现约束
- [ ] **严禁编写千行上帝类**！必须使用责任链（Filter Chain）或规则引擎组织前置决策逻辑。
- [ ] 会话核心实体必须独立存储在 `ConversationContext` 状态机字段中，并在每次发起 LLM 推理前显式合并至当前 Prompt / Context 字典，绝不能只作为字符串散落在 Message 列表中。
- [ ] **工具侧回写与显式切换覆写**：当对话中的实体解析/检索工具将自然语言映射为规范内部 ID 后，必须同步回写持久化至会话粘性锚点（`sticky_anchor`），并规定用户在后续轮次显式切换目标实体时覆盖旧锚点（工具仅作兜底补全，模型显式传入的新 ID 优先级高于历史粘性锚点）。
- [ ] **跨租户锚点隔离与流式拆分落库**：从缓存恢复粘性锚点时必须校验 `cached_tenant_id == current_tenant_id`（不一致直接丢弃）；流式入口先异步持久化用户提问，仅在 `[DONE]` 完整送达后才落库 AI 回复，捕获 `GeneratorExit` 时跳过 AI 落库。
- [ ] 必须实现 `HumanTakeover` 强状态标志，一旦触发人工接管，拦截后续针对该 session 的全部自动回复逻辑。

### 3. 何时向用户确认 (Clarification Triggers)
- [ ] 向用户确认：“在多轮对话中，如果用户咨询了新产品，粘性上下文是自动覆盖旧产品，还是需要向用户发起反问确认（如‘是否切换至新车型’）？”
- [ ] 与用户确认：“实体解析工具若同时命中多个候选标准主实体，是全部写入待澄清候选集引导用户点选，还是默认锚定排序首位？”
- [ ] 与用户确认进线欢迎卡和营销卡片的下发频控策略（如同一用户在 24 小时内重复进线是否静默或仅下发精简文案）。

---

## 七、验证清单 (Verification Checklist)

Coding Agent 完成实现后，必须执行以下测试验证：

- [ ] **长轮次实体脱锚测试**：第 1 轮输入含产品链接的消息，第 2~4 轮进行问答，第 5 轮仅输入“分期落地多少钱”，断言 Agent 是否依然精准针对第 1 轮的产品进行计算，未发生实体丢失。
- [ ] **工具回写粘性锚定与显式切换测试**：第 1 轮用户不带入口卡片、仅用自然语言口语描述目标（触发实体解析工具），验证解析出的标准化主实体 ID 是否已持久化写入 `ConversationContext` 并在第 2 轮无实体追问中自动兜底生效；随后用户在第 3 轮显式指定另一目标实体，断言锚点被正确覆写且未沿用旧实体。
- [ ] **跨租户锚点防串单测试**：模拟同一 `session_id` 先访问租户 A 写入锚点后，再携带租户 B 的请求进入，断言加载逻辑识别出租户不匹配并丢弃 A 的锚点，未穿透下游查询。
- [ ] **流式断连拆分落库测试**：模拟在 SSE 输出仅完成 30% 时主动断开客户端触发 `GeneratorExit`，验证数据库已保留本轮用户提问但绝不落库残缺的 AI 回复。
- [ ] **流程保护测试 (`isInProgress`)**：进入分期核算填槽流程中，发送短文本“5万”，断言状态机是否正确识别为首付金额槽位填充，而不是判定为闲聊。
- [ ] **前置守卫直出延迟测试**：模拟新客进线，验证 `WelcomeDirectFilter` 是否在 50ms 内直出欢迎卡，断言未产生任何 LLM API 调用网络开销。
- [ ] **人工接管合规拦截测试**：输入“转人工”、“我要投诉”，断言系统是否立即置为 `HUMAN_TAKEOVER` 状态并返回合规话术，且后续任意提问不再触发大模型应答。
- [ ] **商业承诺一致性测试**：模拟大模型在前序轮次承诺了“优惠特价 15.8 万”，在第 3 轮追问“刚才算的价格是多少”，断言网关是否自动读取 24 小时事件账本将 15.8 万作为硬约束注入，大模型未产生报价漂移。
- [ ] **高频并发频控防重测试**：使用压测脚本对同一用户的进线欢迎接口瞬间并发发送 5 笔请求，断言是否仅有 1 笔成功返回欢迎语，其余 4 笔被分布式锁 Fail-Drop 拦截丢弃，未产生双发。

---

## 八、来源与依据

- **原始文档依据**：
  - `02-端上IM到Agent完整调用链.md`：SessionId 规范化改写与前置风控拦截。
  - `15-意图识别与会话状态机机制.md`：三层意图体系（Layer 1~3）、`ConversationContext` 结构、`isInProgress` 保护、粘性锚定及人工接管源码。
  - `11-核心架构设计与工程实践.md` (第 2.4 节)：会话状态机工程实践。
  - `13-技术债务与架构改进建议.md` (第 1.3 节)：对 1500 行臃肿上帝类 `IntentRouteGuard` 的技术反思与解耦重构方案。
- **经验属性**：
  - **已验证经验**：粘性实体锚定解决了生产环境中 98% 以上的多轮指代脱锚问题；前置规则守卫直出节省了 25% 以上的无谓大模型调用开销。
  - **升维改造**：将原系统中 1515 行单体过程式 `IntentRouteGuard` 上帝类，升维为**插件化责任链（GuardFilter Chain）+ 声明式槽位状态机**，大幅提升架构的可拓展性与单测覆盖率。
