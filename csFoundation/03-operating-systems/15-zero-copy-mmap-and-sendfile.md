---
title: 7.3 零拷贝技术（mmap 与 sendfile）
domain: 03-操作系统
priority: P1
status: 已理解 / 待复习
tags: [zero-copy, mmap, sendfile, dma, scatter-gather, page-cache, kafka, transferto]
updated: 2026-12-04
verified: false
quiz_result: 完成第 7 章学习，标为已理解/待复习
---

# 7.3 零拷贝技术（`mmap` 与 `sendfile`）

> **一句话定位**：理解传统 `read + write` 发送文件为何消耗大量 CPU 拷贝与态切换，以及 `mmap` 与 `sendfile` 如何借助 Page Cache 与 DMA 减少 CPU 参与的数据搬运。

## 1. 传统 `read() + write()` 文件发送路径
当服务器需要将磁盘文件通过网络发送出去时，传统路径如下：

`磁盘 → (DMA) → 内核 Page Cache → (CPU 拷贝) → 用户态缓冲区 → (CPU 拷贝) → 内核 Socket 发送缓冲区 → (DMA) → 网卡`

- **开销拆解**：
  1. **DMA 搬运**：磁盘 → Page Cache、Socket 发送缓冲区 → 网卡通常由 **DMA** 完成，不占 CPU 计算拷贝；
  2. **CPU 拷贝开销**：Page Cache → 用户态缓冲区、用户态缓冲区 → Socket 发送缓冲区通常涉及 **2 次 CPU 拷贝**，既占用 CPU 周期又污染 CPU Cache 并消耗内存带宽；
  3. **上下文切换开销**：`read()` 与 `write()` 各触发一次用户态 ↔ 内核态切换及返回（共 **4 次**态切换）。

## 2. `mmap + write`
- **工作机制**：`mmap` 将文件直接映射到进程的虚拟地址空间，文件数据依然由内核 **Page Cache** 缓存；用户进程可以直接按虚拟地址读取映射区域，从而**省去从 Page Cache 到独立用户态缓冲区的 CPU 拷贝**。
- **边界与成本**：
  - 后续调用 `write` 发送到网络时，仍可能涉及将数据从 Page Cache 复制到 Socket 发送路径；
  - 首次或未驻留时访问映射页面会触发 **Page Fault**（如 Minor/Major Fault），**不能认为 `mmap` 永远没有额外成本**。

## 3. `sendfile` 与 Scatter-Gather DMA

```mermaid
flowchart LR
    Disk["磁盘"] -->|"1. DMA"| PC["内核 Page Cache"]
    PC -->|"2a. 传统 sendfile: 内核内 CPU 拷贝"| Sock["Socket 发送缓冲区"]
    Sock -->|"3a. DMA"| NIC["网卡"]
    PC -.->|"2b. Scatter-Gather DMA: 仅传页引用/描述符"| NIC
```

- **基本收益**：`sendfile` 完全**避免数据经过用户态中转**，在内核内部直接完成文件数据到 Socket 发送路径的传递，减少了 CPU 拷贝与用户态/内核态切换次数。
- **传统 `sendfile` vs Scatter-Gather DMA**：
  - 传统 `sendfile` 路径下，内核内部从 Page Cache 到 Socket 缓冲区仍可能存在 CPU 拷贝；
  - 当硬件和内核支持 **Scatter-Gather DMA** 等机制时，内核只需向 Socket 发送路径传递**数据页引用与长度描述符**，即可让 **DMA 直接从 Page Cache 数据页读取并发送到网卡**，彻底消除该路径上的 CPU 拷贝。

## 4. 零拷贝概念边界与工程应用
- **核心边界**：**零拷贝（Zero-Copy）不是绝对没有任何数据移动**——物理介质间（磁盘→内存→网卡）的 **DMA 数据传输依然存在**；工程上应重点理解**减少 CPU 参与的数据拷贝与态切换**，而不是机械追求“拷贝次数为零”。
- **典型工程应用**：
  - **Nginx**：静态文件分发开启 `sendfile`；
  - **Kafka**：Broker 将磁盘 Partition 日志文件高吞吐发送给 Consumer（直接走 `sendfile` 路径）；
  - **Java NIO**：`FileChannel.transferTo()` 在底层 Linux 上通常映射到 `sendfile` 系统调用。
- **收益评估维度**：零拷贝的优化收益需结合 **CPU 占用、内存带宽压力、系统调用次数与网络吞吐量**综合评估（例如小文件或需要应用层加密/压缩修改内容时，零拷贝往往无法直接生效）。
