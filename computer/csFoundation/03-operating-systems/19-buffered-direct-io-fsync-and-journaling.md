---
title: 6.2 文件读写缓冲、`fsync` 落盘与崩溃一致性直觉
domain: 03-操作系统
priority: P1
status: 已理解 / 待复习
tags: [buffered-io, direct-io, o-direct, fsync, fdatasync, page-cache, crash-consistency, journaling, wal]
updated: 2026-12-21
verified: false
quiz_result: 完成 6.2 正式学习与验收，标为已理解 / 待复习
---

# 6.2 文件读写缓冲、`fsync` 落盘与崩溃一致性直觉

> **一句话定位**：分清 Buffered I/O、Direct I/O、`fsync`/`fdatasync` 的持久化边界，以及文件系统 Journaling（日志）与数据库 WAL 在崩溃一致性上的同源与差异。

## 1. Buffered I/O vs Direct I/O（`O_DIRECT`）

| 模式 | 工作机制 | 关键边界与工程考量 |
| :--- | :--- | :--- |
| **Buffered I/O（默认）** | `write()` 将数据拷贝进内核 **Page Cache** 即返回，脏页由内核后台线程异步回写 | **`write()` 返回成功不等于数据已经持久化到物理磁盘**，断电仍可能丢失 Page Cache 中未回写的脏页 |
| **Direct I/O（`O_DIRECT`）** | 绕过常规内核 Page Cache，由应用缓冲区直接与存储交互 | 常用于数据库（如 InnoDB）避免 **Buffer Pool 与 OS Page Cache 双重缓存**；有严格**内存与偏移对齐要求**；**重要：`Direct I/O` 不等于自动持久化**（仍需配合存储设备刷新与 `fsync` 保障） |

---

## 2. `fsync()` vs `fdatasync()`
- **`fsync()`**：强制将文件在内核中的**脏数据页以及全部文件元数据**（如修改时间 mtime、文件大小等）同步刷新并持久化到底层存储设备；
- **`fdatasync()`**：同步文件数据页及**读取文件所必需的最小元数据**（如文件大小变化），跳过非必要元数据（如 mtime）更新，往往能减少一次磁盘元数据 I/O；
- **持久化边界**：只有显式调用 `fsync()` / `fdatasync()` 成功返回后，应用层才能确认此前 `write()` 的数据已越过 Page Cache 到达持久化介质。
- **与数据库 WAL 联动**：数据库 Redo Log 持久化依赖 `fsync` 等落盘原语；如 MySQL **`innodb_flush_log_at_trx_commit`** 取值为 `1`（每次提交写入并 `fsync`）、`2`（每次提交仅写 OS Page Cache，约每秒 `fsync`）、`0`（约每秒写入并 `fsync`）。

---

## 3. 崩溃一致性（Crash Consistency）与 Journaling

### 3.1 为什么文件系统需要崩溃一致性？
- 向文件写入并扩展数据时，往往同时涉及 **`Data Block`（数据块）、`inode`（大小/指针）与 `Bitmap`（块分配位图）** 多个结构的更新；
- 若写入中途突然断电，可能出现 `inode` 已指向新块但数据尚未写入、或空间位图泄漏等结构不一致，重启后需要复杂的全盘扫描修复。

### 3.2 Journaling（日志文件系统，如 `ext4`）
- **基本思路**：在更新真实文件系统元数据（甚至数据）之前，**先将变更记录顺序写入日志区（Journal）**；待日志落盘后再更新实际位置，崩溃重启时重放 Journal 即可快速恢复文件系统结构一致性。
- **`ext4` `data=ordered` 模式**：默认折中模式，仅对元数据记录日志，但强制要求**先将对应的数据块写入磁盘，再提交元数据日志**，防止崩溃后 `inode` 指向尚未写入的旧垃圾数据。
- **Journaling vs 数据库 WAL 的边界**：
  - **相同点**：两者都采用“先记顺序日志、再改目标结构”的预写思想；
  - **关键区别**：文件系统 Journaling 主要保护**文件系统自身结构一致性**（常见默认配置下并不保证所有用户文件内容都立即落盘）；因此 **Journaling 不等于所有文件数据都绝对持久化，也绝不能替代应用层/数据库对 `fsync()` 的显式调用需求**。
