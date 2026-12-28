# 知识掌握度追踪表（Mastery Tracker）

> **说明**：全局章节与知识点进度总览。  
> **掌握状态**：`未学习` | `学习中` | `已理解` | `已掌握` | `待复习`  
> **优先级**：`P0`（必须深入掌握）| `P1`（需要理解机制）| `P2`（按需了解）

---

## 统计概览

| 知识域 | 章节数 | 知识点数 | P0 | P1 | P2 | 已理解/已掌握 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| 01. 数据结构与算法 | 7 | 22 | 11 | 9 | 2 | 20 |
| 02. 计算机组成原理 | 6 | 16 | 4 | 8 | 4 | 9 |
| 03. 操作系统 | 7 | 21 | 12 | 7 | 2 | 19 |
| 04. 计算机网络 | 6 | 18 | 9 | 8 | 1 | 18 |
| 05. 数据库系统原理 | 7 | 21 | 11 | 9 | 1 | 21 |
| 06. 软件工程 | 7 | 19 | 10 | 7 | 2 | 17 |
| **六门核心课程合计** | **40** | **117** | **57** | **48** | **12** | **104** |
| 07. 跨领域综合知识 | — | 5 | 4 | 1 | 0 | 5 |

---

## 01. 数据结构与算法（7 章 / 22 点）

| 章节 | 编号 | 知识点 | 优先级 | 状态 | 文档链接 | 最近更新 |
| :--- | :---: | :--- | :---: | :---: | :--- | :---: |
| 第1章 复杂度与性能 | 1.1 | 时间复杂度与渐进分析（大 O、均摊复杂度） | `P0` | 已理解 / 待复习 | [1.1 笔记](./01-data-structures-and-algorithms/01-time-complexity-and-asymptotic-analysis.md) | 2026-11-23 |
| 第1章 复杂度与性能 | 1.2 | 空间复杂度与常数因子（内存布局与缓存友好性） | `P0` | 已理解 / 待复习 | [1.2 笔记](./01-data-structures-and-algorithms/02-space-complexity-and-constant-factors.md) | 2026-12-01 |
| 第2章 线性数据结构 | 2.1 | 动态数组与链表（连续内存 vs 指针跳转） | `P0` | 已理解 / 待复习 | [2.1 笔记](./01-data-structures-and-algorithms/03-dynamic-array-and-linked-list.md) | 2026-11-25 |
| 第2章 线性数据结构 | 2.2 | 栈、队列与双端队列（单调栈/队列直觉） | `P0` | 已理解 / 待复习 | [2.2 笔记](./01-data-structures-and-algorithms/04-stack-queue-and-deque.md) | 2026-11-26 |
| 第2章 线性数据结构 | 2.3 | 跳表（Skip List）与概率平衡结构 | `P1` | 已理解 / 待复习 | [2.3 笔记](./01-data-structures-and-algorithms/13-skip-list-and-probabilistic-balance.md) | 2026-12-22 |
| 第3章 哈希与概率结构 | 3.1 | 哈希函数与冲突解决（拉链法 vs 开放寻址） | `P0` | 已理解 / 待复习 | [3.1 笔记](./01-data-structures-and-algorithms/05-hash-function-and-collision.md) | 2026-11-30 |
| 第3章 哈希与概率结构 | 3.2 | 扩容机制与工程实现（Java `HashMap` vs Python `dict`） | `P0` | 已理解 / 待复习 | [3.2 笔记](./01-data-structures-and-algorithms/06-hash-table-resizing-and-implementations.md) | 2026-11-30 |
| 第3章 哈希与概率结构 | 3.3 | 布隆过滤器（Bloom Filter）与基数估计直觉 | `P1` | 已理解 / 待复习 | [3.3 笔记](./01-data-structures-and-algorithms/14-bloom-filter-and-hyperloglog.md) | 2026-12-22 |
| 第4章 树与索引结构 | 4.1 | 二叉树遍历与递归思维 | `P0` | 已理解 / 待复习 | [4.1 笔记](./01-data-structures-and-algorithms/07-binary-tree-traversal-and-recursion.md) | 2026-12-01 |
| 第4章 树与索引结构 | 4.2 | 平衡二叉搜索树（AVL / 红黑树直觉与取舍） | `P1` | 已理解 / 待复习 | [4.2 笔记](./01-data-structures-and-algorithms/08-avl-and-red-black-tree-intuition.md) | 2026-12-01 |
| 第4章 树与索引结构 | 4.3 | 多路查找树（B 树与 B+ 树抽象结构） | `P0` | 已理解 / 待复习 | [4.3 笔记](./01-data-structures-and-algorithms/09-btree-and-bplustree.md) | 2026-12-01 |
| 第4章 树与索引结构 | 4.4 | 堆（Heap）与优先队列（Top-K 与时间轮/延迟调度） | `P1` | 已理解 / 待复习 | [4.4 笔记](./01-data-structures-and-algorithms/15-heap-priority-queue-and-timing-wheel.md) | 2026-12-22 |
| 第4章 树与索引结构 | 4.5 | 前缀树（Trie）与倒排索引直觉 | `P1` | 已理解 / 待复习 | [4.5 笔记](./01-data-structures-and-algorithms/16-trie-and-inverted-index.md) | 2026-12-23 |
| 第5章 图与核心图算法 | 5.1 | 图的表示（邻接表/邻接矩阵）与 BFS/DFS | `P0` | 已理解 / 待复习 | [5.1 笔记](./01-data-structures-and-algorithms/10-graph-representation-and-bfs-dfs.md) | 2026-12-18 |
| 第5章 图与核心图算法 | 5.2 | 有向无环图（DAG）、环检测与拓扑排序 | `P0` | 已理解 / 待复习 | [5.2 笔记](./01-data-structures-and-algorithms/11-dag-cycle-detection-and-topological-sort.md) | 2026-12-18 |
| 第5章 图与核心图算法 | 5.3 | 最短路径（Dijkstra 直觉）与最小生成树概念 | `P2` | 暂时跳过 | 待创建 | - |
| 第6章 排序查找与思想 | 6.1 | 高效排序算法与工程实现（快排、归并、TimSort） | `P1` | 已理解 / 待复习 | [6.1 笔记](./01-data-structures-and-algorithms/17-sorting-algorithms-and-timsort.md) | 2026-12-23 |
| 第6章 排序查找与思想 | 6.2 | 二分查找及其变体（边界条件与单调性抽象） | `P0` | 已理解 / 待复习 | [6.2 笔记](./01-data-structures-and-algorithms/12-binary-search-variants-and-monotonicity.md) | 2026-12-18 |
| 第6章 排序查找与思想 | 6.3 | 分治、贪心与回溯剪枝 | `P1` | 已理解 / 待复习 | [6.3 笔记](./01-data-structures-and-algorithms/19-divide-conquer-greedy-and-backtracking.md) | 2026-12-23 |
| 第6章 排序查找与思想 | 6.4 | 动态规划（状态定义、转移方程与记忆化搜索） | `P1` | 已理解 / 待复习 | [6.4 笔记](./01-data-structures-and-algorithms/20-dynamic-programming-and-memoization.md) | 2026-12-23 |
| 第7章 AI 检索扩展 | 7.1 | 高维向量检索与近似最近邻（HNSW / IVF 直觉） | `P1` | 已理解 / 待复习 | [7.1 笔记](./01-data-structures-and-algorithms/18-high-dimensional-vector-search-hnsw-ivf.md) | 2026-12-23 |
| 第7章 AI 检索扩展 | 7.2 | 字符串匹配（KMP/AC 自动机）与编辑距离 | `P2` | 暂时跳过 | 待创建 | - |

