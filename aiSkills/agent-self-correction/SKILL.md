---
name: agent-self-correction
domain: ai-agent
description: "AI Agent 质量缺陷驱动的「单轮无工具」极速纠错机制规范。在模型生成乱码、丢失占位符或泄露技术词时，冻结工具执行状态并关闭 tools 能力，以 500ms 极低延迟救回缺陷会话，杜绝工具重复调用的副作用与延迟膨胀。"
version: 1.0.0
tags:
  - agent-runtime
  - self-correction
  - quality-guard
  - react-optimization
  - low-latency
target_stack:
  - Python 3.10+
  - LangGraph / AgentScope / LlamaIndex
  - TypeScript (LangChain.js)
---

# Skill: agent-self-correction (质量缺陷驱动的单轮无工具极速纠错机制)

## 一、Skill 基本信息

- **适用场景**：生产级多轮对话 Agent、自动化工作流、企业客服与销售顾问等对响应延迟与接口幂等性有高要求的场景。
- **解决的问题**：
  1. 大语言模型在 ReAct 循环尾部可能产生偶发缺陷：输出过短、格式损坏、漏掉富媒体卡片标记，或输出“接口未查到”、“数据库错误”等破坏用户体验的技术敏感词。
  2. 传统的容错方式是重跑整个 Agent 或触发多轮 ReAct，这会导致已经耗时执行完成的底层查询工具（如查底价、调征信、查库存）被无意义地重复调用，增加 3~5 秒严重延迟，甚至引发接口重复扣费或副作用。
  3. 无法在极低资源开销与低延迟的前提下，实现确定性的输出质量兜底。
- **关键词**：`Quality Guard`, `Tool-Free Retry`, `Self-Correction`, `Context Freezing`, `Low Latency Recovery`, `Idempotency`

---

## 二、核心工程知识

### 1. 为什么全量重新 ReAct 是生产级 Agent 的灾难？
在学术 Demo 或实验脚本中，很多人习惯使用 `retry(max_attempts=3)` 来包裹整个 Agent 执行。然而在真正的企业级生产环境中，这种朴素重试是灾难性的：
- **延迟爆炸**：一次典型的 ReAct 推理包含 2~3 次模型调用和 1~2 次外部工具 RPC 调用，全链路耗时在 3~8 秒。如果因为回复里漏写了一个标记就全量重跑，用户感知等待时间将飙升至 10 秒以上，极易超时流失。
- **外部非幂等副作用**：并非所有工具都是只读查询。涉及写操作（如预占库存、扣减代金券、发送短信验证码）的工具若被重复执行，将直接导致业务资产损失。
- **成本浪费**：重复的工具调用和重复的上下文长 Prompt 推理，会产生 2~3 倍的 Token 账单。

### 2. “工具结果冻结”与“无工具单轮重试”的核心理念
大模型的推理过程在逻辑上可严格拆分为两个截然不同的阶段：
1. **行动决策与数据获取阶段 (Action & Retrieval)**：模型决定调用哪些工具，从外部系统获取事实数据。
2. **自然语言合成与表达阶段 (Synthesis & Presentation)**：模型基于已获取的事实数据，组织成符合用户人设、格式约定的最终回复。

**核心发现**：
> **生产环境中 90% 以上的模型质量缺陷，仅仅发生在「自然语言合成阶段」，而「行动与数据获取阶段」往往是完全正确的！**

因此，最佳的纠错策略是：
- **冻结工具状态 (Freeze Tool State)**：保留前置所有已经成功执行的 `ToolCall` 和 `ToolResult`，视其为不可变事实。
- **切除缺陷文本 (Prune Defect Text)**：仅从上下文末尾切除大模型生成的缺陷自然语言文本。
- **关闭工具能力 (`tools=None`)**：向模型注入精准的单轮纠错指令，并**强行剥离 tools 参数**，剥夺模型的再次行动权，只允许其专注于文本重构。
- **极速挽救**：利用大模型仅生成自然语言的超快速度（通常仅需 500ms~1s），一次性救回对话！

---

## 三、设计原则

1. **不可变事实原则 (Immutable Facts)**：
   - 外部业务接口返回的数据是客观事实，只要工具未报错且数据有效，严禁在同一会话轮次内重复调用相同参数的工具。
