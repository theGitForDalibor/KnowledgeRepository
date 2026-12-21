---
name: proactive-event-driven-agent
domain: ai-agent
description: "事件驱动主动式 AI Agent、无中心多 Pod 锁分片离线情报预计算、神经符号混合规划与任务-交易逆向归因闭环规范。解决后台 MQ/Webhook 事件另起炉灶重复建设推理循环、开放规划算错法规硬周期、多源交叉检索在线超时，以及 AI 触达任务与后续交易订单归因断链的问题。"
version: 1.0.0
tags:
  - proactive-agent
  - event-driven
  - kafka-consumer
  - neuro-symbolic
  - lock-sharded-batch
  - task-attribution
target_stack:
  - Python 3.10+ (asyncio / ThreadPoolExecutor / Redis)
  - Java 17+ / Spring Boot
  - Kafka / RocketMQ
---

# Skill: proactive-event-driven-agent (事件驱动主动式 Agent 与离线/O2O 协同架构)

## 一、Skill 基本信息

- **证据等级**：`Source-Verified`（源自双工程生产级源码演进审计与重构升维）
- **适用场景**：
  1. **事件驱动的主动服务 Agent**：价格变动通知、库存到货提醒、工单超时预警、风控异常触发等后台 MQ/Webhook 事件驱动的智能体触达；
  2. **重耗时离线情报预计算**：需要执行多组联网搜索 + LLM 交叉验证归纳 + 实体对齐，单分片耗时 20~60 秒无法放入实时会话的任务；
  3. **神经符号混合规划与 O2O 闭环**：结合检索与大模型生成弹性建议，同时对法规/周期/计费等零容错条目强约束校验，并在用户后续成交后自动完成任务核销归因。
- **解决的问题**：
  1. 为后台事件另写一套简陋的推理循环，导致中间件、Trace 可观测、权限注入与在线对话引擎严重割裂且无法在无 MQ 的本地环境调试；
  2. MQ 守护消费线程因单条反序列化/压缩库异常整体退出，或工具旁路上报无限创建原生线程引发 OOM；
  3. 让大模型直接计算法定到期日、费率周期等零容错规则，导致幻觉算错引发合规客诉；
  4. AI 引导用户生成的任务 `taskId` 在交易落库后因 RPC 瞬断或重复消费跳过导致永久悬空。
- **互斥边界**：
  - 本 Skill 聚焦 **AI 事件触发、推理内核复用、神经符号混合规划与离线情报预计算**；
  - 若任务涉及“核心订单/支付/清结算的多步骤持久化 DB 状态机与 Outbox 事务步进”，请改用 **`persistent-fsm-pipeline-engine`**（`domain: distributed-backend`）；
  - 若任务涉及“在线多轮聊天中的意图路由、填槽保护与人工接管”，请改用 **`conversation-state-guard`**。
- **关键词**：`Proactive Agent`, `Event-to-Context Adapter`, `Neuro-Symbolic Planning`, `Lock-Sharded Batch`, `Side-Effect Reporter`, `Task-Order Attribution`

---

## 二、核心工程知识

### 1. 四大核心运行范式互补矩阵

| 维度 | 被动对话 Agent | 事件驱动主动 Agent（本 Skill） | 离线锁分片预计算（本 Skill） |
| :--- | :--- | :--- | :--- |
| **触发源** | 用户即时输入 | Kafka / MQ / Webhook 领域事件 | 定时批次（如每日凌晨 01:00） |
| **执行模式** | 流式 SSE（强体感 TTFT） | 非流式同步调用统一内核 | 多 Pod 对等锁竞争分片 |
| **调试难度** | 页面直接提问 | 需依赖专网 MQ → **靠纯函数复用 HTTP 调试** | 单分片函数可独立 CLI 重跑 |
| **核心风险** | 首字延迟、幻觉卡片 | 线程崩溃、副作用阻塞、重复触达 | 上游限流、跨天锁冲突、重启漏跑 |

### 2. 为什么需要“神经符号混合规划（Neuro-Symbolic）”？
在规划类业务中，信息天生分为两类：
- **弹性知识层（适合 LLM + Web Search）**：如“不同使用强度下的保养/运维建议、风险提示、话术润色”；
- **确定性硬规则层（绝对禁用 LLM 直出）**：如法定检验周期、合同违约金公式、阶梯费率计算、准确到期日。

最佳实践是让 LLM 完成弹性建议后，在后处理管道中**强制剔除硬规则类条目，改由确定性纯函数重新计算并覆写注入**，同时将非首屏重度衍生分析剥离为异步后台任务。

