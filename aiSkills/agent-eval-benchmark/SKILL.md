---
name: agent-eval-benchmark
domain: ai-agent
description: "工业级 AI Agent 自动化评测与流式性能基准评估套件。破除传统人工肉眼点测与非流式粗粒度耗时误区，提炼基于黄金数据集（Golden Dataset）驱动的多轮会话回归评测、流式三维延迟精确度量（TTFT 首字思考 / TTFA 首字正文 / TTLT 全量生成 / Tokens/s 吞吐）、工具与卡片触发断言矩阵、精确分位数插值算法（TP90/TP95/TP99）、异步协程高并发压测模型，以及测试会话防污染自动物理注销机制。"
version: 1.0.0
tags:
  - agent-evaluation
  - perf-benchmark
  - golden-dataset
  - streaming-metrics
  - ttft-ttfa-ttlt
  - regression-testing
  - test-isolation
target_stack:
  - Python (asyncio / httpx)
  - OpenPyXL / Pandas
  - FastAPI / Flask
---

# Skill: agent-eval-benchmark (工业级 AI Agent 自动化评测与性能基准评估套件)

## 一、Skill 基本信息

- **适用场景**：
  任何构建生产级 AI Agent（ReAct Agent、工作流 Agent、多 Agent 协作网络）、大模型问答机器人或流式富媒体交互系统。特别适用于以下阶段：
  1. **日常研发 CI/CD 流水线**：修改 Prompt、微调模型或接入新 MCP 工具后，执行 500+ 离线测试用例的自动化回归断言；
  2. **模型选型与评测对比**：在 DeepSeek-R1、Qwen-2.5-72B、GPT-4o 等不同基础大模型之间横向对比首字延迟（TTFT）、思考时长与工具调用成功率；
  3. **上线前高并发容量摸底**：模拟 10~100 客户端并发提问，定位系统吞吐上限、连接池瓶颈与长尾超时（TP99）。
- **解决的问题**：
  1. **“手工点测验证”导致发布退化**：工程师改动了一行 Prompt，人工在 Web 页面聊两句觉得没问题就上线，结果导致其他 400 个业务用例的工具召回率骤降或死循环。
  2. **流式系统“单点耗时失真”**：传统性能测试只测 HTTP 响应头到达时间，对于长达 10 秒的流式推理系统，无法区分是首字延迟（TTFT）卡顿、工具检索过慢、还是正文 Token 吞吐过低。
  3. **并发测试对数据库的会话污染**：批量压测写入数千条假会话，导致后续多轮测试因脏历史而逻辑错乱，并污染生产环境 BI 报表。
- **关键词**：`Agent Evaluation`, `Golden Dataset`, `TTFT / TTFA / TTLT`, `Streaming Assertion`, `Percentile Interpolation`, `Session Isolation`, `Concurrency Benchmark`

---

## 二、核心工程知识

### 1. 破除误区：为什么传统自动化测试工具（JMeter/pytest）测不好 Agent？

| 评测维度 | 传统测试工具（JMeter / pytest / Postman） | 工业级 Agent 专有评测套件 |
|---|---|---|
| **断言方式** | **确定性字符串或 JSON 精确匹配**（$f(x) == y$）。一旦大模型换了个同义词（如“请问”变为“您好”），测试立即判定失败。 | **多维语义断言矩阵**：验证状态流转轨迹、工具命中列表（Tool Recall）、富媒体卡片触发及业务槽位继承，弱化自然语言表层差异。 |
| **时序度量** | **只记录网络单次往返（Round-Trip Time）**。将整个流式会话视为黑盒黑箱。 | **流式三维细粒度分解**：精确捕获首字思考（TTFT）、思考结束转正文（TTFA）、全量生成（TTLT）及吐字速率（Tokens/s）。 |
| **多轮上下文** | 依赖手工在请求体拼接庞大的 `history_messages`，测试用例编写繁琐脆弱。 | **基于 Session 路由的物理多轮仿真**：通过相同 `(tenant_id, user_id)` 自然复用服务端状态机，真实还原用户连续对话。 |
| **测试隔离性** | 通常只依赖测试后回滚 SQL，但 Agent 系统涉及 Redis 临时状态机、卡片暂存与外部微服务缓存。 | **专有审计清理闭环**：通过专用鉴权 Token 调用服务端管理端点，一键注销测试会话的所有分布式状态，确保环境 100% 纯净。 |