2. **精准纠偏原则 (Targeted Prompting)**：
   - 纠错指令必须针对具体检测出的缺陷类型定制（例如：“检测到上一轮未按约定输出卡片占位符，请基于已有工具数据直接补齐占位符”），杜绝空泛无目标的“重新生成”。
3. **单轮熔断原则 (Strict Single-Shot Budget)**：
   - 极速纠错机制只允许执行 **1 次**！若单轮无工具纠错仍然未达标，立即降级走兜底规则话术，严禁陷入自我纠错的无限递归。
4. **工具剥夺原则 (Tool Revocation)**：
   - 在纠错重试请求中，必须显式传递 `tools=None` 或空的工具定义列表，彻底防止模型在重试时因困惑而二次触发未预期的新工具调用。

---

## 四、推荐实现方式

### 1. 架构流转图

```mermaid
sequenceDiagram
    autonumber
    participant Runtime as Agent Runtime (Orchestrator)
    participant LLM as 大语言模型 (LLM)
    participant Guard as QualityGuard (质量检验器)
    participant State as Context State (会话上下文)

    Note over Runtime,LLM: 正常 ReAct 循环阶段
    Runtime->>LLM: Step 1: 推理并触发工具调用
    LLM-->>Runtime: ToolCall: query_product_price(...)
    Runtime->>Runtime: 执行业务工具，获得准确结果
    Runtime->>State: 追加 ToolCallBlock 与 ToolResultBlock
    Runtime->>LLM: Step 2: 携带工具数据生成最终回复
    LLM-->>Runtime: 返回 TextBlock: "为您查到价格，但未输出任何卡片"

    Note over Runtime,Guard: 质量质检与极速自愈阶段
    Runtime->>Guard: evaluate(reply_text, expected_context)
    
    alt 质量合格 (Quality Pass)
        Guard-->>Runtime: PASS -> 正常推流输出给用户
    else 发现缺陷 (Quality Fail: missing_card_placeholder)
        Guard-->>Runtime: FAIL (reason="missing_card_placeholder")
        
        Note over Runtime,State: 关键操作：冻结上下文，切除缺陷文本！
        Runtime->>State: clone_state() 并剔除末尾生成的 TextBlock
        Note over State: 保留前面的 SystemPrompt, UserQuery, ToolCall, ToolResult!
        
        Runtime->>Runtime: 注入精准纠偏 Prompt: "必须输出 [(card_0:营销文案)]"
        
        Note over Runtime,LLM: 关键操作：tools=None，剥夺工具调用权！
        Runtime->>LLM: POST /chat/completions (messages=retry_messages, tools=None)
        
        LLM-->>Runtime: 返回修复后的 TextBlock: "为您核算到底价：[(card_0:限时直降)]，欢迎咨询"
        
        Runtime->>Guard: 二次校验 (Secondary Check)
        alt 修复成功
            Runtime-->>Runtime: 采纳修复后的文本推流
        else 仍未修复
            Runtime-->>Runtime: 熔断降级 -> 输出安全兜底文案
        end
    end
```

### 2. 生产级 Python 自愈模块与状态图实现模版

采用类似状态图（Graph）思想封装为独立的 `AgentQualityGuard`，告别千行闭包与全局变量污染：

