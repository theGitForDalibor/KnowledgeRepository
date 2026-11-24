---
title: 5.2 CPU Cache 映射、缓存行（Cache Line）与伪共享
domain: 02-计算机组成原理
priority: P0
status: 已理解 / 待复习
tags: [cpu-cache, cache-line, set-associative, write-back, false-sharing, longadder, contended]
updated: 2026-11-24
verified: false
quiz_result: 综合自检通过（仅完成互动推演与概念自检，尚未完成独立性能基准测试）
---

# 5.2 CPU Cache 映射、缓存行（Cache Line）与伪共享

> **一句话定位**：理解 CPU Cache 如何按缓存行组织与映射内存地址、如何在写策略中权衡带宽与复杂度，以及多核环境下“伪共享”如何隐蔽地摧毁并发性能。

## 1. Cache Line（缓存行）
- **基本搬运单位**：CPU Cache 不是按单个字节，而是以固定大小的块（**Cache Line**）为单位从下级存储加载和写回数据。常见大小为 **64 Bytes**（具体取决于处理器实现）。
- **访问模式与命中率**：
  - 顺序访问（Stride-1）在加载第一份数据时，后续相邻元素已随同一 Cache Line 进入缓存，空间局部性利用率极高。
  - 大步长跳跃访问（Stride-k）或指针追踪会导致每条加载进来的 Cache Line 仅使用极少字节就被闲置或替换，命中率与有效带宽显著下降。

## 2. Cache Mapping（缓存映射）与地址拆分

### 2.1 三种映射方式权衡
| 映射方式 | 放置规则 | 优点 | 缺点 |
| :--- | :--- | :--- | :--- |
| **Direct Mapped（直接映射）** | 每个内存块只能映射到唯一的固定槽位 | 硬件电路简单、查找最快 | 极易发生 **Conflict Miss**（热点块互相踢出） |
| **Fully Associative（全相联）** | 内存块可放入 Cache 的任意槽位 | 几乎无冲突不命中，空间利用率最高 | 每次查找需并行比较全部 Tag，硬件功耗与成本极高（仅用于 TLB 等极小缓存） |
| **Set Associative（组相联）** | 先映射到固定组（Set），组内有 $E$ 路（Way）可放 | 兼顾较低冲突率与可控硬件比较成本（现代 CPU 主流） | 硬件复杂度与功耗介于两者之间 |

### 2.2 地址拆分：`Tag | Set Index | Block Offset`

```text
|<-------------- 32 位物理/缓存地址 -------------->|
+------------------------+-------------+-----------+
|      Tag (24 bits)     | Index (2b)  | Offset(6b)|
+------------------------+-------------+-----------+
  31                    8 7           6 5         0
```

**推演示例（32 位地址、64B Cache Line、4 Sets）**：
- **Block Offset**：$64 = 2^6 \Rightarrow$ 占 **6 bits**（低位 `[5:0]`），用于定位 64B 行内的具体字节。
- **Set Index**：$4 = 2^2 \Rightarrow$ 占 **2 bits**（中间位 `[7:6]`），用于定位落在 4 个 Set 中的哪一组。
- **Tag**：$32 - 6 - 2 = 24 \text{ bits}$（高位 `[31:8]`），用于校验组内槽位存放的是否为目标内存块。
- *十六进制例子*：地址 `0x12345680` 的最低字节 `0x80` 二进制为 `1000_0000`，因此 `Offset = 000000`（第 0 字节），`Set Index = 10`（第 2 组），`Tag = 0x123456`。

### 2.3 三种 Cache Miss
- **Compulsory Miss（强制/冷启动不命中）**：数据首次被访问，Cache 中尚无任何记录。
- **Capacity Miss（容量不命中）**：活跃工作集大小超过 Cache 总容量，旧块被淘汰后再次访问。
- **Conflict Miss（冲突不命中）**：Cache 总容量未满，但多个热点地址映射到同一个 Set 且超过了路数（Way），导致互相驱逐。