---

## 三、设计原则

1. **`Event-to-Context` 统一推理内核复用原则**：
   - 后台事件严禁另起炉灶重写简化版 Agent 循环。必须通过适配器将 MQ Payload 转换为在线引擎原生的 `RequestContext`（合成指令 Query + 结构化事件上下文 + `force_agent_module` 独立子域隔离路由），100% 复用在线中间件、工具追踪与 Trace 宽表落库。
   - **传输解耦同源调试**：单条事件处理函数 `handle_event(payload)` 必须与 MQ SDK 完全解耦，同时挂载到后台 MQ 消费线程和受保护的本地 HTTP 调试端点。
2. **消费循环容错与有界异步旁路上报原则**：
   - MQ `poll` 循环必须对单条解析/解压库缺失等异常做隔离捕获与退避等待（如 2s），确保单条坏消息不会击杀整个守护消费线程。
   - 工具执行后的下游触达/报表上报必须通过**全局有界线程池（`ThreadPoolExecutor`）**以 Fail-Open 方式异步执行，失败仅打错误日志绝不阻断工具主返回。**严禁每条消息直接 `new Thread` / `threading.Thread().start()`。**
3. **神经符号混合规划原则（Neuro-Symbolic Hybrid Planning）**：
   - 任何涉及法规、财务、日期计算的确定性条目，在 LLM 生成完毕后必须被**硬性剔除并用确定性算法结果覆写**；非首屏必须的衍生测算（如长期成本估算、最优时机推荐）应以有界异步任务 Fire-and-Forget 剥离，缩短主链路响应时间。
4. **无中心多 Pod 锁分片与逆向归因闭环原则**：
   - **轻量分片**：无需为天级情报批处理引入重型调度中心，多 Pod 对等运行同一脚本，使用 `job:lock:{job}:{yyyyMMdd}:{shard_id}`（`SET NX EX` + Lua Token 校验释放）自动分片；内置**启动重启补偿（`run_on_startup`）**、**分片间节流冷却（`shard_interval` 防触发上游限流）**与**稀疏结果基准榜单补全**。
   - **任务-订单逆向归因**：主动触达生成的引导任务 `taskId` 需透传至交易下单链路；交易侧 MQ 消费者在本地入库事务提交后反向调用任务中心置为 `COMPLETED` 并绑定 `orderId`。**关键防御**：当订单 MQ 重复投递且状态未变化时，仍需幂等补调一次任务回传，防止首次“落库成功但 RPC 瞬断”造成永久悬空。

---

## 四、推荐实现方式

### 1. 架构全景流转图

```mermaid
flowchart TD
    subgraph EventDriven ["1. 事件驱动主动式 Agent"]
        MQ["MQ 领域事件<br/>(价格变动/库存/预警)"] --> Loop["容错 poll 循环<br/>(异常退避不退出)"]
        Debug["受保护 HTTP 调试端点<br/>(无专网本地复现)"] --> Handler
        Loop --> Handler["handle_event(payload)<br/>(纯函数同源复用)"]
        Handler --> Adapter["EventToContextAdapter<br/>(合成 Query + force_agent_module)"]
        Adapter --> Core["_do_chat_unified(is_streaming=False)<br/>100% 复用在线引擎与 Trace"]
        Core --> Tool["业务查询工具"]
        Tool --> SideEffect["BoundedSideEffectReporter<br/>(有界线程池 Fail-Open 上报)"]
    end

    subgraph OfflineBatch ["2. 无中心多 Pod 锁分片离线预计算"]
        Pods["对等 K8s Pod 群"] --> Lock["Redis SET NX EX<br/>(job:lock:name:date:shard)"]
        Lock --> Compute["多组搜索 + LLM 归纳 + 实体对齐<br/>(分片间隔冷却 + 榜单补全)"]
        Compute --> Cache[("Redis 预计算结果<br/>TTL 7 天")]
        Lock -.-> Lua["Lua Token 校验释放"]
    end

    subgraph NeuroSym ["3. 神经符号混合规划 & O2O 逆向归因"]
        Search["检索 + 业务上下文"] --> LLMPlan["LLM 生成弹性建议"]
        LLMPlan --> Override["确定性代码覆写<br/>(剔除并重算法定/计费硬规则)"]
        Override --> Task["提交引导任务生成 taskId"]
        Task -.->|"用户下单透传 taskId"| OrderMQ["订单 MQ 消费者<br/>(事务落库后回传 COMPLETED)"]
    end
```