```python
"""
agent_quality_guard.py
高质量 Agent 响应自愈拦截器
"""
from dataclasses import dataclass
from typing import List, Dict, Any, Optional, Callable
import copy
import re

@dataclass
class QualityCheckResult:
    is_valid: bool
    defect_type: Optional[str] = None
    remedy_instruction: Optional[str] = None

class AgentQualityGuard:
    """
    Agent 质量守卫与极速自愈器
    """
    FORBIDDEN_TECH_TERMS = [
        "接口未返回", "数据库未查到", "系统异常", "NULL", "undefined",
        "API错误", "JSON解析失败", "后端服务", "Internal Error"
    ]

    def __init__(
        self,
        min_length: int = 6,
        card_required_tools: Optional[List[str]] = None,
        llm_caller: Optional[Callable] = None
    ):
        self.min_length = min_length
        self.card_required_tools = card_required_tools or ["query_buy_car_price", "query_product_detail"]
        self.llm_caller = llm_caller  # 底层无工具的大模型调用函数

    def inspect(self, reply_text: str, executed_tools: List[str]) -> QualityCheckResult:
        """
        全面检测大模型回复文本的质量缺陷
        """
        stripped = reply_text.strip()

        # 缺陷 1：文本极度过短或乱码
        if len(stripped) < self.min_length:
            return QualityCheckResult(
                is_valid=False,
                defect_type="too_short",
                remedy_instruction="你的上一轮回复内容过短或不完整。请基于已有的工具查询结果，以热情、专业的顾问口吻给出完整详尽的回答。"
            )

        # 缺陷 2：泄露技术性敏感词汇
        for term in self.FORBIDDEN_TECH_TERMS:
            if term in stripped:
                return QualityCheckResult(
                    is_valid=False,
                    defect_type="tech_terms_leak",
                    remedy_instruction=f"严禁在回答中向用户提及「{term}」等内部技术或系统实现术语！请改用通俗易懂、诚恳得体的业务口吻向用户说明情况。"
                )

        # 缺陷 3：执行了卡片类工具但漏掉了占位符
        has_card_tool = any(tool in self.card_required_tools for tool in executed_tools)
        has_card_placeholder = bool(re.search(r'\[\([a-zA-Z0-9_]+(?::[^\)\]]*)?\)\]', stripped))

        if has_card_tool and not has_card_placeholder:
            return QualityCheckResult(
                is_valid=False,
                defect_type="missing_card_placeholder",
                remedy_instruction="你已成功查询到底层数据，但在回复正文中遗漏了富媒体卡片占位符！请务必在回答正文中合理位置输出类似 [(card_0:个性化卖点推荐)] 的标记，引导用户查看卡片！"
            )

        return QualityCheckResult(is_valid=True)

    async def fast_remedy(
        self,
        raw_messages: List[Dict[str, Any]],
        remedy_instruction: str
    ) -> Optional[str]:
        """
        核心极速纠偏算法：
        1. 深拷贝保留上下文
        2. 剔除末尾有缺陷的 assistant 纯文本
        3. 注入纠偏 user 指令
        4. 强制 tools=None 进行单轮文本生成
        """
        if not self.llm_caller:
            return None

        # 1. 深拷贝保护原始上下文
        remedy_context = copy.deepcopy(raw_messages)

        # 2. 找到最后一条 assistant 消息并清洗缺陷文本（保留其中的 ToolCall 记录）
        if remedy_context and remedy_context[-1].get("role") == "assistant":
            last_msg = remedy_context[-1]
            # 若消息包含多模态/分块内容，过滤掉文本块，保留 tool_calls
            if "content" in last_msg and isinstance(last_msg["content"], str):
                last_msg["content"] = ""  # 清空缺陷文本

        # 3. 追加针对性的单轮纠错指令
        remedy_context.append({
            "role": "user",
            "content": remedy_instruction
        })

        try:
            # 4. 关键：tools 传递 None 或空列表，剥离工具调用能力！
            remedied_response = await self.llm_caller(
                messages=remedy_context,
                tools=None,
                temperature=0.3  # 纠偏时调低采样温度，提升确定性
            )
            return remedied_response
        except Exception as e:
            # 纠错过程报错不向外抛出致命异常，交由上层降级兜底
            return None
```

---

## 五、常见反模式

### 1. 生产真实踩坑反模式
- **反模式 A：全链路递归重跑 Agent**
  - *后果*：在发生卡片漏标时直接调用 `agent.run()`。不仅多耗费 4 秒，而且由于模型随机性，下一轮可能换了一个新工具调用，产生逻辑混乱；若工具包含写动作，造成数据脏写。
- **反模式 B：纠偏时未剥离 `tools` 参数**
  - *后果*：在给模型注入纠偏 prompt 时，仍传递了完整的工具定义列表。大模型在看到纠偏要求后，误以为前一次查询失败，重新输出了一遍相同的 `ToolCall`，纠偏彻底失败，延迟翻倍。
