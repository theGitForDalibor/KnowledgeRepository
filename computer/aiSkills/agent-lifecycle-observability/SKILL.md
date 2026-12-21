---
name: agent-lifecycle-observability
domain: ai-agent
description: "AI Agent 全生命周期轻量化可观测与白盒调试套件。摒弃传统 APM 几百个无意义底层 RPC span 的排查泥潭，提炼 5 阶段业务时间轴建模（input -> workflow -> preload -> thinking -> output）、思维链与工具细粒度追踪及并行分组（Parallel Grouping）、大模型防幻觉参数反向对齐、零构建内嵌可视化调试工作台，以及单轮会话聚合大宽表异步高吞吐落库方案。"
version: 1.1.0
tags:
  - observability
  - agent-debugging
  - trace-workbench
  - parallel-grouping
  - ttft-metrics
  - anti-hallucination-trace
target_stack:
  - Python (FastAPI / Flask)
  - Java / Spring Boot
  - TypeScript / Next.js
---

# Skill: agent-lifecycle-observability (AI Agent 全生命周期轻量化可观测与白盒调试套件)

## 一、Skill 基本信息

- **适用场景**：
  任何构建自主智能体（ReAct Agent、Multi-Agent、工作流 Agent）、流式问答或多工具集成的生产系统；特别是面对“大模型答非所问无法复现”、“工具调用链过长难以定位瓶颈”、“外部 SaaS APM 数据安全合规受限”、“缺乏统一调试与用例评测工作台”的研发团队。
- **解决的问题**：
  1. **传统微服务 APM 失真（只见网络 RPC，不见模型思考）**：Jaeger、SkyWalking 记录了几百个平铺 span，但在排查 Agent 业务逻辑时，研发根本无法获知大模型当前是依据哪条上下文做出的分支决策、思维链是如何推进的。
  2. **大模型幻觉入参对排查人员的严重误导**：大模型生成的工具参数常有幻觉（如臆造 tenantId/userId），中间件在底层注入真实参数后，若追踪系统只捕获模型原始输出，会导致“看日志参数不对，看底层代码又查到了数据”的幽灵调试困境。
  3. **高频写库拖垮系统与重型前端运维负担**：传统方案要么每调一个工具就同步打库导致数据库连接打满，要么为了做个后台引入繁重的 Node.js/Vue 前端构建流水线，导致难以维护。
- **关键词**：`Agent Observability`, `Stage-based Timeline`, `Parallel Grouping`, `Anti-Hallucination Alignment`, `Embedded Workbench`, `TTFT Metrics`, `Single-Turn Aggregation`

---

## 二、核心工程知识

### 1. 破除误区：为什么企业生产系统需要自研轻量可观测工作台？

在落地 AI Agent 时，很多团队会陷入两极分化的误区：
- **误区一：直接依赖通用微服务 APM**。传统 APM 关注的是单机 CPU、网络 I/O、SQL 执行计划与 HTTP 状态码。而 Agent 的核心瓶颈往往在 **Prompt Token 膨胀、ReAct 死循环、幻觉分支、工具并发调度与流式输出卡顿**，传统工具完全无法呈现这些大模型专有语义。
- **误区二：无脑引入商业化云端 LLM APM（如 LangSmith/Langfuse Cloud）**。对于金融、汽车电商、政企等核心业务，客户真实对话记录、内部私密报价与底层数据 Schema 严禁上报至公网三方 SaaS。同时，云端系统往往与团队内部权限体系、Mock 测试集割裂。

**最佳解法：双轨可观测体系**：
- **基础设施轨（底座）**：保留 OpenTelemetry / SkyWalking，处理跨进程 TraceID 传播、RPC 超时与容器监控；
- **业务工作台轨（内嵌）**：建立内嵌于 Agent 服务自身的轻量级可观测看板，聚焦于**业务时间轴、思考链回放、参数真实性校正、在线单步调试与批量评测**。

---

### 2. 五阶段业务生命周期时间轴建模 (Stage-based Timeline)

任何自主 Agent 单轮对话都可以且应该升维抽象为标准化的 **5 大连续业务阶段**：

