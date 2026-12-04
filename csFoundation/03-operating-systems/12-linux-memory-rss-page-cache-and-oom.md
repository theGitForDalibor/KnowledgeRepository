---
title: 5.3 Linux 内存管理（VSZ/RSS/PSS、Page Cache、Swap 与 OOM）
domain: 03-操作系统
priority: P0
status: 已理解 / 待复习
tags: [linux-memory, vsz, rss, pss, page-cache, swap, thrashing, cgroup, oom-killer, jvm-oom]
updated: 2026-12-04
verified: false
quiz_result: 完成核心概念与 Java 容器 OOM 案例，尚有一道线程栈增长排查题待答，标为已理解/待复习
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
  1. **`-Xmx` 只限制 Java Heap 上限，不等于进程或容器内存上限**；即使 Heap Used 只有 `1.2GB`、配置 `-Xmx2g`，在 `4GB` 容器中依然可能因为堆外、线程栈、Native 内存或文件缓存导致 OOM。
  2. **`RSS` 与 `cgroup memory.current` 不是同一个指标**：`memory.current` 统计的是整个 `cgroup` 计费范围内的内存总和（含计入该 `cgroup` 的 Page Cache 等），而容器内存限制约束的是 `cgroup` 计费内存，不只是 Java Heap。
- **OOM Killer 与 Exit Code `137`**：
  - 当容器 `memory.current` 触及 `memory.max` 且内核无法回收到足够内存时，触发 OOM Killer 按分数强杀进程（`SIGKILL`）；
  - `OOMKilled` 常见退出码为 **`137`**（`128 + 9`），但 **`137` 仅表示收到 `SIGKILL`，不足以单独证明一定发生了 OOM**（人工执行 `kill -9` 同样返回 `137`），需结合 `dmesg` / K8s `Reason: OOMKilled` / cgroup OOM 事件确认。

## 4. 常见排查命令与工具边界
- `cat /sys/fs/cgroup/memory.current` & `cat /sys/fs/cgroup/memory.max`：查看容器 cgroup v2 当前计费内存与上限。
- `cat /proc/<pid>/status`：查看进程 `VmSize`（VSZ）、`VmRSS`（RSS）、`Threads` 等核心状态。
- `jcmd <pid> VM.native_memory summary`：查看 JVM NMT 内存分布（Heap/Thread/Code/GC/Internal 等）。
  - **边界提示**：**NMT 需要启动时提前启用**（如 `-XX:NativeMemoryTracking=summary`），且 **NMT 不能覆盖所有 cgroup 内存计费**（如部分第三方 JNI/OS 页缓存开销）。

## 5. 下一次学习待答问题（暂未标记掌握）
- [ ] **待排查分析题**：某 Java 服务 Heap Used 长期稳定在 `1.2GB`，但进程 `RSS` 从 `2GB` 缓慢上涨到 `3.7GB`，同时监控显示线程数量从 `200` 增长到 `1500`，`Direct Memory` 基本稳定。请判断最应该怀疑哪部分内存开销，并从 **Thread Stack** 角度定量/定性分析其成因与排查手段。
