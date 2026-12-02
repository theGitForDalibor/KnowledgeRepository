---
title: 4.3 死锁（Deadlock）、线程状态与 jstack 排查
domain: 03-操作系统
priority: P0
status: 已理解 / 待复习
tags: [deadlock, lock-ordering, bankers-algorithm, thread-states, blocked, waiting, jstack]
updated: 2026-12-02
verified: false
quiz_result: 完成第 4 章互动学习整理，标为已理解/待复习
---

# 4.3 死锁（Deadlock）、线程状态与 `jstack` 排查

> **一句话定位**：理解死锁形成的四个必要条件、通过破坏循环等待实现工程预防、区分 Java 线程等待状态，并掌握利用 `jstack` 定位交叉锁死锁的方法。

## 1. 死锁的形成过程与四个必要条件
**死锁（Deadlock）**：两个或多个线程各自持有部分资源，同时无限期等待对方持有的资源，导致所有相关线程永久阻塞无法推进。

```mermaid
sequenceDiagram
    participant T1 as 线程 1
    participant LA as 锁 A
    participant LB as 锁 B
    participant T2 as 线程 2

    T1->>LA: 成功获取锁 A
    T2->>LB: 成功获取锁 B
    T1->>LB: 请求锁 B (进入 BLOCKED)
    T2->>LA: 请求锁 A (进入 BLOCKED)
    Note over T1,T2: 双方互持互等，形成循环等待 -> 死锁
```

**死锁必须同时满足四个必要条件**（缺少任意一条都不会发生死锁）：
1. **互斥（Mutual Exclusion）**：资源同一时刻只能被一个线程独占。
2. **持有并等待（Hold and Wait）**：线程已持有至少一个资源，同时又在等待获取其他线程持有的资源。
3. **不可抢占（No Preemption）**：已分配给线程的资源不能被强制剥夺，只能由持有者主动释放。
4. **循环等待（Circular Wait）**：存在一个线程等待环路（如 $T_1$ 等 $T_2$，$T_2$ 等 $T_1$）。

*(概念区分：与死锁不同，**活锁 Livelock** 是线程未阻塞但不断相互礼让重试导致都无法推进；**饥饿 Starvation** 是线程长期抢不到锁或 CPU 资源而无法执行。)*

## 2. 死锁应对四策略
| 策略 | 核心思想 | 工程常用度与代表手段 |
| :--- | :--- | :--- |
| **预防（Prevention）** | 事先破坏四个必要条件之一 | **最常用**：通过**全局统一锁获取顺序**破坏“循环等待”（如规定始终先锁 ID 小的账户、再锁 ID 大的账户）；或使用带超时的 `tryLock` 避免无限等待 |
| **避免（Avoidance）** | 每次分配资源前动态评估系统是否处于“安全状态” | 经典代表为**银行家算法**（预判分配后是否仍存在一条能让所有进程顺利完成的安全序列）；由于需预先声明最大资源需求，通用工程中较少直接采用 |
| **检测（Detection）** | 允许运行，定期检查资源分配图是否存在环路 | 数据库事务死锁检测、JVM `jstack` / `ThreadMXBean` 检测死锁环 |
| **恢复（Recovery）** | 检测到死锁后强制终止或回滚部分执行流释放资源 | 数据库回滚代价最小的事务；服务进程层通常依赖超时中止或重启恢复 |

## 3. Java 交叉加锁与统一锁顺序示例
```java
class TransferService {
    // 危险写法：若线程 1 执行 transfer(A, B)，线程 2 同时执行 transfer(B, A)，极易交叉加锁死锁
    void unsafeTransfer(Account from, Account to, int amount) {
        synchronized (from) {
            synchronized (to) {
                from.debit(amount);
                to.credit(amount);
            }
        }
    }

    // 预防写法：按唯一标识固定全局加锁顺序，破坏“循环等待”条件
    void safeTransfer(Account from, Account to, int amount) {
        Account first = from.id < to.id ? from : to;
        Account second = from.id < to.id ? to : from;
        synchronized (first) {
            synchronized (second) {
                from.debit(amount);
                to.credit(amount);
            }
        }
    }
}
```

## 4. Java 线程阻塞/等待状态区分与 `jstack` 排查

### 4.1 `BLOCKED` vs `WAITING` vs `TIMED_WAITING`
| 线程状态 | 核心含义 | 典型触发场景 |
| :--- | :--- | :--- |
| **`BLOCKED`** | 正在等待获取**监视器锁（Monitor Lock）**以进入或重入 `synchronized` 块 | 死锁线程互相卡在进入 `synchronized` 块；或 `wait()` 被唤醒后**重新竞争监视器锁**失败 |
| **`WAITING`** | 无限期等待另一个线程执行特定唤醒动作（已释放自身监视器锁） | `Object.wait()`（无超时）、`Thread.join()`（无超时）、`LockSupport.park()` |
| **`TIMED_WAITING`** | 带有**明确超时上限**的等待，超时或被唤醒后恢复 | `Thread.sleep(ms)`、`Object.wait(timeout)`、`LockSupport.parkNanos(...)` |

### 4.2 使用 `jstack` 排查死锁
1. 通过 `jps` 或 `ps` 找到目标 Java 进程 PID；
2. 执行 `jstack <pid>` 导出全部线程栈转储；
3. 重点查看线程状态为 **`BLOCKED`** 的调用栈，观察 `waiting to lock <addr>` 与 `locked <addr>` 是否首尾相连；`jstack` 末尾通常也会直接输出 `Found one Java-level deadlock:` 及相互持锁等待的线程闭环。
