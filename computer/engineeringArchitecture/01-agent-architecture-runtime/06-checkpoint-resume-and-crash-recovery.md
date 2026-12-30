---
title: 2.3 Checkpoint、状态持久化与恢复控制
domain: 01-agent-architecture-runtime
priority: P0
depth: S
status: 已理解
cs_prerequisites:
  - ../csFoundation/05-database-systems/README.md
  - ../csFoundation/07-cross-domain/03-consistency-spectrum-and-agent-memory.md
updated: 2026-12-30
---

# 2.3 Checkpoint、状态持久化与恢复控制

> **一句话定位**：Checkpoint 不是简单的 `AgentState` 备份，而是支撑 **Pause / Resume / Cancel 与 Worker Crash Recovery** 的可恢复执行快照；但在外部副作用面前，**数据库 CAS 无法替代端到端幂等**。

---

## 1. 学习目标
- 掌握生产级 **Checkpoint** 的核心字段设计、落盘粒度取舍，以及 **PostgreSQL（权威状态）vs Redis（热状态）** 的职责边界。
- 能够设计无阻塞的 **Pause / Resume / Cancel** 跨层控制流，避免 Resume 与 Cancel 之间的 **TOCTOU 竞争**。
- 掌握 **Lease + Heartbeat + Fencing Token** 防止脑裂接管的机制，并解决“Tool 执行成功但 Checkpoint 未落盘”的崩溃窗口难题。

---

## 2. 前置知识（来自 `csFoundation`）
- [05-数据库系统原理：事务、WAL、锁与幂等](../../csFoundation/05-database-systems/README.md) —— 原子事务提交、条件 CAS 更新、Outbox 模式。
- [X.3 一致性谱系：单机事务与 Agent Memory](../../csFoundation/07-cross-domain/03-consistency-spectrum-and-agent-memory.md) —— HITL Checkpoint 与外部副作用一致性边界。

---

## 3. Checkpoint 本质与持久化边界（`2.3.1`）

### 3.1 Checkpoint 到底存什么？
Checkpoint 是**可恢复执行快照（Resumable Execution Snapshot）**，绝不仅仅是聊天记录或 `AgentState`：

| 字段类别 | 关键字段 | 工程作用 |
| :--- | :--- | :--- |
| **身份与隔离** | `task_id`、`tenant_id` | 唯一绑定任务与租户，防止跨租户恢复或串数据 |
| **执行游标** | `step_id`、`next_node` | 明确当前已推进到第几步、恢复后从哪个节点继续 |
| **状态快照** | `agent_state`（含裁剪后的 `messages`、预算消耗等） | 恢复模型推理与上下文装配所需的纯数据状态 |
| **挂起上下文** | `pending_interrupt`、`pending_tool_calls` | 记录 HITL 审批请求或尚未完成的工具调用意图 |
| **并发控制** | `state_version`、`checkpoint_version` | 支撑乐观锁 Version CAS，防止并发写覆盖或旧快照回退 |

### 3.2 落盘粒度与存储选型权衡
- **每 Superstep 持久化 vs 关键节点持久化**：
  - *每 Superstep 持久化*：恢复粒度最细，崩溃最多重放 1 步，但 DB 写入频率高。
  - *关键节点持久化*：写入成本低，但崩溃后需要重放多步推理，Token 与外部重放风险更高。生产级多步 Tool Agent 通常倾向**每个 Superstep（至少每次 Model/Tool 边界）异步/轻量持久化**。
- **PostgreSQL vs Redis 职责边界**：
  - **PostgreSQL**：作为 Task 状态与 Checkpoint 的**权威持久化来源（Source of Truth）**，利用本地事务原子更新任务状态与最新 Checkpoint，并利用 `Version CAS` 保证并发修改不丢更新。
  - **Redis**：仅承担热状态缓存、分布式租约信号、SSE 事件流缓冲与实时控制通知，**绝不单独作为核心 Checkpoint 权威存储**。
- **重要边界**：**数据库事务原子提交 + Version CAS 只能保证内部状态表与 Checkpoint 一致，不能解决外部 Tool 副作用重复执行问题**。

---

## 4. Pause / Resume / Cancel 控制流（`2.3.2`）

### 4.1 核心设计原则
1. **Pause 不阻塞 Worker**：触发 HITL 或人工暂停时，Runtime 必须将 Checkpoint 落盘、更新状态后**彻底释放协程/线程资源**，绝不能 `sleep` 或挂起协程死等人工点击。
2. **HITL 审批状态与 Task 生命周期状态分离**：例如表设计上将 `approval_status`（`PENDING / APPROVED / REJECTED / EXPIRED`）与 `task_status`（`WAITING_APPROVAL / RUNNING / CANCELLED`）解耦，避免多级审批或审批超时演化出指数级状态组合爆炸。
3. **终态不可逆 & 取消 ≠ 回滚**：用户点 Cancel 后，只能阻止**尚未执行**的后续步骤，**已经成功调用并落地的外部副作用（如已发邮件、已扣款）不会因为 Cancel 自动回滚**（需要业务补偿机制）。

### 4.2 Resume 必须重检的六项前置条件与防 TOCTOU 竞争

**TOCTOU（Time-of-Check to Time-of-Use）风险**：如果校验“任务未取消”后、真正派发恢复前，用户恰好点击了 Cancel，若非原子操作就会出现“已取消的任务又被恢复跑起来”。