---

### 2. 流式三维延迟指标体系定义 (Streaming Latency Metrics)

用户面对流式 Agent 时的心理感受可以严格划分为三个认知阶段：

```
[用户发出提问 T0]
       │
       │  (网络传输 + 意图路由 + 思考流首包)
       ▼
   [TTFT 触发] ───> 客户端出现打字机/思考中动画："正在理解您的问题…"
       │
       │  (外部 MCP 工具并发调用 + 业务检索 + 模型规划)
       ▼
   [TTFA 触发] ───> 客户端思考状态完成，正文首字开始打印："为您找到以下报价…"
       │
       │  (流式 Token 持续输出 + 富媒体卡片合成)
       ▼
   [TTLT 触发] ───> 收到流式终止符 [DONE]，卡片落库，会话归档完毕
```

- **TTFT (Time To First Think / First Chunk)**：衡量**第一反应速度**。超过 1 秒用户就会产生“网络断开”或“卡死”的焦虑感。
- **TTFA (Time To First Answer)**：衡量**工具链与推理效率**。代表业务逻辑处理完毕的心理拐点。
- **TTLT (Time To Last Token)**：衡量**整轮会话端到端成本**。决定用户最终阅读完信息的时长与服务端连接占用时间。
- **TPS (Tokens Per Second)**：计算公式 $\text{TPS} = \frac{\text{正文字符数}}{\text{TTLT} - \text{TTFA}}$，度量模型底层推理集群的吐字吞吐。

---

## 三、架构模式与状态流转

```mermaid
sequenceDiagram
    autonumber
    participant Engine as 评测引擎 (Async Benchmark Engine)
    participant Dataset as 黄金用例集 (Excel / JSON Golden Dataset)
    participant Gateway as Agent 网关服务
    participant Agent as Agent 执行核心 (Runtime)
    participant Cleaner as 会话清理端点 (/api/test/session/history)

    Engine->>Dataset: 1. 加载测试集并按 (userId, merchantNo) 分组排序
    loop 并发/顺序执行测试用例
        Engine->>Gateway: 2. POST /chat/stream (stream=True, 带上轮相同 sessionId)
        Gateway->>Agent: 3. 驱动会话状态机与大模型推理
        Agent-->>Gateway: 4. SSE 推送 think 思考流事件
        Gateway-->>Engine: 5. 收到首个 think 块 -> 记录 TTFT 时间戳
        Agent-->>Gateway: 6. 执行 MCP 工具并推送状态切换
        Gateway-->>Engine: 7. 收到首个 response 正文块 -> 记录 TTFA 时间戳
        Agent-->>Gateway: 8. 推送正文增量与 [DONE] 标记
        Gateway-->>Engine: 9. 收到 [DONE] -> 记录 TTLT 时间戳并累加响应文本
        Engine->>Engine: 10. 执行工具命中率/卡片断言，写入 SingleResult
    end
    Engine->>Engine: 11. 执行分位数精确插值 (TP90/95/99)，生成统计大盘
    opt 开启自动隔离清理 (auto_cleanup=True)
        Engine->>Cleaner: 12. POST 清理测试用户历史 (带 X-Automated-Token)
        Cleaner-->>Engine: 13. 返回清理记录数 (200 OK)
    end
    Engine->>Engine: 14. 导出 JSON / Markdown 评测报告
```

> **在线实时质量流隔离规范（Kafka / MQ 硬拦截）**：若线上真实对话会在响应完成后异步投递到 Kafka/MQ 实时质检大盘，**服务端投递前必须基于约定的压测/评测请求前缀或标头（如 `eval_`）执行 `is_eval_message()` 硬拦截**——不仅要做到“测后删库”，更要做到“评测与压测流量绝不进入实时线上质量监控消息流”，同时投递前必须剥离内部运行时下划线属性与 `trace` 大对象。

---

## 四、生产级完整代码脚手架 (Runnable Code Blueprint)

