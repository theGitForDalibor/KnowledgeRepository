---
title: X.3 一致性谱系：单机事务、分布式缓存与 Agent Memory
domain: 07-跨领域综合知识
priority: P0
status: 已理解 / 待复习
tags: [cross-domain, consistency, linearizability, serializability, mvcc, cache-aside, outbox, saga, agent-memory, rag]
updated: 2026-12-25
verified: false
quiz_result: 完成 X.3 五个部分及工程边界学习与验收，标为已理解 / 待复习
---

# X.3 一致性谱系：单机事务、分布式缓存与 Agent Memory

> **一句话定位**：贯通“单机 ACID 强一致 → DB + Redis 缓存双写 → Outbox/Saga 跨服务最终一致 → Agent 短期状态与 RAG 异构索引同步”，建立按业务风险分级的一致性架构决策体系。

```text
强一致 (单机 ACID / 线性一致 / 可串行化)
   │  代价：跨节点锁、RTT 延迟、可用性受限
   ▼
可控最终一致 (Outbox + CDC + 消费幂等 / Cache-Aside + TTL)
   │  代价：存在短暂异步窗口，需防范并发竞态与重复投递
   ▼
异构检索最终一致 (源库 DB ↔ HNSW 向量库 ↔ ES 倒排索引)
   │  关键红线：权限撤销/删除存在索引延迟 → 必须在组装 LLM 上下文前做权威二次校验
```

---

## 1. 一致性谱系与业务分级

- **核心一致性强度谱系**：
  - **线性一致性（Linearizability）**：属于**单对象/多副本实时顺序语义**——一旦某个写操作完成，后续所有真实时间点发生的读操作都必须看到该新值（**严格尊重真实物理时间顺序**）；
  - **事务可串行化（Serializability）**：属于**多对象事务隔离语义**——并发事务的执行结果等价于**某一个**串行执行顺序即可，**不强制要求该串行顺序与真实物理时间完全一致**；
  - **因果一致性 & Read-Your-Own-Writes**：保证有因果依赖的操作或用户自身刚写入的数据对后续读取立即可见；
  - **最终一致性（Eventual Consistency）**：停止新写入后经过一段异步传播窗口，各副本最终收敛到一致状态。
- **CAP / PACELC 工程落地**：追求越强的一致性，往往付出越高的**跨节点锁协调、多数派 RTT 延迟或分区期间可用性受限**代价（详见 [6.3 CAP 与 PACELC](../05-database-systems/16-cap-and-pacelc-tradeoffs.md)）。
- **业务分级选型**：
  - **支付扣款、账户余额、关键状态机跃迁**：强一致性优先；
  - **缓存视图、Feed 流、RAG 知识库索引**：可控最终一致优先，但涉及权限边界时必须额外兜底。

---

## 2. 单机一致性基石（DB 内核 + 应用领域模型）

- **MVCC 与版本链**：InnoDB 通过 `DB_TRX_ID`、`DB_ROLL_PTR` 与 Undo Log 版本链配合 **Read View** 实现无锁快照读——**`RC` 每次快照读生成新 Read View，`RR` 仅首次快照读生成并全程复用**（详见 [4.2 隔离级别与 MVCC](../05-database-systems/10-isolation-levels-and-mvcc.md)）。
- **行锁、间隙锁与 Next-Key Lock**：解决并发写冲突与当前读范围插入幻读（详见 [4.3 锁机制](../05-database-systems/11-locks-gap-lock-and-deadlock.md)）。
- **WAL 与内部 2PC**：Redo Log（崩溃恢复）与 Binlog（主从复制）通过 InnoDB 内部两阶段提交协调一致（详见 [5.1 WAL 与 2PC](../05-database-systems/12-wal-redo-undo-and-2pc.md)）。
- **应用层守门人**：借助 DDD **`Aggregate Root`** 封装一致性边界，配合**乐观锁 `version` 或条件更新（`WHERE status = expected`）**，从应用与数据库协同防护跨行 **Write Skew（写偏斜）**（详见 [2.2 DDD 建模](../06-software-engineering/02-ddd-bounded-context-and-domain-modeling.md)）。

---

## 3. DB 与 Redis 分布式缓存一致性

### 3.1 Cache-Aside 读写与两类双写竞态
- **标准流程**：读命中缓存直接返回，未命中则查 DB 后回填缓存；写操作更新 DB 并使缓存失效。
- **方案 A：先删缓存，再更新 DB（极易脏读）**：
  - 竞态过程：线程 1 删缓存 → 线程 2 查缓存未命中，从 DB 读到**旧值** → 线程 1 更新 DB 为新值 → 线程 2 把**旧值回填进缓存**（导致缓存长期脏数据直到 TTL 过期）。
- **方案 B：先更新 DB，再删缓存（更推荐，但仍存在极端并发竞态）**：
  - 极端竞态窗口：缓存恰好失效 → 线程 1 读 DB 拿到**旧值**后发生长 GC/线程切换停顿 → 线程 2 更新 DB 为新值并删缓存 → 线程 1 恢复后把**旧值写入缓存**。
- **工程兜底手段**：必须为缓存设置合理 **TTL 兜底**；高并发关键场景可结合**延迟双删**或通过 **Binlog / CDC（如 Canal/Debezium）异步删除缓存**消除应用进程崩溃导致的删缓存失败窗口。

