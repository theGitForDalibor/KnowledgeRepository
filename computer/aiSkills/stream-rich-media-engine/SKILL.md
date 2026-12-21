---
name: stream-rich-media-engine
domain: ai-agent
description: "AI Agent 流式交互中的富媒体组件生成与有限状态机（FSM）解析引擎规范。规避大模型直接生成嵌套 JSON 导致的格式损坏，通过轻量占位符与流式词法分析器实现高保真卡片渲染。"
version: 1.1.0
tags:
  - streaming
  - generative-ui
  - fsm
  - rich-media
  - card-engine
target_stack:
  - Python 3.10+
  - TypeScript / Node.js
  - Spring Boot / WebFlux
---

# Skill: stream-rich-media-engine (流式富媒体组件与有限状态机解析引擎)

## 一、Skill 基本信息

- **适用场景**：AI 对话系统、智能客服、销售助手等需要向用户流式返回文本同时穿插渲染图表、表单、商品卡片、按钮等富媒体组件（Generative UI）的交互系统。
- **解决的问题**：
  1. 大语言模型直接流式生成包含复杂嵌套结构、图片 URL 和交互 Action 的 2KB+ JSON 字符串时，语法破坏率高达 15% 以上。
  2. 流式 Token 逐字吐出时，组件标记极易被切分在两个不同的网络 Chunk 中（如 `[(` 与 `card_0)]` 跨包），导致朴素的正则表达式失效或产生严重截断漏判。
  3. 静态业务数据（如官方底价、库存编号）与 AI 动态生成的个性化营销导语（如“到店享限时直降”）难以低成本、高保真地动态融合。
- **关键词**：`Stream Parsing`, `Finite State Machine (FSM)`, `Rich Media Card`, `Generative UI`, `Sliding Window Buffer`, `Token Chunking`

---

## 二、核心工程知识

### 1. 为什么坚决不要让大模型直接流式生成复杂 JSON？
让大模型直接生成富媒体 JSON 是新手开发最易犯的严重错误。
- **Token 浪费**：大模型必须花费大量 Token 逐字输出 `{"type": "product_card", "style": {"borderRadius": 8...}}` 等静态样式代码，显著增加生成延迟（TTFT）与推理成本。
- **脆弱性极高**：在流式输出中，若用户网络偶发断流，或者模型在长文本生成尾部出现微小幻觉（如少了一个闭合的 `}` 或转义引号错误），整个前端 JSON 解析器将直接抛出语法异常，导致整张卡片完全白屏崩溃。
- **职责错位**：确定性的业务数据（如数据库中的商品价格、优惠券 ID）应当由后端业务微服务保证 100% 准确，大模型的长项在于**自然语言导语生成与意图决策**，而非充当静态数据搬运工。

### 2. 占位符驱动模式 (Marker Pattern) vs. 工具直接驱动模式 (Tool-Direct Generative UI)
业界目前存在两种主流的高可靠富媒体渲染范式：

| 维度 | 占位符驱动模式 (Marker Pattern) | 工具直接驱动模式 (Tool-Direct Generative UI) |
|---|---|---|
| **核心机制** | 工具执行后将结构化数据暂存至缓存；模型在自然语言流中输出轻量标记 `[(card_0:营销导语)]`；网关/解析器在流式传输中拦截并融合替换。 | 工具调用（Tool Call）直接返回 UI 组件元数据，前端通过专有数据流（如 Vercel AI SDK Data Stream）独立渲染组件。 |
| **排版灵活性** | **极高**。AI 可精确决定卡片出现在回答的哪一段话之后（如“先分析两款车区别 -> 插入对比卡片 -> 继续总结”）。 | **中等**。组件通常挂载在消息底部或工具调用栏，难以精准穿插在自然语言文本的特定句子之间。 |
| **动态语义赋能** | **极强**。AI 可以针对当前上下文为卡片动态注入个性化副标题、推荐理由。 | **较弱**。卡片内容主要来源于工具返回的静态字典，较少经过二次语言润色。 |
| **选型建议** | **当交互要求图文自然穿插、卡片需要动态 AI 文案时，首选占位符模式。** | 当卡片仅作为工具执行的确定性结果附带展示时，首选工具直接驱动模式。 |