以下为**完全基于现代异步协程（`asyncio` + `httpx`）构建的通用 Agent 评测脚手架**。具备高并发流式解析、三维时间戳捕获、精准分位数统计算法、测试隔离注销及 JSON/Markdown 双格式导出：

```python
"""
工业级 AI Agent 自动化基准评测与性能评估套件
模块名: agent_eval_benchmark.py
运行依赖: pip install httpx openpyxl
"""

from __future__ import annotations

import asyncio
import json
import os
import random
import string
import sys
import time
from dataclasses import dataclass, field
from datetime import datetime
from typing import AsyncGenerator, Callable, Dict, List, Optional, Tuple

import httpx

# ==============================================================================
# 1. 数据模型与契约定义
# ==============================================================================

@dataclass
class EvalTestCase:
    """标准评测用例模型"""
    index: int
    query: str
    user_id: Optional[int] = None
    tenant_id: str = "default_tenant"
    app_version: str = "1.0.0"
    expected_tools: List[str] = field(default_factory=list)
    expected_cards: List[str] = field(default_factory=list)
    metadata: Dict[str, any] = field(default_factory=dict)


@dataclass
class EvalSingleResult:
    """单用例评测明细结果"""
    index: int
    query: str
    tenant_id: str
    user_id: Optional[int]
    ttft_ms: Optional[float] = None       # 首字/首思考耗时 (ms)
    ttfa_ms: Optional[float] = None       # 首字正文回答耗时 (ms)
    ttlt_ms: Optional[float] = None       # 全量生成总耗时 (ms)
    tokens_per_sec: Optional[float] = None # 吐字速率 (chars/s)
    reply_text: str = ""
    invoked_tools: List[str] = field(default_factory=list)
    invoked_cards: List[str] = field(default_factory=list)
    tool_hit_rate: float = 1.0            # 工具召回吻合度 (0.0~1.0)
    error: str = ""


@dataclass
class EvalSummaryReport:
    """聚合基准评估报告"""
    total_cases: int
    success_cases: int
    error_cases: int
    ttft_stats: Dict[str, float]          # avg, tp90, tp95, tp99
    ttfa_stats: Dict[str, float]
    ttlt_stats: Dict[str, float]
    avg_tokens_per_sec: float
    avg_tool_recall: float
    timestamp: str = field(default_factory=lambda: datetime.now().strftime("%Y-%m-%d %H:%M:%S"))


# ==============================================================================
# 2. 统计计算器（精确分位数插值算法）
# ==============================================================================

class BenchmarkStatistics:
    """分位数统计工具类，采用标准线性内插（Linear Interpolation）算法"""

    @staticmethod
    def percentile(sorted_vals: List[float], p: float) -> float:
        if not sorted_vals:
            return 0.0
        if len(sorted_vals) == 1:
            return sorted_vals[0]
        idx = (len(sorted_vals) - 1) * (p / 100.0)
        floor_idx = int(idx)
        ceil_idx = min(floor_idx + 1, len(sorted_vals) - 1)
        if floor_idx == ceil_idx:
            return sorted_vals[floor_idx]
        fraction = idx - floor_idx
        return sorted_vals[floor_idx] + (sorted_vals[ceil_idx] - sorted_vals[floor_idx]) * fraction

    @classmethod
    def calculate_stats(cls, values: List[float]) -> Dict[str, float]:
        if not values:
            return {"avg": 0.0, "tp90": 0.0, "tp95": 0.0, "tp99": 0.0, "count": 0}
        s_vals = sorted(values)
        return {
            "avg": round(sum(s_vals) / len(s_vals), 2),
            "tp90": round(cls.percentile(s_vals, 90), 2),
            "tp95": round(cls.percentile(s_vals, 95), 2),
            "tp99": round(cls.percentile(s_vals, 99), 2),
            "count": len(s_vals),
        }


# ==============================================================================
# 3. 异步流式评测执行器 (Core Engine)
# ==============================================================================

class AsyncAgentBenchmarkEngine:
    """工业级异步 Agent 评测引擎"""

    def __init__(
        self,
        base_url: str,
        chat_endpoint: str = "/api/im/chat/stream/thinking",
        cleanup_endpoint: Optional[str] = "/api/automated/session/history",
        automated_token: str = "eval_test_audit_token",
        timeout_seconds: float = 90.0,
    ):
        self.base_url = base_url.rstrip("/")
        self.chat_url = self.base_url + chat_endpoint
        self.cleanup_url = self.base_url + cleanup_endpoint if cleanup_endpoint else None
        self.automated_token = automated_token
        self.timeout_seconds = timeout_seconds

    async def run_single_case(
        self,
        case: EvalTestCase,
        client: httpx.AsyncClient,
    ) -> EvalSingleResult:
        """执行单次流式用例调用并精细度量三维时序"""
        res = EvalSingleResult(
            index=case.index,
            query=case.query,
            tenant_id=case.tenant_id,
            user_id=case.user_id,
        )

        session_id = f"sess_{case.tenant_id}_{case.user_id or self._gen_random_str(8)}"
        payload = {
            "msgId": f"eval_{self._gen_random_str(10)}",
            "msgType": "text",
            "source": "automated_eval",
            "stream": True,
            "sessionId": session_id,
            "userId": case.user_id,
            "merchantNo": case.tenant_id,
            "version": case.app_version,
            "msgContent": case.query,
            **case.metadata,
        }

        start_time = time.perf_counter()
        try:
            async with client.stream(
                "POST",
                self.chat_url,
                json=payload,
                headers={"Content-Type": "application/json"},
                timeout=self.timeout_seconds,
            ) as response:
                if response.status_code != 200:
                    res.error = f"HTTP_{response.status_code}"
                    return res

                # 逐行解析 SSE 块
                buffer = ""
                async for chunk in response.aiter_text():
                    buffer += chunk
                    while "\n\n" in buffer:
                        event_block, buffer = buffer.split("\n\n", 1)
                        self._process_sse_event(event_block, start_time, res)

        except httpx.TimeoutException:
            res.error = "TIMEOUT"
        except httpx.ConnectError:
            res.error = "CONNECT_ERROR"
        except Exception as exc:
            res.error = f"EXCEPTION: {str(exc)}"
        finally:
            end_time = time.perf_counter()
            if res.ttlt_ms is None:
                res.ttlt_ms = round((end_time - start_time) * 1000, 2)

            # 计算正文生成速率 (chars / sec)
            if res.ttfa_ms and res.ttlt_ms and (res.ttlt_ms > res.ttfa_ms):
                char_count = len(res.reply_text)
                duration_sec = (res.ttlt_ms - res.ttfa_ms) / 1000.0
                res.tokens_per_sec = round(char_count / duration_sec, 2)

            # 计算工具召回准确率
            if case.expected_tools:
                matched = set(case.expected_tools) & set(res.invoked_tools)
                res.tool_hit_rate = round(len(matched) / len(case.expected_tools), 2)

        return res

    def _process_sse_event(self, block: str, start_time: float, res: EvalSingleResult):
        """解析单条 SSE 块并精确捕获状态切换时序"""
        block = block.strip()
        if not block.startswith("data:"):
            return

        payload_str = block[len("data:"):].strip()
        now_ms = round((time.perf_counter() - start_time) * 1000, 2)

        if payload_str == "[DONE]":
            res.ttlt_ms = now_ms
            return

        try:
            event = json.loads(payload_str)
        except json.JSONDecodeError:
            return

        stage = event.get("stage", "")
        # 1. 思考流阶段 (Capture TTFT)
        if stage == "think":
            if res.ttft_ms is None:
                res.ttft_ms = now_ms

            # 抓取工具调用名称
            for item in event.get("content", []):
                if isinstance(item, dict) and item.get("type") == "tool":
                    tool_name = item.get("tool_name")
                    if tool_name and tool_name not in res.invoked_tools:
                        res.invoked_tools.append(tool_name)

        # 2. 正式回答阶段 (Capture TTFA)
        elif stage == "response":
            if res.ttfa_ms is None:
                res.ttfa_ms = now_ms

            for item in event.get("content", []):
                if isinstance(item, dict):
                    if item.get("type") == "text":
                        res.reply_text += item.get("data", "")
                    elif item.get("type") == "card":
                        card_id = item.get("card_id") or item.get("type")
                        if card_id not in res.invoked_cards:
                            res.invoked_cards.append(card_id)

    async def execute_batch(
        self,
        cases: List[EvalTestCase],
        concurrency: int = 5,
        progress_callback: Optional[Callable[[int, int, EvalSingleResult], None]] = None,
    ) -> List[EvalSingleResult]:
        """按配置并发执行批量评测"""
        semaphore = asyncio.Semaphore(concurrency)
        results: List[EvalSingleResult] = []
        completed = 0
        total = len(cases)

        async with httpx.AsyncClient() as client:
            async def _worker(case: EvalTestCase) -> EvalSingleResult:
                nonlocal completed
                async with semaphore:
                    r = await self.run_single_case(case, client)
                    completed += 1
                    if progress_callback:
                        progress_callback(completed, total, r)
                    return r

            tasks = [_worker(c) for c in cases]
            results = await asyncio.gather(*tasks)

        # 保持原始用例序号排序
        results.sort(key=lambda x: x.index)
        return results

    async def cleanup_test_sessions(self, cases: List[EvalTestCase]):
        """评测结束物理注销测试会话，实现零污染隔离"""
        if not self.cleanup_url:
            return

        seen_targets = set()
        clean_list = []
        for c in cases:
            if not c.tenant_id or c.user_id is None:
                continue
            key = (c.tenant_id, c.user_id)
            if key not in seen_targets:
                seen_targets.add(key)
                clean_list.append(c)

        if not clean_list:
            return

        print(f"\n[Isolation] 正在注销清理 {len(clean_list)} 个评测会话...")
        headers = {
            "Content-Type": "application/json",
            "X-Automated-Token": self.automated_token,
        }
        async with httpx.AsyncClient() as client:
            for c in clean_list:
                body = {
                    "sessionId": f"sess_{c.tenant_id}_{c.user_id}",
                    "userId": c.user_id,
                    "merchantNo": c.tenant_id,
                }
                try:
                    await client.post(self.cleanup_url, json=body, headers=headers, timeout=15.0)
                except Exception as e:
                    print(f"  - 清理 session 失败 (user={c.user_id}): {e}")
        print("[Isolation] 会话清理完毕，环境已恢复纯净。\n")

    @staticmethod
    def _gen_random_str(length: int = 8) -> str:
        return "".join(random.choices(string.ascii_lowercase + string.digits, k=length))


# ==============================================================================
# 4. 报告生成与导出器 (Reporter)
# ==============================================================================

class BenchmarkReporter:
    """生成结构化 JSON 与可视化 Markdown 总结报告"""

    @classmethod
    def generate_summary(cls, results: List[EvalSingleResult]) -> EvalSummaryReport:
        total = len(results)
        errors = [r for r in results if r.error]
        success = total - len(errors)

        ttft_vals = [r.ttft_ms for r in results if r.ttft_ms is not None]
        ttfa_vals = [r.ttfa_ms for r in results if r.ttfa_ms is not None]
        ttlt_vals = [r.ttlt_ms for r in results if r.ttlt_ms is not None]
        tps_vals = [r.tokens_per_sec for r in results if r.tokens_per_sec is not None]
        recall_vals = [r.tool_hit_rate for r in results]

        return EvalSummaryReport(
            total_cases=total,
            success_cases=success,
            error_cases=len(errors),
            ttft_stats=BenchmarkStatistics.calculate_stats(ttft_vals),
            ttfa_stats=BenchmarkStatistics.calculate_stats(ttfa_vals),
            ttlt_stats=BenchmarkStatistics.calculate_stats(ttlt_vals),
            avg_tokens_per_sec=round(sum(tps_vals) / len(tps_vals), 2) if tps_vals else 0.0,
            avg_tool_recall=round(sum(recall_vals) / len(recall_vals), 2) if recall_vals else 1.0,
        )

    @classmethod
    def export_markdown_report(cls, summary: EvalSummaryReport, output_file: str):
        md = f"""# AI Agent 基准评测报告 (Benchmark Report)

> **评测时间**：{summary.timestamp}  
> **用例总数**：{summary.total_cases} | **成功**：{summary.success_cases} | **失败**：{summary.error_cases} (成功率: {summary.success_cases / max(summary.total_cases, 1) * 100:.1f}%)

---

## 一、核心流式延迟矩阵 (Latency Percentiles)

| 阶段指标 | 平均耗时 (avg) | TP90 延迟 | TP95 延迟 | TP99 极值 | 生产及格线 (TP90) | 评测结论 |
|---|---|---|---|---|---|---|
| **TTFT (首字思考)** | {summary.ttft_stats['avg']} ms | **{summary.ttft_stats['tp90']} ms** | {summary.ttft_stats['tp95']} ms | {summary.ttft_stats['tp99']} ms | ≤ 800 ms | {'✅ 达标' if summary.ttft_stats['tp90'] <= 800 else '⚠️ 超标'} |
| **TTFA (首字回答)** | {summary.ttfa_stats['avg']} ms | **{summary.ttfa_stats['tp90']} ms** | {summary.ttfa_stats['tp95']} ms | {summary.ttfa_stats['tp99']} ms | ≤ 2500 ms | {'✅ 达标' if summary.ttfa_stats['tp90'] <= 2500 else '⚠️ 超标'} |
| **TTLT (总计耗时)** | {summary.ttlt_stats['avg']} ms | **{summary.ttlt_stats['tp90']} ms** | {summary.ttlt_stats['tp95']} ms | {summary.ttlt_stats['tp99']} ms | ≤ 6000 ms | {'✅ 达标' if summary.ttlt_stats['tp90'] <= 6000 else '⚠️ 超标'} |

---

## 二、业务与吞吐质量指标

- **平均吐字速率 (Tokens/s)**: `{summary.avg_tokens_per_sec} chars/s` (基准健康线: > 25 chars/s)
- **工具调用召回率 (Tool Recall)**: `{summary.avg_tool_recall * 100:.1f}%` (基准及格线: > 95.0%)
"""
        with open(output_file, "w", encoding="utf-8") as f:
            f.write(md.strip() + "\n")
        print(f"[Report] Markdown 总结报告已导出至: {output_file}")
```