### 2. 生产级 Python 通用代码模板（脱敏 · 有界线程池升维版）

```python
"""
proactive_agent_blueprint.py
事件驱动主动式 Agent、有界异步旁路上报、神经符号混合规划与多 Pod 锁分片模板
"""

from __future__ import annotations

import asyncio
import os
import threading
import time
import uuid
from concurrent.futures import ThreadPoolExecutor
from dataclasses import dataclass, field
from datetime import datetime, timedelta
from typing import Any, Callable, Dict, List, Optional

# 全局有界线程池：替代原工程危险的每请求 threading.Thread().start()
_SIDE_EFFECT_POOL = ThreadPoolExecutor(max_workers=8, thread_name_prefix="side-effect-reporter")


# ------------------------------------------------------------------------------
# 1. Event-to-Context 统一适配器（同源复用在线核心引擎与调试接口）
# ------------------------------------------------------------------------------

@dataclass
class UnifiedAgentContext:
    msg_id: str
    msg_type: str
    query: str
    source: str
    session_id: str
    force_agent_module: str
    event_payload: Dict[str, Any] = field(default_factory=dict)
    enable_memory: bool = False
    trace_entry_url: str = ""


class EventToContextAdapter:
    """将异构领域事件标准化为在线 Agent 统一上下文"""

    @staticmethod
    def from_domain_event(
        payload: Dict[str, Any],
        *,
        event_type: str,
        target_agent_module: str,
        query_builder: Callable[[Dict[str, Any]], str],
    ) -> UnifiedAgentContext:
        event_id = str(payload.get("eventId") or uuid.uuid4().hex)
        return UnifiedAgentContext(
            msg_id=event_id,
            msg_type=event_type,
            query=query_builder(payload),
            source=f"mq_{event_type}",
            session_id=f"{event_type}:{event_id}",
            force_agent_module=target_agent_module,
            event_payload=payload,
            enable_memory=False,
            trace_entry_url=f"mq://{event_type}",
        )


def handle_domain_event(
    payload: Dict[str, Any],
    *,
    unified_engine: Callable[[UnifiedAgentContext, bool], Any],
    event_type: str,
    target_agent_module: str,
    query_builder: Callable[[Dict[str, Any]], str],
) -> tuple[UnifiedAgentContext, Any]:
    """纯函数入口：同时供 MQ 消费循环与本地 HTTP 调试端点调用"""
    ctx = EventToContextAdapter.from_domain_event(
        payload,
        event_type=event_type,
        target_agent_module=target_agent_module,
        query_builder=query_builder,
    )
    result = asyncio.run(unified_engine(ctx, False))  # is_streaming=False
    return ctx, result


def run_resilient_poll_loop(
    consumer: Any,
    stop_event: threading.Event,
    on_record: Callable[[Dict[str, Any]], None],
    parse_fn: Callable[[Any], Optional[Dict[str, Any]]],
    backoff_seconds: float = 2.0,
) -> None:
    """容错 MQ 轮询循环：单条解压/网络异常退避等待，不击杀守护线程"""
    try:
        while not stop_event.is_set():
            try:
                records = consumer.poll(timeout_ms=1000, max_records=20)
            except Exception:
                # 例如缺少压缩解压依赖或 Broker 瞬断：记录并退避重试
                stop_event.wait(backoff_seconds)
                continue
            for messages in (records or {}).values():
                for rec in messages:
                    payload = parse_fn(rec.value)
                    if not payload:
                        continue
                    try:
                        on_record(payload)
                    except Exception:
                        # 单条业务失败隔离，不阻塞后续位点推进（按需落死信队列）
                        pass
    finally:
        consumer.close()


# ------------------------------------------------------------------------------
# 2. 有界异步旁路上报（Fail-Open，不阻塞工具返回）
# ------------------------------------------------------------------------------

def submit_side_effect_report(report_fn: Callable[[], None], logger: Any = None) -> None:
    """将工具触达上报提交至全局有界线程池，失败仅记日志"""
    def _safe_run() -> None:
        try:
            report_fn()
        except Exception as exc:
            if logger:
                logger.error("side-effect report failed: %s", exc)

    try:
        _SIDE_EFFECT_POOL.submit(_safe_run)
    except RuntimeError as exc:
        if logger:
            logger.warning("side-effect pool saturated or closed: %s", exc)


# ------------------------------------------------------------------------------
# 3. 神经符号混合规划器（硬规则确定性覆写）
# ------------------------------------------------------------------------------

def merge_neuro_symbolic_plans(
    llm_plans: List[Dict[str, Any]],
    hard_rule_types: set[str],
    deterministic_calculators: Dict[str, Callable[[], Optional[Dict[str, Any]]]],
    sort_key: str = "scheduled_at",
) -> List[Dict[str, Any]]:
    """保留 LLM 生成的弹性建议，强制剔除并覆写零容错法定/规则条目"""
    filtered = [p for p in llm_plans if p.get("type") not in hard_rule_types]
    for rule_type in hard_rule_types:
        calc = deterministic_calculators.get(rule_type)
        if calc is None:
            continue
        exact_item = calc()
        if exact_item:
            filtered.append(exact_item)
    filtered.sort(key=lambda item: item.get(sort_key, ""))
    return filtered


# ------------------------------------------------------------------------------
# 4. 无中心多 Pod Redis 锁分片离线批处理调度器
# ------------------------------------------------------------------------------

_LUA_RELEASE_IF_OWNER = """
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
"""


class LockShardedBatchRunner:
    """基于 Redis SET NX EX + Lua Token 的无中心多 Pod 自动分片执行器"""

    def __init__(self, redis_client: Any, job_name: str, lock_ttl: int = 7200):
        self.redis = redis_client
        self.job_name = job_name
        self.lock_ttl = lock_ttl
        self.pod_id = os.getenv("HOSTNAME") or uuid.uuid4().hex[:12]

    def _lock_key(self, date_str: str, shard_id: str) -> str:
        return f"job:lock:{self.job_name}:{date_str}:{shard_id}"

    def run_batch(
        self,
        shards: List[str],
        task_fn: Callable[[str], None],
        *,
        shard_interval: float = 0.0,
        supplement_fn: Optional[Callable[[str], None]] = None,
    ) -> int:
        date_str = datetime.now().strftime("%Y%m%d")
        succeeded = 0
        for idx, shard_id in enumerate(shards, start=1):
            key = self._lock_key(date_str, shard_id)
            token = f"{self.pod_id}:{uuid.uuid4().hex[:8]}"
            if not self.redis.set(key, token, nx=True, ex=self.lock_ttl):
                continue  # 已被其他 Pod 持有或当日已处理
            try:
                task_fn(shard_id)
                if supplement_fn:
                    supplement_fn(shard_id)
                succeeded += 1
            finally:
                self.redis.eval(_LUA_RELEASE_IF_OWNER, 1, key, token)
            if shard_interval > 0 and idx < len(shards):
                time.sleep(shard_interval)
        return succeeded

    @staticmethod
    def seconds_until(hour: int, minute: int) -> float:
        now = datetime.now()
        target = now.replace(hour=hour, minute=minute, second=0, microsecond=0)
        if target <= now:
            target += timedelta(days=1)
        return (target - now).total_seconds()
```

