---
title: 4.2 隔离级别与 MVCC（Read View 与 Undo Log 版本链）
domain: 05-数据库系统原理
priority: P0
status: 已理解 / 待复习
tags: [isolation-level, mvcc, read-view, undo-log, rc, rr, snapshot-read, current-read]
updated: 2026-12-14
verified: false
quiz_result: 完成 4.2 正式学习与验收，标为已理解 / 待复习
---

# 4.2 隔离级别与 MVCC（Read View 与 Undo Log 版本链）

> **一句话定位**：掌握 SQL 四大隔离级别、InnoDB 隐藏字段与 Undo Log 版本链，以及 Read View 如何通过不同生成时机在 RC 与 RR 下实现无锁快照读。

## 1. 四种事务隔离级别
- **`RU`（Read Uncommitted，读未提交）**：可能出现脏读、不可重复读、幻读；
- **`RC`（Read Committed，读已提交）**：避免脏读，仍可能出现不可重复读与幻读；
- **`RR`（Repeatable Read，可重复读）**：InnoDB 默认隔离级别，普通快照读保持事务内可重复读；
- **`SERIALIZABLE`（串行化）**：通过强制加锁串行执行提供最高隔离性，并发度最低。

---

## 2. InnoDB 隐藏字段与 Undo Log 版本链

InnoDB 每条聚簇索引行记录除用户列外，还维护关键隐藏字段：
- **`DB_TRX_ID`**：最近一次修改该行记录的事务 ID；
- **`DB_ROLL_PTR`**：回滚指针，指向 **Undo Log** 中该行的上一个旧版本；
- **`DB_ROW_ID`**：当表没有合适显式主键或唯一非空索引作为聚簇索引时，InnoDB 可能自动生成的内部隐藏行 ID。

```text
当前聚簇索引行: [col=v3 | DB_TRX_ID=103 | DB_ROLL_PTR]
                                               │
                                               ▼
Undo Log 旧版本: [col=v2 | DB_TRX_ID=102 | DB_ROLL_PTR] ──▶ [col=v1 | DB_TRX_ID=100 | NULL]
```

- **版本链与存储边界**：每次更新都会把旧版本相关信息写入 Undo Log 并通过 `DB_ROLL_PTR` 串联成**版本链**；**Undo Log 保存的是足以重建旧版本的信息，不一定是整行的完整物理副本**。

---

## 3. Read View 结构与可见性判断规则

**Read View（一致性视图）** 包含四个核心字段：
- **`m_ids`**：创建 Read View 时，系统中**仍处于活跃（未提交）状态的读写事务 ID 集合**；
- **`min_trx_id`**：`m_ids` 中的**最小事务 ID**；
- **`max_trx_id`**：创建 Read View 时，系统**下一个将要分配的事务 ID**（即当前已分配最大事务 ID + 1）；
- **`creator_trx_id`**：**创建该 Read View 的当前事务 ID**。

### 可见性判断步骤
对某个版本记录的 `DB_TRX_ID`，按以下规则判断：
1. **`DB_TRX_ID == creator_trx_id`**：当前事务**自身修改**的版本，**可见**；
2. **`DB_TRX_ID < min_trx_id`**：修改该版本的事务在生成 Read View 前早已提交，**可见**；
3. **`DB_TRX_ID >= max_trx_id`**：修改该版本的事务在生成 Read View 之后才开启，**不可见**；
4. **`min_trx_id <= DB_TRX_ID < max_trx_id`**：
   - 若 `DB_TRX_ID` **在 `m_ids` 中**：说明生成 Read View 时该事务仍活跃未提交，**不可见**；
   - 若 `DB_TRX_ID` **不在 `m_ids` 中**：说明生成 Read View 时该事务已提交，**可见**；
5. 若当前版本不可见，则沿着 `DB_ROLL_PTR` 遍历 **Undo Log 版本链**，对更早版本重复上述判断，直到找到可见版本（或到达链尾无可见版本）。

---

## 4. `RC` vs `RR` 的本质区别

| 隔离级别 | Read View 生成时机 | 效果 |
| :--- | :--- | :--- |
| **`RC`（读已提交）** | **每次执行快照读（`SELECT`）时都生成一个新的 Read View** | 能读到其他事务最新已提交的数据，因此同一事务内两次查询同一行可能结果不同 |
| **`RR`（可重复读）** | **只在事务内第一次快照读时创建一次 Read View，后续快照读直接复用** | 只要不混用当前读，普通快照读通常可以保持事务内可重复读取 |

---

## 5. 快照读（Snapshot Read）vs 当前读（Current Read）

| 读取方式 | 典型 SQL | 读取语义与锁行为 |
| :--- | :--- | :--- |
| **快照读** | 普通 `SELECT ...` | 通过 **MVCC + Read View** 读取历史可见版本，**不加锁** |
| **当前读** | `SELECT ... FOR UPDATE` | 读取**最新已提交版本**，并尝试获取**排他锁（X 锁）** |
| **当前读** | `SELECT ... FOR SHARE`（旧语法 `LOCK IN SHARE MODE`） | 读取最新可用版本，并获取**共享锁（S 锁）** |
| **当前读** | `INSERT`、`UPDATE`、`DELETE` | 涉及**当前最新版本**的访问与加锁 |

> **RR 下混合读取的“看似幻读”现象**：如果在 `RR` 事务中先执行一次普通 `SELECT`（快照读，固定了 Read View），期间另一个事务插入并提交了新记录；随后当前事务执行 `UPDATE` 或 `SELECT ... FOR UPDATE`（**当前读**）再查一次，就会读到甚至更新到那条新插入的记录。这不是 MVCC 失效，而是因为**快照读与当前读使用了完全不同的读取语义**。