```mermaid
flowchart TD
    S1["1. input (原始入参/提问/调用方)"] --> S2{"2. workflow (前置路由/硬规则判定)"}
    S2 -->|"命中守卫/兜底熔断"| S5["5. output (直接下发引导/转人工结果)"]
    S2 -->|"放行进入推理"| S3["3. preload (静态资产/会话上下文装配)"]
    S3 --> S4["4. thinking (思维链推理 + 工具调用链)"]
    S4 --> S5
```

1. **`input`（输入阶段）**：记录用户提问文本（`query`）、原始上下文（`raw_input`）、商户/租户标识、用户 ID、渠道来源与 IP。
2. **`workflow`（工作流/守卫阶段）**：记录意图路由决策。若命中敏感拦截、打招呼、表单快捷直出或转人工熔断，直接在此阶段产出结果，避免浪费大模型推理 Token。
3. **`preload`（预加载阶段）**：记录进入推理前注入的动态资产（如用户资产、推荐候选集、门店在售列表）以及组装完成的多轮会话上下文（`message_context`）。
4. **`thinking`（思考与工具链阶段）**：记录大模型思维链（CoT）、工具/MCP/Skill 执行细节、并行分支、单步毫秒耗时与状态。
5. **`output`（输出阶段）**：记录最终下发的自然语言文本、结构化卡片载荷、Token 消耗以及错误堆栈（`error_message`）。

---

### 3. 工具调用的细粒度追踪与并行分组 (Parallel Grouping)

在 ReAct 或 Plan-and-Solve 范式中，Agent 执行的步骤并非单一的工具调用。必须对 `thinking` 步骤进行标准化细分（`step_type`）：

| 步骤类型 (`step_type`) | 图标标识 | 说明与记录重点 |
| :--- | :---: | :--- |
| **`mcp`** | 🔌 | 外部远程微服务协议工具（记录 JSON-RPC 入参出参及网络耗时） |
| **`tool`** | 🔧 | 进程内本地 Python/Java 工具函数 |
| **`skill`** | 🧩 | 复合业务技能（封装了多次多步骤的业务流程） |
| **`create_agent`** | 🤖 | 子智能体（Sub-Agent）的实例化与上下文分派 |
| **`model_think`** | 💭 | 大模型的显式思维链（CoT / Reasoning Tokens） |
| **`model_output`** | 💬 | 大模型的最终自然语言生成耗时与输出快照 |
| **`output_clean`** | 🧹 | 针对大模型生成文本的正则清洗与脏数据剔除 |

**并行分组建模**：
当 Agent 通过并发（如 `asyncio.gather` 或多线程）调度多个工具时，为每个 step 打上相同的 `group` 标签。在 UI 展示时，自动聚拢为 **`⿻ 并行执行 (group)`** 分支框，让并发加速收益一目了然。

---

### 4. 防大模型幻觉的真实参数反向对齐机制

- **问题本质**：大模型生成的 Tool Arguments 是由概率预测产出的，当缺乏上下文约束时，极易生成错误的业务主键（例如臆造 `merchantNo: "111111"`）。生产级系统通常会在安全拦截层由中间件强行注入真实上下文参数并覆盖。
- **对齐规范**：如果链路追踪只在模型生成时单向记录，排查人员看到的入参是假参数，与底层服务真实收到的请求脱节。
- **机制解法**：追踪器必须提供 `update_last_tool_arguments(tool_name, actual_arguments)` API。当安全中间件校验并改写参数后，立即**反向回写覆盖 Trace 中的入参**，保证看板呈现“绝对真实的执行参数”。

---

### 5. 专业大模型流式体验指标度量体系 (TTFT / TTFA / TTLT)

不能用传统的 HTTP 响应时间评估流式 Agent，必须建立 3 维流式体感基准：