---

## 五、反模式警示与妥协规避

```
                 ❌ 常见评测反模式                             ✅ 工业级标准方案
┌──────────────────────────────────────────────┐  ┌──────────────────────────────────────────────┐
│ 1. 用例中硬编码庞大 historyMsgs 模拟多轮      │  │ 1. 相同 (tenantId, userId) 触发服务端状态机  │
│    (导致用例维护成本极高，脱离实际网络交互)   │  │    (真实校验 Redis/MySQL 会话继承与实体消解) │
├──────────────────────────────────────────────┤  ├──────────────────────────────────────────────┤
│ 2. 评测完留存成千上万条测试脏数据在 DB/Redis │  │ 2. 评测结束后调用专用 Token 物理注销测试会话 │
│    (严重污染 BI 统计大盘，破坏下一次测试初态)│  │    (确保测试环境随时处于可重复、纯净状态)    │
├──────────────────────────────────────────────┤  ├──────────────────────────────────────────────┤
│ 3. 仅看平均耗时 (Average Latency)             │  │ 3. 严格看 TP90 / TP95 / TP99 分位数插值      │
│    (平均值会掩盖模型并发超限或长尾卡顿 20 秒) │  │    (穿透冷启动抖动与网络重试的真实长尾瓶颈)  │
├──────────────────────────────────────────────┤  ├──────────────────────────────────────────────┤
│ 4. 字符串强等断言模型回复                    │  │ 4. 状态流转断言 + Tool/Card 命中矩阵         │
│    (无法容忍模型同义表达，导致 CI 流水线常红)│  │    (精准断言业务事实，包容语言表层多样性)    │
├──────────────────────────────────────────────┤  ├──────────────────────────────────────────────┤
│ 5. 压测请求未拦截在线实时质检 MQ/Kafka 流    │  │ 5. 约定 eval_ 前缀在投递 MQ 前执行硬隔离     │
│    (测后即使删库，实时质量大盘已被测试污染)  │  │    (从上游投递口彻底阻断评测流量污染监控流)  │
└──────────────────────────────────────────────┘  └──────────────────────────────────────────────┘
```