## 3. Cache 写策略
| 策略 | 工作方式 | 优点 | 缺点与复杂度 |
| :--- | :--- | :--- | :--- |
| **Write-Through（写直达）** | 写 Cache 时同步写入下一级存储（常配合 **Write Buffer** 异步缓冲以减少 CPU 停顿） | 数据与下级存储始终一致，实现简单 | 写流量大，高频重复写同一地址时带宽开销高 |
| **Write-Back（写回）** | 只更新 Cache 并置 **Dirty Bit（脏位）**；仅当脏行被替换或显式刷出时才写回下级存储 | 合并多次写操作，显著降低写流量与延迟 | 需维护 Dirty Bit；多核私有缓存下会引发副本不一致问题 |

## 4. Cache Coherence（缓存一致性）引子
- **问题根源**：多核 CPU 通常各自拥有私有的 L1/L2 Cache，可能同时持有同一内存地址的副本。
- **核心机制**：硬件以 **Cache Line** 为最小粒度管理一致性与写权限；当某核心要写入某缓存行时，需通过 **Invalidate（失效）** 机制使其他核心中的同地址缓存行副本失效，并完成缓存行所有权转移。
- *(注：具体的 **MESI 状态机** 流转留在 [5.3 多核 Cache 一致性与内存屏障](./README.md) 深入，本节仅建立一致性粒度与失效直觉。)*

## 5. False Sharing（伪共享）

```mermaid
flowchart LR
    subgraph Line["同一个 64B Cache Line"]
        X["线程 A 写入变量 x"]
        Y["线程 B 写入变量 y"]
    end
    Core1["CPU Core 1"] -->|"修改 x -> 广播 Invalidate 整行"| Line
    Core2["CPU Core 2"] -->|"修改 y -> 缓存行失效，被迫重载并反使 Core 1 失效"| Line
```

- **发生条件**：两个**逻辑上完全独立**的变量落在**同一个 Cache Line** 中，且被多个 CPU 核心频繁写入（至少一方存在写操作）。
- **本质现象**：虽然 Java 代码层没有共享变量、也没有加锁，但硬件以 **Cache Line** 为粒度维护一致性，导致整条缓存行在多个核心间来回失效与抢夺所有权（**Cache Line Ping-Pong**），引发严重性能下降。
- **关键边界区分**：
  - 区分**Java 逻辑变量共享**与**硬件缓存行共享**；
  - 强调：**缓存一致性管理粒度通常是 Cache Line，这不等于 CPU 写操作的最小粒度**（CPU 仍可以按字节/字写入，但一致性协议按整行同步权限）。

## 6. Java 工程实践：`AtomicLong` vs `LongAdder` 与 `@Contended`
- **Padding 与 `@Contended`**：通过在高频写字段前后填充占位字段（Padding）或使用 `@Contended` 注解，使独立的热点变量被分配到不同的 Cache Line 上，避免伪共享。
- **`AtomicLong` vs `LongAdder`**：
  - `AtomicLong` 属于 **True Sharing（真共享）**：所有线程通过 CAS 竞争更新同一个 `value` 变量，高并发写下 CAS 重试与缓存行竞争极高。
  - `LongAdder`（基于 `Striped64`）：通过 **分段计数（`Cell[]`）** 将单点竞争分散到多个 `Cell` 上；同时 `Cell` 类上使用 **`@Contended`** 缓解相邻 `Cell` 对象落在同一 Cache Line 时产生的 **False Sharing（伪共享）**。
- **使用边界**：`LongAdder.sum()` 在并发更新期间**不保证原子快照**（读取期间可能有其他 `Cell` 正在被修改），因此适用于监控统计、计数聚合等场景，**不适用于要求强一致精确实时值的业务判断**（如库存扣减、资金校验）。

## 7. 仍需复习清单
- [ ] `Tag / Set Index / Block Offset` 地址拆分与十六进制转换推演。
- [ ] 三种 Cache Mapping（Direct / Fully / Set Associative）的区别与 Miss 对应关系。
- [ ] Write-Through（含 Write Buffer）与 Write-Back 的性能及写流量比较。
- [ ] Cache Coherence 与后续 MESI 状态机的关系（不混为一谈）。
- [ ] `AtomicLong` 的 CAS 真共享竞争、`LongAdder` 分段优化与 False Sharing 缓解三者的区别。

## 8. 延伸阅读与权威信源
- *Computer Systems: A Programmer's Perspective* (CS:APP)：第 6 章 6.4 节（高速缓存存储器）。
- OpenJDK `java.util.concurrent.atomic.Striped64` 与 `LongAdder` 源码及注释。