```text
请求发起 (T0)
  │
  ├──────> TTFT (Time To First Think): 首次收到思考状态事件的时间差 (T1 - T0)
  │        (标准要求: < 200ms) -> 消除点击白屏等待焦虑
  │
  ├──────────────────> TTFA (Time To First Answer): 思考结束，首个自然语言字符到达 (T2 - T0)
  │                    (标准要求: < 2.5s) -> 衡量预加载与推理首字效率
  │
  └─────────────────────────────────────────────> TTLT (Time To Last Token): 收到 [DONE] (T3 - T0)
                                                  (整轮对话流结束释放连接的总耗时)
```

---

## 三、设计原则

1. **业务生命周期升维原则 (Stage Elevation)**：
   - 拒绝将底层零散的几十个 RPC span 直接抛给业务开发；必须升维聚合成 `input -> workflow -> preload -> thinking -> output` 5 大确定性阶段。
2. **真实入参对齐原则 (Ground-Truth Alignment)**：
   - 追踪系统记录的必须是“系统真实执行的入参”，中间件修正参数后必须反向覆盖大模型的幻觉入参，确保排查证据链 100% 真实。
3. **单轮聚合与异步防爆原则 (Single-Turn Batch & Async Flush)**：
   - 一次对话（含多轮 ReAct 迭代）在内存上下文聚合，流式结束时作为单条大宽表记录一次性异步持久化；严禁每次工具调用同步打库。大文本采用 `MEDIUMTEXT` (16MB) 搭配硬截断保护。
4. **零外部构建轻量交付原则 (Zero-Build In-House Delivery)**：
   - 内嵌工作台界面采用纯原生 HTML5/CSS/Vanilla JS 编写，不引入 Node.js、npm 或打包构建步骤，直接由后端静态路由提供服务，支持随容器热更新。
5. **生产安全与数据脱敏原则 (Data Sanitization & Zero-Leak)**：
   - 调试页面在对外暴露的公网网关必须强制阻断（仅限内网访问或带鉴权 Token）；入库前自动对手机号、身份证、密钥等敏感信息进行脱敏（Sanitization）。
6. **跨线程异步桥接透传与 Span 白名单降噪原则 (Cross-Thread OTel Propagation & Span Filtering)**：
   - 当同步 Web 框架（如 Flask/WSGI）派发后台线程运行 `asyncio` 事件循环并驱动 SSE 推流时，主线程必须捕获父级追踪上下文（Trace Context），并在后台线程入口处显式 `attach`，防止跨线程链路断裂为孤儿 Trace。
   - 接入 OpenTelemetry 自动插桩（HTTP/DB/Cache）与标准化 AI APM（如 Langfuse）时，必须通过导出过滤器（`should_export_span`）配置 Span 白名单（仅保留 AI 推理与关键基础设施 Span，排除健康检查与调试端点的探针噪声），同时通过模型中间件补全标准 `gen_ai.input.messages` 与流式 Token 用量度量。

---

## 四、推荐实现方式

### 1. 架构流向与闭环拓扑

```mermaid
flowchart LR
    subgraph Runtime ["Agent 运行时 (Python/Java)"]
        Req["收到用户请求"] --> Ctx["初始化 RequestContext\n(绑定 LifecycleTraceLogger)"]
        Ctx --> FSM["五阶段时序推进 (Input/Workflow/Preload/Think/Output)"]
        FSM --> Flush["流式结束: trace.flush()"]
    end

    subgraph Storage ["数据持久化"]
        Flush --> BoundedQueue["有界缓冲队列 (Queue / ThreadPool)"]
        BoundedQueue --> DB[("MySQL 单轮宽表\nagent_conversation_trace")]
    end

    subgraph Workbench ["内嵌轻量工作台 (/test/*)"]
        DB -->|"按需懒加载 (列表元数据 + 详情拉取)"| UI1["trace_log.html (时间轴看板)"]
        UI1 -->|"一键跳转上下文"| UI2["trace_context.html (会话气泡还原)"]
        UI1 -.->|"提取报错参数"| UI3["mcp_tools_viewer.html (在线单步调试)"]
    end
```

---

### 2. 生产级追踪器完整脚手架 (`LifecycleTraceLogger`)

以下为具备**防幻觉参数修正、并行分组、单轮异步聚合、有界线程池队列与 Token/耗时统计**的工业级 Python 实现：

