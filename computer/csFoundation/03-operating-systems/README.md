# 03. 操作系统（Operating Systems）

> **返回总览**：[全局 README](../README.md) | [学习路线](../LEARNING-ROADMAP.md) | [掌握度追踪表](../MASTERY-TRACKER.md)

---

## 1. 课程定位

操作系统是后端服务、JVM、Python 运行时与 AI Agent Sandbox 的**直接运行底座**。本课程以 **OSTEP（虚拟化、并发、持久化）+ Linux 内核机制**为主线，重点解决高并发调度、锁与可见性、内存/OOM 排查、I/O 多路复用以及容器隔离等核心工程问题。

## 2. 核心学习目标

1. 彻底理解进程、线程、虚拟线程（Loom）与协程（asyncio）的调度差异与适用场景。
2. 掌握并发同步原语、锁、死锁与内存屏障，打通 OS 机制与 Java JMM 的联系。
3. 理解虚拟内存、Page Cache 与 Linux OOM Killer，具备容器化环境内存排查能力。
4. 深入掌握 `epoll` 等 I/O 多路复用模型与零拷贝技术，理解 Netty 和异步事件循环的底层原理。
5. 理解 Namespace / Cgroups 等隔离机制，看懂 Coding Agent 执行沙箱的安全与资源边界。

## 3. 知识体系总览

```text
01. 内核态/用户态与系统调用
         │
         ├──▶ 02. 进程/线程/协程 ──▶ 03. CPU 调度 ──▶ 04. 并发、同步与死锁
         │
         ├──▶ 05. 虚拟内存与 Page Cache ──▶ 06. 文件系统与落盘一致性
         │
         └──▶ 07. I/O 多路复用、零拷贝与容器隔离
```

## 4. 章节划分与知识点（共 21 个：P0=12, P1=7, P2=2）

### 第 1 章：操作系统基本机制
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 1.1 | [内核态与用户态、系统调用（Syscall）与中断异常](./01-kernel-user-mode-syscall-and-interrupts.md) | `P0` | 本课程主归属（前置：[02-组成原理：指令与中断](../02-computer-organization/README.md)） | 已理解 / 待复习 |
| 1.2 | 操作系统架构演进（宏内核 vs 微内核直觉） | `P2` | 本课程主归属 | 暂时跳过 |

