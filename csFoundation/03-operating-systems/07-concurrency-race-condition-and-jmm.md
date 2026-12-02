---
title: 4.1 并发与竞态条件
domain: 03-操作系统
priority: P0
status: 已理解 / 待复习
tags: [concurrency, parallelism, race-condition, critical-section, jmm, volatile, synchronized, happens-before]
updated: 2026-12-02
verified: false
quiz_result: 完成第 4 章互动学习整理，标为已理解/待复习
---

# 4.1 并发与竞态条件

> **一句话定位**：理解多执行流共享状态时为何会出现竞态失序，以及如何通过临界区边界、锁一致性与 JMM 语义共同守住并发下的业务不变量。

## 1. 并发 vs 并行
| 概念 | 核心含义 | 硬件前提 |
| :--- | :--- | :--- |
| **并发（Concurrency）** | 多个任务在逻辑时间段内**交替推进**（宏观上同时进行） | 单核 CPU 通过时间片切换或事件循环即可实现 |
| **并行（Parallelism）** | 多个任务在同一物理时刻**真正同时执行** | 必须依赖多核 CPU 或多处理器硬件 |

## 2. 竞态条件、临界区与业务不变量
- **竞态条件（Race Condition）**：多个执行流交错访问和修改同一共享状态，最终结果依赖于线程调度的先后时序。
- **临界区（Critical Section）**：访问或修改共享资源、必须保证同一时刻最多只能由一个执行流进入的代码区域。
- **典型非原子操作（`count++`）**：在高级语言中看似一行代码，底层通常拆解为 `读取 count → 计算 +1 → 写回 count` 三步，因此 **`count++` 不是原子操作**，并发交错会导致丢失更新（Lost Update）。

```mermaid
sequenceDiagram
    participant T1 as 线程 A
    participant Mem as 共享变量 count=0
    participant T2 as 线程 B

    T1->>Mem: 读取 count (0)
    T2->>Mem: 读取 count (0)
    T1->>Mem: 写回 0+1 = 1
    T2->>Mem: 写回 0+1 = 1
    Note over Mem: 两次自增后结果仍为 1（丢失更新）
```

- **线程安全与业务不变量**：线程安全的核心不只是“单行语句不报错”，而是无论调度器如何交错执行，程序始终满足**业务不变量（Invariant）**（例如“账户 A 与账户 B 转账前后总余额恒定”、“先检查库存充足再扣减”的复合操作不被打断）。因此，**锁的保护范围必须覆盖完整的业务不变量，而不能只包住某一行读写代码**。

## 3. 并发三大核心特性
- **原子性（Atomicity）**：一个操作或一组操作不可分割，要么全部完成，要么完全未发生，中间状态不可被其他线程观察或插入干扰。
- **可见性（Visibility）**：一个线程对共享变量的修改，能够及时被其他线程读取到（关联 [02-组成原理 5.3 MESI 与内存屏障](../02-computer-organization/05-mesi-and-memory-barriers.md)）。
- **有序性（Ordering）**：程序执行与内存访问结果在多线程观察视角下符合语言内存模型约定的顺序，不被编译器或 CPU 重排序破坏语义。

## 4. JMM、`happens-before` 与 `volatile` / `synchronized`

### 4.1 JMM 与 `happens-before`
- **Java Memory Model（JMM）**：屏蔽不同底层 CPU 架构（如 x86 vs ARM）的内存模型差异，为 Java 程序定义统一的跨线程可见性与有序性规则。
- **`happens-before`**：若操作 `A happens-before B`，则 `A` 的执行结果对 `B` 可见，且 `A` 的执行顺序逻辑上排在 `B` 之前（例如同一线程内的程序次序、`volatile` 写读同步、解锁与后续加锁等）。

### 4.2 `volatile` 的保障与边界
- **保障**：保证修饰变量的跨线程**可见性**，并通过禁止关键指令重排序提供**有序性**（`volatile` 写 `happens-before` 后续对同一变量的 `volatile` 读）。
- **关键边界**：**`volatile` 不保证复合操作的原子性**。例如将 `count` 声明为 `volatile int count = 0;`，`count++` 依然存在丢失更新问题。

```java
class CounterDemo {
    volatile int volatileCount = 0;
    int syncCount = 0;
    private final Object lock = new Object();

    void unsafeIncrement() {
        volatileCount++; // 仅保证单次读/写可见性，读-改-写三步仍可能交错
    }

    void safeIncrement() {
        synchronized (lock) { // 同一把锁：同时保证互斥原子性、可见性与有序性
            syncCount++;
        }
    }
}
```

### 4.3 `synchronized` 与锁对象一致性
- **三大保障**：`synchronized` 同时提供**互斥（原子性边界）**、**可见性**（解锁前将修改刷出使后续获锁线程可见）与**有序性**。
- **锁对象一致性原则**：**`synchronized` 必须通过同一把锁建立互斥关系**。如果两个线程分别锁住不同的对象实例（如各自 `new Object()`，或一个锁实例 `this`、另一个锁 `Class` 对象），它们之间**不存在任何互斥保护**，仍会发生竞态条件。
- **同步范围**：应精确覆盖保护共享不变量的完整临界区（如“检查并更新”整体放在同一同步块内），避免把“先读后改”拆成两个独立的同步块导致中间被其他线程插队。