```python
"""
LifecycleTraceLogger: 生产级 Agent 全生命周期轻量化链路追踪器
适用框架: FastAPI / Flask
特性:
  1. 五阶段生命周期管理 (input, workflow, preload, thinking, output)
  2. 支持工具 step_type 细分与 group 并行执行分组
  3. 支持中间件反向修正真实参数 (update_last_tool_arguments)
  4. 后台有界线程池异步落库，0 阻塞业务主流程
  5. 16MB 大文本截断安全保护与敏感数据脱敏
"""

from __future__ import annotations

import copy
import json
import logging
import re
import threading
import time
import traceback
from concurrent.futures import ThreadPoolExecutor
from dataclasses import asdict, dataclass, field
from typing import Any, Callable, Dict, List, Optional

logger = logging.getLogger("agent.trace")

_MAX_FIELD_LEN = 16 * 1024 * 1024  # 16MB 安全保护截断
_PHONE_PATTERN = re.compile(r"(?<!\d)(1[3-9]\d)\d{4}(\d{4})(?!\d)")

# 全局有界线程池，避免频繁创建原生线程造成系统资源耗尽
_TRACE_EXECUTOR = ThreadPoolExecutor(max_workers=4, thread_name_prefix="trace-writer")


def _sanitize_and_truncate(data: Any) -> Optional[str]:
    """序列化为 JSON、正则脱敏手机号并进行截断保护"""
    if data is None:
        return None
    try:
        raw_str = json.dumps(data, ensure_ascii=False, default=str)
    except Exception:
        raw_str = str(data)

    # 敏感手机号脱敏 (138****1234)
    sanitized = _PHONE_PATTERN.sub(r"\1****\2", raw_str)
    if len(sanitized) > _MAX_FIELD_LEN:
        return sanitized[:_MAX_FIELD_LEN] + "...[truncated]"
    return sanitized


@dataclass
class ThinkingStep:
    seq: int
    node_id: str
    step_type: str  # mcp | tool | skill | create_agent | model_think | model_output | output_clean
    name: str
    arguments: Any = None
    result: Any = None
    error: Optional[str] = None
    status: str = "success"  # success | error
    group: Optional[str] = None  # 并行分组标识
    duration_ms: Optional[int] = None
    ts: str = field(default_factory=lambda: time.strftime("%Y-%m-%d %H:%M:%S"))


class LifecycleTraceLogger:
    """挂载在请求上下文上的全生命周期追踪器"""

    def __init__(
        self,
        trace_id: str,
        session_id: str,
        user_id: Optional[str] = None,
        tenant_id: Optional[str] = None,
        entry_url: str = "",
        caller_ip: str = "",
        save_handler: Optional[Callable[[dict], None]] = None,
    ) -> None:
        self.trace_id = trace_id
        self.session_id = session_id
        self.user_id = user_id
        self.tenant_id = tenant_id
        self.entry_url = entry_url
        self.caller_ip = caller_ip
        self._save_handler = save_handler

        self._lock = threading.Lock()
        self._start_ts = time.time()
        self._flushed = False

        # 1. input
        self._raw_input: Any = None
        self._query: Optional[str] = None

        # 2. workflow
        self._workflow_triggered: bool = False
        self._workflow_type: Optional[str] = None
        self._workflow_result: Any = None

        # 3. preload & context
        self._preload_data: Any = None
        self._message_context: Any = None

        # 4. thinking (工具/思维链)
        self._thinking_process: List[ThinkingStep] = []
        self._active_timers: Dict[str, float] = {}

        # 5. output & metrics
        self._output_result: Optional[str] = None
        self._error_message: Optional[str] = None
        self._tokens_usage: Dict[str, int] = {"prompt_tokens": 0, "completion_tokens": 0, "total_tokens": 0}

    # ==================== 1. Input 阶段 ====================
    def set_input(self, raw_input: Any, query: Optional[str] = None) -> None:
        with self._lock:
            self._raw_input = copy.deepcopy(raw_input)
            if query:
                self._query = query[:512]

    # ==================== 2. Workflow 阶段 ====================
    def set_workflow(self, triggered: bool, wf_type: Optional[str] = None, result: Any = None) -> None:
        with self._lock:
            self._workflow_triggered = triggered
            self._workflow_type = wf_type
            self._workflow_result = copy.deepcopy(result)

    # ==================== 3. Preload 阶段 ====================
    def set_preload(self, preload_data: Any, message_context: Any = None) -> None:
        with self._lock:
            self._preload_data = copy.deepcopy(preload_data)
            if message_context is not None:
                self._message_context = copy.deepcopy(message_context)

    # ==================== 4. Thinking 阶段 ====================
    def start_tool_timer(self, tool_name: str) -> None:
        """记录工具开始调用的时间戳"""
        self._active_timers[tool_name] = time.time()

    def add_thinking_step(
        self,
        step_type: str,
        name: str,
        arguments: Any = None,
        result: Any = None,
        error: Optional[str] = None,
        group: Optional[str] = None,
        duration_ms: Optional[int] = None,
    ) -> None:
        """追加一个思考/工具步骤"""
        if duration_ms is None:
            start = self._active_timers.pop(name, None)
            duration_ms = int((time.time() - start) * 1000) if start else 0

        with self._lock:
            seq = len(self._thinking_process) + 1
            step = ThinkingStep(
                seq=seq,
                node_id=f"think_{seq}",
                step_type=step_type,
                name=name,
                arguments=copy.deepcopy(arguments) if arguments is not None else None,
                result=copy.deepcopy(result) if result is not None else None,
                error=str(error) if error else None,
                status="error" if error else "success",
                group=group,
                duration_ms=duration_ms,
            )
            self._thinking_process.append(step)

    def update_last_tool_arguments(self, tool_name: str, actual_arguments: Any) -> None:
        """核心防幻觉机制：用中间件修正后的真实参数覆盖最后一条同名工具记录"""
        with self._lock:
            if not self._thinking_process:
                return
            for step in reversed(self._thinking_process):
                if step.name == tool_name or step.name.endswith(tool_name):
                    step.arguments = copy.deepcopy(actual_arguments)
                    return

    # ==================== 5. Output 阶段 ====================
    def set_output(self, output: Any, tokens_usage: Optional[dict] = None) -> None:
        with self._lock:
            self._output_result = output if isinstance(output, str) else json.dumps(output, ensure_ascii=False)
            if tokens_usage:
                self._tokens_usage.update(tokens_usage)

    def set_error(self, error: Any, with_traceback: bool = True) -> None:
        with self._lock:
            err_msg = str(error)
            if with_traceback:
                tb = traceback.format_exc()
                if tb and tb.strip() != "NoneType: None":
                    err_msg = f"{err_msg}\n{tb}"
            self._error_message = err_msg

    # ==================== 持久化落库 ====================
    def build_record(self) -> dict:
        total_duration_ms = int((time.time() - self._start_ts) * 1000)
        return {
            "trace_id": self.trace_id,
            "session_id": self.session_id,
            "user_id": self.user_id,
            "tenant_id": self.tenant_id,
            "entry_url": self.entry_url,
            "caller_ip": self.caller_ip,
            "query": self._query,
            "raw_input": _sanitize_and_truncate(self._raw_input),
            "workflow_triggered": 1 if self._workflow_triggered else 0,
            "workflow_type": self._workflow_type,
            "workflow_result": _sanitize_and_truncate(self._workflow_result),
            "preload_data": _sanitize_and_truncate(self._preload_data),
            "message_context": _sanitize_and_truncate(self._message_context),
            "thinking_process": _sanitize_and_truncate([asdict(s) for s in self._thinking_process]),
            "output_result": _sanitize_and_truncate(self._output_result),
            "tokens_usage": json.dumps(self._tokens_usage),
            "duration_ms": total_duration_ms,
            "error_message": self._error_message,
            "created_stime": time.strftime("%Y-%m-%d %H:%M:%S"),
        }

    def flush(self) -> None:
        """异步非阻塞落库：将组装好的记录提交给全局有界线程池"""
        with self._lock:
            if self._flushed:
                return
            self._flushed = True
            record = self.build_record()

        if self._save_handler:
            try:
                _TRACE_EXECUTOR.submit(self._save_handler, record)
            except Exception as e:
                logger.error(f"[trace] submit to executor failed, trace_id={self.trace_id}, err={e}")
```

