---
title: 4.2 同步原语（Mutex、Spinlock、CAS、Semaphore、Condition）
domain: 03-操作系统
priority: P0
status: 已理解 / 待复习
tags: [mutex, spinlock, cas, aba, semaphore, condition-variable, wait-notify, sleep]
updated: 2026-12-02
verified: false
quiz_result: 完成第 4 章互动学习整理，标为已理解/待复习
---

# 4.2 同步原语（Mutex、Spinlock、CAS、Semaphore、Condition）

> **一句话定位**：掌握操作系统与并发编程中五类核心同步原语的底层等待策略、适用边界与组合方式，避免锁粒度错配与条件等待陷阱。

## 1. 互斥锁（Mutex）vs 自旋锁（Spinlock）
| 维度 | 互斥锁（Mutex） | 自旋锁（Spinlock） |
| :--- | :--- | :--- |
| **拿不到锁时的行为** | 线程**阻塞休眠**，让出 CPU | 线程在当前 CPU 上**忙等待循环（Busy-wait）**重试 |
| **开销特征** | 涉及内核态切换与线程上下文切换开销 | 无阻塞切换开销，但**持续消耗 CPU 周期** |
| **适用场景** | 临界区执行时间较长、或单核/竞争较激烈场景 | 多核环境下**极短**临界区（等待时间短于两次上下文切换代价） |

## 2. 无锁原子操作与 CAS（Compare-And-Swap）
- **核心机制**：CAS 是硬件原语支撑的乐观并发操作，包含三个操作数：内存位置 `V`、预期原值 `A`、新值 `B`。仅当 `V` 的当前值等于 `A` 时，才**原子地**将 `V` 更新为 `B`；否则更新失败。
- **失败后循环重试**：CAS 的比较与交换本身是原子的，但**失败后通常需要在循环中重新读取最新值 `A` 并重新计算新值 `B` 后再次尝试 CAS**。
- **ABA 问题与解决**：
  - **问题**：线程 1 读到 `V = A` 后挂起；期间线程 2 将 `A` 改为 `B` 后又改回 `A`；线程 1 恢复后执行 CAS 发现当前值仍为 `A` 于是误以为从未被修改而成功写入。
  - **解决**：引入**版本号 / 时间戳**共同参与比较与交换，例如 Java 中使用 **`AtomicStampedReference`**（将引用与整数版本戳打包，每次修改版本号递增），从而识别中间变化。

```java
AtomicStampedReference<Integer> ref = new AtomicStampedReference<>(100, 0);
int[] stampHolder = new int[1];
Integer expected = ref.get(stampHolder); // 读取当前值与版本戳
int expectedStamp = stampHolder[0];
// 只有值与版本戳同时匹配才更新，并将版本戳 +1
boolean updated = ref.compareAndSet(expected, 101, expectedStamp, expectedStamp + 1);
```

## 3. 信号量（Semaphore）
- **核心定位**：通过维护一个**许可（Permit）计数器**控制同时访问某一资源的线程并发数量（`acquire` 扣减许可、无许可时阻塞；`release` 归还许可）。
- **与 Mutex 的区别（重要边界）**：
  - **Mutex 强调“所有权与互斥”**（通常谁加锁谁解锁，同一时刻仅 1 个线程进入临界区）；
  - **Semaphore 通过许可数量控制并发度，不等同于 Mutex**（初始许可可为 `N > 1`，用于连接池、接口限流、下游并发保护；且允许一个线程释放许可唤醒另一个等待线程）。

```java
Semaphore limiter = new Semaphore(10); // 最多允许 10 个并发调用下游 LLM/DB
limiter.acquire();
try {
    callExternalService();
} finally {
    limiter.release();
}
```

## 4. 条件变量（Condition Variable）与 `wait` / `notifyAll`
条件变量用于解决“线程进入临界区后发现某个业务条件尚未满足（如队列为空/已满），如何安全释放锁并休眠等待”的问题。

### 4.1 `wait()` vs `sleep()` 核心区别
| 对比维度 | `Object.wait()` | `Thread.sleep(ms)` |
| :--- | :--- | :--- |
| **锁行为** | **释放当前对象的监视器锁**，进入等待队列 | **不会释放任何已持有的锁**，抱着锁休眠 |
| **使用前提** | 必须在持有该对象监视器锁（`synchronized` 块内）时调用 | 任意位置均可调用 |
| **唤醒方式** | 由其他线程调用 `notify()`/`notifyAll()` 唤醒，并**重新竞争锁**后继续 | 睡眠时间到期后自动恢复就绪 |

### 4.2 虚假唤醒与 `while` 条件检查
- **为什么必须用 `while` 而不是 `if` 检查条件？**：
  1. **虚假唤醒（Spurious Wakeup）**：底层 OS 条件变量允许线程在没有收到显式通知的情况下意外醒来；
  2. **条件被抢先消费**：当 `notifyAll()` 唤醒多个等待线程后，线程被唤醒后**必须重新竞争监视器锁**；等它真正抢到锁恢复执行时，条件可能已经被先抢到锁的线程再次改回不满足状态。

```java
synchronized (queueLock) {
    while (queue.isEmpty()) { // 必须用 while 循环重检条件，禁止用 if
        queueLock.wait();     // 原子释放 queueLock 并挂起；唤醒后先重抢锁再回到 while 条件
    }
    consume(queue.poll());
}
```

## 5. 多种同步原语组合使用直觉
工程中常将原语组合使用以各取所长：例如用 **`Semaphore` 控制整体并发配额**，用 **`synchronized` / Mutex 配合条件变量**保护内部共享缓冲区状态（入队/出队与空满等待），用 **CAS / `Atomic*`** 处理无锁统计计数。