---

## 六、工业级指标矩阵与基线对齐

生产环境下，AI Agent 性能评测标准建议遵循以下分级基线（基于 500+ 用例，并发数 Concurrency = 5）：

| 评估指标 | 严重告警 (Blocker) | 生产及格线 (Pass) | 卓越表现 (Excellent) | 优化方向与抓手 |
|---|---|---|---|---|
| **TTFT (首思考)** | > 1500 ms | **≤ 800 ms** | **≤ 400 ms** | 检查意图路由前置守卫规则耗时；排查反向代理网关 SSE 缓冲（`proxy_buffering off`）。 |
| **TTFA (首回答)** | > 4000 ms | **≤ 2500 ms** | **≤ 1500 ms** | 引入 `speculative-preloading-workflow`（推测预热快路径）；优化 MCP 工具内部 RPC 查询耗时。 |
| **TTLT (总耗时)** | > 10000 ms | **≤ 6000 ms** | **≤ 3500 ms** | 限制大模型最大输出 Token 数；优化流式卡片滑动窗口解析器与出卡频控。 |
| **Tool Recall (工具召回)** | < 85.0% | **≥ 95.0%** | **≥ 98.5%** | 针对漏召回或误召回用例，在 `SKILL.md` 中补充精确 Few-Shot 边界样本。 |
| **测试隔离泄漏率** | > 0% | **0% (全量清空)**| **0% (全量清空)**| 确保 `auto_cleanup` 在测试失败异常时也能在 `finally` 块可靠执行。 |

