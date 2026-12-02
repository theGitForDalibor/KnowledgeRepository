---
title: 3.2 Linux CFS 完全公平调度器直觉与上下文切换开销
domain: 03-操作系统
priority: P0
status: 已理解 / 待复习
tags: [linux-cfs, eevdf, vruntime, red-black-tree, context-switch, cpu-throttling, working-set]
updated: 2026-12-02
verified: false
quiz_result: 完成第 3 章学习整理，标为已理解/待复习
---

# 3.2 Linux CFS 完全公平调度器直觉与上下文切换开销

> **一句话定位**：理解 Linux 调度器如何借助虚拟运行时间与红黑树按权重公平分配 CPU，上下文切换的真实硬件代价（局部性与工作集），以及容器 CPU Quota 限流对线上延迟的影响。

## 1. Linux CFS 公平调度思想与 `vruntime`
- **设计目标**：不再静态分配固定长度的时间片，而是让所有可运行任务按权重“公平分享”物理 CPU 时间。
- **虚拟运行时间（`vruntime`）**：
  - `vruntime` 是**经过权重修正后的虚拟运行时间，不等于任务实际占用 CPU 的物理时间**。
  - 核心关系概念：
    $$\Delta \text{vruntime} = \Delta t_{\text{actual}} \times \frac{\text{weight}_0}{\text{weight}_i}$$
    其中 $\Delta t_{\text{actual}}$ 为实际物理运行时间，$\text{weight}_0$ 为基准权重（nice=0），$\text{weight}_i$ 为当前任务权重。
  - **权重影响直觉**：任务权重越高，分母越大，单位实际运行时间对应的 **`vruntime` 增长越慢**；因此高权重任务更容易保持较小的 `vruntime`，在后续调度中更频繁地被选中、分得更多物理 CPU 时间。

## 2. 红黑树组织与最左节点缓存
- **数据结构选择**：CFS 使用**红黑树**（衔接 [01-数据结构 4.2](../01-data-structures-and-algorithms/08-avl-and-red-black-tree-intuition.md)）按 `vruntime` 从小到大组织所有可运行任务。
- **复杂度特征**：
  - 任务入队（插入）、出队（删除）与按序查找的复杂度均为 **$O(\log n)$**（$n$ 为当前可运行任务数）；
  - 调度器需要挑选下一个运行任务时，直接取红黑树的**最左节点（最小 `vruntime`）**；由于内核实现会额外**缓存最左节点指针（`rb_leftmost`）**，挑选下一任务的读取操作可达 **$O(1)$**。

## 3. 内核演进边界：传统 CFS vs EEVDF
- **历史实现**：自 Linux 2.6.23 起至 Linux 6.5，Linux 默认通用调度器长期为 **CFS（Completely Fair Scheduler）**。
- **当前内核演进**：从 **Linux 6.6** 开始，内核主线引入 **EEVDF（Earliest Eligible Virtual Deadline First）** 调度器替代传统 CFS。EEVDF 依然沿用虚拟运行时间与红黑树等核心基础，但额外引入了“虚拟截止时间（Virtual Deadline）”机制，以更好地改善延迟敏感型短任务的响应及时性，避免传统 CFS 下短任务等待周期过长的问题。

## 4. 上下文切换过程与真实成本
- **直接开销**：保存/恢复 `PC/RIP`、`SP/RSP`、通用寄存器及标志位等 CPU 现场（详见 [2.2 线程模型](./03-thread-models-1to1-and-mn-virtual-threads.md)），切换内核栈，执行调度器选核与唤醒逻辑。
- **间接开销（局部性与工作集）**：
  - 线程切换后，新任务上核执行可能会发现 CPU L1/L2 Cache 中留存的是上一任务的数据，导致短期内 Cache Miss 率升高；如果是跨进程切换，还可能涉及地址空间与 TLB 压力。
  - **两个关键边界澄清**：
    1. **上下文切换不意味着 Cache 必然完全失效**，也不意味着每次都要重新从主存读取全部数据（例如极短时间片内切回、或共享只读数据仍可能命中）；
    2. **同进程内线程共享虚拟地址空间，但不意味着工作集（Working Set）相同**：线程 A 处理请求 1 的对象集合，线程 B 处理请求 2 的另一批堆内存对象，两者在同核交替切换时依然会互相挤占有限的 L1/L2 Cache，引发 Cache Miss。

## 5. 容器 CPU Throttling 与工程实践
- **Docker / K8s CPU Quota 的本质**：`cpu.cfs_quota_us` / K8s `limits.cpu` 限制的是**容器在一个调度周期（如 100ms）内可使用的 CPU 时间总量，而不是限制容器内能创建的线程数量**。
- **CPU Throttling（CPU 节流）成因**：
  - 假设容器配额为 `2 核`（每 `100ms` 周期可用 `200ms` CPU 时间），但内部 Java 服务开启了 64 个活跃 CPU 密集型线程；
  - 多个核在周期开始后的前 `25ms` 内并发跑完总计 `200ms` 的 CPU 配额，剩余 `75ms` 内该容器的所有线程都会被内核强制挂起（Throttled），直到下一个 `100ms` 周期开始才恢复调度。
- **工程影响**：CPU Throttling 是云原生微服务与 Agent Service 出现**周期性 P99 延迟毛刺**的常见根因；因此 Java 平台线程池大小应匹配容器实际可用的 CPU 配额（CPU 密集型接近核数），避免无节制开大线程池加剧切换与配额抢占。
