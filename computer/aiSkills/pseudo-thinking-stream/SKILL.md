---
name: pseudo-thinking-stream
domain: ai-agent
description: "AI Agent 业务级思考进度状态机与乱序防御流式协议规范。破除裸露大模型底层原生思维链的安全与体验风险，通过 4 步业务状态推进、10s 长耗时保活心跳、指纹去重以及原子复合时序协议，彻底根治用户等待焦虑与移动端气泡倒挂问题。"
version: 1.1.0
tags:
  - streaming
  - sse
  - thinking-state-machine
  - anti-inversion
  - event-protocol
target_stack:
  - Java / Spring Boot / WebFlux
  - Python (FastAPI / Flask)
  - TypeScript (Node.js)
---

# Skill: pseudo-thinking-stream (业务级思考进度状态机与乱序防御流式协议)

## 一、Skill 基本信息

- **适用场景**：企业级生产客服、销售顾问、多 Agent 协作工作流等需要向终端用户呈现流式交互过程，同时后端涉及长耗时工具调用的系统。
- **解决的问题**：
  1. **原生思维链泄密与体验粗糙**：大模型原生的 Chain-of-Thought (CoT) Token（如 DeepSeek-R1、o1 的 `<think>` 标签内容）包含内部 Prompt 指令、数据库 Schema、敏感业务参数及模型自我质疑的生硬语句，直接暴露给终端客户存在合规越狱与差评风险。
  2. **网络空闲超时中断**：模型在深度推理或多工具聚合时存在数秒静默期，缺少保活机制极易导致反向代理（如 Nginx、ALB、API 网关）切断空闲 TCP 连接。
  3. **移动端气泡倒挂灾难**：在分布式网络下，思考进度消息与最终文本回复分别异步下发，因网络抖动与数据库落库时间戳微小差异，经常导致端侧界面上“已完成思考”的气泡错误渲染在“最终回答”正下方，造成严重 UI 乱序。
- **关键词**：`Pseudo-Thinking`, `State Machine`, `Heartbeat Rotation`, `Anti-Inversion`, `Atomic Composite Protocol`, `Fingerprint Deduplication`

---

## 二、核心工程知识

### 1. 破除误区：为什么企业生产系统应优先使用“业务级思考状态机”？
大模型深度思考虽然强大，但在面对终端客户的商业化场景中，必须严格区分：
- **模型原生思维链 (Model-Native CoT)**：大模型逐 Token 生成的内部推理推导。适合开发者调试、复杂数理逻辑求解。但在商业客服中，可能暴露内部底价策略（如“正在分析该用户是否容易被说服...”），严禁裸露。
- **业务级思考状态机 (Pseudo-Thinking State Machine)**：由业务编排层驱动的、结构化、进度化的“用户友好交互态状态机”。它将复杂的后台工具调用翻译为通俗的业务语言（如“正在核算当地门店补贴…”）。

**核心工程收益**：
1. **安全性与确定性**：100% 杜绝敏感业务指令与模型自言自语外泄。无论底层更换为 Qwen、DeepSeek 还是 GPT-4，前端看到的事件结构与文案风格永远统一。
2. **消解等待焦虑 (TTFT)**：在请求到达后 100ms 内立即推流首个状态（“正在理解您的问题…”），提供极佳的首字体感。
3. **解释 Agent 行动**：向用户透明展示“AI 正在做什么”，大幅增加用户对系统可靠性的信任度。

### 2. 状态机的四阶段生命周期与心跳保活模型

```text
[阶段 1: 理解 (understand)] ──> [阶段 2: 工具执行 (tool)*] ──> [阶段 3: 资料整理 (organize)] ──> [阶段 4: 完成态 (completed)]
       (status=start)                (status=running)                  (status=running)                   (status=completed)
       首包直出 ~100ms              映射业务工具单行文案               10秒心跳交替轮换文案               暂存并原子化下发
```

- **阶段 1：理解阶段 (`understand`)**：首包直出，状态为 `start`。
- **阶段 2：工具执行阶段 (`tool`)**：捕获 Agent 的 `ToolCallStart` 事件，通过字典将内部函数名（如 `queryBuyCarPrice`）转译为业务文案（“正在获取最新报价…”），状态为 `running`。
- **阶段 3：答案整理阶段 (`organize`)**：工具执行完毕、模型进入长文本吐出期。启动后台心跳协程，每 10 秒在“正在梳理资料…”与“请耐心等待…”之间交替轮换，防止空闲断流。
- **阶段 4：完成阶段 (`completed`)**：推理与流式全量结束，产出状态为 `completed` 的终态思考块。