---

## 02. 计算机组成原理（6 章 / 16 点）

| 章节 | 编号 | 知识点 | 优先级 | 状态 | 文档链接 | 最近更新 |
| :--- | :---: | :--- | :---: | :---: | :--- | :---: |
| 第1章 概论与性能 | 1.1 | 冯·诺依曼体系结构与程序执行全景 | `P0` | 已理解 / 待复习 | [1.1 笔记](./02-computer-organization/01-von-neumann-and-program-execution.md) | 2026-11-23 |
| 第1章 概论与性能 | 1.2 | 性能公式（CPU 时间、CPI、主频与吞吐/延迟权衡） | `P1` | 暂时跳过 | 待创建 | - |
| 第2章 数据表示与运算 | 2.1 | 整数编码（补码、溢出与位运算） | `P1` | 已理解 / 待复习 | [2.1 笔记](./02-computer-organization/07-integer-encoding-twos-complement-and-overflow.md) | 2026-12-23 |
| 第2章 数据表示与运算 | 2.2 | 浮点数表示（IEEE 754）与精度丢失 | `P1` | 已理解 / 待复习 | [2.2 笔记](./02-computer-organization/08-floating-point-ieee754-and-precision.md) | 2026-12-23 |
| 第2章 数据表示与运算 | 2.3 | 低精度数值与量化直觉（FP16/BF16/INT8） | `P2` | 暂时跳过 | 待创建 | - |
| 第3章 指令与 CPU 执行 | 3.1 | 指令周期、寄存器与函数调用栈帧（ABI 直觉） | `P0` | 已理解 / 待复习 | [3.1 笔记](./02-computer-organization/02-instruction-cycle-registers-and-stack-frame.md) | 2026-11-24 |
| 第3章 指令与 CPU 执行 | 3.2 | CISC vs RISC（x86 vs ARM 架构取舍） | `P2` | 暂时跳过 | 待创建 | - |
| 第4章 流水线与并行 | 4.1 | 指令流水线与冒险（数据/控制/结构冒险） | `P1` | 暂时跳过 | 待创建 | - |
| 第4章 流水线与并行 | 4.2 | 分支预测与乱序执行（Out-of-Order） | `P1` | 暂时跳过 | 待创建 | - |
| 第4章 流水线与并行 | 4.3 | SIMD 向量指令与数据级并行 | `P2` | 暂时跳过 | 待创建 | - |
| 第5章 存储器层次(核心) | 5.1 | 存储器金字塔与局部性原理（时间/空间局部性） | `P0` | 已理解 / 待复习 | [5.1 笔记](./02-computer-organization/03-memory-hierarchy-and-locality.md) | 2026-11-24 |
| 第5章 存储器层次(核心) | 5.2 | CPU Cache 映射、缓存行（Cache Line）与伪共享 | `P0` | 已理解 / 待复习 | [5.2 笔记](./02-computer-organization/04-cpu-cache-and-false-sharing.md) | 2026-11-24 |
| 第5章 存储器层次(核心) | 5.3 | 多核 Cache 一致性（MESI 直觉）与内存屏障硬件基础 | `P1` | 已理解 / 待复习 | [5.3 笔记](./02-computer-organization/05-mesi-and-memory-barriers.md) | 2026-11-25 |
| 第5章 存储器层次(核心) | 5.4 | 主存（DRAM）机制与 MMU/TLB 硬件寻址支持 | `P1` | 已理解 / 待复习 | [5.4 笔记](./02-computer-organization/06-dram-mmu-and-tlb.md) | 2026-11-25 |
| 第6章 I/O 与异构计算 | 6.1 | 总线、中断机制与 DMA（直接内存访问） | `P1` | 已理解 / 待复习 | [6.1 笔记](./02-computer-organization/09-bus-interrupt-and-dma.md) | 2026-12-23 |
| 第6章 I/O 与异构计算 | 6.2 | GPU 架构基础（SIMT、显存带宽）与 AI 推理瓶颈直觉 | `P2` | 暂时跳过 | 待创建 | - |

---

## 03. 操作系统（7 章 / 21 点）

