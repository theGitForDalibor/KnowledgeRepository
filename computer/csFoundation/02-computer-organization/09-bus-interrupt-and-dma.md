---
title: 6.1 总线、中断机制与 DMA（直接内存访问）
domain: 02-计算机组成原理
priority: P1
status: 已理解 / 待复习
tags: [bus, interrupt, isr, polling, pio, dma, scatter-gather, sendfile, netty]
updated: 2026-12-23
verified: false
quiz_result: 完成 6.1 正式学习与验收，标为已理解 / 待复习
---

# 6.1 总线、中断机制与 DMA（直接内存访问）

> **一句话定位**：理解总线三类职责、中断 vs 轮询、DMA 控制器与 Scatter-Gather DMA 如何解放 CPU 搬运开销，并与 Linux `sendfile`、Java NIO / Netty 形成硬件到内核的闭环。

## 1. 总线功能与轮询 vs 中断
- **总线三大功能**：传输**地址**（定位内存单元或外设端口）、**数据**（实际载荷）与**控制信号**（读写命令、总线仲裁、中断请求）。
- **Polling（轮询）vs Interrupt（中断）**：
  - **Polling**：CPU 周期性主动查询设备状态寄存器，空转等待浪费大量算力；
  - **Interrupt**：外设就绪后主动向 CPU 发送中断信号，CPU **保存当前执行现场 → 跳转执行中断服务程序（ISR） → 恢复现场**继续原任务，大幅提升 CPU 利用率。

---

## 2. PIO vs DMA 与 Scatter-Gather DMA

| 数据搬运方式 | CPU 参与程度 | 核心机制与边界 |
| :--- | :--- | :--- |
| **PIO（Programmed I/O）** | 每个字节/字都由 CPU 亲自读写搬运 | 极度消耗 CPU 周期 |
| **DMA（Direct Memory Access）** | CPU 只需配置**源地址、目标地址、传输长度**，完成后由 DMA 通过**中断通知 CPU** | **DMA 减少 CPU 参与批量数据搬运，但不意味着完全不需要 CPU**（发起配置与收尾中断仍需 CPU） |
| **Scatter-Gather DMA** | 支持从多个**非连续物理内存页**收集数据直接发送（或分散写入多页） | 配合描述符合并发送，避免为了凑连续缓冲区而做额外内存拷贝 |

---

## 3. 与 Linux `sendfile`、Java NIO / Netty 的关系
- **概念边界澄清**：**DMA 是硬件层面的数据搬运机制，而 `sendfile` 是操作系统内核的数据路径优化**，两者位于不同抽象层；
- **协同效果**：`sendfile`（及 Java NIO `FileChannel.transferTo()`、Netty 文件传输）通过绕开用户态缓冲区减少态切换与 CPU 拷贝；在底层硬件与驱动支持 **Scatter-Gather DMA** 时，网卡可直接按页描述符从内核 Page Cache 收集并发送数据。
- **严谨边界**：**`sendfile` 减少用户态与内核态往返及不必要的数据复制，但不能简单理解为所有平台或驱动实现都绝对“零拷贝”**（部分场景内核内部仍可能发生拷贝）。
