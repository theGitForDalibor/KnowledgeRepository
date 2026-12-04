---
title: 7.2 select / poll / epoll 底层机制与 Reactor 模式
domain: 03-操作系统
priority: P0
status: 已理解 / 待复习
tags: [select, poll, epoll, lt, et, reactor, netty, asyncio]
updated: 2026-12-04
verified: false
quiz_result: 完成第 7 章学习，标为已理解/待复习
---

# 7.2 `select` / `poll` / `epoll` 底层机制与 Reactor 模式

> **一句话定位**：理解 `epoll` 如何通过分离注册与就绪获取解决海量连接监控瓶颈，掌握 LT/ET 触发边界，以及 Netty 与 Python `asyncio` 中的 Reactor 线程调度原则。

## 1. `select` vs `poll` vs `epoll` 机制演进

| 机制 | FD 集合管理与传递 | 内核检查方式 | 复杂度与核心限制 |
| :--- | :--- | :--- | :--- |
| **`select`** | 每次调用需将全部待监控 FD 集合从用户态传入内核 | 内核线性扫描全部传入的 FD；返回后应用也需遍历检查 | 传统环境下 `FD_SETSIZE` 常见为 `1024`（具体取决于平台/编译配置，非所有平台永远固定）；每次全量拷贝与扫描 |
| **`poll`** | 使用 `pollfd` 数组，**不受传统 `select` 固定 `FD_SETSIZE` 限制** | 每次仍需向内核传递整个监控数组，内核线性扫描；应用遍历返回结果 | 解除数量硬上限，但连接数大且活跃少时全量拷贝与 $O(n)$ 扫描开销依然很高 |
| **`epoll`** | 通过 `epoll_ctl` 增量增删改，无需每次全量传递 | `epoll_wait` 获取**就绪事件**，而非每次扫描全部注册 FD | 避免全量传递与全量扫描（不可简单声称所有操作都是 $O(1)$，实际成本与就绪事件数量及内核管理操作相关） |

## 2. `epoll` 核心结构与事件通知路径
- **三大系统调用**：
  - `epoll_create`：创建 epoll 实例；
  - `epoll_ctl`：向实例中**添加、修改或删除**被监控的 FD；
  - `epoll_wait`：等待并获取当前就绪的事件集合。
- **内部核心结构**：
  - **Interest List（关注列表）**：维护所有需要监控的 FD，典型 Linux 实现使用**红黑树**等结构；
  - **Ready List（就绪列表）**：维护当前已经就绪的事件，典型实现使用**就绪链表**等结构。
- **就绪通知路径（准确性边界）**：当网络数据到达后，**并非网卡中断直接把 FD 插入 Ready List**——而是数据包先经过**网络协议栈**和 **Socket 就绪通知路径**，再由 `epoll` 注册的内核事件回调机制将对应事件加入或标记为就绪，并唤醒等待中的 `epoll_wait`。

## 3. 水平触发（LT）vs 边缘触发（ET）
| 模式 | 触发条件 | 编程要求与工程注意点 |
| :--- | :--- | :--- |
| **LT（Level-Triggered，水平触发）** | 只要 FD 持续满足可读/可写条件（如接收缓冲区仍有未读数据），`epoll_wait` 就可能持续报告 | 默认模式，容错性高，未读完下次仍会通知 |
| **ET（Edge-Triggered，边缘触发）** | 关注就绪状态的**边沿变化**（典型为从未就绪变为就绪） | **通常必须搭配非阻塞 FD**：收到事件后必须循环 `read`/`recv` 直到返回 `EAGAIN` / `EWOULDBLOCK`；若只读部分就停止，剩余数据可能因没有新边沿而无法及时获通知 |

- **ET 下的饥饿与公平调度细节**：在 ET 模式下，若单个高速连接持续不断涌入大量数据，一口气读完可能会占用 Event Loop 过长时间而饿死其他连接。工程上可通过设置**单次处理预算（Budget）**或公平调度机制切分处理，但必须确保未处理完的连接仍有后续重新调度的机会。

## 4. Reactor 模式与 Netty / `asyncio` 工程映射

```mermaid
flowchart LR
    Boss["Boss EventLoopGroup (Accept 新连接)"] -->|"注册已建连 Socket"| Worker["Worker EventLoopGroup (epoll_wait 分发读写)"]
    Worker -->|"轻量编解码 / 协议处理"| Worker
    Worker -->|"耗时 DB / 阻塞 RPC 异步卸载"| BizPool["独立业务线程池"]
    BizPool -->|"任务完成后提交回对应 EventLoop"| Worker
```

- **Reactor 核心角色**：**Event Loop** 负责等待事件与分发事件；**Handler** 负责处理具体 I/O 事件，实现少量线程管理海量连接。
- **Netty 线程模型**：`Boss EventLoopGroup` 通常负责 `Accept` 新连接，`Worker EventLoopGroup` 负责已建立连接的 I/O 读写。
- **核心工程铁律**：**Event Loop 线程绝不应执行长时间同步阻塞业务**（如耗时数据库查询、同步 HTTP 调用）；耗时业务必须交给**独立业务线程池**，完成后再将需要写回响应的 Channel 操作提交回对应 Event Loop。
- **Python `asyncio` 映射**：Linux 下的 `SelectorEventLoop` 通常通过 `epoll` selector 监听 Socket readiness；需要注意，**`await` 挂起协程不等于每个 `await` 都直接调用 `epoll`**（例如 `await` 一个已完成或纯内存 Future 时无需触发系统调用）。