| 章节 | 编号 | 知识点 | 优先级 | 状态 | 文档链接 | 最近更新 |
| :--- | :---: | :--- | :---: | :---: | :--- | :---: |
| 第1章 基本机制 | 1.1 | 内核态与用户态、系统调用（Syscall）与中断异常 | `P0` | 已理解 / 待复习 | [1.1 笔记](./03-operating-systems/01-kernel-user-mode-syscall-and-interrupts.md) | 2026-12-01 |
| 第1章 基本机制 | 1.2 | 操作系统架构演进（宏内核 vs 微内核直觉） | `P2` | 暂时跳过 | 待创建 | - |
| 第2章 进程、线程与协程 | 2.1 | 进程模型、PCB 与进程间通信（IPC） | `P0` | 已理解 / 待复习 | [2.1 笔记](./03-operating-systems/02-process-pcb-states-and-ipc.md) | 2026-12-01 |
| 第2章 进程、线程与协程 | 2.2 | 线程模型（内核线程 1:1 vs 用户态线程/虚拟线程 M:N） | `P0` | 已理解 / 待复习 | [2.2 笔记](./03-operating-systems/03-thread-models-1to1-and-mn-virtual-threads.md) | 2026-12-01 |
| 第2章 进程、线程与协程 | 2.3 | Python GIL、`asyncio` 事件循环与 Java 线程池/Loom 对比 | `P0` | 已理解 / 待复习 | [2.3 笔记](./03-operating-systems/04-python-gil-asyncio-and-java-concurrency.md) | 2026-12-01 |
| 第3章 CPU 调度 | 3.1 | 调度目标（吞吐、响应时间、公平性）与经典调度算法 | `P1` | 已理解 / 待复习 | [3.1 笔记](./03-operating-systems/05-cpu-scheduling-goals-and-algorithms.md) | 2026-12-02 |
| 第3章 CPU 调度 | 3.2 | Linux CFS 完全公平调度器直觉与上下文切换开销 | `P0` | 已理解 / 待复习 | [3.2 笔记](./03-operating-systems/06-linux-cfs-and-context-switch-cost.md) | 2026-12-02 |
| 第4章 并发、同步与死锁 | 4.1 | 竞态条件、临界区与原子操作（CAS） | `P0` | 已理解 / 待复习 | [4.1 笔记](./03-operating-systems/07-concurrency-race-condition-and-jmm.md) | 2026-12-02 |
| 第4章 并发、同步与死锁 | 4.2 | 互斥锁、自旋锁、读写锁与信号量 | `P0` | 已理解 / 待复习 | [4.2 笔记](./03-operating-systems/08-synchronization-primitives-mutex-cas-semaphore.md) | 2026-12-02 |
| 第4章 并发、同步与死锁 | 4.3 | 死锁四条件、预防/检测与活锁/饥饿 | `P0` | 已理解 / 待复习 | [4.3 笔记](./03-operating-systems/09-deadlock-prevention-detection-and-jstack.md) | 2026-12-02 |
| 第4章 并发、同步与死锁 | 4.4 | 内存可见性与指令重排（结合 JVM JMM 与硬件屏障） | `P1` | 已理解 / 待复习 | [4.4 笔记](./03-operating-systems/17-memory-visibility-reordering-and-barriers.md) | 2026-12-21 |
| 第5章 内存与虚拟内存 | 5.1 | 虚拟内存、分页机制与多级页表 | `P0` | 已理解 / 待复习 | [5.1 笔记](./03-operating-systems/10-virtual-memory-paging-and-cow.md) | 2026-12-04 |
| 第5章 内存与虚拟内存 | 5.2 | 页面置换算法（LRU/Clock）与缺页异常（Page Fault） | `P1` | 已理解 / 待复习 | [5.2 笔记](./03-operating-systems/11-page-fault-and-page-replacement.md) | 2026-12-04 |
| 第5章 内存与虚拟内存 | 5.3 | Linux 内存管理（RSS/VSZ、Page Cache、Swap 与 OOM Killer） | `P0` | 已理解 / 待复习 | [5.3 笔记](./03-operating-systems/12-linux-memory-rss-page-cache-and-oom.md) | 2026-12-04 |
| 第6章 文件系统与存储 | 6.1 | 虚拟文件系统（VFS）、inode 与目录结构 | `P1` | 已理解 / 待复习 | [6.1 笔记](./03-operating-systems/18-vfs-inode-and-directory-structure.md) | 2026-12-21 |
| 第6章 文件系统与存储 | 6.2 | 文件读写缓冲、`fsync` 落盘与崩溃一致性直觉 | `P1` | 已理解 / 待复习 | [6.2 笔记](./03-operating-systems/19-buffered-direct-io-fsync-and-journaling.md) | 2026-12-21 |
| 第7章 I/O 与容器隔离 | 7.1 | 五种 I/O 模型（阻塞、非阻塞、多路复用、信号驱动、异步 IO） | `P0` | 已理解 / 待复习 | [13-io-models-blocking-nio-multiplexing-aio.md](./03-operating-systems/13-io-models-blocking-nio-multiplexing-aio.md) | 2026-12-04 |
| 第7章 I/O 与容器隔离 | 7.2 | `select` / `poll` / `epoll` 底层机制与 Reactor 模式 | `P0` | 已理解 / 待复习 | [14-select-poll-epoll-and-reactor.md](./03-operating-systems/14-select-poll-epoll-and-reactor.md) | 2026-12-04 |
| 第7章 I/O 与容器隔离 | 7.3 | 零拷贝技术（`sendfile` / `mmap`） | `P1` | 已理解 / 待复习 | [15-zero-copy-mmap-and-sendfile.md](./03-operating-systems/15-zero-copy-mmap-and-sendfile.md) | 2026-12-04 |
| 第7章 I/O 与容器隔离 | 7.4 | 容器与沙箱隔离基石（Namespace、Cgroups、Seccomp） | `P1` | 已理解 / 待复习 | [16-containers-namespace-cgroups-seccomp.md](./03-operating-systems/16-containers-namespace-cgroups-seccomp.md) | 2026-12-04 |
| 第7章 I/O 与容器隔离 | 7.5 | Linux 常用排查与观测原语（`/proc`、Load、CPU/IO 指标直觉） | `P2` | 暂时跳过 | 待创建 | - |

---

## 04. 计算机网络（6 章 / 18 点）