---

### 3. 时间轴前端页面渲染核心算法 (Vanilla JS)

在零构建的前端界面中，通过如下极简 JavaScript 算法即可动态呈现带并行分组（`parallel-group`）的漂亮时间轴：

```javascript
// 渲染思考过程与工具调用链 (支持并行分组)
function renderThinkingStage(steps) {
    let stepsHtml = '';
    let i = 0;
    while (i < steps.length) {
        const curGroup = steps[i].group;
        if (curGroup) {
            // 抓取具有相同 group 标识的所有相邻并发步骤
            const batch = [];
            while (i < steps.length && steps[i].group === curGroup) {
                batch.push(steps[i]);
                i++;
            }
            stepsHtml += `
            <div class="parallel-group" style="border: 1px dashed #10b981; padding: 10px; border-radius: 8px; margin-bottom: 8px; background: rgba(16,185,129,0.04);">
                <div style="font-size: 11px; color: #059669; font-weight: 600; margin-bottom: 6px;">⿻ 并行执行分支 (${escapeHtml(curGroup)})</div>
                <div class="steps-container">${batch.map(renderSingleStep).join('')}</div>
            </div>`;
        } else {
            stepsHtml += renderSingleStep(steps[i]);
            i++;
        }
    }
    return stepsHtml;
}

function renderSingleStep(s) {
    const isErr = s.status === 'error';
    const icons = { mcp: '🔌', tool: '🔧', skill: '🧩', model_think: '💭', model_output: '💬' };
    const icon = icons[s.step_type] || '•';
    return `
    <div class="step-card ${isErr ? 'step-error' : ''}" style="border: 1px solid #e2e8f0; border-radius: 6px; margin-bottom: 6px; padding: 8px 12px; background: #fff;">
        <div style="display: flex; align-items: center; gap: 8px; cursor: pointer;" onclick="toggleStepDetails(this)">
            <span>${icon}</span>
            <span style="font-weight: 600; font-family: monospace; font-size: 12px;">${escapeHtml(s.name)}</span>
            <span style="font-size: 10px; color: #64748b; background: #f1f5f9; padding: 2px 6px; border-radius: 4px;">${s.step_type}</span>
            <span style="margin-left: auto; font-family: monospace; font-size: 11px; color: #94a3b8;">${s.duration_ms != null ? s.duration_ms + 'ms' : ''}</span>
            ${isErr ? '<span style="color:#ef4444; font-size: 11px; font-weight: 600;">✕ 失败</span>' : ''}
        </div>
        <div class="step-details" style="display: none; margin-top: 8px; border-top: 1px solid #f1f5f9; padding-top: 8px;">
            <div style="font-size: 11px; font-weight: 600; color: #64748b;">入参 (Arguments):</div>
            <pre style="background: #0f172a; color: #e2e8f0; padding: 8px; border-radius: 4px; font-size: 11px; overflow-x: auto;">${escapeHtml(JSON.stringify(s.arguments, null, 2))}</pre>
            <div style="font-size: 11px; font-weight: 600; color: #64748b; margin-top: 4px;">出参 (Result):</div>
            <pre style="background: #0f172a; color: #e2e8f0; padding: 8px; border-radius: 4px; font-size: 11px; overflow-x: auto;">${escapeHtml(JSON.stringify(s.result, null, 2))}</pre>
            ${s.error ? `<div style="color: #ef4444; font-size: 11px; margin-top: 4px;"><b>错误:</b> ${escapeHtml(s.error)}</div>` : ''}
        </div>
    </div>`;
}
```

