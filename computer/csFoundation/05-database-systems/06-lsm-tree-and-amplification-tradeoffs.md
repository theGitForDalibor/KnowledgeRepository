---
title: 2.3 LSM-Tree 存储引擎与读写放大权衡
domain: 05-数据库系统原理
priority: P0
status: 已理解 / 待复习
tags: [lsm-tree, wal, memtable, sstable, compaction, bloom-filter, write-amplification, rocksdb]
updated: 2026-12-08
verified: false
quiz_result: 完成 2.3 正式学习与验收，标为已理解 / 待复习
---

# 2.3 LSM-Tree 存储引擎与读写放大权衡

> **一句话定位**：理解 LSM-Tree 如何通过 WAL + MemTable + 不可变 SSTable 将随机写转为顺序追加写，以及 Bloom Filter、Size-Tiered/Leveled Compaction 与读写/空间放大之间的三角权衡。

## 1. LSM-Tree 核心思想与写入/读取路径

- **核心设计思想**：通过**追加写（Append-Only）**将底层磁盘的**随机写转换为顺序写**，换取极高的写入吞吐。

```text
写入请求 ──▶ 1. 顺序追加 WAL (崩溃恢复)
         ──▶ 2. 写入内存 MemTable (有序结构)
                  │ (达到阈值冻结)
                  ▼
             Immutable MemTable (只读，不再接收新修改)
                  │ (后台异步 Flush 顺序落盘)
                  ▼
             磁盘 SSTable (有序、不可变文件，多批次形成多个 SSTable)
                  │ (后台 Compaction 合并与清理)
                  ▼
             L0 → L1 → L2 ... 多层级 SSTable
```

- **更新与删除机制**：
  - **更新**：通常以**新版本追加写入**，**不直接原地修改旧 SSTable**；读取时按“MemTable → Immutable MemTable → 各层 SSTable”顺序查找，依据版本与可见性规则选择有效值；
  - **删除（Tombstone）**：写入一个**墓碑标记（Tombstone）**代表该 Key 已删除；旧版本数据与 Tombstone 通常在**满足安全条件的后台 Compaction** 中被真正清理释放空间。

---

## 2. Bloom Filter（布隆过滤器）加速点查

由于多个 SSTable 可能共存且目标 Key 未必存在，直接逐个 SSTable 二分查找会产生极高磁盘读开销。LSM-Tree 常为每个 SSTable 配备 **Bloom Filter**：
- **任意一个比特位为 `0`**：可以 **100% 确定该 Key 一定不存在**于当前 SSTable，直接跳过读盘；
- **所有对应比特位都为 `1`**：只能说明**可能存在**（受哈希冲突影响），仍需继续检查对应 SSTable；
- **误差边界**：正常的 Bloom Filter **没有假阴性（False Negative，不会漏报存在）**，但**可能有假阳性（False Positive，可能误报存在）**。

---

## 3. Compaction 策略与三类放大（Amplification）权衡

**Compaction（合并压缩）** 用于合并多个 SSTable、维持层级有序性、清理过期历史版本与 Tombstone，并控制磁盘文件总数量。

### 3.1 三类放大定义
- **写放大（Write Amplification, WA）**：$\text{WA} = \dfrac{\text{磁盘实际写入量}}{\text{业务逻辑写入量}}$（同一份数据在多轮 Compaction 中被反复重写）。
- **读放大（Read Amplification, RA）**：一次查询实际需要检查的数据结构、SSTable 文件或页数量。
- **空间放大（Space Amplification, SA）**：$\text{SA} = \dfrac{\text{磁盘实际占用空间}}{\text{当前有效数据量}}$（旧版本与未清理 Tombstone 占用的额外空间）。

### 3.2 Size-Tiered vs Leveled Compaction

| 策略 | 写放大（WA） | 读放大（RA） | 空间放大（SA） | 核心特征 |
| :--- | :---: | :---: | :---: | :--- |
| **Size-Tiered Compaction** | **较低** | **较高** | **较高** | 相近大小的 SSTable 合并，同一 Key 可能跨多个 SSTable 存在 |
| **Leveled Compaction** | **较高** | **较低** | **较低** | 严格控制每层总容量且层内 Key 范围互不重叠（L1+），点查与空间利用率高，但合并重写频繁 |

---

## 4. B+Tree vs LSM-Tree 工程选型

| 维度 | B+Tree（如 InnoDB） | LSM-Tree（如 RocksDB） |
| :--- | :--- | :--- |
| **写入方式** | 原地更新（In-Place Update），易伴随随机页 I/O 与页分裂 | 顺序追加（Append-Only），写吞吐极高 |
| **读取与范围查询** | 点查与范围查询表现稳定、低尾延迟 | 需跨内存与多层 SSTable，依赖 Bloom Filter 与 Compaction 控制读放大 |
| **典型适用场景** | **关系型数据库、多条件过滤、复杂 `JOIN`、范围查询与事务型负载** | **高吞吐 KV 存储、写密集型负载、时序/日志/状态存储底座** |

> **工程定位边界**：**RocksDB 是嵌入式 KV 存储引擎，不等于 MySQL 这样的完整关系型数据库**（缺乏 SQL 解析、优化器、多表 `JOIN` 等完整关系型 Server 层能力；不过它可以作为底层存储引擎嵌入到上层数据库系统中使用）。
