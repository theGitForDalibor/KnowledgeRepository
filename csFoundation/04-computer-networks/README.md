# 04. 计算机网络（Computer Networks）

> **返回总览**：[全局 README](../README.md) | [学习路线](../LEARNING-ROADMAP.md) | [掌握度追踪表](../MASTERY-TRACKER.md)

---

## 1. 课程定位

微服务调用、API 网关、LLM 流式响应（SSE）以及 MCP 协议通信全部建立在网络协议栈之上。本课程以**自顶向下工程视角**为主线，重点打通 **TCP 状态机与拥塞控制、HTTP/2 与流式协议、TLS 安全与性能、以及网络背压与断连恢复**，略过物理层信号调制与路由协议复杂数学推导。

## 2. 核心学习目标

1. 理解 TCP 可靠传输、状态机（`TIME_WAIT`/`CLOSE_WAIT`/`RST`）与流量/拥塞控制对高并发服务的影响。
2. 掌握 HTTP/1.1、HTTP/2、SSE、WebSocket 的演进逻辑，明确 LLM 流式输出与 MCP 传输层的选型依据。
3. 理解 TLS 握手开销与会话复用、DNS 与 L4/L7 负载均衡/反向代理的常见工程陷阱。
4. 建立网络背压、超时传递与连接池管理的系统级认知。

## 3. 知识体系总览

```text
01. 分层架构与链路基础 ──▶ 02. IP 与路由转发
                                │
                                ▼
05. TLS 与安全传输 ◀── 03. TCP/UDP 与 Socket 连接管理
         │                      │
         ▼                      ▼
04. HTTP/SSE/WebSocket ──▶ 06. 代理、RPC 与网络背压容错
```

## 4. 章节划分与知识点（共 18 个：P0=9, P1=8, P2=1）