---

## 三、设计原则

1. **确定性与随机性彻底解耦原则**：
   - 确定性的数据结构体（ID、价格、链接、样式模板）由业务服务/工具直接生成并暂存（如 Redis），大模型只接触轻量标识符。
   - 大模型仅负责输出占位符与动态上下文文案，严禁让大模型拼装或修改底层字段格式。
2. **流式防御式缓冲原则 (Streaming Defensive Buffering)**：
   - 流式解析器在遇到不完整的前缀标记（如 `[(`）时，必须将疑似部分保留在缓冲区，绝不能将内部未闭合的占位符碎片泄露给前端真实用户。
3. **清洗与降级容错原则**：
   - 当流式结束（EOF / Flush）时，若缓冲区存在未闭合的损坏标记或大模型编造的非法占位符，解析器必须执行正则剥离清洗，退化为纯文本输出，坚决杜绝原始控制代码泄露给用户界面。
4. **两阶段会话级频控与同请求防穿透原则 (Two-Phase Card Frequency Control)**：
   - 在多轮连续对话中，同类交互卡片严禁在冷却窗口内重复刷屏，且必须拆分为两阶段原子执行：
     - **阶段一（调用前 `peek` + 拦截标记）**：构建组件前通过原子脚本试探计数；命中拦截时更新冷却计数并在单次请求上下文记录已拦截指纹，防止大模型在同一次请求内反复重试强行“顶过阈值”穿透频控。
     - **阶段二（占位符渲染替换时 `commit`）**：组件接口返回成功时不急于扣减配额，只有当流式词法器真正将该占位符替换并输出给客户端时才正式落账，杜绝“取卡成功但模型回复最终未引用占位符”造成的配额浪费。
5. **算法实验因果归因原则 (Causal Inference via Recursive Injection)**：
   - 在富媒体卡片下发前，拦截器应递归遍历卡片 JSON 树，确定性注入当前用户命中的 AB 实验分流参数（如 `{test_id}-{version}`），确保前端用户点击卡片行为能精确反哺算法模型调优与转化分析。
6. **客户端版本与多端平台兼容协商原则 (Version & Platform Negotiation with Fail-Open)**：
   - 在向远程服务请求富媒体卡片数据前，必须依据组件配置的版本区间（`[startVersion, endVersion]`）与平台白名单（如 iOS / Android / Harmony / Web H5）进行兼容性校验；若客户端元信息缺失（如老版本未上报或未知终端），应采用 **Fail-Open 放行原则**，确保兼容性拦截不误杀存量基础流量。对于**云端热更新容器（如小程序 `appSource=weapp`）**，因模板随云端即时生效、无原生旧包白屏包袱，可按白名单跳过语义版本号拦截。
7. **强确定性场景绕过 LLM 直出与卡文同源防幻觉原则 (Direct Card SSE & Single-Source Copy)**：
   - 对于表单提交后的结果卡等强确定性场景，网关应提供**绕过 LLM 的 SSE 直出旁路**，复用既有卡片策略工厂并支持双向帧序控制（`isCardBeforeText()`）：普通引导/表单卡保持「先文后卡」；重型数据结果卡采用「**先卡抢占首屏，再基于同一份 `cardData` 同源生成分析 Markdown**」，从根源杜绝“卡片数字与文字结论打架”。
8. **多源并发扇出、壳卡保底与出口双层埋点兜底原则 (Fan-out Skeleton Card & Dual-Layer Tracking)**：
   - 多数据源聚合卡片须使用**独立隔离线程池**并行发起 `CompletableFuture`，单源失败单次重试、总超时后 `getNow(null)` 局部置空，核心身份反查失败自动降级输出**“壳卡（Skeleton Card）”**而非白屏报错；
   - 在消息序列化出口处设立**双层 AOP 埋点兜底**（主兜底利用回调上下文补全商户/租户参数，次兜底覆盖 MQ 异步推卡等无上下文链路，通过判重防重复注入且异常静默回退原卡片）。