### 第 2 章：进程、线程与协程
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 2.1 | [进程模型、PCB 与进程间通信（IPC）](./02-process-pcb-states-and-ipc.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 2.2 | [线程模型（内核线程 1:1 vs 用户态线程/虚拟线程 M:N）](./03-thread-models-1to1-and-mn-virtual-threads.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 2.3 | [Python GIL、`asyncio` 事件循环与 Java 线程池/Loom 对比](./04-python-gil-asyncio-and-java-concurrency.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |

### 第 3 章：CPU 调度
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 3.1 | [调度目标（吞吐、响应时间、公平性）与经典调度算法](./05-cpu-scheduling-goals-and-algorithms.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 3.2 | [Linux CFS 完全公平调度器直觉与上下文切换开销](./06-linux-cfs-and-context-switch-cost.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |

### 第 4 章：并发、同步与死锁
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 4.1 | [并发与竞态条件（临界区、JMM 与原子性）](./07-concurrency-race-condition-and-jmm.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 4.2 | [同步原语（Mutex、自旋锁、CAS、Semaphore 与条件变量）](./08-synchronization-primitives-mutex-cas-semaphore.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 4.3 | [死锁四条件、预防/检测、线程状态与 `jstack` 排查](./09-deadlock-prevention-detection-and-jstack.md) | `P0` | 本课程主归属（数据库锁死锁见 [05-数据库](../05-database-systems/README.md)） | 已理解 / 待复习 |
| 4.4 | [内存可见性与指令重排（结合 JVM JMM 与硬件屏障）](./17-memory-visibility-reordering-and-barriers.md) | `P1` | 机制串联归属本课程（硬件基础见 [02-组成原理](../02-computer-organization/README.md)） | 已理解 / 待复习 |

### 第 5 章：内存管理与虚拟内存
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 5.1 | [虚拟内存、分页机制与多级页表](./10-virtual-memory-paging-and-cow.md) | `P0` | OS 机制归属本课程（硬件 MMU/TLB 见 [02-组成原理](../02-computer-organization/README.md)） | 已理解 / 待复习 |
| 5.2 | [页面置换算法（LRU/Clock）与缺页异常（Page Fault）](./11-page-fault-and-page-replacement.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 5.3 | [Linux 内存管理（RSS/VSZ、Page Cache、Swap 与 OOM Killer）](./12-linux-memory-rss-page-cache-and-oom.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |

### 第 6 章：文件系统与存储 I/O
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 6.1 | [虚拟文件系统（VFS）、inode 与目录结构](./18-vfs-inode-and-directory-structure.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 6.2 | [文件读写缓冲、`fsync` 落盘与崩溃一致性直觉](./19-buffered-direct-io-fsync-and-journaling.md) | `P1` | OS 文件落盘归属本课程；数据库 WAL 见 [05-数据库](../05-database-systems/README.md) | 已理解 / 待复习 |

### 第 7 章：I/O 模型、网络 I/O 与容器隔离
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 7.1 | [五种 I/O 模型（阻塞、非阻塞、多路复用、信号驱动、异步 IO）](./13-io-models-blocking-nio-multiplexing-aio.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 7.2 | [`select` / `poll` / `epoll` 底层机制与 Reactor 模式](./14-select-poll-epoll-and-reactor.md) | `P0` | 内核机制归属本课程；Socket/协议栈见 [04-网络](../04-computer-networks/README.md) | 已理解 / 待复习 |
| 7.3 | [零拷贝技术（`sendfile` / `mmap`）](./15-zero-copy-mmap-and-sendfile.md) | `P1` | 本课程主归属（硬件基础见 [02-组成原理：DMA](../02-computer-organization/README.md)） | 已理解 / 待复习 |
| 7.4 | [容器与沙箱隔离基石（Namespace、Cgroups、Seccomp）](./16-containers-namespace-cgroups-seccomp.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 7.5 | Linux 常用排查与观测原语（`/proc`、Load、CPU/IO 指标直觉） | `P2` | 本课程主归属 | 暂时跳过 |

## 5. 知识点前置依赖

- `1.1`（系统调用与态切换）是理解 `2.x`、`5.x`、`7.x` 的总前提。
- `2.1/2.2`（进程与线程）→ `3.2`（上下文切换）→ `4.1/4.2/4.3`（并发同步与死锁）。
- [02-组成原理：Cache/MMU](../02-computer-organization/README.md) → `4.4`（内存可见性）与 `5.1/5.3`（虚拟内存与 Page Cache）。
- [02-组成原理：DMA](../02-computer-organization/README.md) + `1.1` → `7.1/7.2/7.3`（I/O 多路复用与零拷贝）。

## 6. 工程与架构关联

- **与 Java 后端工程的关联**：理解线程池参数设计（CPU 密集 vs IO 密集的上下文切换代价）；理解 `synchronized` 锁升级与 AQS 底层；理解 Netty Reactor 模型为何能单机支撑数万长连接；排查容器内 JVM 堆外内存/Page Cache 导致的 OOM Killed。
- **与分布式系统的关联**：理解 `fsync` 与 Page Cache 对 Kafka/RocketMQ 顺序写及零拷贝吞吐的决定性作用；理解单机资源隔离（Cgroups）是微服务弹性调度与多租户 SLA 的基础。
- **与 AI Agent 工程的关联**：Agent 并发调用多个 LLM/MCP Tool 时，Python `asyncio`（单线程协程防阻塞陷阱）与 Java 虚拟线程的底层调度差异；Coding Agent 执行终端命令与代码测试时，依赖 Namespace/Cgroups/Seccomp 构建安全执行沙箱。

## 7. 推荐学习资料及对应章节

- **《Operating Systems: Three Easy Pieces》（OSTEP）**：虚拟化（第 4–9、13–22 章）、并发（第 26–32 章）、持久化（第 36–42 章）。
- **《Linux/UNIX 系统编程手册》（TLPI）**：I/O 模型与 `epoll`（第 63 章）、进程/线程与信号量参考。
- **Java JEP 444（Virtual Threads）官方设计文档** & **Python `asyncio` 官方架构说明**。

## 8. 能力验收标准

- [ ] 能对比说明进程、内核线程、Java 虚拟线程与 Python 协程在上下文切换、内存占用与阻塞行为上的本质差异。
- [ ] 能画出 `epoll` 的就绪事件驱动流程，并解释为何传统阻塞 I/O 在 C10K 场景下会崩溃。
- [ ] 能解释为什么容器里 JVM `-Xmx` 没满却依然被 Linux OOM Killer 杀掉（RSS、Page Cache、Cgroups 限制）。
- [ ] 能讲清 Coding Agent 沙箱如何通过 Namespace 和 Cgroups 实现文件系统、进程、网络与资源配额隔离。