### 第 1 章：网络体系结构与链路基础
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 1.1 | [OSI 与 TCP/IP 分层模型、封装与解封装](./01-osi-tcpip-layers-and-encapsulation.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |
| 1.2 | [物理层与数据链路层基础（MAC、ARP、MTU/分片）](./02-mac-arp-mtu-mss-and-ip-fragmentation.md) | `P2` | 本课程主归属（含同/跨网段 ARP、MTU/MSS 与分段分片） | 已理解 / 待复习 |

### 第 2 章：网络层（IP 与路由）
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 2.1 | [IPv4/IPv6 地址、CIDR 子网划分与 NAT 机制](./03-ipv4-cidr-subnetting-and-nat.md) | `P1` | 本课程主归属（含 IPv4/CIDR/NAT/PAT、IPv6 双栈与 Happy Eyeballs 竞速） | 已理解 / 待复习 |
| 2.2 | [路由表、网关转发与 ICMP（Ping/Traceroute 排障）](./04-routing-table-gateway-and-longest-prefix.md) | `P1` | 本课程主归属（含路由表/最长前缀/ICMP 与 UDP/ICMP/TCP Traceroute 分层排障） | 已理解 / 待复习 |

### 第 3 章：传输层（TCP 与 UDP）
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 3.1 | [UDP 特性与适用场景（QUIC/实时传输基础）](./05-udp-datagram-and-boundaries.md) | `P1` | 本课程主归属（含数据报边界、缓冲区截断与 `DatagramPacket`） | 已理解 / 待复习 |
| 3.2 | [TCP 可靠传输机制（序列号、ACK、超时重传、滑动窗口）](./06-tcp-byte-stream-and-framing.md) | `P0` | 本课程主归属（含按字节编号、累计 ACK、RTO/指数退避、粘包拆包与 Netty 解码） | 已理解（待综合巩固） |
| 3.3 | [TCP 连接状态机（三次握手、四次挥手、TIME_WAIT/CLOSE_WAIT/RST）](./07-tcp-handshake-teardown-and-timewait.md) | `P0` | 本课程主归属（含四元组、握手/挥手、TIME_WAIT、`CLOSE_WAIT`/`RST` 与连接池空闲超时） | 已理解 / 待复习 |
| 3.4 | [TCP 流量控制与拥塞控制（慢启动、拥塞避免、BBR 直觉）](./08-tcp-flow-and-congestion-control.md) | `P0` | 本课程主归属（含流控/拥塞控制、`min(rwnd,cwnd)`、慢启动/拥塞避免/快速重传、Cubic vs BBR） | 已理解 / 待复习 |
| 3.5 | [Socket 编程模型、连接池原理与长连接保活（Keepalive）](./09-socket-listen-address-ports-and-keepalive.md) | `P0` | `epoll` 见 [03-操作系统](../03-operating-systems/README.md)（含 Socket 生命周期/队列、连接池超时与背压） | 已理解 / 待复习 |

### 第 4 章：应用层核心协议
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 4.1 | [DNS 解析过程、缓存与常见故障](./10-dns-resolution-and-records.md) | `P1` | 本课程主归属（含 A/AAAA/CNAME/TXT、权威/递归 DNS、JVM 缓存与连接池切流排查） | 已理解 / 待复习 |
| 4.2 | [HTTP/1.1 语义、管线化与队头阻塞（含 4.2.1 状态码与幂等性、4.2.2 HTTP 缓存、4.2.3 Web 安全）](./11-http11-stateless-keepalive-and-hol.md) | `P0` | 本课程主归属（`4.2.1`、`4.2.2`、`4.2.3` 均已完成；网关 `502`/`503`/`504` 归入第 6 章） | 已理解 / 待复习 |
| 4.3 | [HTTP/2 多路复用、头部压缩与 HTTP/3（QUIC）直觉](./12-http2-http3-and-quic.md) | `P1` | 本课程主归属 | 已理解 / 待复习 |
| 4.4 | [流式传输协议：SSE（Server-Sent Events）vs WebSocket vs Chunked](./13-sse-websocket-and-chunked.md) | `P0` | 本课程主归属 | 已理解 / 待复习 |

### 第 5 章：网络安全与加密传输
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 5.1 | [对称/非对称加密、数字证书与 PKI 信任链](./14-certificates-san-and-pki-verification.md) | `P1` | 本课程主归属（含混合加密、数字签名、CA/TrustStore、`SAN` 域名校验与三类密钥） | 已理解 / 待复习 |
| 5.2 | [TLS 1.2 / 1.3 握手流程与性能优化（会话复用）](./15-https-request-chain-overview.md) | `P0` | 本课程主归属（含 TLS 1.2/1.3 RTT 边界、ECDHE/PFS、AEAD、Session Resumption 与 0-RTT 重放风险） | 已理解 / 待复习 |

### 第 6 章：分布式网络工程与性能
| 编号 | 知识点 | 优先级 | 跨课程关联 / 归属说明 | 状态 |
| :--- | :--- | :---: | :--- | :---: |
| 6.1 | [负载均衡（L4 vs L7）与反向代理（Nginx/网关缓冲陷阱）](./16-nginx-reverse-proxy-and-load-balancing.md) | `P1` | 本课程主归属（含算法/长连接倾斜、健康检查与优雅下线、XFF/Proxy Protocol、upstream 连接池与排障） | 已理解 / 待复习 |
| 6.2 | [RPC 通信与序列化取舍（REST/JSON vs gRPC/Protobuf）](./17-rpc-serialization-and-grpc.md) | `P1` | 本课程主归属（含链路、gRPC 四流模式、Protobuf Tag/reserved 与异构通信） | 已理解 / 待复习 |
| 6.3 | [网络背压、超时控制与断连恢复](./18-backpressure-timeouts-and-recovery.md) | `P0` | 传输层/连接背压归属本课程（含 `6.3.1`～`6.3.6` 全部完成）；跨层全链路见 [07-跨领域](../07-cross-domain/README.md) | 已理解 / 待复习 |

## 5. 知识点前置依赖

- `1.1`（分层封装）→ `2.1/2.2`（IP 路由）→ `3.2/3.3/3.4`（TCP 核心机制）。
- `3.2/3.3` + [03-操作系统：epoll](../03-operating-systems/README.md) → `3.5`（Socket 与连接池）与 `6.3`（背压与断连恢复）。
- `3.2/3.3` → `4.2/4.3/4.4`（理解 HTTP 队头阻塞与流式协议）。
- `5.1` → `5.2`（TLS 握手）→ `6.1`（网关 TLS 卸载与七层代理）。

## 6. 工程与架构关联

- **与 Java 后端工程的关联**：排查 `CLOSE_WAIT` 泄漏（未关闭连接/流）与 `TIME_WAIT` 端口耗尽；理解 OkHttp/Apache HttpClient/WebClient 连接池空闲回收与服务端 `keepalive_timeout` 不匹配导致的 `NoHttpResponseException` / `Connection reset`。
- **与分布式系统的关联**：理解微服务调用链超时传递（Deadline Propagation）避免下游雪崩；理解 L4/L7 负载均衡在长连接（gRPC/WebSocket）下的流量倾斜问题。
- **与 AI Agent 工程的关联**：理解 LLM API 为什么普遍采用 **SSE（基于 HTTP 长连接单向流）**，而多轮实时交互/MCP 协议为何涉及 `stdio` / SSE / Streamable HTTP / WebSocket；排查 Nginx `proxy_buffering` 导致的流式响应“假卡顿”与断流重连。

## 7. 推荐学习资料及对应章节

- **《计算机网络：自顶向下方法》（Kurose & Ross）**：第 1–4 章（应用层、传输层、网络层核心原理）。
- **《Web 性能权威指南》（High Performance Browser Networking）**：第 1–4 章（TCP/TLS）、第 11–17 章（HTTP/2、SSE、WebSocket）。
- **RFC 9110 / 9113（HTTP）** 与 **MCP Transport 官方规范**。

## 8. 能力验收标准

- [ ] 能完整画出 TCP 三次握手与四次挥手状态转换，并解释 `TIME_WAIT` 存在的必要性及 `CLOSE_WAIT` 堆积的常见代码原因。
- [ ] 能对比 HTTP/1.1、HTTP/2、SSE 与 WebSocket 的连接模型、队头阻塞位置及适用场景。
- [ ] 能解释一次 HTTPS 请求的 RTT 开销（DNS + TCP + TLS），以及连接池复用如何消除这些开销。
- [ ] 能定位“Agent 流式输出在本地正常、经过网关后整段缓冲吐出或超时断开”的网络层根因。
