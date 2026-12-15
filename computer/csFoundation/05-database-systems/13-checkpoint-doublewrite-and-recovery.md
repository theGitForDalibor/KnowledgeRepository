---
title: 5.2 Checkpoint 机制、双写缓冲（Doublewrite）与崩溃恢复
domain: 05-数据库系统原理
priority: P1
status: 已理解 / 待复习
tags: [checkpoint, fuzzy-checkpoint, sharp-checkpoint, doublewrite, partial-page-write, crash-recovery]
updated: 2026-12-15
verified: false
quiz_result: 完成 5.2 正式学习与验收，标为已理解 / 待复习
---

# 5.2 Checkpoint 机制、双写缓冲（Doublewrite）与崩溃恢复

> **一句话定位**：理解 Checkpoint 如何推进安全落盘边界并回收循环 Redo 空间、Doublewrite Buffer 如何解决 16KB 页撕裂问题，以及端到端 Crash Recovery 的完整协作。

## 1. Checkpoint 机制与空间回收
- **为什么需要 Checkpoint**：
  - Redo Log 使用**有限的循环写空间**，不能无限增长；
  - 只要某个修改对应的数据页**尚未安全落盘**，相关的 Redo Log 就**不能安全回收**（否则崩溃后既没数据页又没日志）；
  - 后台线程将脏页刷回磁盘后，推进 **`Checkpoint LSN`**（崩溃恢复所需的最早日志边界），该边界之前已安全落盘的旧日志空间即可被循环覆盖复用。
- **Sharp Checkpoint vs Fuzzy Checkpoint**：
  | 类型 | 行为特征 | 工程影响 |
  | :--- | :--- | :--- |
  | **Sharp Checkpoint** | 某一时刻集中将全部脏页一次性刷盘 | 可能带来剧烈 I/O 尖峰与业务抖动 |
  | **Fuzzy Checkpoint** | 后台平滑刷脏、逐步推进 Checkpoint LSN | **InnoDB 更接近这种方式**，兼顾恢复时间可控与业务平滑（**Checkpoint 不等于一次性刷完所有脏页**） |

---

## 2. Partial Page Write（页撕裂）与 Doublewrite Buffer

### 2.1 为什么会出现页撕裂（Page Torn）？
- InnoDB 数据页通常为 **16KB**，而底层文件系统/存储设备单次写入并不保证整个 16KB 页面原子完成；
- 如果正在将 16KB 脏页刷入磁盘时突然断电，可能只写了一部分（如前 4KB/8KB）而剩下部分仍是旧数据——即 **Partial Page Write（部分页写 / 页撕裂）**；
- **致命后果**：页面结构或 Checksum 校验信息已经损坏，**Redo Log 不一定能够在已损坏的页面上直接正确重放**。

### 2.2 Doublewrite Buffer（双写缓冲）
- **核心作用**：为待刷盘的数据页保留一份**完整副本**；**用于防止和修复页撕裂，不替代 Redo Log**。
- **基本流程**：
  1. 刷脏页时，先将完整的 16KB 脏页写入 **Doublewrite 区域**并确保副本安全落盘；
  2. 再将脏页写入表空间的真实数据文件位置；
  3. 若崩溃重启时发现表空间中的某个数据页发生撕裂，先从 Doublewrite 区域提取完整副本覆盖修复该页，再重放 Redo Log。
- **实现差异边界**：Doublewrite 的具体存储布局和写入实现可能因 MySQL / InnoDB 版本而异（如独立双写文件 vs 系统表空间）。

---

## 3. 端到端 Crash Recovery 完整流程

```text
1. 确定恢复起点 (读取最近 Checkpoint LSN)
        │
        ▼
2. Analysis 阶段 (分析恢复所需日志、活跃事务与脏页)
        │
        ▼
3. 修复撕裂页 (若检测到页损坏，利用 Doublewrite 完整副本修复)
        │
        ▼
4. Redo 前滚恢复 (重放日志恢复修改，可能包含未提交事务的修改)
        │
        ▼
5. Undo 回滚阶段 (结合两阶段提交与活跃事务状态，撤销未提交事务)
```

- **最终一致性保证**：经过上述流程，**已提交事务的修改最终全部保留，崩溃时尚未提交的事务最终全部回滚**。
