---
title: 3.2 TCP 可靠传输、字节流与粘包拆包
domain: 04-计算机网络
priority: 必须深入掌握
status: 待复习
tags: [tcp, byte-stream, framing, netty, sliding-window]
updated: 2026-12-05
verified: false
---

# 3.2 TCP 可靠传输、字节流与粘包拆包

> **一句话定位**：TCP 向上层提供**可靠、有序、无边界的字节流**抽象，应用层必须自行设计帧边界（Framing）协议才能正确拆分业务消息。

> **定位说明**：本文档中“TCP 粘包/拆包、长度字段与 Netty 解码器”属于 **57 题综合审计发现的薄弱知识点补充材料**，并非本阶段正式学习完成的章节；本阶段正式学习中关于窗口、流控与快速重传的内容见 [3.4 笔记](./08-tcp-flow-and-congestion-control.md)（`3.2` 仅部分学习）。

## 1. 核心概念
- **字节流（Byte Stream）**：TCP 把应用层写入的数据看作一串连续的字节流，内部根据 MSS、发送窗口、拥塞窗口和 Nagle 算法等切分或合并为 TCP Segment 发送，**不保留应用层 `write` 的调用边界**。
- **可靠有序机制**：通过序列号（Seq）、确认应答（ACK）、超时重传（RTO）、快速重传（3 次重复 ACK）以及滑动窗口保证字节流不丢、不重、按序到达。

## 2. 粘包与拆包的本质原因
1. **一次 `write` 不对应一次 `read`**：发送端连续 `write` 两条消息，TCP 可能合并成一个 Segment 发出，或在接收端缓冲区积压，导致接收方一次 `read` 读到**多条消息（粘包）**。
2. **半条消息（拆包/半包）**：发送端 `write` 一条较大消息，因超过 MSS、发送窗口受限或接收端单次 `read` 缓冲区较小，接收方一次 `read` 可能只读到**半条消息**。
3. **本质结论**：“粘包/拆包”不是 TCP 的 Bug，而是字节流协议的必然属性——协议栈只负责字节顺序到达，消息边界必须由**应用层协议**定义。

## 3. 常见应用层分帧（Framing）方案与 Netty 解码器
| 方案 | 原理 | 典型代表 / Netty 解码器 | 适用场景与注意 |
| :--- | :--- | :--- | :--- |
| **固定长度** | 每条消息固定 $N$ 字节，不足补齐 | `FixedLengthFrameDecoder` | 定长指令/报文，空间利用率较低 |
| **特殊分隔符** | 用 `\r\n`、`\n\n`、`\0` 等标记消息结尾 | `DelimiterBasedFrameDecoder` / `LineBasedFrameDecoder` | HTTP/1.1 头、SSE 事件流（`\n\n`），需处理正文中分隔符转义 |
| **长度字段（推荐）** | 消息头固定字节声明消息体长度（Header + Body） | `LengthFieldBasedFrameDecoder` | RPC / 自定义二进制协议（如 Dubbo、gRPC 帧），高效且无需扫描载荷 |

### Netty 如何处理半包和粘包？
- Netty 在 `ByteToMessageDecoder` 中维护一个**累加缓冲区（`cumulation`）**：
  1. 每次 Channel 可读时，把新收到的 `ByteBuf` 追加到 `cumulation`；
  2. 调用子类的 `decode(ctx, in, out)` 检查当前缓冲区是否已满足一条完整消息的长度/分隔符条件；
  3. 若数据不够一条完整消息（**半包**），子类不消耗字节直接返回，等待下一次读事件继续拼接；
  4. 若包含多条完整消息（**粘包**），`ByteToMessageDecoder` 循环切分出一条条完整业务对象放入 `out` 向下游传递，剩余未完整部分继续留在 `cumulation`。

## 4. 常见误区
- **误区 1**：“把发送端的 `TCP_NODELAY` 打开（关闭 Nagle）就能彻底解决粘包。” → **错误**。关闭 Nagle 只能减少发送端小包延迟合并；只要网络传输或接收端处理存在积压，接收缓冲区依然可能一次读到多条消息，**应用层分帧永远不可省**。
- **误区 2**：“HTTP 不会粘包拆包。” → HTTP/1.1 同样跑在 TCP 上，它正是靠 `\r\n` 分隔符 + `Content-Length` / `Transfer-Encoding: chunked` 在应用层解决了粘包与拆包。

## 5. 自我检验问题
1. 为什么说 TCP 的一次 `write` 不保证对应对端的一次 `read`？
2. 长度字段分帧（`LengthFieldBasedFrameDecoder`）相比分隔符方案有什么优势？
3. Netty 的 `ByteToMessageDecoder` 遇到半包和粘包时分别是如何处理的？
