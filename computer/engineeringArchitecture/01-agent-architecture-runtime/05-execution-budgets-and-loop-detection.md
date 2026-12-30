---
title: 2.2 执行预算与失控防护（Budget & Loop Protection）
domain: 01-agent-architecture-runtime
priority: P0
depth: S
status: 已理解
cs_prerequisites:
  - ../csFoundation/06-software-engineering/README.md
  - ../csFoundation/07-cross-domain/02-cross-layer-backpressure-and-flow-control.md
  - ../csFoundation/07-cross-domain/05-deterministic-microservices-vs-agent-systems.md
updated: 2026-12-30
---

# 2.2 执行预算与失控防护（Budget & Loop Protection）

> **一句话定位**：**Model 有推理决策权，但 Runtime 握有绝对的预算一票否决权与熔断权**——通过三维硬预算、循环/无进展检测以及 Replan 边界控制，杜绝“死循环烧钱”和“失控重复副作用”。

---

## 1. 学习目标
- 掌握 **Max Steps、Token Budget、Time Budget（Deadline）** 三维硬预算的协同拦截机制（调用前预检查 + 调用后结算）。
- 区分“单次模型 `max_tokens`”“上下文窗口”与“Task 累计 Token 预算 / 租户配额”的差异。
- 能够设计针对单工具重复调用与多工具互跳（`A → B → A → B`）的 **Loop Detection 与无进展检测**。
- 划清 **允许 Replan 的可恢复错误** 与 **严禁突破的安全/预算/幂等边界**。

---

## 2. 前置知识（来自 `csFoundation`）
- [06-软件工程：分布式容错与限流](../../csFoundation/06-software-engineering/README.md) —— 指数退避、Full Jitter、Deadline 与 `Idempotency-Key`。
- [X.5 确定性微服务 vs 非确定性 Agent Systems](../../csFoundation/07-cross-domain/05-deterministic-microservices-vs-agent-systems.md) —— 预算约束与 Termination Condition。

---

## 3. 三维硬预算控制（`2.2.1`）

单靠任何一个维度的限制都防不住 Agent 失控：步数少可能单步塞满 100K Token，Token 没超可能单个工具卡死 3 分钟，时间够长可能空转 50 轮。因此必须建立**三维硬预算**：

### 3.1 三个核心预算维度

| 预算维度 | 约束对象 | 典型失控场景（若缺失） | 工程实施要点 |
| :--- | :--- | :--- | :--- |
| **Max Steps** | 最大推理 / Tool 轮次 | 模型反复微调参数试错，跑上百轮才结束 | 按 Agent 类型分级配置（如普通问答 5 步、复杂排障 15 步） |
| **Token Budget** | 整个 Task 的累计输入 + 输出 Token | 单轮上下文膨胀，10 步累计消耗数百万 Token | **调用前预估/预检查 + 调用后按真实 Usage 原子扣减结算** |
| **Time Budget (Deadline)** | 任务端到端绝对截止时间戳 | Gateway 已 504 断连，Runtime 和模型仍在后台跑 | Gateway 传**绝对 `deadline_epoch_ms`**（而非相对超时），各层据此计算剩余时间 |

### 3.2 极易混淆的四个 Token 概念辨析

| 概念 | 作用域 | 控制目标 |
| :--- | :--- | :--- |
| **单次 `max_tokens`** | 单次 LLM API 请求的**最大输出长度** | 防止某一次模型吐出过长回复或截断 JSON |
| **Context Window** | 单次 LLM API 请求的**输入 + 输出总长度上限** | 模型的物理/协议容量红线（如 128K） |
| **Task Token Budget** | **单个 Agent Task 全生命周期**累计输入+输出 Token | 防止多轮 Loop 把单个任务成本打穿 |
| **Tenant Quota（租户配额）** | **整个租户在时间周期内**的总预算池 | 防止单一租户并发大量 Task 耗尽平台资源 |

### 3.3 调用前预检查 vs 调用后结算（Java ↔ Python 协同）

```mermaid
sequenceDiagram
    participant G as Java Gateway
    participant R as Python Runtime
    participant L as LLM Provider

    Note over G: 提取租户配额，计算绝对 deadline_ms
    G->>R: StartTask(deadline_ms, max_steps, task_token_budget)
    loop 每个 Superstep
        R->>R: Pre-Check: step < max_steps? now < deadline_ms? remaining_tokens > min_reserve?
        alt 任一预算耗尽
            R-->>G: 触发降级总结或 BUDGET_EXHAUSTED 终止
        else 预检查通过
            R->>L: Invoke(timeout = min(step_timeout, deadline_ms - now), max_tokens)
            L-->>R: Response + usage(prompt_tokens, completion_tokens)
            R->>R: Post-Settle: 原子扣减 Task & 上报租户 Token 消耗
        end
    end
```

> **设计细节**：为什么传**绝对 `deadline_ms`** 而不是相对 `timeout_seconds`？因为网络传输、队列排队和前一跳耗时都会消耗时间；传绝对时间戳，下游随时用 `deadline_ms - now()` 就能算出准确剩余时间，避免每跳“重新开始算 30 秒”导致总耗时失控。

---

## 4. Loop Detection 与无进展检测（`2.2.2`）

预算控制是“最后一道防线”，往往在烧了不少步数和钱之后才触发；**Loop Detection** 的目标是在死循环刚苗头出现时就及时纠正或熔断。

