# 05. 数据库系统原理（Database Systems）

> **返回总览**：[全局 README](../README.md) | [学习路线](../LEARNING-ROADMAP.md) | [掌握度追踪表](../MASTERY-TRACKER.md)

---

## 1. 课程定位

本课程超越“MyBatis-Plus 业务 CRUD 与 SQL 调优口诀”，从**存储引擎、事务并发控制、WAL 崩溃恢复与分布式一致性**四个维度拆解数据库内核原理，直接服务于高并发支付/订单链路、分布式缓存一致性以及 AI Agent 状态持久化与 RAG 数据底座选型。

## 2. 核心学习目标

1. 理解关系模型与数据库内部组件分工，建立 SQL 执行代价与执行计划的工程直觉。
2. 深刻掌握 B+ 树与 LSM-Tree 两类主流存储引擎的架构差异与读写放大权衡。
3. 彻底理解 ACID、隔离级别、MVCC 与锁机制（行锁/间隙锁/死锁），能独立分析并发事务异常。
4. 掌握 WAL 预写日志与恢复机制，理解数据库如何在高性能与持久性之间取得平衡。
5. 掌握分布式存储的分片、主从复制、CAP/PACELC 与共识/分布式事务直觉，并理解 Redis 与向量数据库在 Agent 中的定位。

## 3. 知识体系总览

```text
01. 关系模型与体系结构
         │
         ├──▶ 02. 存储引擎（B+树 vs LSM）──▶ 03. 查询执行与优化
         │
         ├──▶ 04. 事务、MVCC 与锁机制 ──▶ 05. WAL 与故障恢复
         │
         └──▶ 06. 分布式存储与一致性 ──▶ 07. 内存/向量/扩展存储选型
```

## 4. 章节划分与知识点（共 21 个：P0=11, P1=9, P2=1）