- **反模式 C：闭包内大量使用 `nonlocal` 共享重试状态**
  - *后果*：在单个长达 800 行的函数体内维护 `retry_count`、`is_retrying`、`temp_buffer`，并发场景或协程切换时极易引发上下文污染，且无法进行独立单测。

### 2. 一般设计风险
- **风险 A：死循环纠偏**：未设硬性计数器，纠偏未通过又触发纠偏。必须严格限定最大纠偏次数为 1。
- **风险 B：纠错指令过长喧宾夺主**：向模型输入上千字的说明性纠错 Prompt，导致模型注意力被分散。指令应控制在 50~100 字内，直指核心动作（如“必须输出占位符”）。

---

## 六、Coding Agent 执行指导

当你在构建 Agent Runtime、中间件或编写对齐业务规范的对话输出模块时，遵循以下指导：

### 1. 架构设计与代码组织
- [ ] 将“质量检测”与“极速自愈”抽离为独立的服务组件（如 `QualityGuard`），严禁将其散落在主推理循环的代码分支中。
- [ ] 确保 Agent 框架的 Message 抽象支持保留 `tool_calls` 和 `tool_results` 的同时剥离 `content`（如 AgentScope 的 `TextBlock` 过滤，或 LangChain 的 `AIMessage(content="", tool_calls=[...])`）。

### 2. 执行自愈前的必备检查
- [ ] **检查工具幂等性**：若已执行的工具列表中包含非幂等写操作工具（如 `create_order`），更要严格采用“冻结上下文 + 禁用 tools”策略，绝对不能触发重新决策。
- [ ] **严格配置 Budget**：纠错操作最大次数必须硬编码为 1（`MAX_RETRY = 1`）。

### 3. 何时向用户确认（Clarification Triggers）
- [ ] 当特定场景要求极低端到端延迟（如语音对讲 Agent，要求延迟 < 800ms）时，向用户确认：“发生格式缺陷时，是优先花费 500ms 进行单轮文本自愈，还是直接下发预设的静态兜底话术？”
- [ ] 与用户确认业务专属的技术敏感词屏蔽清单（如是否需要过滤特定的内部微服务名称或内部代号）。

---

## 七、验证清单 (Verification Checklist)

Coding Agent 在代码审查或实现完成后，自查以下清单：

- [ ] **工具状态隔离验证**：断言在自愈重试的 LLM 请求中，历史工具调用的入参和返回值完整存在于 Message History 中，没有被意外清空。
- [ ] **Tools 剥离验证**：断言发往 LLM 的 Payload 中，`tools` 参数为 `None` 或不存在，大模型无法在此轮返回 `tool_calls`。
- [ ] **延迟表现验证**：对比全量重跑（耗时 > 3000ms）与单轮极速重试（耗时 < 1000ms），验证自愈链路的时延指标。
- [ ] **熔断机制验证**：模拟模型在纠偏后依然返回缺陷文本（如依然不含卡片），系统是否能够优雅 fallback 至默认兜底文案，而不会崩溃或发生死循环？
- [ ] **并发安全验证**：并发发起 10 个触发纠错的会话，验证各请求间的深拷贝上下文完全隔离，无变量交叉污染。

---

## 八、来源与依据

- **原始文档依据**：
  - `05-Agent内部执行机制.md` (第五节)：单轮极速纠错机制与 `_check_reply_quality` 源码实现。
  - `11-核心架构设计与工程实践.md` (第 2.5 节)：质量缺陷单轮无工具重试模式与收益剖析。
  - `12-值得学习与迁移的技术实现.md` (第 2.2 节)：生产级 Agent 单轮极速纠错模版。
  - `13-技术债务与架构改进建议.md` (第 1.3 节)：800 行面向过程上帝闭包的技术债务反思与重构建议。
- **经验属性**：
  - **已验证经验**：在日均几十万对话量的生产环境实证，该机制能以极小的 500ms~1s 延迟代价救回 95% 以上因模型幻觉丢失卡片或输出乱码的缺陷对话。
  - **升维改造**：将原代码中深嵌在 Web 路由巨型闭包内的面向过程逻辑，抽象为**解耦的状态图条件自愈组件（AgentQualityGuard）**，兼顾高可用性与代码可维护性。