| 章节 | 编号 | 知识点 | 优先级 | 状态 | 文档链接 | 最近更新 |
| :--- | :---: | :--- | :---: | :---: | :--- | :---: |
| 第1章 体系结构与链路 | 1.1 | OSI 与 TCP/IP 分层模型、封装与解封装 | `P0` | 已理解 / 待复习 | [1.1 笔记](./04-computer-networks/01-osi-tcpip-layers-and-encapsulation.md) | 2026-12-05 |
| 第1章 体系结构与链路 | 1.2 | 物理层与数据链路层基础（MAC、ARP、MTU/分片） | `P2` | 已理解 / 待复习 | [1.2 笔记](./04-computer-networks/02-mac-arp-mtu-mss-and-ip-fragmentation.md) | 2026-12-05 |
| 第2章 网络层(IP与路由) | 2.1 | IPv4/IPv6 地址、CIDR 子网划分与 NAT 机制 | `P1` | 已理解 / 待复习 | [2.1 笔记](./04-computer-networks/03-ipv4-cidr-subnetting-and-nat.md) | 2026-12-07 |
| 第2章 网络层(IP与路由) | 2.2 | 路由表、网关转发与 ICMP（Ping/Traceroute 排障） | `P1` | 已理解 / 待复习 | [2.2 笔记](./04-computer-networks/04-routing-table-gateway-and-longest-prefix.md) | 2026-12-07 |
| 第3章 传输层(TCP/UDP) | 3.1 | UDP 特性与适用场景（QUIC/实时传输基础） | `P1` | 已理解 / 待复习 | [3.1 笔记](./04-computer-networks/05-udp-datagram-and-boundaries.md) | 2026-12-05 |
| 第3章 传输层(TCP/UDP) | 3.2 | TCP 可靠传输机制（序列号、ACK、超时重传、滑动窗口） | `P0` | 已理解（待综合巩固） | [3.2 笔记](./04-computer-networks/06-tcp-byte-stream-and-framing.md) | 2026-12-05 |
| 第3章 传输层(TCP/UDP) | 3.3 | TCP 连接状态机（三次握手、四次挥手、TIME_WAIT/CLOSE_WAIT/RST） | `P0` | 已理解 / 待复习 | [3.3 笔记](./04-computer-networks/07-tcp-handshake-teardown-and-timewait.md) | 2026-12-05 |
| 第3章 传输层(TCP/UDP) | 3.4 | TCP 流量控制与拥塞控制（慢启动、拥塞避免、BBR 直觉） | `P0` | 已理解 / 待复习 | [3.4 笔记](./04-computer-networks/08-tcp-flow-and-congestion-control.md) | 2026-12-05 |
| 第3章 传输层(TCP/UDP) | 3.5 | Socket 编程模型、连接池原理与长连接保活（Keepalive） | `P0` | 已理解 / 待复习 | [3.5 笔记](./04-computer-networks/09-socket-listen-address-ports-and-keepalive.md) | 2026-12-07 |
| 第4章 应用层核心协议 | 4.1 | DNS 解析过程、缓存与常见故障 | `P1` | 已理解 / 待复习 | [4.1 笔记](./04-computer-networks/10-dns-resolution-and-records.md) | 2026-12-07 |
| 第4章 应用层核心协议 | 4.2 | HTTP/1.1 语义、管线化与队头阻塞（4.2.1 状态码与幂等性：已完成；4.2.2 HTTP 缓存：已完成；4.2.3 Web 安全：已完成） | `P0` | 已理解 / 待复习 | [4.2 笔记](./04-computer-networks/11-http11-stateless-keepalive-and-hol.md) | 2026-12-07 |
| 第4章 应用层核心协议 | 4.3 | HTTP/2 多路复用、头部压缩与 HTTP/3（QUIC）直觉 | `P1` | 已理解 / 待复习 | [4.3 笔记](./04-computer-networks/12-http2-http3-and-quic.md) | 2026-12-07 |
| 第4章 应用层核心协议 | 4.4 | 流式传输协议：SSE（Server-Sent Events）vs WebSocket vs Chunked | `P0` | 已理解 / 待复习 | [4.4 笔记](./04-computer-networks/13-sse-websocket-and-chunked.md) | 2026-12-07 |
| 第5章 安全与加密传输 | 5.1 | 对称/非对称加密、数字证书与 PKI 信任链 | `P1` | 已理解 / 待复习 | [5.1 笔记](./04-computer-networks/14-certificates-san-and-pki-verification.md) | 2026-12-05 |
| 第5章 安全与加密传输 | 5.2 | TLS 1.2 / 1.3 握手流程与性能优化（会话复用） | `P0` | 已理解 / 待复习 | [5.2 笔记](./04-computer-networks/15-https-request-chain-overview.md) | 2026-12-05 |
| 第6章 分布式网络工程 | 6.1 | 负载均衡（L4 vs L7）与反向代理（Nginx/网关缓冲陷阱） | `P1` | 已理解 / 待复习 | [6.1 笔记](./04-computer-networks/16-nginx-reverse-proxy-and-load-balancing.md) | 2026-12-07 |
| 第6章 分布式网络工程 | 6.2 | RPC 通信与序列化取舍（REST/JSON vs gRPC/Protobuf） | `P1` | 已理解 / 待复习 | [6.2 笔记](./04-computer-networks/17-rpc-serialization-and-grpc.md) | 2026-12-07 |
| 第6章 分布式网络工程 | 6.3 | 网络背压、超时控制与断连恢复（6.3.1～6.3.6 全部完成） | `P0` | 已理解 / 待复习 | [6.3 笔记](./04-computer-networks/18-backpressure-timeouts-and-recovery.md) | 2026-12-07 |

---

## 05. 数据库系统原理（7 章 / 21 点）