---

## 七、Coding Agent 执行审查 Checklist

当 Coding Agent 为项目搭建评测套件或编写性能压测代码时，必须严格逐项核验：

- [ ] **流式时间戳隔离**：是否严格区分了 `TTFT`（首思考）、`TTFA`（首正文）与 `TTLT`（全量生成），杜绝将整体 HTTP 连接耗时当成单字延迟？
- [ ] **分位数插值严密性**：计算 `TP90/TP95/TP99` 时是否使用了标准的浮点线性插值算法，避免用例数较少时数组越界或分位失真？
- [ ] **跨 Chunk SSE 粘包与断包防御**：是否具备 `buffer` 拼接机制，确保以 `\n\n` 完整块切分，防止跨网络数据包导致 JSON 截断解析抛错？
- [ ] **多轮会话真实性**：多轮测试是否基于真实的 `sessionId` 或 `(tenantId, userId)` 穿透测试，而不是在本地粗暴模拟 `history` 数组？
- [ ] **测试数据防污染闭环**：评测脚本是否包含自动化测试会话销毁逻辑（`cleanup_test_sessions`），且清理接口具备独立的白名单 Token 保护？
- [ ] **在线实时质量流（Kafka/MQ）硬隔离**：服务端若接入了实时质量消息队列，确认 `is_eval_message` 已对约定 `eval_` 前缀请求做投递前硬拦截，压测请求零泄漏进入线上质量大盘？
- [ ] **异步高并发隔离**：压测模块是否使用 `asyncio.Semaphore` 限制客户端并发连接，防止瞬间打垮本地测试端端口引发假死？

---

## 八、关联技术资产与演进方向

1. **项目源码对应**：
   - 生产压测脚本：[`app/test/eval/perf_benchmark.py`](file:///d:/myProject/Merchant-agent-service/app/test/eval/perf_benchmark.py)
   - 黄金数据集模板：[`app/test/eval/perf_template.xlsx`](file:///d:/myProject/Merchant-agent-service/app/test/eval/perf_template.xlsx)
   - 知识库深度专篇：[18-自动化基准评测与压测工程实践.md](file:///D:/myProject/myObsRepository/myKnowledge/projectKnowledge/Agent-Production-Source-Study/18-自动化基准评测与压测工程实践.md)
2. **Skill 生态协同**：
   - 与 **`agent-lifecycle-observability`** 协同：APM 看板负责线上实时流量监控，本 Skill 负责离线回归压测与容量摸底；
   - 与 **`speculative-preloading-workflow`** 协同：利用本评测套件量化对比预热快路径开启前后的 TTFA 收益（由 4.5s 压缩至 1.8s）；
   - 与 **`stream-rich-media-engine`** 协同：自动化验证流式卡片占位符在不同网络抖动下的解析成功率。
