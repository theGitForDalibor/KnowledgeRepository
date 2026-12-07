---
title: 6.1 负载均衡（L4 vs L7）与 Nginx 反向代理
domain: 04-计算机网络
priority: P1
status: 已理解 / 待复习
tags: [nginx, reverse-proxy, l4, l7, load-balancing, consistent-hashing, health-check, xff, proxy-protocol, keepalive, upstream]
updated: 2026-12-07
verified: false
quiz_result: 完成 6.1 正式学习与互动验收，标为已理解 / 待复习
---

# 6.1 负载均衡（L4 vs L7）与 Nginx 反向代理

> **一句话定位**：七层反向代理（Nginx）本质上扮演“连接终结者 + 新建上游请求代理”的双重角色，与四层透明转发在 TCP 连接拓扑和语义感知上完全不同。

> **定位说明**：本篇已合并原审计补充（Nginx 两段式 TCP 连接、L4/L7 基本对比）与本轮正式学习的 `6.1.1` 负载均衡算法与长连接倾斜、`6.1.2` 健康检查与优雅下线、`6.1.3` 真实 IP 透传、`6.1.4` Nginx 上游连接池及 `6.1.5` 超时与故障排障，达到正式完成状态。

## 1. Nginx 反向代理的两段式 TCP 连接模型
在典型的 `Client → Nginx → Java 上游服务` 架构中，**不是一条贯穿端到端的 TCP 连接**，而是至少两段独立的连接：
1. **前端连接（Client ↔ Nginx）**：客户端与 Nginx 完成 TCP 三次握手（及可能的 TLS 卸载），由 **Nginx 终止客户端连接** 并完整解析 HTTP 报文。
2. **后端连接（Nginx ↔ Upstream）**：Nginx 作为客户端，向选定的 Java 上游服务建立**另一条独立的 TCP 连接**，将请求转发给上游。
3. **上游连接池 / Keepalive 复用**：
   - 默认配置下（Nginx `proxy_http_version 1.0`），Nginx 向上游转发每次可能新建/关闭短连接；
   - 在生产配置中，开启 `upstream` 块中的 `keepalive N;` 配合 `proxy_http_version 1.1;` 与 `proxy_set_header Connection "";` 后，Nginx 会将**已建立的上游 TCP 连接放入连接池复用**，大幅降低上游 `TIME_WAIT` 与握手开销。

## 2. 反向代理（L7）vs 四层透明转发（L4）
| 维度 | L7 反向代理（如 Nginx HTTP 代理） | L4 负载均衡 / 透明转发（如 LVS DR/NAT、Nginx Stream） |
| :--- | :--- | :--- |
| **工作层级** | 应用层（HTTP/gRPC） | 传输层（基于 IP + 端口五元组） |
| **TCP 连接关系** | **终结客户端 TCP 连接**，独立向上游发起另一条 TCP 连接 | 通常做报文转发或 IP/MAC 改写（如 LVS DR 模式甚至回包不经负载均衡器），**不解析 HTTP 应用层载荷**（注：NAT/Full-NAT 虽改写地址，仍不终止 HTTP 语义） |
| **路由与治理能力** | 可按 URL Path、Header、Cookie 路由，支持 TLS 卸载、缓存、缓冲、改写响应头 | 吞吐极高、延迟极低，但不感知 URL/Header，无法做基于 HTTP 内容的精细路由 |

## 3. 6.1.1 负载均衡算法与长连接流量倾斜
| 算法 | 核心机制 | 工程特征与长连接局限 |
| :--- | :--- | :--- |
| **轮询（Round Robin）** | 按请求顺序依次分发 | 仅按请求分配，**无法保证 SSE/WebSocket/gRPC 等长连接场景下各节点实时连接数均匀** |
| **加权轮询（Weighted RR）** | 按机器权重比例分配请求 | 适配异构机型，但同样存在长连接存活时间差异导致的负载倾斜 |
| **最少连接（Least Connections）** | 优先转发给当前活跃连接数最少的上游 | **可改善长连接分布**，但**连接数不等于真实 CPU 或业务负载** |
| **一致性哈希（Consistent Hashing）** | 按 `sessionId`/`userId` 等 Key 映射到哈希环节点 | 可提高节点本地会话/缓存亲和性，**但不能代替 Redis 等分布式会话存储** |

- **L4 vs L7 转发依据**：L4 仅依据 IP、端口、五元组连接信息转发；L7 理解 HTTP 语义，可基于 URL、Header、Cookie 路由。

## 4. 6.1.2 健康检查、故障摘除与优雅下线
- **主动 vs 被动健康检查**：主动检查由负载均衡器定期探活；被动检查根据真实业务请求失败率/超时摘除异常节点，避免继续分配新请求。
- **Liveness vs Readiness 边界**：
  - **Liveness**：检查进程是否存活（决定是否重启容器/进程）；
  - **Readiness**：检查服务是否具备接收新请求的能力（决定是否从负载均衡摘除）。
  - **关键原则**：**下游依赖（如外部模型/DB）不可用不代表本进程已死亡**，切勿把所有依赖故障无条件转化为 Liveness 重启，以免引发级联重启与故障放大。
