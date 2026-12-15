---
title: 5.1 WAL（预写日志）原理与 Redo/Undo 协同
domain: 05-数据库系统原理
priority: P0
status: 已理解 / 待复习
tags: [wal, redo-log, undo-log, lsn, steal-no-force, aries, 2pc, binlog, crash-recovery]
updated: 2026-12-15
verified: false
quiz_result: 完成 5.1 正式学习与验收，标为已理解 / 待复习
---

# 5.1 WAL（预写日志）原理与 Redo/Undo 协同

> **一句话定位**：理解数据库如何在 Buffer Pool 采用 Steal / No-Force 策略下，借助 WAL 原则、LSN 标尺、简化 ARIES 三阶段以及 Redo/Binlog 两阶段提交，同时保障持久性与原子性。

## 1. 为什么不每次提交都强制刷回所有数据页？
- **I/O 性能差异**：数据页修改分散在各个 16KB 页面中（**随机写**），而 Redo Log 采用**顺序追加写**，两者 I/O 吞吐存在数量级差距。
- **Buffer Pool 的 Steal / No-Force 策略**：
  - **Steal（允许偷页）**：允许**未提交事务**修改的脏页提前被淘汰刷盘，因此必须有 **Undo Log** 支持在回滚/崩溃恢复时撤销这些未提交修改；
  - **No-Force（不强制刷盘）**：允许**已提交事务**的脏页延迟刷盘（不必在提交瞬间把所有脏页刷回表空间），因此必须有 **Redo Log** 支持在崩溃重启后重做恢复。
- **Buffer Pool 角色边界**：Buffer Pool 同时承担**数据页读缓存**与**脏页写缓冲区**的双重职责。

---

## 2. LSN 与 Redo-First / WAL 协同原则
- **LSN（Log Sequence Number，日志序列号）**：单调递增的序列号，贯穿 **Redo Log**、**数据页头（`FIL_PAGE_LSN`）** 与 **Checkpoint**：
  - **`FIL_PAGE_LSN`**（Page LSN）：记录该数据页当前已经应用到的最新日志位置；
  - 崩溃恢复时，通过比较页头 LSN 与日志 LSN 等状态判断是否需要重放该日志，避免重复应用已经反映到页面上的修改。
- **Redo-First / WAL 核心约束**：
  - **WAL 是预写日志原则，Redo Log 是 InnoDB 对该原则的具体实现之一，两者不是同义词**；
  - 在任何被修改的数据页刷盘持久化之前，**对应的 Redo Log 必须先持久化到磁盘**；
  - **Undo 页自身的修改同样需要 Redo 保护**（保证崩溃重启后 Undo 信息不丢失，能够顺利回滚未提交事务）；
  - **Undo 职责边界**：Undo Log 不只是用于事务回滚，**也同时支撑 MVCC 多版本快照读**。

---

## 3. 简化 ARIES 崩溃恢复三阶段
1. **Analysis（分析阶段）**：扫描日志确定崩溃时的**脏页集合**与**仍处于活跃（未提交）状态的事务列表**；
2. **Redo（重放阶段）**：从恢复起点向前重放所有需要恢复的物理/逻辑修改，使页恢复到崩溃前状态（此阶段**可能包含未提交事务的修改**）；
3. **Undo（回滚阶段）**：利用 Undo Log **撤销崩溃时尚未提交的事务**修改，使数据库最终只保留已提交事务的结果。

> **边界澄清**：**Redo 负责恢复日志记录的修改，不负责最终判定事务是否提交**；最终是提交还是回滚，需结合事务提交状态与两阶段提交协调结果确定。

---

## 4. Redo Log 与 Binlog 两阶段提交（2PC）
为了保证 InnoDB 内部存储状态（Redo Log）与 Server 层复制日志（Binlog）一致，事务提交采用内部两阶段提交：

```text
1. InnoDB Redo Prepare ──▶ 2. Server 写入并持久化 Binlog ──▶ 3. InnoDB Redo Commit
```

- **崩溃恢复判断规则**：
  - 若 Redo 处于 **Prepare** 状态且 **Binlog 中该事务完整** → 事务已事实进入提交阶段，崩溃恢复时**完成提交**；
  - 若 **Binlog 不完整**（尚未落盘完成）→ **回滚整个 InnoDB 事务**；
- **回滚机制边界**：回滚是通过 **Undo Log 撤销事务修改**，**不是重新执行 Binlog 或反向执行 `UPDATE` SQL**。