---

## 三、设计原则

1. **白盒转译原则 (White-Box Translation)**：
   - 内部代码名、SQL 语句、JSON-RPC 入参出参绝对不能作为思考内容暴露；必须建立确定性的映射字典，将技术动作转译为用户易懂的单行状态短语。
2. **指纹去重原则 (Fingerprint Deduplication)**：
   - 消费端接收流式事件时，必须基于 `id|status|text` 计算指纹；若连续收到的事件指纹相同（如心跳重发），坚决丢弃，严禁在前端刷屏产生重复动画。
3. **完成态暂存与原子闭环原则 (Atomic Finalization)**：
   - 在流式传输阶段，**绝对不要**提前将 `status=completed` 的终态消息推入持久化 IM 队列。必须将其暂存在内存中，待流彻底结束时，与最终回答绑定为原子操作进行下发。
4. **拒绝线程阻塞妥协原则 (No Thread.sleep)**：
   - 解决分布式乱序倒挂的根本途径是**升级端侧协议为原子复合包或父子树**。只有在必须对接不可控的陈旧第三方 IM 平台且无其他手段时，才允许使用非阻塞延迟调度，严禁使用阻塞性 `Thread.sleep` 挂起容器线程。
5. **前置过渡话术缓冲与终端型工具差异化放行原则 (Pre-Tool Filler Buffering vs Terminal Tool Flush)**：
   - 在流式 ReAct 循环中，模型决定调用工具前吐出的自然语言碎片应先暂存于前置缓冲区：当随后触发**检索/查询型工具**时，必须整块丢弃前置缓冲区（避免“我先帮您查一下”与后续正式回答割裂拼接）；而当触发**终端展示/富媒体出卡型工具**时，前置文本往往是正式开场正文，必须立即执行 `flush` 保留输出，防止吞字断句。
6. **异步流式端点裸流放行与跨线程缓存/异步生成器显式生命周期原则**：
   - **禁止用缓存包装器拦截 SSE**：Servlet 过滤器严禁用 `ContentCachingResponseWrapper` 包装 `StreamingResponseBody / SseEmitter` 等异步流端点（必须在 `shouldNotFilter` 中显式豁免），并确保响应头携带 `X-Accel-Buffering: no`。
   - **异步写流线程显式管理 `ThreadLocal` 缓存**：脱离原 HTTP 入口线程的异步流回调内，必须手动成对包裹 `beginRequestCache() ... finally { clearRequestCache(); }`，防止缓存失效与线程池复用脏数据串号。
   - **Python 断连异步生成器回收**：同步生成器桥接后台 `asyncio` 事件循环时，关闭 loop 前必须显式执行 `loop.run_until_complete(loop.shutdown_asyncgens())`，回收客户端中途断连遗留的底层流式 HTTP 句柄。

---

## 四、推荐实现方式

### 1. 架构时序图（标准流式与防倒挂闭环）

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Python Agent Service
    participant Rotator as ThinkingRotator (10s心跳)
    participant Gateway as Java Gateway / Proxy
    participant MQ as 消息中心 / IM 平台
    participant Client as 端侧客户端 (App/Web)

    Note over Agent,Gateway: 阶段一：首包即时反馈 (~100ms)
    Agent->>Gateway: SSE think (phase=understand, text="正在理解你的问题…", status="start")
    Gateway->>MQ: 下发在线临时进度 (is_persisted=0)
    MQ->>Client: 渲染动态思考组件动画

    Note over Agent,Gateway: 阶段二：工具执行转译
    Agent->>Gateway: SSE think (phase=tool, text="正在获取最新报价…", status="running")
    Gateway->>Gateway: 指纹去重 (id|status|text)
    Gateway->>MQ: 更新在线临时进度 (is_persisted=0)
    MQ->>Client: 动态切换思考文案

    Note over Agent,Rotator: 阶段三：长文本生成期 (10s心跳轮换)
    Agent->>Rotator: 启动后台轮换保活协程
    loop 每隔 10 秒
        Rotator->>Gateway: SSE think (text="正在梳理资料…") / (text="请耐心等待…")
        Gateway->>Gateway: 刷新 TCP 连接防超时断开 (不产生冗余消息)
    end

    Note over Agent,Gateway: 阶段四：流结束与终态处理
    Rotator->>Rotator: stop() 停止心跳
    Agent->>Gateway: SSE think (text="正在整理答案…", status="completed")
    Agent->>Gateway: SSE response (整包文本答案)
    Agent->>Gateway: SSE [DONE]

    Note over Gateway: 极其关键！识别 completed，严禁立即单独发送！<br/>采用推荐的「原子复合包协议」或「非阻塞调度」
    
    rect rgb(240, 255, 240)
        Note over Gateway,Client: 现代最佳实践：原子复合消息包 (Atomic Compound Message)
        Gateway->>MQ: 发送复合包: {thought_process: "已完成思考...", reply_text: "...", cards: [...]}
        MQ->>Client: 单次推送原子复合包
        Client->>Client: 前端布局引擎天然保证：思考框在上，回答框在下，100% 杜绝倒挂！
    end
