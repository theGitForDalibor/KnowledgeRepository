---
title: 4.3 HTTP/2 多路复用、头部压缩与 HTTP/3（QUIC）
domain: 04-计算机网络
priority: P1
status: 已理解 / 待复习
tags: [http2, http3, quic, multiplexing, hpack, qpack, hol-blocking, udp]
updated: 2026-12-07
verified: false
quiz_result: 完成 4.3 正式教学与互动练习，核心概念与边界均已掌握；保留 2 项工程细节待后续复习巩固
---

# 4.3 HTTP/2 多路复用、头部压缩与 HTTP/3（QUIC）

> **一句话定位**：HTTP/2 通过二进制分帧与多路复用消除 HTTP/1.1 应用层队头阻塞，并用 HPACK 压缩头部；HTTP/3 进一步将传输底座从 TCP 迁移至基于 UDP 的 QUIC，消除多路复用下的 TCP 传输层队头阻塞。

## 1. HTTP/2 核心机制：二进制分帧与多路复用

### 1.1 二进制分帧（Binary Framing）与 Stream
- **二进制分帧**：HTTP/2 不再使用 HTTP/1.1 的纯文本换行格式，而是在应用层与传输层之间引入二进制分帧层，将完整的 HTTP 请求/响应消息拆分为更小的 **Frame（帧）**（如 `HEADERS` 帧、`DATA` 帧）。
- **Stream（流）**：Stream 是 HTTP/2 连接中的**逻辑双向数据流**，每个 Stream 拥有独立的 **Stream ID**，通常对应一次完整的请求-响应交互。
- **交错传输与重组**：多个 Stream 的 Frame 可以在**同一条 TCP 连接上交错发送（Interleaving）**；接收端根据每个 Frame 携带的 Stream ID 将其重新组装回对应的 HTTP 消息。

```text
同一条 TCP 连接:
[Stream 1: HEADERS] [Stream 3: HEADERS] [Stream 1: DATA] [Stream 3: DATA] [Stream 1: DATA]
```

### 1.2 解决 HTTP/1.1 应用层队头阻塞
- HTTP/1.1 即使开启 Pipelining，仍要求服务端严格按请求发送顺序依次返回响应，队头慢请求会阻塞后续所有响应（**应用层队头阻塞**）。
- HTTP/2 中各 Stream 逻辑独立、响应帧可按准备就绪的顺序交错返回，因此**彻底解决了 HTTP/1.1 的应用层队头阻塞**。

### 1.3 HPACK 头部压缩
- **压缩范围**：**HPACK 只压缩 HTTP Headers（请求头/响应头），不压缩 HTTP Body**（Body 压缩仍由 `Content-Encoding: gzip/br` 等机制负责）。
- **核心机制**：
  - **静态表（Static Table）**：预置高频标准头部字段及常见值（如 `:method: GET`、`:path: /`）。
  - **动态表（Dynamic Table）**：连接双方维护并同步的索引表，记录当前连接出现过的自定义或重复头部，后续只需发送索引号。
  - **Huffman 编码**：对无法直接命中索引表的字符串字面量进行霍夫曼编码压缩。

---

## 2. HTTP/2 的局限：TCP 传输层队头阻塞

- **根本原因**：HTTP/2 底层仍然运行在**单条 TCP 连接**之上，而 TCP 协议向应用层提供的是**严格有序的字节流**。
- **阻塞传导过程**：只要网络中**任意一个 TCP 段（Segment）丢失**，即使其他 Stream 的数据已经到达对端内核接收缓冲区，TCP 也必须等待丢失段重传并按序抵达后，才能将后续字节交付给上层 HTTP/2 解析。
- **结果**：在丢包率较高的弱网环境下，**一个 TCP 段丢失可能阻塞同一连接上所有 Stream 的数据交付**（即 **TCP 传输层队头阻塞**）。

---

## 3. HTTP/3 与 QUIC

### 3.1 QUIC 的定位与常见误区澄清
- **误区澄清**：**HTTP/3 更快并不是因为“UDP 不可靠所以不重传”**，HTTP 依然需要可靠传输与加密。
- **真实机制**：HTTP/3 使用 **QUIC** 作为传输协议。QUIC **基于 UDP 在用户态实现**了可靠传输、拥塞控制、连接迁移以及内置的 **TLS 1.3** 加密。

### 3.2 为什么 QUIC 能改善传输层队头阻塞？
- QUIC 在协议层原生支持**多 Stream 复用**，且**不同 Stream 的可靠传输与数据交付相对独立**：
  - 当属于 Stream A 的 UDP 数据包丢失时，QUIC 仅需等待 Stream A 对应的数据重传恢复；
  - 已经到达的 Stream B、Stream C 的数据**不必等待 Stream A**，可以直接向上交付给 HTTP/3 处理。
- 由此，HTTP/3 显著缓解了 HTTP/2 在多路复用场景下的**传输层队头阻塞**。

### 3.3 QPACK（替代 HPACK）
- **HTTP/3 使用 QPACK，而非 HPACK**。
- 由于 QUIC 的不同 Stream 可以乱序交付，如果直接沿用依赖严格顺序更新动态表的 HPACK，动态表状态会因跨流乱序而错乱；QPACK 专门针对 QUIC 多流独立交付特性设计，避免头部压缩本身引入新的跨流阻塞。

---

## 4. 三代 HTTP 核心对比

| 维度 | HTTP/1.1 | HTTP/2 | HTTP/3 |
| :--- | :--- | :--- | :--- |
| **底层传输** | TCP | TCP | QUIC（基于 UDP） |
| **传输格式** | 纯文本 | 二进制分帧（Frame / Stream） | 二进制分帧（QUIC Stream） |
| **多路复用** | 不支持（Pipelining 受限于顺序响应） | 支持（单 TCP 连接多 Stream） | 支持（单 QUIC 连接多独立 Stream） |
| **头部压缩** | 无（重复发送纯文本头） | **HPACK**（静态表 + 动态表 + Huffman） | **QPACK** |
| **队头阻塞位置** | 应用层 + 传输层 | **仅传输层（TCP 有序字节流）** | 消除跨 Stream 传输层队头阻塞（单 Stream 内仍有序） |

---

## 5. 后续复习与待巩固工程细节

- [ ] **HPACK 动态表细节**：动态表的增量更新、索引引用规则，以及敏感头字段（如 `Authorization`、`Cookie`）通过 *Never Indexed* 标记防止被存入动态表/防 CRIME 类攻击的机制。
- [ ] **QUIC 拥塞控制与独立恢复边界**：QUIC 的独立可靠交付是 **Stream 级**的，但**拥塞控制与流量调控仍在 Connection（连接）级**运行；需要进一步厘清连接级拥塞窗口收紧时对多 Stream 吞吐的具体影响边界。