```mermaid
sequenceDiagram
    participant U as User / Approver
    participant G as Java Gateway
    participant PG as PostgreSQL
    participant R as Redis
    participant W as Python Runtime Worker

    Note over G,W: 1. 跨层 Cancel 协作
    U->>G: POST /tasks/{id}/cancel
    G->>PG: 原子 CAS 更新 status='CANCELLED' (仅非终态允许)
    G->>R: 发布 cancel:{task_id} 信号
    W->>R: 节点/I/O 边界检查取消标记，主动中止退出

    Note over U,W: 2. Resume 原子防 TOCTOU
    U->>G: POST /tasks/{id}/approve
    G->>PG: 事务校验: 任务非终态 + 未过 Deadline + 审批人权限 + 预算充足
    G->>PG: 原子 CAS: WHERE status='WAITING_APPROVAL' AND version=? -> 'QUEUED'
    G->>W: 投递恢复执行请求 (携带 fencing_token / checkpoint_version)
    W->>PG: 抢占执行权并核对最新 Checkpoint 版本后继续
```

**Resume 恢复前必查清单**：
1. **Task 状态**：仍处于可恢复状态（`PAUSED` / `WAITING_APPROVAL`），未被 `CANCELLED` 或 `TIMED_OUT`。
2. **Deadline**：当前时间未超过绝对截止时间。
3. **权限重验**：发起恢复者/原用户是否仍拥有租户及目标 Tool 的执行权限。
4. **预算充足**：Remaining Steps 与 Tenant/Task Token Budget 仍大于最小阈值。
5. **Checkpoint 版本**：加载目标 `checkpoint_version` 未过期或未被替代。
6. **执行权（Ownership）**：通过原子抢占或 `fencing_token` 确认当前 Worker 合法持有执行权。

---

## 5. Runtime Crash Recovery 与崩溃窗口治理（`2.3.3`）

### 5.1 Worker 生命周期与 Task 生命周期分离
Python Worker 可能随时因为 `OOMKilled`、发版重启或节点宕机而消失，但 Task 必须在集群内安全接管：
- **Lease（租约）+ Heartbeat（心跳）**：Worker 抢占任务后，在数据库或协调层获得带过期时间 `lease_expires_at` 的租约，执行期间周期性续约。
- **Lease Expiration 接管**：若 Worker 崩溃停止续约，租约过期后，扫表器/调度器允许新 Worker 抢占该任务，并从**最新完整 Checkpoint** 恢复运行。

### 5.2 Split Brain 与 Fencing Token
**风险场景（脑裂）**：Worker A 发生长时间 GC 或网络分区卡顿，租约过期；Worker B 接管了任务并开始执行；随后 Worker A 苏醒过来，拿着旧上下文继续往数据库写 Checkpoint 或调外部工具。

**工程解法——Fencing Token（单调递增执行代数）**：
- 每次成功抢占租约时，数据库原子递增任务的 `fencing_token`（如从 `1` 变为 `2`）。
- 后续所有写 Checkpoint、改任务状态、甚至下游支持校验的 Tool Server 请求都必须携带并校验 `WHERE fencing_token = current_token`；旧 Worker A 携带的 `token = 1` 会被直接拒绝。

### 5.3 崩溃窗口：“Tool 已成功，Checkpoint 未落盘”

```text
[加载 Step 3] ──► [调用支付/发券 Tool：外部已成功!] ──► 💥 Worker 崩溃 (Checkpoint 未写入 Step 4)
```

恢复后，新 Worker 看到的最新 Checkpoint 仍是 Step 3，可能会再次走到同一 Tool Call：
1. **稳定 `Idempotency-Key`**：由 Runtime 基于 `(task_id, step_id, tool_call_index)` 确定性生成，**不能用随机 UUID，也不能让模型每次自己编**。这样重放时下游拿到完全相同的幂等键。
2. **外部状态查证（Read-before-Retry）**：对关键写操作，恢复执行前或遇到幂等冲突时先查证外部业务单据真实状态，再把已知结果补写成 Observation。
3. **Outbox 模式**：当 Tool 侧属于内部业务库时，将副作用与幂等去重表放入同一本地事务，配合 Outbox 保证最终一致。
4. **核心认知边界**：**不要把端到端 `exactly-once` 当作任意外部第三方系统都能保证的能力**——多数真实世界只能做到 `at-least-once 投递 + 幂等消费/状态查证`。

---

## 6. 常见错误设计与生产异常
1. **把 `cancel` 当成只需要在内存里设一个 `asyncio.Event`**：多实例部署下请求可能打到另一个 Gateway，必须以 PostgreSQL 终态 + Redis 广播双保险。
2. **没有 Fencing Token 只靠分布式锁 TTL**：GC 停顿超过 TTL 后两个 Worker 并发推进同一个 Agent Task，产生交叉污染与双倍扣费。

---

## 7. 自测题
1. 为什么数据库乐观锁 `Version CAS` 已经能防止 Checkpoint 并发覆盖，却依然不能单独解决“Worker 崩溃恢复后重复调用外部 Tool”的问题？
2. 什么是 `Fencing Token`？在 Worker A 假死卡顿、Worker B 接管任务后 Worker A 又恢复的场景中，它如何防止脑裂写入？
3. 在 HITL 恢复场景中，如何防止“校验通过准备恢复”与“用户同时点击取消”之间的 TOCTOU 竞争？