---

## 四、推荐实现方式

### 1. 架构流转图

```mermaid
flowchart TD
    subgraph Tool_Execution ["1. 工具执行与数据暂存"]
        AgentRuntime["Agent 执行业务工具<br/>(query_product / calculate_price)"]
        BizService["业务微服务构建结构化卡片 DTO"]
        Cache[("Redis / 内存暂存<br/>key: card:{msg_id}:{marker_id}")]
        
        AgentRuntime --> BizService
        BizService -->|写入完整卡片JSON| Cache
        BizService -->|返回占位符契约| AgentRuntime
    end

    subgraph LLM_Generation ["2. 模型流式推理"]
        LLM["大语言模型"]
        LLMStream["流式输出自然语言片段<br/>'为您核算好价格：[(card_0:到店享直降)] 欢迎到店'"]
        AgentRuntime --> LLM
        LLM --> LLMStream
    end

    subgraph FSM_Engine ["3. 流式有限状态机解析器 (Streaming FSM)"]
        direction TB
        FSM["StreamingCardLexer (逐字符/滑动窗口状态机)"]
        StateNormal["状态: TEXT (纯文本累加)"]
        StatePotential["状态: MAYBE_MARKER (遇到 '[(' 暂停下发)"]
        StateInMarker["状态: PARSING_MARKER (提取 id 与 ai_desc)"]
        
        LLMStream --> FSM
        FSM --> StateNormal
        FSM --> StatePotential
        FSM --> StateInMarker
    end

    subgraph Assembly_And_Output ["4. 融合与多通道输出"]
        FSM -->|"输出纯文本事件"| StreamOutText["SSE stage: response (自然语言)"]
        FSM -->|"触发卡片识别"| FetchCache["根据 marker_id 读取 Cache"]
        FetchCache --> DynamicMerge["将 dynamic_desc 注入卡片标题"]
        DynamicMerge -->|"输出卡片事件"| StreamOutCard["SSE stage: card (结构化组件)"]
    end
```

### 2. 生产级 Python 流式状态机解析器实现模版

采用有限状态机（FSM）思想，彻底规避脆弱的 Ad-hoc 正则截断：