---

## 五、常见反模式

| 序号 | 常见反模式 | 严重后果与生产事故 | 推荐正向实践 |
| :---: | :--- | :--- | :--- |
| **1** | **每次工具调用都同步向 DB 插入一条记录** | 遇到并发流量时数据库连接池瞬间打满，高频 I/O 阻塞主服务，导致推理流卡顿中断。 | **单轮聚合宽表原则**：内存聚合，流结束时单次组装，交由有界后台线程池异步批量落库。 |
| **2** | **日志直接记录模型生成的幻觉参数** | 大模型臆造了租户 ID，中间件注入正确 ID 后，排查人员看到的入参是假数据，造成严重排查方向误导。 | **真实入参对齐机制**：中间件改写参数后，必须调用 `update_last_tool_arguments` 反向覆盖 Trace 记录。 |
| **3** | **直接 `threading.Thread(...).start()` 异步写库** | 高并发请求下创建成千上万个原生操作系统线程，容器内存耗尽 OOM，且进程平滑退出时日志直接丢失。 | **全局有界线程池**（`ThreadPoolExecutor(max_workers=4)`）或消息队列缓冲落库。 |
| **4** | **仅统计整轮 HTTP 接口响应耗时** | 无法评估流式体验，模型卡顿 10 秒用户早已关掉窗口，平均耗时却看起来“正常”。 | **三维流式指标度量**：严密统计与优化 `TTFT`（<200ms）与 `TTFA`（<2.5s）。 |
| **5** | **测试与追踪页面直接裸露在公网环境** | 攻击者可通过 `/test/trace-context` 查阅全量 Prompt、敏感商业数据与用户私人聊天记录，造成严重数据泄露。 | **网关层强制阻断**：生产网关拦截 `/test/**`；或增加全局强制 Token/Header 鉴权过滤器。 |
| **6** | **后台异步推流线程未续接 OTel Context** | WSGI/Web 主线程派生后台线程运行 Agent 后，模型推理与工具 RPC 生成新的孤立 TraceId，无法与网关入口 HTTP 链路串联。 | **显式 Context 透传**：主线程捕获 `otel_context.get_current()`，子线程入口第一时间执行 `otel_context.attach()`（并在 `finally` 中 `detach`）。 |
| **7** | **全量导出 OTel 自动插桩 Span 无白名单降噪** | `/api/health` 探针与琐碎内部方法产生海量低价值 Span，淹没核心 LLM 推理树并推高 Langfuse/APM 存储费用。 | **白名单 Span 过滤 + 探针排除**：配置 Flask 排除规则并通过 `should_export_span` 仅放行 AI 核心 Span 与基础设施 Span。 |
| **8** | **流式入口打印原始请求体泄露会话 Cookie，或追踪过滤器包装 SSE 响应流** | 业务自定义登录态 Cookie 随日志外泄引发安全事故；`ContentCachingResponseWrapper` 包装异步 SSE 响应导致客户端零字节卡死。 | **脱敏扩展 + 流式入口免打 Body + Filter 豁免**：正则脱敏器纳入业务自定义会话 Cookie 键名，流式端点仅打脱敏元信息且在 `shouldNotFilter` 中跳过响应包装。 |