### 4.1 常见死循环模式

1. **单工具原地打转**：连续多次对同一个 Tool 传入完全相同（或等价）的参数并反复失败或拿回相同结果。
2. **多工具互跳震荡（`A → B → A → B`）**：先查 A 再查 B，条件不满足又回头查 A，陷入状态震荡。
3. **工具成功但任务无进展（Tool Success ≠ Task Progress）**：每次调用 HTTP 200 返回了空列表或无关数据，模型换个同义词继续搜，看似每次都“成功”，实则毫无进展。

### 4.2 工程检测机制：Tool Call Signature + 滑动窗口

```python
import hashlib, json
from collections import deque

def tool_call_signature(tool_name: str, args: dict) -> str:
    # 参数键排序规范化，避免 {"a":1,"b":2} 与 {"b":2,"a":1} 算出不同 Hash
    normalized = json.dumps(args, sort_keys=True, ensure_ascii=False)
    raw = f"{tool_name}:{normalized}"
    return hashlib.sha256(raw.encode("utf-8")).hexdigest()[:16]

class LoopDetector:
    def __init__(self, window_size: int = 6, max_repeat: int = 2):
        self.history = deque(maxlen=window_size)
        self.max_repeat = max_repeat

    def record_and_check(self, tool_name: str, args: dict) -> str:
        sig = tool_call_signature(tool_name, args)
        repeat_count = sum(1 for item in self.history if item == sig)
        self.history.append(sig)
        if repeat_count >= self.max_repeat:
            return "CIRCUIT_BREAK"   # 多次重复：熔断或强制总结
        if repeat_count == 1:
            return "INJECT_NUDGE"    # 首次重复：注入纠正提示要求换策略
        return "OK"
```

### 4.3 检测到 Loop 后的分级处置策略
1. **轻度（首次重复/轻微震荡）→ 注入纠正提示（Nudge）**：向 Observation 附加提示：“你刚刚已经用相同参数调用过该工具且未取得进展，禁止重复调用，请更换思路或直接基于现有信息回答。”
2. **中度（提示后仍重复 / 连续无进展步数超阈值）→ 强制降级总结（Force Summary）**：禁用全部 Tool（`tool_choice="none"`），要求模型基于已有上下文给出当前进展与缺失说明。
3. **重度（仍异常或预算见底）→ 熔断终止（Circuit Break）**：直接置为 `FAILED` / `BUDGET_EXHAUSTED`，保护平台资源。

---

## 5. Planning / Replanning 与安全边界（`2.2.3`）

### 5.1 什么时候允许 Replan，什么时候严禁 Replan？

Runtime 拦截到 Tool 执行失败或拒绝时，必须按错误性质分类决策，**绝不能把所有失败都扔给模型自由发挥重规划**：

| 错误类别 | 典型示例 | 是否允许 Replan | Runtime 处置方式 |
| :--- | :--- | :---: | :--- |
| **可恢复语义错误** | 参数格式错、查询返回空结果、临时网络抖动/503 | **允许**（受步数与重试次数限制） | 返回结构化错误 Observation，允许模型修正参数或切换备用工具 |
| **权限拒绝** | 当前租户/用户无权调用该工具或访问该记录 | **严禁绕过式 Replan** | 明确告知“权限不足，禁止尝试绕过路径”，必要时直接终止或转人工 |
| **预算耗尽** | `Max Steps`、`Token Budget`、`Deadline` 到达 | **严禁继续 Replan** | 硬拦截终止循环，最多执行一次无工具的收尾总结 |
| **幂等冲突 / 未知状态** | 支付、扣款、下单等副作用操作超时或幂等键冲突 | **严禁盲目重规划重试** | 必须先查单确认状态或挂起转人工，防止重复扣款/重复下单 |

### 5.2 有副作用工具的幂等安全边界
- **Model 不可自造幂等键用于绕过防重**：`Idempotency-Key` 应由 **Java Gateway 或 Runtime 基于 `(task_id, step_id, logical_action)` 确定性生成**，并由 **MCP Tool Server / 下游业务库** 强制执行唯一性校验。
- 如果一次支付工具调用发生网络超时，Runtime **不知道下游到底成功还是失败**，此时绝不允许模型自己“再换个参数重新发起支付”，只能走**状态查询工具**确认或进入失败人工处理分支。

---

## 6. 常见错误设计
1. **只在前端或 Gateway 设一个 HTTP 超时**：没传绝对 `Deadline` 给 Python Runtime，导致前端断开后后台空跑几分钟。
2. **只检查 `Max Steps` 不看 Token Budget**：模型在 4 步内把几万字工具日志来回塞进上下文，成本同样失控。
3. **把“权限不足”当普通报错交给模型 Replan**：模型可能尝试换用另一个低权限工具或诱导话术去套取数据，埋下安全越权隐患。

---

## 7. 自测题
1. 为什么 Java Gateway 向 Python Runtime 传递超时控制时，应该传**绝对 `deadline_epoch_ms`**，而不是相对的 `timeout = 30s`？
2. 某 Agent 在 6 步内调用的 6 次工具全部返回 HTTP 200，为什么依然可能触发 Loop Detection / 无进展熔断？
3. 当一个“发起退款”工具调用出现超时时，为什么不能直接让模型 Replan 再试一次？Runtime 应该如何保证不发生重复退款？