```python
"""
stream_rich_media_lexer.py
工业级流式富媒体组件有限状态机解析引擎
"""
from enum import Enum, auto
from typing import List, Tuple, Optional
import re

class LexerState(Enum):
    TEXT = auto()          # 正常纯文本流输出状态
    SEEKING_OPEN = auto()  # 遇到 '['，等待确定是否为 '[('
    IN_MARKER = auto()     # 处于占位符内部 '[('，正在提取内部内容
    SEEKING_CLOSE = auto() # 遇到 ')'，等待确定是否为 ')]'

class StreamingCardLexer:
    """
    通用流式富媒体占位符词法分析器
    占位符规范语法: [([id]:[optional_dynamic_desc])]
    例如:
      [(card_0)]
      [(card_0:限时直降2.5万元)]
      [(chart_trend:近半年走势)]
    """
    START_TOKEN = "[("
    END_TOKEN = ")]"

    def __init__(self):
        self._state = LexerState.TEXT
        self._buffer: List[str] = []
        self._marker_content: List[str] = []

    def feed(self, chunk: str) -> List[Tuple[str, str, Optional[str]]]:
        """
        向状态机喂入新的 chunk Token
        返回事件元组列表: [(event_type, payload, optional_dynamic_desc)]
        event_type 取值: "text" | "card"
        """
        events: List[Tuple[str, str, Optional[str]]] = []
        text_accumulator: List[str] = []

        def flush_text():
            if text_accumulator:
                events.append(("text", "".join(text_accumulator), None))
                text_accumulator.clear()

        i = 0
        n = len(chunk)
        while i < n:
            char = chunk[i]

            if self._state == LexerState.TEXT:
                if char == '[':
                    self._state = LexerState.SEEKING_OPEN
                    self._buffer.append(char)
                else:
                    text_accumulator.append(char)

            elif self._state == LexerState.SEEKING_OPEN:
                if char == '(':
                    # 成功命中起始符 '[('，切换至标记提取状态
                    flush_text()
                    self._state = LexerState.IN_MARKER
                    self._buffer.clear()
                    self._marker_content.clear()
                else:
                    # 只是普通的中括号（如 '[2024款]'），回滚退化为纯文本
                    text_accumulator.extend(self._buffer)
                    self._buffer.clear()
                    self._state = LexerState.TEXT
                    continue  # 重新评估当前字符

            elif self._state == LexerState.IN_MARKER:
                if char == ')':
                    self._state = LexerState.SEEKING_CLOSE
                    self._buffer.append(char)
                elif char == '\n' or len(self._marker_content) > 120:
                    # 异常：标记内部不允许出现跨行，或者长度超过阈值，判定为损坏标记，退化输出
                    text_accumulator.append(self.START_TOKEN)
                    text_accumulator.extend(self._marker_content)
                    text_accumulator.append(char)
                    self._marker_content.clear()
                    self._buffer.clear()
                    self._state = LexerState.TEXT
                else:
                    self._marker_content.append(char)

            elif self._state == LexerState.SEEKING_CLOSE:
                if char == ']':
                    # 成功闭合 ')]'，提取 marker_id 与 dynamic_desc
                    full_content = "".join(self._marker_content).strip()
                    marker_id, dynamic_desc = self._parse_marker_content(full_content)
                    events.append(("card", marker_id, dynamic_desc))
                    self._marker_content.clear()
                    self._buffer.clear()
                    self._state = LexerState.TEXT
                else:
                    # 只是普通的 ')'，非 ')]'，继续作为标记内容累加
                    self._marker_content.extend(self._buffer)
                    self._buffer.clear()
                    self._state = LexerState.IN_MARKER
                    continue

            i += 1

        flush_text()
        return events

    def flush(self) -> List[Tuple[str, str, Optional[str]]]:
        """流结束时清空并安全释放所有剩余缓冲区"""
        events: List[Tuple[str, str, Optional[str]]] = []
        leftover: List[str] = []

        if self._state == LexerState.SEEKING_OPEN:
            leftover.extend(self._buffer)
        elif self._state in (LexerState.IN_MARKER, LexerState.SEEKING_CLOSE):
            # 未正常闭合的非法占位符：采用安全降级策略，剔除控制字符，不让垃圾代码裸露
            broken_raw = self.START_TOKEN + "".join(self._marker_content) + "".join(self._buffer)
            clean_text = re.sub(r'\[\([a-zA-Z0-9_:]*', '', broken_raw)
            if clean_text:
                leftover.append(clean_text)

        self._state = LexerState.TEXT
        self._buffer.clear()
        self._marker_content.clear()

        if leftover:
            events.append(("text", "".join(leftover), None))
        return events

    @staticmethod
    def _parse_marker_content(content: str) -> Tuple[str, Optional[str]]:
        if ":" in content:
            marker_id, desc = content.split(":", 1)
            return marker_id.strip(), desc.strip()
        return content.strip(), None
```

### 3. 高阶模式：全链路算法 AB 实验穿透与卡片递归埋点注入

为了衡量新模型、新 Prompt 策略对真实业务转化率（CVR）的提升，卡片在最终组装发送给端上前，需自动递归注入用户所命中的 AB 实验标识，避免模型生成内容不可靠导致的埋点丢失：