---

## 六、Coding Agent 执行指导

当用户要求你为 Agent 系统**设计链路追踪、排查工具调用链路、实现调试面板或优化响应耗时**时，请按如下规约执行：

1. **生命周期阶段必须对齐**：
   在编写路由与调度层代码时，严禁随手 `print` 或散落 `logger.info`；必须显式在上下文 Trace 对象中依次打桩 `set_input` -> `set_workflow` -> `set_preload` -> `add_thinking_step` -> `set_output`。
2. **中间件参数注入必须回写**：
   如果编写了拦截器或中间件改写了 Agent 的 Tool 参数（如租户鉴权、默认分页限制），**必须紧接着调用反向修正方法**（如 `trace.update_last_tool_arguments`）。
3. **跨线程推流延续父级 OTel 上下文**：
   只要采用“Web 主线程 + 后台工作线程跑 `asyncio`”模型，必须在线程跳转边界显式透传父级 OpenTelemetry Context，并为 Langfuse/OTel 配置 `should_export_span` 与模型 `gen_ai.input.messages` 采集包装。
4. **前端页面坚持零依赖内嵌**：
   除非用户特别指明要建一个独立的 Vue/React 中后台工程，否则默认在后端（Flask/FastAPI/Spring Boot）静态目录中输出自包含的纯原生 HTML+CSS+JS 页面，降低使用与部署门槛。