### 第 1 章：关系模型与数据库体系结构
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 1.1 | [关系模型、范式与反范式工程权衡](./01-relational-model-and-normalization.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 1.2 | [关系代数直觉与 SQL 执行生命周期](./02-relational-algebra-and-sql-lifecycle.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 1.3 | [单机数据库整体架构（连接器、优化器、执行器、存储引擎）](./03-standalone-database-architecture.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |

### 第 2 章：存储引擎与索引结构
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 2.1 | [页（Page）结构与 Buffer Pool 缓冲池管理](./04-page-structure-and-buffer-pool.md) | `P0` | 本课程主归属（配合 [03-操作系统：Page Cache](../03-operating-systems/README.md)） | 已理解 / 待复习 |
| 2.2 | [B+ 树索引实现（聚簇索引 vs 二级索引、回表与覆盖索引）](./05-bplustree-index-clustering-and-covering.md) | `P0` | 引擎实现归属本课程；抽象结构见 [01-数据结构](../01-data-structures-and-algorithms/README.md) | 已理解 / 待复习 |
| 2.3 | [LSM-Tree 存储引擎（MemTable、SSTable、Compaction）与读写放大权衡](./06-lsm-tree-and-amplification-tradeoffs.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |

### 第 3 章：查询执行与优化
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 3.1 | [连接算法（Nested Loop / Hash Join / Sort-Merge Join）](./07-join-algorithms-nlj-hash-sort-merge.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 3.2 | [查询优化器（CBO 代价模型、统计信息与执行计划分析）](./08-query-optimizer-cbo-stats-and-explain.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |

### 第 4 章：事务与并发控制
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 4.1 | [事务 ACID 属性与并发异常（脏读、不可重复读、幻读、写偏斜）](./09-acid-wal-and-concurrency-anomalies.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 4.2 | [隔离级别与 MVCC（Read View、Undo Log 版本链）](./10-isolation-levels-and-mvcc.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 4.3 | [锁机制（表锁、行锁、间隙锁 Gap Lock、Next-Key Lock 与死锁检测）](./11-locks-gap-lock-and-deadlock.md) | `P0` | 数据库锁归属本课程；OS 锁原语见 [03-操作系统](../03-operating-systems/README.md) | 已理解 / 待复习 |

### 第 5 章：日志与故障恢复
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 5.1 | [WAL（预写日志）原理与 Redo/Undo 协同](./12-wal-redo-undo-and-2pc.md) | `P0` | 数据库日志归属本课程；`fsync` 见 [03-操作系统](../03-operating-systems/README.md) | 已理解 / 待复习 |
| 5.2 | [Checkpoint 机制、双写缓冲（Doublewrite）与崩溃恢复](./13-checkpoint-doublewrite-and-recovery.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |

### 第 6 章：分布式数据库与一致性
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 6.1 | [数据分片（Sharding）与一致性哈希](./14-sharding-and-consistent-hashing.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 6.2 | [主从复制（异步/半同步/全同步）、主从延迟与读写分离](./15-master-slave-replication-and-lag.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 6.3 | [CAP 与 PACELC 定理：分区下的真实工程取舍](./16-cap-and-pacelc-tradeoffs.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 6.4 | [分布式共识基础（Raft 选主与日志复制直觉）](./17-raft-consensus-and-replication.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 6.5 | [分布式事务模型（2PC、TCC、Saga / 本地消息表 Outbox）](./18-distributed-transactions-2pc-tcc-saga-outbox.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |

### 第 7 章：扩展存储与 AI 场景选型
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 7.1 | [内存数据库（Redis）持久化（RDB/AOF）与数据结构选型](./19-redis-persistence-and-data-structures.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 7.2 | [向量数据库与混合检索存储架构（RAG / Agent Memory 选型）](./20-vector-db-and-hybrid-search.md) | `P1` | 存储架构归属本课程；HNSW 算法见 [01-数据结构](../01-data-structures-and-algorithms/README.md) | 已理解 / 待复习 |
| 7.3 | [时序/列式存储直觉（OLTP vs OLAP / ClickHouse 概念）](./21-oltp-olap-columnar-and-timeseries.md) | `P2` | 本课程主归属 | 已理解 / 待复习 |

## 5. 知识点前置依赖

- [01-数据结构：B+ 树](../01-data-structures-and-algorithms/README.md) + [03-操作系统：Page Cache/fsync](../03-operating-systems/README.md) → `2.1/2.2/2.3`（存储引擎）。
- `2.2`（索引）→ `3.1/3.2`（执行与优化）。
- `4.1`（并发异常）→ `4.2`（MVCC）与 `4.3`（锁机制）→ `5.1/5.2`（WAL 与恢复）。
- `4.1` + `5.1` + [04-网络：分区与超时](../04-computer-networks/README.md) → `6.2/6.3/6.4/6.5`（分布式复制与一致性）。

## 6. 工程与架构关联

- **与 Java 后端工程的关联**：支付/订单资金扣减中如何用悲观锁、乐观锁版本号或唯一索引防重；分析 MySQL 间隙锁导致的并发插入死锁；用 Outbox 本地消息表替代脆弱的跨服务分布式事务。
- **与分布式系统的关联**：理解主从复制延迟引起的“写后立即读不到”问题；理解 Redis 缓存与 DB 双写一致性的本质局限；理解 Raft 如何保证元数据（etcd/ZooKeeper）高可用。
- **与 AI Agent 工程的关联**：Agent 长时运行需要**状态持久化与断点恢复（Checkpointer）**，本质依赖事务与幂等日志；RAG 知识库与 Agent Memory 涉及关系型元数据过滤 + 向量检索的混合存储与一致性同步。

## 7. 推荐学习资料及对应章节

- **《数据密集型应用系统设计》（DDIA）**：第 3 章（存储与检索）、第 5–9 章（复制、分片、事务、一致性与共识），**全书核心必读**。
- **《Database Internals》（Alex Petrov）**：第 1–6 章（B-Tree 与 LSM-Tree 对比）。
- **《MySQL 技术内幕：InnoDB 存储引擎》** 或 **PostgreSQL 官方文档 Concurrency Control 章节**。

## 8. 能力验收标准

- [ ] 能清晰对比 B+ 树与 LSM-Tree 在点查、范围查询、随机写与空间放大上的差异，并说明各自适用场景。
- [ ] 能用 Read View 和 Undo Log 解释 InnoDB 可重复读（RR）下的快照读行为，并说明为什么仍需要间隙锁解决幻读。
- [ ] 能解释 WAL 如何把随机页修改转化为顺序日志写，并说明 Checkpoint 的作用。
- [ ] 能在“支付状态流转”或“Agent Workflow 断点恢复”场景中，设计出兼具幂等性与可恢复性的存储方案。