```python
def inject_abtest_to_card(card_data: dict, test_id: str, version: str) -> None:
    """递归遍历卡片 JSON，定位所有 abTestInfo 槽位并规范化追加"""
    if not test_id or not version:
        return
    abtest_info = f"{test_id}-{version}"
    _recursive_inject(card_data, abtest_info)

def _recursive_inject(obj: Any, abtest_info: str) -> bool:
    injected = False
    if isinstance(obj, dict):
        for key, val in obj.items():
            if key == "abTestInfo":
                if not val:
                    obj[key] = abtest_info
                else:
                    parts = str(val).split(",")
                    if abtest_info not in parts:
                        parts.append(abtest_info)
                        obj[key] = ",".join(parts)
                injected = True
            elif isinstance(val, (dict, list)):
                injected = _recursive_inject(val, abtest_info) or injected
    elif isinstance(obj, list):
        for item in obj:
            if isinstance(item, (dict, list)):
                injected = _recursive_inject(item, abtest_info) or injected
    return injected
```

### 4. 高阶模式：网关确定性双向帧序 SSE 直出与多源扇出壳卡降级（Java / Spring Boot 模版）

```java
// 1. 支持双向帧序与同源文案的卡片策略接口
public interface StreamCardStrategy {
    Result<Map<String, Object>> queryCard(CardQueryRequest req);
    default String buildStreamText(Object cardData) { return ""; }
    /** false=先文后卡（引导卡）；true=先卡后文（重数据结果卡） */
    default boolean isCardBeforeText() { return false; }
}

// 2. 多源并发扇出 + 总超时局部降级 + 壳卡保底
public Result<Map<String, Object>> queryResultCard(CardQueryRequest req) {
    // 核心身份反查失败不报错，走壳卡路径（基础占位结构）
    ItemIdentity identity = resolveIdentityOrNull(req.getItemId());
    CompletableFuture<PriceInfo> priceF = supplyAsyncSafe(() -> withRetryOnce(() -> priceClient.query(identity)));
    CompletableFuture<RankInfo> rankF = supplyAsyncSafe(() -> withRetryOnce(() -> rankClient.query(identity)));
    CompletableFuture<TrendInfo> trendF = supplyAsyncSafe(() -> withRetryOnce(() -> trendClient.query(identity)));
    try {
        CompletableFuture.allOf(priceF, rankF, trendF).get(3000, TimeUnit.MILLISECONDS);
    } catch (TimeoutException e) {
        log.warn("card fan-out timeout, partial degrade enabled, reqId={}", req.getReqId());
    }
    priceF.cancel(false); rankF.cancel(false); trendF.cancel(false);
    Map<String, Object> cardData = assembleWithFallback(identity, priceF.getNow(null), rankF.getNow(null), trendF.getNow(null));
    return Result.success(Map.of("cardType", req.getCardType(), "cardData", cardData));
}

// 3. 双向帧序写出（同源 cardData 生成分析 Markdown，杜绝数字打架）
if (strategy.isCardBeforeText()) {
    String analysisMd = strategy.buildStreamText(cardResult.getData().get("cardData"));
    writeSseEvent(outputStream, "card", cardJson);
    if (!analysisMd.isBlank()) {
        writeSseEvent(outputStream, "response", analysisMd);
    }
} else {
    String guideText = strategy.buildStreamText(cardResult.getData().get("cardData"));
    if (!guideText.isBlank()) {
        writeSseEvent(outputStream, "response", guideText);
    }
    writeSseEvent(outputStream, "card", cardJson);
}
writeRawFrame(outputStream, "[DONE]");
```

---

## 五、常见反模式

### 1. 生产真实踩坑反模式
- **反模式 A：让大模型流式吐出整包 JSON 卡片**
  - *后果*：遇到网络抖动或模型幻觉导致单个引号未闭合，整个前端卡片解析抛出 `SyntaxError`，白屏率高达 15% 以上。
- **反模式 B：跨 Chunk 截断直接使用单次正则 `re.findall`**
  - *后果*：网络传输切片将 `[(` 切分在 Chunk 1，`card_0)]` 切分在 Chunk 2。单次正则表达式无法匹配，导致占位符被当作纯文本直接推给用户，端侧用户界面直接看到生硬的 `[(card_0)]` 字符串代码。