| 章节 | 编号 | 知识点 | 优先级 | 状态 | 文档链接 | 最近更新 |
| :--- | :---: | :--- | :---: | :---: | :--- | :---: |
| 第1章 模型与体系结构 | 1.1 | 关系模型、范式与反范式工程权衡 | `P1` | 已理解 / 待复习 | [1.1 笔记](./05-database-systems/01-relational-model-and-normalization.md) | 2026-12-08 |
| 第1章 模型与体系结构 | 1.2 | 关系代数直觉与 SQL 执行生命周期 | `P1` | 已理解 / 待复习 | [1.2 笔记](./05-database-systems/02-relational-algebra-and-sql-lifecycle.md) | 2026-12-08 |
| 第1章 模型与体系结构 | 1.3 | 单机数据库整体架构（连接器、优化器、执行器、存储引擎） | `P0` | 已理解 / 待复习 | [1.3 笔记](./05-database-systems/03-standalone-database-architecture.md) | 2026-12-08 |
| 第2章 存储引擎与索引 | 2.1 | 页（Page）结构与 Buffer Pool 缓冲池管理 | `P0` | 已理解 / 待复习 | [2.1 笔记](./05-database-systems/04-page-structure-and-buffer-pool.md) | 2026-12-08 |
| 第2章 存储引擎与索引 | 2.2 | B+ 树索引实现（聚簇索引 vs 二级索引、回表与覆盖索引） | `P0` | 已理解 / 待复习 | [2.2 笔记](./05-database-systems/05-bplustree-index-clustering-and-covering.md) | 2026-12-08 |
| 第2章 存储引擎与索引 | 2.3 | LSM-Tree 存储引擎（MemTable、SSTable、Compaction）与读写放大权衡 | `P0` | 已理解 / 待复习 | [2.3 笔记](./05-database-systems/06-lsm-tree-and-amplification-tradeoffs.md) | 2026-12-08 |
| 第3章 查询执行与优化 | 3.1 | 连接算法（Nested Loop / Hash Join / Sort-Merge Join） | `P1` | 已理解 / 待复习 | [3.1 笔记](./05-database-systems/07-join-algorithms-nlj-hash-sort-merge.md) | 2026-12-10 |
| 第3章 查询执行与优化 | 3.2 | 查询优化器（CBO 代价模型、统计信息与执行计划分析） | `P0` | 已理解 / 待复习 | [3.2 笔记](./05-database-systems/08-query-optimizer-cbo-stats-and-explain.md) | 2026-12-10 |
| 第4章 事务与并发控制 | 4.1 | 事务 ACID 属性与并发异常（脏读、不可重复读、幻读、写偏斜） | `P0` | 已理解 / 待复习 | [4.1 笔记](./05-database-systems/09-acid-wal-and-concurrency-anomalies.md) | 2026-12-14 |
| 第4章 事务与并发控制 | 4.2 | 隔离级别与 MVCC（Read View、Undo Log 版本链） | `P0` | 已理解 / 待复习 | [4.2 笔记](./05-database-systems/10-isolation-levels-and-mvcc.md) | 2026-12-14 |
| 第4章 事务与并发控制 | 4.3 | 锁机制（表锁、行锁、间隙锁 Gap Lock、Next-Key Lock 与死锁检测） | `P0` | 已理解 / 待复习 | [4.3 笔记](./05-database-systems/11-locks-gap-lock-and-deadlock.md) | 2026-12-14 |
| 第5章 日志与故障恢复 | 5.1 | WAL（预写日志）原理与 Redo/Undo 协同 | `P0` | 已理解 / 待复习 | [5.1 笔记](./05-database-systems/12-wal-redo-undo-and-2pc.md) | 2026-12-15 |
| 第5章 日志与故障恢复 | 5.2 | Checkpoint 机制、双写缓冲（Doublewrite）与崩溃恢复 | `P1` | 已理解 / 待复习 | [5.2 笔记](./05-database-systems/13-checkpoint-doublewrite-and-recovery.md) | 2026-12-15 |
| 第6章 分布式与一致性 | 6.1 | 数据分片（Sharding）与一致性哈希 | `P1` | 已理解 / 待复习 | [6.1 笔记](./05-database-systems/14-sharding-and-consistent-hashing.md) | 2026-12-17 |
| 第6章 分布式与一致性 | 6.2 | 主从复制（异步/半同步/全同步）、主从延迟与读写分离 | `P0` | 已理解 / 待复习 | [6.2 笔记](./05-database-systems/15-master-slave-replication-and-lag.md) | 2026-12-17 |
| 第6章 分布式与一致性 | 6.3 | CAP 与 PACELC 定理：分区下的真实工程取舍 | `P0` | 已理解 / 待复习 | [6.3 笔记](./05-database-systems/16-cap-and-pacelc-tradeoffs.md) | 2026-12-17 |
| 第6章 分布式与一致性 | 6.4 | 分布式共识基础（Raft 选主与日志复制直觉） | `P1` | 已理解 / 待复习 | [6.4 笔记](./05-database-systems/17-raft-consensus-and-replication.md) | 2026-12-17 |
| 第6章 分布式与一致性 | 6.5 | 分布式事务模型（2PC、TCC、Saga / 本地消息表 Outbox） | `P1` | 已理解 / 待复习 | [6.5 笔记](./05-database-systems/18-distributed-transactions-2pc-tcc-saga-outbox.md) | 2026-12-17 |
| 第7章 扩展存储与 AI | 7.1 | 内存数据库（Redis）持久化（RDB/AOF）与数据结构选型 | `P1` | 已理解 / 待复习 | [7.1 笔记](./05-database-systems/19-redis-persistence-and-data-structures.md) | 2026-12-18 |
| 第7章 扩展存储与 AI | 7.2 | 向量数据库与混合检索存储架构（RAG / Agent Memory 选型） | `P1` | 已理解 / 待复习 | [7.2 笔记](./05-database-systems/20-vector-db-and-hybrid-search.md) | 2026-12-18 |
| 第7章 扩展存储与 AI | 7.3 | 时序/列式存储直觉（OLTP vs OLAP / ClickHouse 概念） | `P2` | 已理解 / 待复习 | [7.3 笔记](./05-database-systems/21-oltp-olap-columnar-and-timeseries.md) | 2026-12-18 |

---

## 06. 软件工程（7 章 / 19 点）

