---
title: 5.3 Linux 内存管理（VSZ/RSS/PSS、Page Cache、Swap 与 OOM）
domain: 03-操作系统
priority: P0
status: 已理解 / 待复习
tags: [linux-memory, vsz, rss, pss, page-cache, swap, thrashing, cgroup, oom-killer, jvm-oom]
updated: 2026-12-04
verified: false
quiz_result: 完成核心概念、Java 容器 OOM 与 Thread Stack 增长排查分析，标为已理解/待复习
---

# 5.3 Linux 内存管理（VSZ/RSS/PSS、Page Cache、Swap 与 OOM）

> **一句话定位**：掌握 Linux 真实物理内存度量和 Page Cache 回收机制，打通容器 `cgroup` 内存计费与 JVM 进程 `OOMKilled` 的系统级排查思路。

## 1. 内存度量指标：`VSZ` vs `RSS` vs `PSS`
| 指标 | 全称与含义 | 共享页面处理方式 | 适用视角 |
| :--- | :--- | :--- | :--- |
| **`VSZ`** | Virtual Set Size（虚拟内存总量） | 包含所有映射、未实际分配物理页的预留空间 | 仅反映地址空间声明规模，**不代表真实物理占用** |
| **`RSS`** | Resident Set Size（常驻物理内存） | 共享库/CoW 共享页**会在多个进程中重复计算** | 看单进程独立物理驻留上限，**多进程不可直接相加** |
| **`PSS`** | Proportional Set Size（按比例分摊集） | 共享页面**按共享进程数量均摊**（如 2 个进程共享则各算 1/2） | 较准确评估多进程实际分摊消耗的物理内存总和 |

## 2. Page Cache、可用内存与 Swap / Thrashing
- **Page Cache（页缓存）**：Linux 利用空闲物理内存缓存磁盘文件数据以加速文件读写；当应用需要更多内存时，内核可优先回收 Page Cache：
  - **Clean Page Cache**：内容与磁盘一致，可直接丢弃回收（几乎零 I/O 代价）；
  - **Dirty Page Cache**：已被修改但尚未刷盘，必须先写回磁盘（`writeback`）后才能回收。
- **`free` vs `available`**：Linux `free` 内存很低**不代表内存不足**，很多时候只是被可回收的 Page Cache 暂用，判断真实可用余量应看 **`available`**。
- **Swap 与 Thrashing（抖动）**：
  - Swap 允许将不活跃匿名页换出到磁盘以腾出物理内存，但磁盘 I/O 延迟远高于 DRAM；
  - 当系统**活跃工作集超过物理内存**时，会出现页面刚被换出又立刻触发 Major Fault 换入的恶性循环（**Thrashing**），CPU 大量空转在换页 I/O 上，系统响应急剧恶化。

## 3. 容器 `cgroup` 内存计费与 JVM 容器 OOM

```text
容器 cgroup memory.current（受 limits.memory / memory.max 约束）
 ├── JVM 进程匿名/私有内存（受 RSS 反映一部分）
 │    ├── Java Heap（受 -Xmx 限制，如 Used 1.2GB / -Xmx2g）
 │    ├── Metaspace（类元数据）
 │    ├── Thread Stack（每个线程独立栈）
 │    ├── Direct Memory（堆外 ByteBuffer）
 │    └── Native Memory（JIT CodeCache / GC / JNI 等）
 └── 计入 cgroup 的文件缓存（Page Cache 等）
```

- **核心工程边界**：
  1. **`-Xmx` 只限制 Java Heap 上限，不等于进程或容器内存上限**：除 Java Heap 外，JVM 进程还包含 Metaspace、Thread Stack、Direct Memory、Code Cache、JVM Native Memory 等开销；cgroup 内存限制接近上限时，即使 Heap 尚有空间，也可能触发 `OOMKilled`。
  2. **`RSS` 与 `cgroup memory.current` 不是同一个指标**：`memory.current` 统计的是整个 `cgroup` 计费范围内的内存总和（含计入该 `cgroup` 的 Page Cache 等），两者统计范围不同，**不能直接相加**。
  3. **典型排障场景**：容器内存限制 `4GB`、JVM 参数 `-Xms512m -Xmx2g`，出现 `Java Heap Used = 1.2GB`、进程 `RSS = 3.7GB`、`cgroup memory.current = 3.95GB` 随后触发 `OOMKilled`——根因在于非 Heap 内存与 cgroup 计费内存叠加逼近 `4GB` 上限，而非 Heap 溢出。
- **OOM Killer 与 Exit Code `137`**：
  - 当容器 `memory.current` 触及 `memory.max` 且内核无法回收到足够内存时，触发 OOM Killer 按分数强杀进程（`SIGKILL`）；
  - `OOMKilled` 常见退出码为 **`137`**（`128 + 9`），但 **`137` 仅表示收到 `SIGKILL`，不足以单独证明一定发生了 OOM**（人工执行 `kill -9` 同样返回 `137`），需结合 `dmesg` / K8s `Reason: OOMKilled` / cgroup OOM 事件确认。

## 4. 常见排查命令与工具边界
- `cat /sys/fs/cgroup/memory.current` & `cat /sys/fs/cgroup/memory.max`：查看容器 cgroup v2 当前计费内存与上限。
- `cat /proc/<pid>/status`：查看进程 `VmSize`（VSZ）、`VmRSS`（RSS）、`Threads` 等核心状态。
- `jcmd <pid> VM.native_memory summary`：查看 JVM NMT 内存分布（Heap/Thread/Code/GC/Internal 等）。
  - **边界提示**：**NMT 需要启动时提前启用**（如 `-XX:NativeMemoryTracking=summary`），且 **NMT 不能覆盖所有 cgroup 内存计费**（如部分第三方 JNI/OS 页缓存开销）。

## 5. 线程数量增长与 Thread Stack 机制
- **典型异常特征**：Java 服务 `Heap Used` 长期稳定在 `1.2GB`，`Direct Memory` 基本稳定，但进程 `RSS` 从 `2GB` 缓慢上涨到 `3.7GB`，同时线程数量从 `200` 增长到 `1500`——此时最应怀疑 **Thread Stack（及线程相关 Native 开销）**。
- **底层机制**：
  - 每个 Java 平台线程通常拥有独立的 Native Stack；线程数量增加会同时推高线程栈的虚拟地址空间预留需求，并可能增加实际物理内存占用。
  - **`-Xss` 与按需驻留（Demand Paging）**：`-Xss` 用于设置 Java 线程栈大小，但**不能简单认为预留的栈空间全部立即成为 RSS**；线程栈实际物理页面通常按需使用，随着栈访问深度逐步提交和驻留，因此必须区分**线程栈虚拟地址空间预留量**与**实际 RSS**。
- **典型计算直觉**：`1000` 个线程、每个线程栈预留 `1MB` 时，虚拟地址空间预留约 **`1GB`**，而 RSS 中线程栈实际驻留可能仅约 **`200MB`**——两者并不矛盾，因为虚拟内存预留不代表立即占用同等物理内存。

## 6. 线程异常场景的排查区分
排查内存与线程异常时，必须严格区分以下三类问题，避免混为一谈：
- **线程数量暴涨**：优先检查线程池配置、线程泄漏、线程创建逻辑及线程未正常退出等问题（推高总虚拟栈预留与整体 RSS）。
- **递归过深**：持续消耗**单个线程**的栈空间，最终触发 `StackOverflowError`。
- **死循环**：通常不会因为循环本身持续增加栈空间，但会造成线程长期占用 CPU 或无法正常退出。