### 3.2 缓存防护与分布式锁边界
- **Bloom Filter 边界**：无假阴性、有假阳性，且**标准 Bloom Filter 只增不删**（详见 [3.3 布隆过滤器](../01-data-structures-and-algorithms/14-bloom-filter-and-hyperloglog.md)）；
- **穿透 / 击穿**：分别用 Bloom Filter / 缓存空值防穿透，用**逻辑过期**或**互斥锁重建**防热点击穿（详见 [7.1 Redis](../05-database-systems/19-redis-persistence-and-data-structures.md)）；
- **Redis 分布式锁安全边界**：
  - 加锁用 **`SET key token NX EX ttl`**，释放必须通过 **Lua 脚本校验唯一 `token`** 后原子删除，防止误删别人持有的锁；
  - 仍需面对**锁续期（Watchdog）与业务执行超时**风险，以及 **Redis 主从异步复制下主节点宕机导致的锁丢失与脑裂风险**；
  - **终极红线**：Redis 锁只用于减少并发冲突，**核心资金/库存/状态流转必须以 DB 唯一约束、乐观锁或条件更新作为最终兜底**。

---

## 4. 跨服务与长流程一致性（Outbox & Saga）

### 4.1 DB + MQ 双写失败窗口与 Transactional Outbox
- **双写困境**：DB 与 MQ 不共处同一本地事务——先写 DB 再发 MQ 可能因宕机/超时丢消息，先发 MQ 再写 DB 可能因 DB 回滚发出“幽灵消息”。
- **Transactional Outbox 解法**：
  1. 在**同一个本地 DB 事务**内同时完成业务表写入与 **Outbox 消息表**插入；
  2. **Debezium / CDC** 或后台轮询异步将 Outbox 事件投递到 MQ；
  3. MQ/CDC 在投递成功、更新状态前宕机可能引发**重复投递**，因此消费者必须将 **`event_id` 唯一约束（消费记录表）与业务副作用放在同一个本地事务边界**内实现幂等消费；
  - **本质边界**：Outbox 实现的是可靠的**最终一致（At-Least-Once + 消费幂等）**，**不是跨系统的原子事务**。

### 4.2 Saga 长流程补偿边界
- 将长事务拆分为多个正向本地事务与对应的逆向补偿操作（详见 [6.5 分布式事务](../05-database-systems/18-distributed-transactions-2pc-tcc-saga-outbox.md)）；
- **关键边界**：**Saga 补偿是新的正向业务操作，不等于数据库物理回滚，且全程不具备 ACID 隔离性**（并发请求可见中间态）；必须依托**状态机 + 幂等键**防止并发下的**重复补偿**与**脏回滚**。

---

## 5. Agent Memory 与 RAG 异构存储一致性

### 5.1 短期记忆：Session State、Checkpoint 与 SSE 游标
在多实例部署的 Agent Gateway + Runtime 架构中，**绝不能只把状态存在单个 JVM/Python 进程内存中**，必须外置到 **Redis 或关系型 DB**，并清晰区分三类状态：

| 状态类型 | 核心职责 | 持久化与恢复要点 |
| :--- | :--- | :--- |
| **Working Memory / Session State** | 对话上下文窗口、当前用户会话变量 | 存 Redis / DB，支持跨实例读取 |
| **Agent / HITL Checkpoint** | 多步推理或人工审批挂起时的执行节点与状态快照 | 持久化 `task_id`、当前 `step_id` 与工具上下文 |
| **SSE `Last-Event-ID` 事件游标** | 支撑前端断线重连后的流式事件续传 | 服务端持久化按序事件流与游标，重连时 Replay |

- **防 Tool 重复执行**：进程崩溃重启或 HITL 恢复时，同一 Tool 可能在“已调用外部副作用、但 Checkpoint 尚未落盘”的窗口被重新触发——必须依托 **持久化执行记录 + `task_id` + `step_id` + 业务幂等键** 实现安全防重。

### 5.2 长期记忆与 RAG 异构存储同步
- **异构存储现状**：源文档与权限关系保存在 **MySQL / PostgreSQL**，语义向量保存在 **Milvus / Qdrant（HNSW）**，关键词索引保存在 **Elasticsearch（倒排索引）**——**三种异构存储之间不存在跨库原子事务**。
- **异步同步与权限元数据**：通常通过 **Outbox / CDC** 异步将文档 `Upsert` / `Delete` 同步到向量库与 ES，并在索引中附带 **文档版本、`tenant_id` 与 ACL 元数据**。
- **致命安全窗口与防御红线**：
  - 当业务库中**文档被删除或用户权限被撤销**后，由于异步索引同步存在延迟，向量库/ES 短时间内仍可能命中旧切片；
  - 若直接把召回结果喂给模型，就会发生**越权信息泄露**！
  - **工程铁律**：必须在 **LLM 上下文组装之前**，结合源业务数据库执行 **Post-Filtering / 权威权限二次校验**（并校对文档版本号过滤已删除或过时切片）。
- **中小规模简化架构**：对于中小规模业务，可直接采用 **`PostgreSQL + pgvector + 全文检索`**，在**单库本地事务内**同时保障源文档、权限 ACL 与向量/全文索引的强一致性，大幅降低异构同步复杂度。