---

## 七、验证清单 (Verification Checklist)

交付可观测性与追踪代码前，必须自检以下 9 项标准：

- [ ] **五阶段完整性**：单次对话记录中是否完整覆盖 `input`, `workflow`, `preload`, `thinking`, `output`？
- [ ] **异步落库隔离**：Trace 落库是否完全运行在独立后台线程池/队列中？是否保证 0 阻塞用户 HTTP/SSE 连接？
- [ ] **大文本截断安全**：Prompt 上下文或大 JSON 超过 16MB 时是否有截断保护机制，防止数据库报 `PacketTooBig` 异常？
- [ ] **敏感信息脱敏**：手机号、身份证、接口密钥及**业务自定义会话/登录态 Cookie** 在落库或打日志前是否已经正则掩码（如 `138****1234`），且流式入口未直接打印原始完整请求 Body？
- [ ] **追踪过滤器流式安全**：Servlet/Web 追踪拦截器是否已在 `shouldNotFilter` 中豁免异步 SSE 流端点，防止 `ContentCachingResponseWrapper` 吞噬响应帧？
- [ ] **并发分组正确性**：并发发起的多个工具调用是否打上了相同的 `group` 字段并在前端聚合？
- [ ] **真实参数对齐**：中间件改写参数后，是否已调用 `update_last_tool_arguments` 修正追踪事实？
- [ ] **跨线程 OTel 串联**：在 `run_async` 子线程中触发的模型调用与 MCP RPC Span，其 `trace_id` 是否与入口 HTTP 请求严格一致，无断链孤儿 Span？
- [ ] **Span 白名单降噪生效**：健康检查、调试端口不会向 APM/Langfuse 写入废 Span，同时大模型 Span 上能查看到 `gen_ai.input.messages` 与流式 Token 用量？
- [ ] **生产访问鉴权**：测试与追踪端点在生产部署中是否具备网络白名单或 Token 鉴权阻断？

---

## 八、来源与依据

- **原工程核心源起**：
  - 链路追踪模型与反幻觉修正：[app/services/trace_logger.py](file:///d:/myProject/Merchant-agent-service/app/services/trace_logger.py) (`TraceLogger`)
  - 数据模型与宽表索引：[app/models/agent_trace_log.py](file:///d:/myProject/Merchant-agent-service/app/models/agent_trace_log.py) (`AgentConversationTrace`)
  - 内嵌可视化看板：[app/test/pages/trace_log.html](file:///d:/myProject/Merchant-agent-service/app/test/pages/trace_log.html) 与 [trace_context.html](file:///d:/myProject/Merchant-agent-service/app/test/pages/trace_context.html)
  - 在线工具调试：[app/test/pages/mcp_tools_viewer.html](file:///d:/myProject/Merchant-agent-service/app/test/pages/mcp_tools_viewer.html)
  - 流式性能指标评测体系：[app/test/eval/perf_benchmark.py](file:///d:/myProject/Merchant-agent-service/app/test/eval/perf_benchmark.py) (TTFT/TTFA/TTLT)
  - 脱敏与流式过滤器避坑：`16-链路追踪与可视化可观测性设计.md`（第 7 节）& `19-主动式Agent、流式直出卡片与离线预计算架构演进.md`（第三节）
- **相较原工程的升维与重构**：
  1. **剔除特定垂直业务字段**：将原工程专有的 `merchantNo`、`spuId`、二手车质检项等剥离，升维为通用多租户 `tenant_id`、`step_type` 与通用上下文。
  2. **消除原生线程风险**：将原工程中直接调用 `threading.Thread(...).start()` 升级为规范的**全局有界线程池（`ThreadPoolExecutor`）与队列提交机制**，防止高并发下系统崩溃。
  3. **补强 Token 成本与脱敏**：增加了显式的 `tokens_usage` 记录通道与手机号脱敏过滤，让模型成本度量在可观测看板上一目了然。