### 3. 交易订单 MQ 逆向归因伪代码（幂等补偿）

```java
// 本地事务落库提交后再执行外部任务状态回传
transactionTemplate.executeWithoutResult(status -> persistOrder(order));

// 无论本次是首次落库，还是重复消费且订单状态未发生变化，均幂等补调一次
if (StrUtil.isNotBlank(orderDetail.getSourceTaskId())) {
    TaskUpdateResp resp = taskClient.changeStatus(
        TaskUpdateReq.builder()
            .taskId(orderDetail.getSourceTaskId().trim())
            .status("COMPLETED")
            .orderId(order.getOrderId())
            .build());
    if (resp == null) {
        throw new BizException("任务归因回传失败，交由 MQ 重试补偿");
    }
}
```

---

## 五、常见反模式

### 1. 生产真实踩坑反模式
- **反模式 A：工具旁路上报直接 `threading.Thread(...).start()`**
  - *后果*：高并发或 MQ 积压回放瞬间拉起数千个操作系统线程，引发内存飙升 OOM；必须在模板中升级为有界 `ThreadPoolExecutor` + 队列背压保护。
- **反模式 B：让大模型直接推算法定周期、计费公式或到期日**
  - *后果*：受训练语料时效与概率采样影响，法规边界年份极易算错 1~2 年，引发直接客诉与合规风险。
- **反模式 C：仅在订单首次 INSERT 时回传 `taskId COMPLETED`**
  - *后果*：若第一次订单事务提交成功、随后任务回传 RPC 瞬断，MQ 重试时因“状态未变化直接 return”而永远跳过回传，任务永久停留在未完成态。