```

### 2. 生产级 Python 思考状态机与心跳生成器模版

```python
"""
thinking_engine.py
通用业务级思考状态机与心跳保活引擎
"""
import asyncio
from typing import AsyncGenerator, Optional, Dict

class ThinkingState:
    UNDERSTAND = "understand"
    TOOL = "tool"
    ORGANIZE = "organize"
    COMPLETED = "completed"

TOOL_LABEL_MAP: Dict[str, str] = {
    "query_price": "正在获取最新报价…",
    "query_inventory": "正在查询附近现车库存…",
    "calculate_installment": "正在分析金融方案…",
    "search_knowledge": "正在检索知识库…",
}

class ThinkingEngine:
    """
    负责在 SSE 流中规范发射思考事件与保活心跳
    """
    def __init__(self, msg_id: str, heartbeat_interval: float = 10.0):
        self.msg_id = msg_id
        self.heartbeat_interval = heartbeat_interval
        self._current_phase = ThinkingState.UNDERSTAND
        self._is_active = True
        self._heartbeat_task: Optional[asyncio.Task] = None
        self._queue: asyncio.Queue = asyncio.Queue()

    def format_sse_event(self, text: str, status: str, phase: str) -> str:
        import json
        payload = {
            "stage": "think",
            "content": [{
                "type": "step",
                "msg": json.dumps({
                    "id": self.msg_id,
                    "phase": phase,
                    "status": status,
                    "text": text
                }, ensure_ascii=False)
            }]
        }
        return f"data: {json.dumps(payload, ensure_ascii=False)}\n\n"

    def emit_initial(self) -> str:
        """首包直出"""
        return self.format_sse_event("正在理解你的问题…", "start", ThinkingState.UNDERSTAND)

    def emit_tool_status(self, tool_name: str) -> str:
        """根据工具映射业务文案"""
        self._current_phase = ThinkingState.TOOL
        label = TOOL_LABEL_MAP.get(tool_name, "正在处理相关数据…")
        return self.format_sse_event(label, "running", ThinkingState.TOOL)

    def start_heartbeat(self):
        """进入长文本生成期，启动 10s 心跳轮换"""
        self._current_phase = ThinkingState.ORGANIZE
        if not self._heartbeat_task:
            self._heartbeat_task = asyncio.create_task(self._heartbeat_loop())

    async def _heartbeat_loop(self):
        rotation_texts = ["正在梳理资料…", "请耐心等待…"]
        idx = 0
        while self._is_active:
            await asyncio.sleep(self.heartbeat_interval)
            if not self._is_active:
                break
            text = rotation_texts[idx % len(rotation_texts)]
            idx += 1
            event_str = self.format_sse_event(text, "running", ThinkingState.ORGANIZE)
            await self._queue.put(event_str)

    def emit_completed(self) -> str:
        """完成态事件"""
        self._is_active = False
        if self._heartbeat_task:
            self._heartbeat_task.cancel()
        return self.format_sse_event("已完成思考", "completed", ThinkingState.COMPLETED)
```

### 3. 消费端防倒挂实现的对比与演进

#### 方案 A：现代最佳实践（原子复合消息协议）—— 强烈推荐
彻底改变下发协议，不分发多条孤立消息，而是定义单条复合消息 DTO：
```json
{
  "msgId": "msg_12345678",
  "sessionId": "sess_user_001",
  "msgType": "COMPOUND_AI_REPLY",
  "payload": {
    "thoughtProcess": {
      "summary": "已深度分析现车库存与底价补贴",
      "steps": ["正在理解问题", "正在获取最新报价", "完成解答"]
    },
    "replyText": "为您查询到该车型的最新落地价格如下：",
    "cards": [{ "cardType": "price_card", ... }]
  }
}
```
*优势*：**前端在单个消息气泡内由 Flexbox 布局引擎天然保证层级上下渲染，彻底在物理上消灭乱序倒挂，零网络延迟与零线程挂起开销！**

#### 方案 B：受限遗留系统妥协方案（非阻塞延迟分发）—— 仅用于第三方只读平台
若下游平台（如老旧企业微信应用、第三方 Webhook）不支持复合消息，必须分两条独立消息发送，**严禁使用 `Thread.sleep(300)`**，必须改用**非阻塞定时调度器**：
```java
// Java 推荐非阻塞实现，规避 Worker 线程挂起
ScheduledExecutorService scheduler = Executors.newSingleThreadScheduledExecutor();