| 章节 | 编号 | 知识点 | 优先级 | 状态 | 文档链接 | 最近更新 |
| :--- | :---: | :--- | :---: | :---: | :--- | :---: |
| 第1章 思想与复杂度 | 1.1 | 软件的本质复杂性与偶然复杂性（银弹困境） | `P1` | 已理解 / 待复习 | [1.1 笔记](./06-software-engineering/16-essential-vs-accidental-complexity.md) | 2026-12-23 |
| 第1章 思想与复杂度 | 1.2 | 模块化、信息隐藏与高内聚低耦合 | `P0` | 已理解 / 待复习 | [1.2 笔记](./06-software-engineering/01-modularity-information-hiding-and-deep-modules.md) | 2026-12-18 |
| 第2章 需求分析与建模 | 2.1 | 需求边界识别与非功能性需求（性能/可用性/成本） | `P1` | 已理解 / 待复习 | [2.1 笔记](./06-software-engineering/17-requirements-boundaries-and-nfr.md) | 2026-12-23 |
| 第2章 需求分析与建模 | 2.2 | 逻辑建模与领域建模（DDD 限界上下文、实体/值对象直觉） | `P0` | 已理解 / 待复习 | [2.2 笔记](./06-software-engineering/02-ddd-bounded-context-and-domain-modeling.md) | 2026-12-18 |
| 第3章 面向对象与原则 | 3.1 | SOLID 设计原则与依赖倒置（DIP） | `P0` | 已理解 / 待复习 | [3.1 笔记](./06-software-engineering/03-solid-principles-and-dependency-inversion.md) | 2026-12-18 |
| 第3章 面向对象与原则 | 3.2 | 核心设计模式（策略、模板方法、责任链、状态、观察者、适配器） | `P0` | 已理解 / 待复习 | [3.2 笔记](./06-software-engineering/04-core-design-patterns.md) | 2026-12-21 |
| 第4章 架构与系统抽象 | 4.1 | 分层架构、六边形/整洁架构与依赖方向控制 | `P0` | 已理解 / 待复习 | [4.1 笔记](./06-software-engineering/05-layered-and-hexagonal-architecture.md) | 2026-12-21 |
| 第4章 架构与系统抽象 | 4.2 | 状态机与工作流编排抽象（管道、DAG、人机协同 HITL） | `P0` | 已理解 / 待复习 | [4.2 笔记](./06-software-engineering/06-fsm-workflow-dag-and-hitl.md) | 2026-12-21 |
| 第4章 架构与系统抽象 | 4.3 | 分布式容错设计（超时、重试、熔断、幂等、限流与降级） | `P0` | 已理解 / 待复习 | [4.3 笔记](./06-software-engineering/07-distributed-resilience-and-rate-limiting.md) | 2026-12-21 |
| 第4章 架构与系统抽象 | 4.4 | 接口契约设计与演进（向后兼容、Schema 校验与版本管理） | `P1` | 已掌握 | [4.4 笔记](./06-software-engineering/11-api-contracts-and-schema-evolution.md) | 2026-12-21 |
| 第5章 测试与系统评测 | 5.1 | 测试金字塔（单元、集成、契约、端到端测试） | `P0` | 已理解 / 待复习 | [5.1 笔记](./06-software-engineering/08-testing-pyramid-and-contract-testing.md) | 2026-12-21 |
| 第5章 测试与系统评测 | 5.2 | 非确定性系统评测（Agent Eval、基准集与 LLM-as-a-Judge） | `P1` | 已掌握 | [5.2 笔记](./06-software-engineering/12-non-deterministic-agent-eval.md) | 2026-12-21 |
| 第6章 代码质量与重构 | 6.1 | 代码坏味道识别与安全重构手法 | `P0` | 已理解 / 待复习 | [6.1 笔记](./06-software-engineering/09-code-smells-and-safe-refactoring.md) | 2026-12-21 |
| 第6章 代码质量与重构 | 6.2 | 技术债管理与架构决策记录（ADR） | `P1` | 已掌握 | [6.2 笔记](./06-software-engineering/13-technical-debt-and-adr.md) | 2026-12-21 |
| 第7章 可观测与演进 | 7.1 | 可观测性三大支柱（Tracing、Metrics、Logging 与上下文传播） | `P0` | 已理解 / 待复习 | [7.1 笔记](./06-software-engineering/10-observability-and-context-propagation.md) | 2026-12-21 |
| 第7章 可观测与演进 | 7.2 | CI/CD 流水线、灰度发布与回滚机制 | `P1` | 已掌握 | [7.2 笔记](./06-software-engineering/14-cicd-canary-and-rollback.md) | 2026-12-21 |
| 第7章 可观测与演进 | 7.3 | 遗留系统演进（绞杀者模式与防腐层 ACL） | `P1` | 已掌握 | [7.3 笔记](./06-software-engineering/15-legacy-evolution-strangler-and-acl.md) | 2026-12-21 |
| 第7章 可观测与演进 | 7.4 | 团队协作工程规范（Code Review、分支策略与文档即代码） | `P2` | 暂时跳过 | 待创建 | - |
| 第7章 可观测与演进 | 7.5 | 传统软件工程方法论演进（瀑布/敏捷/精益直觉） | `P2` | 暂时跳过 | 待创建 | - |

---

## 07. 跨领域综合知识（5 个综合主题）

| 编号 | 主题 | 优先级 | 状态 | 文档链接 | 最近更新 |
| :---: | :--- | :---: | :---: | :--- | :---: |
| X.1 | 一次网络请求到 Agent Tool Call 的全链路资源拆解 | `P0` | 已掌握 | [X.1 笔记](./07-cross-domain/01-request-to-agent-tool-call-lifecycle.md) | 2026-12-28 |
| X.2 | 背压（Backpressure）与流控的跨层视角 | `P0` | 已掌握 | [X.2 笔记](./07-cross-domain/02-cross-layer-backpressure-and-flow-control.md) | 2026-12-28 |
| X.3 | 一致性谱系：单机事务、分布式缓存与 Agent Memory | `P0` | 已掌握 | [X.3 笔记](./07-cross-domain/03-consistency-spectrum-and-agent-memory.md) | 2026-12-28 |
| X.4 | Agent 执行沙箱的底层隔离与资源控制 | `P1` | 已掌握 | [X.4 笔记](./07-cross-domain/04-agent-sandbox-isolation-and-resource-limits.md) | 2026-12-28 |
| X.5 | 确定性微服务 vs 非确定性 Agent Systems 架构范式 | `P0` | 已掌握 | [X.5 笔记](./07-cross-domain/05-deterministic-microservices-vs-agent-systems.md) | 2026-12-28 |

