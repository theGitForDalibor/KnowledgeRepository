---
title: 1.3 单机数据库整体架构（Server 层与存储引擎层）
domain: 05-数据库系统原理
priority: P0
status: 已理解 / 待复习
tags: [mysql-architecture, server-layer, innodb, buffer-pool, redo-log, wal, page-cache, fsync, o-direct]
updated: 2026-12-08
verified: false
quiz_result: 完成 1.3 正式学习与验收，标为已理解 / 待复习
---

# 1.3 单机数据库整体架构（Server 层与存储引擎层）

> **一句话定位**：厘清 MySQL Server 层、InnoDB 存储引擎层与操作系统缓存/落盘原语之间的职责边界，打通 SQL 执行、Buffer Pool、WAL 与 `fsync` 的完整链路。

## 1. Server 层与存储引擎层职责边界

MySQL 采用“**Server 层 + 可插拔存储引擎层**”的分层架构，两者通过统一的 **Handler / 存储引擎接口**协作，实现职责解耦：

| 层级 | 核心组件与职责 |
| :--- | :--- |
| **Server 层** | • **连接管理与认证**：TCP 连接、鉴权与线程/连接管理<br>• **SQL 解析（Parser）**：词法/语法分析生成 AST<br>• **语义检查（Preprocessor）**：表/列/权限校验<br>• **查询优化（Optimizer）**：选择索引与执行计划<br>• **执行计划调度（Executor）**：通过 Handler 接口驱动存储引擎读写 |
| **存储引擎层（InnoDB）** | • **数据与索引组织**：Page 与 B+Tree 结构<br>• **Buffer Pool**：数据页与索引页的内存缓冲<br>• **并发控制**：事务、MVCC 与行锁/间隙锁<br>• **日志机制**：Redo Log、Undo Log 等崩溃恢复与多版本支持 |

```text
Client ──▶ [Server 层: 连接管理 → 解析器 → 预处理器 → 优化器 → 执行器]
                                    │ (Handler / 存储引擎接口)
                                    ▼
           [InnoDB 存储引擎: Buffer Pool / B+Tree / MVCC & 锁 / Redo & Undo Log]
                                    │ (系统调用: write / fsync / O_DIRECT)
                                    ▼
           [操作系统内核 & 磁盘: OS Page Cache / 文件系统 / 物理磁盘]
```

---

## 2. Buffer Pool、Redo Log 与 WAL 核心机制

### 2.1 Buffer Pool（缓冲池）
- **缓存对象**：缓存数据库 **Page**，包括**数据页和索引页**；**不缓存 SQL 查询结果**。
- **执行边界**：Buffer Pool 命中只意味着**免除了物理磁盘读取**，并不意味着没有 CPU 开销（页内查找、条件过滤、加锁/MVCC 可见性判断等仍消耗 CPU）。
- **脏页持久化**：被修改后的内存页成为脏页，需要通过刷盘机制异步或按检查点持久化到磁盘。

### 2.2 Redo Log 与 WAL（Write-Ahead Logging）
- **核心作用**：用于数据库异常崩溃后的**崩溃恢复（Crash Recovery）**，记录数据页修改相关信息。
- **WAL 原则**：在数据页本身刷盘持久化之前，**对应的 Redo Log 必须先持久化到磁盘**；从而既将随机数据页刷盘延迟合并，又保证已提交修改不丢失。
- **持久化行为边界**：事务提交时 Redo Log 的实际刷盘行为（如每次提交立即 `fsync` 还是每秒刷盘）受数据库配置影响。

---

## 3. 数据库缓存 vs 操作系统缓存与落盘原语

| 层次 / 原语 | 职责与安全边界 |
| :--- | :--- |
| **InnoDB Buffer Pool** | 数据库用户态内存缓冲，按数据库页（16KB）管理数据页/索引页及脏页状态 |
| **OS Page Cache** | 操作系统内核态文件页缓存，**与 Buffer Pool 是完全不同层次的缓存** |
| **`write()`** | 仅将数据写入内核缓冲区/Page Cache，**`write()` 返回成功不等于数据已经持久化到物理磁盘** |
| **`fsync()`** | 显式请求操作系统将文件修改同步刷新并持久化到底层存储设备 |
| **`O_DIRECT`** | 可以让数据库绕过常规 OS Page Cache 路径（避免双缓冲），**但 `O_DIRECT` 本身不代表自动保证持久化**，关键持久化节点仍需配合 `fsync` 等落盘保证 |