// 1. 发送持久化思考完成态 (isPersisted=1)
imClient.sendMessage(completedThinkMsg);

// 2. 调度 300ms 后异步执行最终回答下发，释放当前工作线程
scheduler.schedule(() -> {
    try {
        imClient.sendMessage(finalReplyMsg);
    } catch (Exception e) {
        log.error("Failed to send delayed reply", e);
    }
}, 300, TimeUnit.MILLISECONDS);
```

### 4. 跨栈流式基础设施防吞流与句柄回收模板（Spring Boot & Python）

```java
// Spring Boot：Trace 过滤器必须豁免异步 SSE 流端点，严禁 ContentCachingResponseWrapper 吞帧
@Override
protected boolean shouldNotFilter(HttpServletRequest request) {
    String path = request.getRequestURI();
    if (path != null && (path.endsWith("/stream") || path.startsWith("/api/stream/"))) {
        return true; // 裸流直通，防止异步写入帧被缓存内存且无人 copyBodyToResponse()
    }
    return !needsTraceLogging(path);
}

// Spring Boot：StreamingResponseBody 异步线程内显式托管 ThreadLocal 请求缓存边界
StreamingResponseBody stream = outputStream -> {
    requestCacheManager.beginRequestCache();
    try {
        writeSseFrames(request, outputStream);
    } finally {
        requestCacheManager.clearRequestCache();
    }
};
```

```python
# Python：同步生成器桥接 asyncio loop 收尾时，回收客户端断连遗留的异步生成器（如 httpx aiter_bytes）
finally:
    try:
        loop.run_until_complete(loop.shutdown_asyncgens())
    except Exception:
        pass
    loop.close()