- **Graceful Shutdown 与 Connection Draining（优雅下线）**：
  1. 从负载均衡可用节点中摘除，停止接收新请求；
  2. 保留已有进行中的请求与长连接（SSE、WebSocket、gRPC）；
  3. 等待已有请求自然完成；
  4. 超过最大排空时间（Drain Timeout）后强制关闭剩余连接。

## 5. 6.1.3 真实客户端 IP 透传（XFF vs Proxy Protocol）
- **`X-Forwarded-For`（XFF）**：
  - 属于 **HTTP 请求头**，**客户端可以自行伪造**；
  - 后端不能无条件信任原始 XFF，必须**明确可信代理边界**，由边缘可信代理规范化/覆盖或追加后，Java Gateway 再从可信代理链中提取真实客户端 IP。
- **`Proxy Protocol`**：
  - 属于 **TCP 连接建立后的前置元数据协议**，**不是 HTTP Header**（可用于 L4 转发保留源 IP）；
  - **发送端与接收端必须同时支持并正确配置**；
  - **Nginx 接收与发送方向区分**：接收 Proxy Protocol 需在监听端口启用 `listen ... proxy_protocol`；向上游发送 Proxy Protocol 需对应上游协议支持（如 Stream 模块配置），不能当作普通 HTTP 反向代理通用配置。

## 6. 6.1.4 Nginx 上游连接池配置与容量理解
```nginx
upstream agent_runtime {
    server 10.0.2.10:8000;
    keepalive 32;
}

server {
    location /api/ {
        proxy_pass http://agent_runtime;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```
- **Worker 维度边界**：`keepalive 32` 是**每个 Worker 进程缓存的空闲上游连接数量上限**，不是全局最大连接数，也不是最大活动连接数（例如 **4 个 Worker 理论上最多缓存约 128 条空闲连接**）。
- **活动连接约束**：真实最大活动连接数还受 `worker_connections`、文件描述符（`ulimit -n`）及上游服务处理能力共同限制。
- 排障与容量评估时，务必严格区分**客户端到 Nginx 的连接**与 **Nginx 到 Runtime 的上游连接**。

## 7. 6.1.5 Nginx 超时、流式缓冲与故障排障
- **502 / 503 / 504 排障语义**：
  - **`502 Bad Gateway`**：上游连接失败、连接重置（如半死连接复用到已关闭端口）或收到无效响应；
  - **`503 Service Unavailable`**：无可用健康上游、主动限流或熔断拒绝服务；
  - **`504 Gateway Timeout`**：已连上上游但等待响应超时。
  - 排障需结合 **Nginx error log、access log 与 `$upstream_response_time` 等时间指标**交叉定位。
- **三类核心超时区分**：
  | 指令 | 语义边界 |
  | :--- | :--- |
  | `proxy_connect_timeout` | Nginx 与上游建立 TCP 连接的超时时间 |
  | `proxy_read_timeout` | **两次连续读取上游响应数据之间**允许等待的间隔时间，**不是整个请求的总时长** |
  | `keepalive_timeout` | **客户端与 Nginx 之间**的空闲连接保持超时，不等于上游读取超时 |
- **SSE 流式输出配置**：Nginx 默认 `proxy_buffering on` 会攒批缓冲导致流式“假卡顿”；需关闭缓冲并配合合理的读取超时及应用层 SSE 心跳：
```nginx
location /api/chat/stream {
    proxy_pass http://agent_runtime;
    proxy_buffering off;
    proxy_read_timeout 180s;
}
```

## 8. 常见误区
- **误区 1**：“客户端连上 Nginx 之后，数据包就直接透传到 Java 进程，整条链路只有一条 TCP 连接。” → **错误**，Nginx HTTP 反向代理是七层终止并重新发起两条独立 TCP 连接；四层透明转发才不终止应用层协议。
- **误区 2**：“Nginx 配置了 `keepalive`，所以上游连接就不会再有短连接了。” → **错误**，在 Nginx `upstream` 中若忘记同时配置 `proxy_http_version 1.1;` 和 `proxy_set_header Connection "";`，上游长连接复用依然不生效。

## 9. 建议复习项
- [ ] Nginx 不同版本和部署方式（开源版 vs Plus / 第三方模块）的主动健康检查能力差异。
- [ ] 上游连接池、长连接排空与流式响应的生产级配置验证。

## 10. 自我检验问题
1. 在 `客户端 → Nginx → Java 服务` 的七层反向代理链路中，存在几条 TCP 连接？Nginx `keepalive 32` 在 4 个 Worker 下代表什么？
2. Liveness 与 Readiness 探针误混用为什么会放大下游依赖故障？优雅下线应遵循什么步骤？
3. 为什么不能无条件信任请求头中的 `X-Forwarded-For`？`Proxy Protocol` 与 XFF 有何本质不同？
4. 生产环境分别遇到 HTTP `502`、`503`、`504` 时，各自最先应该排查哪一段链路？`proxy_read_timeout 180s` 是否意味着整个 SSE 流最多只能持续 180 秒？