---

## 重点复习清单（当前阶段）

- **01-数据结构与算法 第 1 章（基础学习完成，待复习强化）**：
  1. 均摊复杂度：独立推导动态数组容量翻倍时的总复制成本。
  2. 空间复杂度：区分输入空间、辅助空间、总空间。
  3. Java 对象模型：基本类型、引用变量、对象及其存储位置。
  4. 数组和链表：从内存布局、Cache Line、指针追踪解释性能差异。
  5. Big O 与真实性能：结合实际代码、数据规模和基准测试分析。
- **02-计算机组成原理 1.1（已理解 / 待复习）**：
  1. 冯·诺依曼结构与改进哈佛结构的区别，以及 L1i/L1d 分离为什么只能缓解而不能消除内存墙。
  2. 操作系统、虚拟内存、页表、MMU 之间的职责关系。
  3. Java 字节码、JVM 解释器、JIT 编译器与 CPU 机器指令之间的关系。
  4. PC 与 IR 的职责区别。
  5. 时间局部性、空间局部性及 Cache 命中机制。
- **02-计算机组成原理 3.1（已理解 / 待复习，优先代码推演与过程分析）**：
  - [ ] 寄存器分配、活跃区间、Spill 与 Reload。
  - [ ] Caller-saved / Callee-saved，能够独立推演一次函数调用中的寄存器保护过程。
  - [ ] PC、SP、返回地址在 CALL/RET 中的变化过程。
  - [ ] Java 局部变量、对象引用、堆对象与 JIT 优化之间的关系。
  - [ ] 操作系统线程上下文切换时的执行现场保存与恢复。
- **02-计算机组成原理 5.1（已理解 / 待复习，四组自检通过）**：
  - [ ] AoS 与 SoA 的适用场景。
  - [ ] 工作集、活跃数据和缓存容量之间的关系。
  - [ ] CPU Cache 与软件缓存、LLM KV Cache 的机制区别。
- **02-计算机组成原理 5.2（已理解 / 待复习）**：
  - [ ] Tag / Index / Offset 地址拆分与十六进制转换。
  - [ ] 三种 Cache Mapping 的区别。
  - [ ] Write-Through / Write-Back 的性能比较。
  - [ ] Cache Coherence 与 MESI 的关系。
  - [ ] `AtomicLong` 的 CAS 竞争、`LongAdder` 分段和 False Sharing 的区别。
- **02-计算机组成原理 5.3（已理解 / 待复习，P1）**：
  - [ ] MESI 四种状态及转换。
  - [ ] Store Buffer 与 Invalidate Queue 的区别。
  - [ ] Cache Coherence 与 Memory Consistency 的区别。
  - [ ] 内存屏障与硬件缓冲机制的关系。
  - [ ] `volatile` 写读与 `happens-before` 的推导。
- **02-计算机组成原理 5.4（已理解 / 待复习，P1）**：
  - [ ] Page Fault 的硬件与操作系统职责边界（及与 TLB Miss 的区别）。
  - [ ] 4KB 分页拆分、多级页表与 TLB 协同流程。
  - [ ] ASID/PCID 在进程切换 vs 线程切换中的作用。
- **01-数据结构与算法 2.1（已理解 / 待复习，P0）**：
  - [ ] 容量翻倍与几何级数推导。
  - [ ] 单次 O(n) 与均摊 O(1) 的区别。
  - [ ] 已知节点引用与按索引查找的复杂度区别。
  - [ ] 双向链表插入、删除时的指针维护和边界处理。
  - [ ] ArrayList 与 LinkedList 的真实内存布局及缓存性能差异。
- **01-数据结构与算法 2.2（已理解 / 待复习，P0）**：
  - [ ] 单调栈连续弹出多个元素时的推演（如 `[5, 4, 3, 2, 1, 6]`）。
  - [ ] 单调栈整体 O(n) 的均摊复杂度理解。
  - [ ] Java ArrayDeque 与 Python collections.deque 的实现差异和选型。
  - [ ] RingBuffer 判空、判满与边界状态推演（head/tail 环绕与 capacity - 1）。
- **01-数据结构与算法 3.1 & 3.2（已理解 / 待复习，P0）**：
  - [ ] HashCode 到数组下标的具体计算（如 `capacity = 8` 时 `hash & 7`）。
  - [ ] 高位扰动与 XOR 计算（如 `h ^ (h >>> 16)`）。
  - [ ] `equals`/`hashCode` 契约及可变 Key 风险（修改 Key 后 Entry 不会自动迁移）。
  - [ ] 开放寻址法的墓碑、探测链、聚集问题与线性探测推演（如 `capacity = 8` 下 `A～F`）。
  - [ ] 负载因子与扩容阈值的数字计算、扩容前后桶下标重新分布与 Lo/Hi Split 位运算。
  - [ ] ConcurrentHashMap 中 CAS、synchronized、volatile 的职责边界。
  - [ ] Python dict Compact Dict（`dk_indices` + `dk_entries`）的双数组结构。
  - [ ] 渐进式 Rehash 的工作量与延迟分布。
  - [ ] 一致性哈希环的节点区间、虚拟节点分布及 `1/(N+1)` 迁移比例。