```

---

## 五、常见反模式

### 1. 生产真实踩坑反模式
- **反模式 A：直接将模型 `<think>` 原生 Token 推送给用户**
  - *后果*：用户直接看到类似“该用户似乎想试探底价，我先给一个较高报价”、“内部系统返回错误码 504”等敏感思考过程，引发严重舆情与投诉。
- **反模式 B：收到 `completed` 立即发送，依赖毫秒级网络先后顺序**
  - *后果*：在弱网或分布式 MQ 乱序消费下，最终回答先入库，思考气泡后入库，端上展示严重颠倒。
- **反模式 C：使用 `Thread.sleep(300ms)` 进行粗粒度时延控制**
  - *后果*：高并发场景下（如 1000 QPS），300ms 的线程阻塞会瞬间吃满容器的线程池（300 个线程常驻被挂起），引发系统雪崩与 OOM。
- **反模式 D：全局 `ContentCachingResponseWrapper` 过滤器误包装异步 SSE 端点**
  - *后果*：`StreamingResponseBody` 在异步线程逐帧写出的所有数据都会被滞留在内存包装器中且无人调用 `copyBodyToResponse()`，导致客户端长连接一直挂起、收到**零字节**。必须在 `shouldNotFilter` 中显式豁免流式路径。

### 2. 一般设计风险
- **风险 A：思考文案过于死板**：每次工具调用都显示相同的“正在处理中”，用户无法感知具体业务进展。必须维护针对工具分类的语义映射表。
- **风险 B：心跳频率过快**：设置 1 秒一次心跳推送，导致网关网络带宽与前端 DOM 刷新频率过载。心跳间隔应维持在 8~10 秒。
- **风险 C：工具调用前文本缓冲“一刀切”丢弃或透传**：若调用检索工具前直接透传文本，“我先帮您查一下”会撕裂最终答复；但若遇到终端展示型工具也一律清空缓冲区，会把已经生成的正式导语正文吞掉，导致上下文断层。

---

## 六、Coding Agent 执行指导

当用户要求你开发带有“思考过程展现”、“思考链流式下发”或“防乱序交互”的功能时，遵循以下规范：

### 1. 架构选型前排查 (Pre-check)
- [ ] 检查下游消费端是否具备复合消息渲染能力。若具备，**必须首选方案 A（原子复合消息 DTO）**，从根源规避倒挂问题。
- [ ] 检查底层使用的模型是否输出原生 CoT（如 DeepSeek-R1 / Qwen-QwQ）。若存在，必须在输出层编写过滤器切除 `<think>` 标签，转译为本 Skill 规范的标准化业务思考事件。

### 2. 代码实现约束
- [ ] 严禁在任何地方调用 `Thread.sleep()` 或类似语言的同步阻塞挂起函数来调整消息时序！若必须引入时延，必须使用 `ScheduledExecutorService`、`setTimeout` 等异步非阻塞调度器。
- [ ] 流式消费端必须实现**三元组指纹去重器**：`hash(id, status, text)`，遇到相同指纹直接丢弃。
- [ ] **工具前置缓冲差异化处置**：触发检索类 `ToolCallStart` 时清空 `pending_response` 丢弃中间碎碎念；触发终端展示/出卡类工具时先执行 `_flush_pending()` 保留前置正式正文。
- [ ] 首个思考事件必须在接收请求后的前 100~200ms 内直出（TTFT 优化）。

### 3. 何时向用户确认 (Clarification Triggers)
- [ ] 若用户希望展示模型深度推导细节，向用户确认：“是否需要对面向终端用户的展示内容做脱敏与安全转译？是否需要隐藏底层真实 SQL 与接口名？”
- [ ] 若终端依赖第三方平台的独立消息 ID，向用户确认：“下游平台是否支持消息父子关联（如 `reply_to_msg_id`），以便用树状结构替代时间戳排序？”

---

## 七、验证清单 (Verification Checklist)

Coding Agent 完成实现后，必须执行以下测试验证：

- [ ] **原生 CoT 隔离测试**：模拟大模型输出 `<think>这是内部敏感思考</think>这是对外回答`，验证对外输出流中是否彻底切除了 `<think>` 标签，仅保留业务思考状态机事件。
- [ ] **高频心跳去重测试**：向消费端连续发送 5 条相同的心跳进度事件，验证消费端只向前端/IM 推送了 1 次，其余 4 次被指纹识别拦截。
- [ ] **端到端倒挂乱序测试**：模拟网络延迟（最终回答延迟 10ms，思考完成态延迟 50ms），验证端侧或复合消息结构体是否能保证思考在回答正上方。
- [ ] **前置话术差异化放行测试**：模拟模型在调用检索工具前输出“我先帮您查一下”，断言该文本被丢弃未进最终回答；模拟模型在输出正文后调用终端出卡工具，断言前置正文被 `flush` 完整保留。
- [ ] **非阻塞高并发验证**：在压测下验证网关没有因为时延调度导致线程池工作线程耗尽。
- [ ] **SSE 防吞流与句柄回收验证**：用 `curl -N` 压测流式接口确认逐帧即时到达（未受 `ContentCachingResponseWrapper` 或 Nginx 缓冲阻塞）；模拟客户端读完首帧后强行断开，确认 Python 侧无 `"aclose was never awaited"` 告警及连接泄漏。
- [ ] **异步流 ThreadLocal 隔离验证**：连续并发请求不同租户的 `StreamingResponseBody` 接口，断言无跨请求缓存串号。

---

## 八、来源与依据

- **原始文档依据**：
  - `08-Thinking与流式响应机制.md`：业务思考状态机生命周期、工具转译映射表及 300ms 延迟根因剖析。
  - `11-核心架构设计与工程实践.md` (第 1.2 节 & 第 2.3 节)：伪思维链模式与规避端上倒挂的工程实践。
  - `13-技术债务与架构改进建议.md` (第 1.4 节)：对显式 `Thread.sleep(300ms)` 技术债务的深刻反思与原子复合协议演进蓝图。
  - `appendices/02-event-protocol-reference.md`：`stage: think` 协议规范。
  - `04-Python-Agent-Service源码分析.md` & `19-主动式Agent、流式直出卡片与离线预计算架构演进.md`：异步生成器回收 `shutdown_asyncgens()`、Spring `ContentCachingResponseWrapper` 吞噬异步 SSE 流避坑与异步线程 `ThreadLocal` 缓存生命周期。
- **经验属性**：
  - **已验证经验**：将原生 CoT 转化为业务状态机消除了 100% 的 Prompt 泄密风险；10s 心跳轮换彻底解决了 Nginx 60s 空闲断流问题。
  - **升维改造**：明确将原项目的 `Thread.sleep(300ms)` 标记为**不宜迁移的反模式**，给出了**原子复合消息包协议（推荐）**与**非阻塞异步延迟调度（兼容）**两大现代更优解。
