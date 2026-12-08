---
title: 2.1 页（Page）结构与 Buffer Pool 缓冲池管理
domain: 05-数据库系统原理
priority: P0
status: 已理解 / 待复习
tags: [page, innodb, buffer-pool, dirty-page, lru, young-old, wal, page-cache]
updated: 2026-12-08
verified: false
quiz_result: 完成 2.1 正式学习与验收，标为已理解 / 待复习
---

# 2.1 页（Page）结构与 Buffer Pool 缓冲池管理

> **一句话定位**：理解数据库为什么以 16KB Page 作为磁盘 I/O 与缓存管理的基本单位，以及 InnoDB Buffer Pool 如何通过脏页刷盘、WAL 协同与 Young/Old 冷热分区保护热点缓存。

## 1. InnoDB Page 结构（默认 16KB）
数据库以 **Page（页）** 为磁盘 I/O 与内存缓存管理的基本单位（InnoDB 默认页大小为 **16KB**），**B+Tree 的各个节点同样按 Page 组织**。

```text
+-----------------------------------------------------------------------+
| Page Header (页头元信息) | User Records (行记录区) | Page Directory (槽位) | Checksum |
+-----------------------------------------------------------------------+
```

- **Page Header**：记录页号、上一页/下一页指针、页内记录数等控制信息；
- **User Records**：按主键或索引顺序存放的实际行记录；
- **Page Directory（页目录）**：将页内记录分组并记录各组偏移槽位（Slots），**帮助在页内进行二分查找**，避免每次从头线性遍历整页记录；
- **Checksum（页尾校验）**：用于校验页在落盘或读取过程中是否发生损坏。

---

## 2. Buffer Pool 工作机制与容量估算

- **缓存对象**：Buffer Pool 缓存数据库页，包括**数据页和索引页**；**不缓存 SQL 查询结果**。
- **容量估算**：以 `1GB` Buffer Pool、InnoDB 默认 `16KB` 页大小计算：
  $$\frac{1\text{ GB}}{16\text{ KB}} = \frac{1024 \times 1024\text{ KB}}{16\text{ KB}} = 65536\text{ 页}$$
- **读写与脏页刷盘**：
  1. **读页命中**：页已在 Buffer Pool 中，直接内存读取（省去磁盘 I/O）；
  2. **读页未命中**：从磁盘将整页加载进 Buffer Pool；
  3. **脏页（Dirty Page）**：页在内存中被修改后与磁盘版本不一致，由后台线程**异步刷盘**持久化；
  4. **淘汰前约束**：**脏页不能直接从 Buffer Pool 淘汰丢弃，必须先刷盘**；且遵循 **WAL** 原则——在数据页刷盘之前，对应的 **Redo Log** 必须已经先持久化。

---

## 3. 缓存污染防护：Young / Old 冷热分区 LRU

- **传统 LRU 的痛点**：如果直接将新读取的页插入标准 LRU 链表头部，一次**全表扫描**或**预读失效**就会把大量低频冷页塞满链表头部，把真正高频的热点页全部挤出（**缓存污染**）。
- **InnoDB Young / Old 分区策略**：
  - 将 LRU 链表按比例划分为 **Young 区（热区）** 与 **Old 区（冷区）**；
  - 从磁盘新读入的页**先进入 Old 区头部**；
  - 只有当该页在 Old 区**停留时间超过一定阈值且再次被访问**时，才将其晋升（Move）到 Young 区头部，从而有效抵御全表扫描对热数据的冲击。

---

## 4. Buffer Pool vs OS Page Cache

| 维度 | InnoDB Buffer Pool | OS Page Cache |
| :--- | :--- | :--- |
| **管理层级** | 数据库存储引擎用户态内存 | 操作系统内核态文件页缓存 |
| **管理粒度与感知** | 按数据库 16KB Page 管理，**感知脏页与 WAL 顺序** | 按 OS 内存页（通常 4KB）管理，不理解数据库事务与索引语义 |
| **淘汰策略** | 针对数据库负载定制（Young/Old 冷热分区） | 通用操作系统页替换算法 |
| **关系边界** | 两者是**不同层次的缓存**；数据库可通过 `O_DIRECT` 绕过常规 Page Cache 以避免双缓冲 | — |