- **反模式 C：流式结束时不进行 Clean Flush**
  - *后果*：模型被强制中断或提前停止时，缓冲区残留 `[(card_0`。如果不做清洗直接 dump，用户界面末尾会残留破碎乱码。

### 2. 一般设计风险
- **风险 A：卡片无序泛滥下发或“未展示先扣额度”**：用户每问一句话都弹出同张卡片会引发刷屏；而若在工具取卡成功瞬间直接扣频控，遇到模型后续文本忘写占位符会冤枉耗尽配额，若拦截递增计数未做单请求去重还会被同轮重试顶过阈值。必须落实“调用前 `peek` + 同请求拦截防重 + 占位符渲染替换时 `commit`”两阶段频控。
- **风险 B：静态与动态数据冲突**：大模型生成的 `dynamic_desc` 直接覆盖了业务工具返回的核心数据（如覆盖了原价）。必须限定动态文案仅能注入卡片的非核心展示字段（如宣传副标题、推荐理由标签）。
- **风险 C：新版富媒体组件缺少多端版本准入与 Fail-Open 兜底**：向不支持新样式的老旧客户端或不支持该组件类型的平台强行下发高版本卡片导致端侧白屏崩溃；或者客户端未上报版本元信息时直接一刀切拦截造成正常流量无法出卡。
- **风险 D：重数据结果卡与分析文字双源生成导致数据冲突**：卡片走后端 RPC 取值、分析文字却让大模型自由复述，极易出现数字不一致；且聚合多个下游数据源时若缺少单源降级与“壳卡”保底，任一非核心依赖超时都会引发整卡白屏。
- **风险 E：非主回调链路推卡遗漏埋点**：MQ 异步推卡或网关直出卡绕过了 `/getcard` 主切面，导致报表转化漏统计；应在序列化出口加双层 AOP 判重兜底。

---

## 六、Coding Agent 执行指导

当用户要求你在对话系统或 Agent 中实现富媒体渲染、卡片下发或 Generative UI 时，严格遵循以下步骤：

### 1. 开发前检查 (Pre-check)
- [ ] 检查当前前端 UI 是否支持独立的结构化事件协议（如 SSE 多 Stage 分发：`stage: response` 与 `stage: card`）。
- [ ] 检查卡片是否需要在文本中精确排版。若需要精准穿插在文本段落间，采用本 Skill 推荐的「占位符 + FSM 解析器」模式；若卡片始终附在消息末尾，采用「Tool 调用直接返回卡片元数据」模式。

### 2. 需求分析与契约设计
- [ ] 定义占位符格式（统一推荐使用 `[(component_type_index:dynamic_desc)]`，绝不要使用常见的 Markdown 链接语法 `[card](url)` 以免产生混淆）。
- [ ] 严禁在 System Prompt 中让大模型直接输出业务卡片复杂 JSON。仅需告知大模型：“当调用工具获取数据后，请在回答合适位置输出 `[(card_0:个性化推荐文案)]` 引导用户阅读”。

### 3. 代码组织与实现约束
- [ ] 将流式词法分析器独立封装为 `StreamingCardLexer`（或相应语言的 Lexer 类），**严禁在 Web 路由闭包中直接写带有 global/nonlocal 标志的复杂 if-else**。
- [ ] 接入层在流式消费时，遇到 `event_type == "card"`，从缓存中检索原始数据，动态填入 `dynamic_desc`，并封装为标准的卡片事件发送给客户端。
- [ ] **落实两阶段频控与版本准入**：取卡前执行 `peek` 校验（叠加请求级拦截集合去重）以及 `[startVersion, endVersion]` + 平台白名单校验（元信息缺失时 fail-open），仅当占位符真实替换并下发时才执行频控配额 `commit`。
- [ ] 必须在流式结束的 `finally` 块中显式调用 `lexer.flush()`，并调用 `clean_stream_text()` 确保没有未闭合标记泄露。

