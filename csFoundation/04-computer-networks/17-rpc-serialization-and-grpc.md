---
title: 6.2 RPC 通信与序列化取舍（REST/JSON vs gRPC/Protobuf）
domain: 04-计算机网络
priority: P1
status: 已理解 / 待复习
tags: [rpc, rest, json, grpc, protobuf, http2, http3, quic, schema-evolution, agent-runtime]
updated: 2026-12-07
verified: false
quiz_result: 完成 6.2 正式学习与互动验收，标为已理解 / 待复习
---

# 6.2 RPC 通信与序列化取舍（REST/JSON vs gRPC/Protobuf）

> **一句话定位**：理解 RPC 远程调用全链路、Protobuf 二进制编解码与 Schema 演进规则，以及对外 REST/JSON、对内 gRPC/Protobuf 在 Java Gateway 与 Python Agent Runtime 异构通信中的选型边界。

## 1. RPC 完整调用链路

远程过程调用（RPC）屏蔽了底层网络通信细节，但在工程上必须始终正视**网络不可靠、跨进程序列化开销与部分失败（Partial Failure）**。一次典型 RPC 调用包含以下核心环节：

```text
客户端业务代码 → Stub（动态代理）→ 序列化（编码）→ 服务发现/负载均衡
       → 网络传输（TCP / HTTP/2）→ 服务端反序列化（解码）→ 服务端业务执行 → 响应逆向回传
```

- **服务发现（Service Discovery）**：将逻辑服务名解析为可用的下游实例 IP:Port 列表。
- **Stub（客户端存根 / 服务端骨架）**：由 IDL（如 `.proto`）生成或动态代理封装，负责把本地方法调用转化为网络请求帧。
- **序列化与反序列化**：将内存对象编码为可跨网络传输的字节流（如 JSON 文本或 Protobuf 二进制），并在对端还原。

---

## 2. REST/JSON vs gRPC/Protobuf 核心对比

| 维度 | REST / JSON | gRPC / Protobuf |
| :--- | :--- | :--- |
| **典型传输底座** | HTTP/1.1（或 HTTP/2） | **HTTP/2**（原生二进制分帧与多路复用） |
| **数据格式** | 文本 JSON（自描述、含大量字段名重复文本） | **Protobuf 二进制**（紧凑、Tag 标识字段、编解码 CPU 开销低） |
| **接口契约** | 弱契约/文档驱动（如 OpenAPI），字段类型易漂移 | **强契约（`.proto` IDL）**，自动生成跨语言 Stub |
| **调试友好度** | 极高（`curl`、浏览器、日志直接可读） | 较低（需借助 `grpcurl` 或反序列化工具） |
| **流式能力** | 需额外借助 SSE / WebSocket | **原生内置四种流式模式** |

### 传输层演进与队头阻塞补充
- **HTTP/2 多路复用与 TCP 队头阻塞**：gRPC 基于 HTTP/2，可在单条 TCP 连接上交错并发多个 Stream，解决了 HTTP/1.1 应用层队头阻塞；但受限于底层 TCP 有序字节流，**单个 TCP 段丢失仍会阻塞同连接上的所有 Stream**（TCP 层队头阻塞）。
- **HTTP/3 / QUIC 的多 Stream 丢包隔离**：QUIC 基于 UDP 实现连接管理与可靠性，不同 Stream 数据独立交付，**单个 Stream 丢包不必阻塞其他 Stream**（详见 [4.3 笔记](./12-http2-http3-and-quic.md)）。

---

## 3. gRPC 四种通信模式

| 模式 | 请求 → 响应流 | 典型工程场景 |
| :--- | :--- | :--- |
| **Unary（一元调用）** | 单请求 → 单响应 | 常规微服务查询、下单、状态检查 |
| **Server Streaming（服务端流）** | 单请求 → 服务端连续返回多条响应 | **Gateway 调用 Python Agent Runtime 流式输出 Token / 执行步骤** |
| **Client Streaming（客户端流）** | 客户端连续发送多条 → 服务端单响应 | 大文件分片上传、批量日志/指标上报 |
| **Bidirectional Streaming（双向流）** | 双方独立、并发连续收发流 | 实时全双工语音/多轮协同交互 |

---

## 4. Protobuf Field Number（Tag）与 Schema 演进

Protobuf **不依赖字段名**，而是依靠每个字段的唯一 **Field Number（Tag）** 识别二进制载荷中的字段位置：

```protobuf
message AgentStepEvent {
  string task_id = 1;
  string token = 2;
  // reserved 3;              // 删除旧字段后必须保留编号，防止后续误复用
  // reserved "legacy_flag";
  int64 seq = 4;              // 新增可选字段使用新 Tag
}
```

### Schema Evolution（向后/向前兼容规则）
1. **新增字段兼容**：使用**全新且未占用过的 Field Number**；旧端收到新消息时会忽略未知 Tag，新端收到旧消息时新字段取默认值。
2. **禁止修改已有字段的 Field Number 或不兼容类型**：否则会导致跨版本解析错乱。
3. **删除字段必须使用 `reserved`**：删除不再使用的字段时，应通过 **`reserved <tag>`（及可选字段名）** 锁定该编号，防止未来其他开发者误复用同一个 Tag 解析出脏数据。

---

## 5. 工程选型与异构通信架构

- **对外 REST/JSON（+ SSE）**：面向浏览器前端、第三方开放 API 与外部合作伙伴，优先保证通用性、网关生态兼容与可读可调试性；LLM 对外流式响应常由网关对外暴露 **SSE**。
- **内部 gRPC/Protobuf**：面向内部微服务高频调用与跨语言服务通信，优先保证强契约、低序列化开销、HTTP/2 多路复用与原生流式/Deadline 支持。
- **Java Gateway → Python Agent Runtime 异构通信**：
  - **Java Gateway** 负责鉴权、限流、连接池与对外暴露 REST / SSE；
  - **Java Gateway ↔ Python Agent Runtime** 之间采用 **gRPC（Unary / Server Streaming / Bidirectional）+ Protobuf**：双方通过同一份 `.proto` 生成 Java 与 Python Stub，天然对齐字段契约，避免动态语言与强类型语言之间因 JSON 字段/类型漂移引发运行时故障，并能直接借助 gRPC **Server Streaming** 将 Python 侧大模型推理流回传给 Gateway 转发为 SSE。