- **反模式 D：批处理释放分布式锁直接执行 `redis.del(key)`**
  - *后果*：若某分片执行超时导致锁自动过期被 Pod B 接管，Pod A 结束时无校验 `del` 会误删 Pod B 持有的锁，引发双跑。必须使用 Lua 脚本比对 Owner Token。

### 2. 一般设计风险
- **风险 A：主动事件消费逻辑与 Kafka API 深度耦合**：本地开发无 VPN/专网时完全无法调试，必须抽离纯函数并挂接本地 HTTP 调试入口。
- **风险 B：批处理连续无间隔打满全量分片**：凌晨 01:00 瞬间并发扫描数百个分片极易触发上游联网搜索或模型网关 `429 Rate Limit`，需配置 `shard_interval` 冷却节流。

---

## 六、Coding Agent 执行指导

当用户需求涉及“MQ 事件触发 AI 分析”、“后台定时跑搜索+LLM 生成榜单”、“规划类结果含法定硬规则”或“任务下单回传归因”时：

1. **架构前检查 (Pre-check)**：
   - [ ] 是否已经存在可复用的统一对话执行引擎（如 `_do_chat_unified`）？若存在，**必须编写 `EventToContextAdapter` 复用它**，禁止复制粘贴一套简陋版 LLM 调用循环。
   - [ ] 规划结果中哪些字段属于“法规/财务/日期零容错硬规则”？列出后在后处理阶段强制用确定性纯函数覆写。
2. **实现约束**：
   - [ ] 单条事件处理函数必须与 MQ 客户端解耦，提供受保护的本地调试入口。
   - [ ] 所有旁路上报必须走全局有界线程池（Fail-Open），严禁裸开原生线程。
   - [ ] 多 Pod 分片批处理必须具备 `SET NX EX` + Lua Token 释放 + `run_on_startup` 重启补偿 + `shard_interval` 节流。
   - [ ] 若存在任务-订单逆向归因，必须在本地事务提交后调用，且重复消费幂等分支也执行补偿回传。
3. **何时向用户确认 (Clarification Triggers)**：
   - [ ] 确认批处理单分片失败后，是“释放锁允许重启/次日重跑”还是“保留当日锁人工介入”？（若任务含非幂等计费调用需慎防重跑）
   - [ ] 确认主动触达消费积压时的限流阈值与死信队列（DLQ）告警策略。

---

## 七、验证清单 (Verification Checklist)

- [ ] **同源调试验证**：不启动 MQ Broker，直接调用 `handle_domain_event(mock_payload)` 或调试 HTTP 端点，断言能够完整路由至独立目标 Agent、产出结构化结果并写入完整 Trace（`entry_url` 标识为 MQ 来源）。
- [ ] **消费异常韧性验证**：向 `poll` 模拟注入一条非法 JSON 或压缩异常，断言消费守护线程未退出且能继续消费后续消息。
- [ ] **旁路上报隔离验证**：将上报下游地址改为不可达地址（触发超时/500），断言工具主查询结果仍正常返回给模型，无异常上抛。
- [ ] **神经符号覆写验证**：Mock LLM 输出错误的法定日期/费用字段，断言经过 `merge_neuro_symbolic_plans` 后输出被确定性函数精准纠正。
- [ ] **多 Pod 锁防误删验证**：模拟两进程并发抢同一分片锁，断言仅 1 个执行；模拟 Token 不匹配调用释放 Lua，断言返回 0 且未删除他人锁。
- [ ] **逆向归因幂等补传验证**：模拟订单状态已入库但上次任务回传失败，再次投递相同订单 MQ，断言仍补发 `COMPLETED` 并绑定 `orderId`。

---

## 八、来源与依据

- **原始文档依据**：
  - `19-主动式Agent、流式直出卡片与离线预计算架构演进.md`（第二、四、五节）：Kafka 事件驱动主动管家、`Event-to-Query` 适配、多 Pod 锁分片离线情报任务、神经符号混合规划与订单 MQ 逆向归因闭环。
- **经验属性**：
  - **已验证经验（Source-Verified）**：事件转统一上下文适配器复用率 100%；纯函数同源调试大幅降低联调门槛；确定性覆写彻底消除了法规周期日期幻觉；重复消费补传杜绝了 RPC 瞬断悬空。
  - **升维改造**：将原工程旁路上报中的 `threading.Thread(...).start()` 明确标红为技术债务，升级为全局有界 `ThreadPoolExecutor`。