### 4. 必须向用户确认的场景 (Clarification Triggers)
- [ ] 若端侧 IM 平台或客户端不支持多 Stage 事件分离协议（即仅支持单条纯文本），必须向用户确认：“当前客户端是否支持渲染独立卡片，还是需要将卡片降级为 Markdown 表格或富文本呈现？”
- [ ] 若业务场景存在高频多轮连续咨询，必须与用户确认同类卡片的展示频控策略（默认建议：相同卡片类型在 2 轮内不重复出现）。

---

## 七、验证清单 (Verification Checklist)

Coding Agent 在完成代码编写后，必须逐项自检：

- [ ] **跨包截断测试**：模拟 Token 流将 `[(`、`card_0`、`)]` 拆分成 3 个独立 chunk 输入，Lexer 是否能正确识别并输出一次完整的 `card` 事件？
- [ ] **普通括号干扰测试**：输入含有普通中括号的自然语言（如 `"推荐【2024款】车型 (配置丰富)"`），Lexer 是否能将其作为普通文本正确输出，而不发生误判吞字？
- [ ] **未闭合损坏测试**：模拟流在 `[(card_0` 处突然中断，调用 `flush()` 后，是否安全剥离了损坏标记，没有向最终文本输出生硬的控制代码？
- [ ] **超长非法输入保护**：输入 `[(` 后连续输入 500 个字符且不包含闭合符，解析器是否有最大长度阈值保护并安全降级？
- [ ] **动态文案注入边界**：验证大模型生成的 `dynamic_desc` 包含冒号、特殊符号时，解析器是否能安全处理而不抛出数组越界异常？
- [ ] **两阶段频控与防重试击穿测试**：模拟模型取卡成功但最终回答漏写占位符，确认频控计数未被误扣；模拟被频控拦截后模型同轮反复重试调用取卡工具，确认依然被拦截且计数只推进一次。
- [ ] **多端版本区间与 Fail-Open 测试**：模拟低版本客户端与非白名单平台请求高版本组件，确认被正确拦截过滤；模拟客户端未传 `version`/`deviceType` 时，确认 fail-open 正常放行；模拟云端热更新容器（如小程序 `appSource=weapp`）确认按白名单跳过语义版本拦截。
- [ ] **双向帧序与卡文同源测试**：验证 `isCardBeforeText=true` 的结果卡严格先推 `card` 帧再推 `response` 帧，且分析文字中的关键数字直接源自 `cardData` 同源渲染。
- [ ] **扇出部分超时与壳卡保底测试**：模拟 1 路非核心数据源超时超过 3s，断言整张卡片仍在超时上限内正常返回其余字段；模拟核心身份反查返回 null，断言降级输出壳卡而不抛 500 报错。
- [ ] **出口双层埋点兜底测试**：模拟无回调上下文的异步推卡路径，断言序列化切面正确补齐 `analytics` 锚点且异常时静默回退原卡片。

---

## 八、来源与依据

- **原始文档依据**：
  - `07-卡片获取构建与返回机制.md`：核心业务卡片模型、占位符语法设计、Redis 暂存键设计规范。
  - `11-核心架构设计与工程实践.md` (第 1.3 节)：滑动窗口流式占位符拦截与替换模式的工程收益。
  - `12-值得学习与迁移的技术实现.md` (第 2.1 节)：流式占位符解析通用 Python 模版。
  - `appendices/02-event-protocol-reference.md` (第 2.3 节)：`stage: card` 结构化事件协议规范。
  - `19-主动式Agent、流式直出卡片与离线预计算架构演进.md`（第三节）：网关直出 SSE 双向帧序控制、六路并发扇出壳卡降级、双层 AOP 埋点兜底与小程序版本豁免策略。
- **经验属性**：
  - **已验证经验**：占位符替代重度 JSON 流式输出可将卡片生成成功率从 85% 提升至 99.9% 以上；滑动窗口缓冲可有效避免跨包漏判。
  - **升维改造**：原项目的简单正则匹配在边缘场景存在风险，本 Skill 升维为**基于状态机的有限流式词法分析器（FSM Lexer）**，具备更强的容错性与跨语言通用性。