- **01-数据结构与算法 4.1～4.3（已理解 / 待复习）**：
  - [ ] 4.1 迭代中序遍历与迭代后序遍历的完整实现。
  - [ ] 4.2 AVL 严格高度差与红黑树近似平衡的读写权衡。
  - [ ] 4.3 区分 B+ 树查询中的 Page 访问次数与实际 SSD I/O 次数（Buffer Pool 命中）。
  - [ ] 4.3 扇出与树高的数量级估算，以及叶子/内部节点分裂、借位和合并的差异。
  - [ ] 4.3 InnoDB 聚簇索引/二级索引与较短稳定主键的空间/扇出优势。
- **03-操作系统 5.1～5.3（已理解 / 待复习）**：
  - [ ] 5.1 Redis BGSAVE 下 CoW 按页粒度（4KB）复制与 RSS 重复统计边界。
  - [ ] 5.3 `-Xss` 线程栈虚拟地址预留量与实际物理 RSS 驻留量的区别，以及线程暴涨/递归过深/死循环三类问题区分。
- **04-计算机网络（2026-12-05 同步第 5 章：`5.1`、`5.2` 正式教学完成；`1.1`、`1.2`、`3.1`～`3.4`、`4.2`、`5.1`、`5.2` 共 9 项已理解，`2.1`、`2.2`、`4.1` 共 3 项待综合巩固）**：
  - **正式教学已完成（已理解）**：`1.1`、`1.2`、`3.1`（UDP 数据报边界与截断）、`3.2`（TCP 序列号/累计 ACK/RTO/粘包拆包，部分工程细节待巩固）、`3.3`（握手/挥手/TIME_WAIT/`CLOSE_WAIT`/`RST`/连接池空闲超时）、`3.4`（流控/拥塞控制/Cubic vs BBR）、`4.2`（HTTP/1.1 核心）、**`5.1`（对称/非对称/混合加密、数字签名、PKI/CA/TrustStore、`SAN` 域名校验与三类密钥）**、**`5.2`（TLS 1.2/1.3 RTT、ECDHE、PFS、AEAD、Session Resumption 与 0-RTT 重放风险）**。
  - **已讲授、待综合巩固（学习中）**：`2.1`（IPv4/CIDR/NAT + IPv6 基础双栈）、`2.2`（路由表/最长前缀 + ICMP 与分层排障）、`4.1`（DNS 记录 A/AAAA/CNAME/TXT、TTL/JVM 缓存、UDP/TCP 53 与故障排查）。
  - **仍需综合巩固的工程细节与对比点**：
    - [ ] `2.1`：IPv6 双栈环境下客户端选择 IPv4/IPv6 的实际过程，以及服务端监听和网络可达性排查。
    - [ ] `2.2`：Traceroute 不同探测模式和中间路由设备过滤 ICMP 时的排障判断。
    - [ ] `3.2`：SRTT、RTTVAR、RTO 的计算含义与实际 TCP 重传抓包分析。
    - [ ] `3.2`：Netty `ByteToMessageDecoder` 的解码边界、缓冲区管理和最大帧长度防护。
    - [ ] `3.3`：通过线程栈、连接池状态和抓包进一步定位 `CLOSE_WAIT`、`RST`。
    - [ ] `3.4`：BBR 与 Cubic 在真实网络条件下的性能差异和适用限制。
    - [ ] `4.1`：JVM DNS 缓存、连接池旧连接、权威 DNS 与递归 DNS 的组合排查。
    - [ ] `5.1/5.2`：综合复习区分 CA 信任链验证 vs SAN 域名验证；服务器长期私钥 vs ECDHE 临时私钥 vs 会话密钥；HTTP Keep-Alive vs TCP Keepalive vs TLS Session Resumption；0-RTT 重放风险与业务幂等性边界；TLS 1.3 的 1-RTT 不省略 TCP 三次握手。
  - **尚未正式学习**：`3.5`、`4.3`、`4.4`、`6.1`、`6.2`、`6.3`（其中 `3.5`、`6.1` 仅保留先前的审计补充材料，不计入正式已学）。

---

## 2026-12-28 综合验收与薄弱点复核记录

- **验收范围**：完成全库 4 轮跨层综合验收（覆盖 `01`～`06` 核心机制与 `07-cross-domain` `X.1`～`X.5`），并对暴露的 6 个薄弱点及 2 个加餐抽查点逐一复盘确认。
- **状态晋升**：`07-cross-domain` 全部 5 个跨领域综合主题（`X.1`～`X.5`）由 `已理解 / 待复习` 更新为 `已掌握`；六门核心课程其余未逐点单测的条目保持原状态不变，不虚报 `已掌握`。
- **本次重点巩固的 8 项核心边界**：
  1. DCL `volatile` 除禁止编译器重排外，还通过内存屏障约束 CPU 乱序与 Store Buffer 可见性。
  2. 容器 `OOMKilled`（Exit Code 137）由内核触发，除进程 RSS（含 Heap/线程栈/堆外内存等）外，容器内文件 I/O 产生的 Page Cache 也计入 `cgroup memory.max`。
  3. 跨层背压传导：下游 SSE 慢 → `WriteBufferWaterMark` 不可写 → 上游 `autoRead(false)` → TCP/HTTP/2 流控 → Python `asyncio.Queue(maxsize)` + `writer.drain()`。
  4. `HttpOnly` 仅防 JS 读取 `document.cookie`，防不住同源 XSS 直接借用浏览器自动携带的 Cookie 调接口。
  5. InnoDB `UPDATE` / `SELECT ... FOR UPDATE` 走**当前读**（绕过 `Read View` 读最新已提交版本并加 Record/Next-Key Lock），不是重建 `Read View`。
  6. 强隔离沙箱：普通容器共享宿主机内核存在逃逸风险，高安全场景需 gVisor / Firecracker；Agent Eval 需 `Deterministic Graders + LLM-as-a-Judge + Golden Dataset` 协同。
  7. CPU 缓存行（Cache Line）伪共享与填充隔离；Redis `ZSet` 中跳表（有序范围/排名）与哈希表（$O(1)$ 查分）的分工。
  8. `TaskId`（跨请求/重连的业务长任务）vs `TraceId`（单次技术调用链路）；蓝绿/灰度删列需遵循 Expand-Contract，确认度过回滚期后再 `DROP COLUMN`。
