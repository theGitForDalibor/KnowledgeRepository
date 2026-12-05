---
title: 6.1 负载均衡（L4 vs L7）与 Nginx 反向代理
domain: 04-计算机网络
priority: 理解机制
status: 待复习
tags: [nginx, reverse-proxy, l4, l7, tcp-connection, keepalive, upstream]
updated: 2026-12-05
verified: false
---

# 6.1 负载均衡（L4 vs L7）与 Nginx 反向代理

> **一句话定位**：七层反向代理（Nginx）本质上扮演“连接终结者 + 新建上游请求代理”的双重角色，与四层透明转发在 TCP 连接拓扑和语义感知上完全不同。

> **定位说明**：本文档为 **57 题综合审计发现的薄弱知识点补充材料**（Nginx 反向代理两段 TCP 连接及上游连接池），`6.1` 主题尚未完成本阶段正式学习。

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

## 3. 常见工程陷阱（Gateway / AI Agent 场景）
- **流式输出（SSE）缓冲假卡顿**：Nginx 作为七层反向代理默认开启 `proxy_buffering on`，会攒够缓冲区才向下游吐数据，导致 LLM 流式输出变成“卡半天后整段吐出”。SSE 接口必须设置 `proxy_buffering off;`（或响应头 `X-Accel-Buffering: no`）。
- **502 / 503 / 504 排障语义区分**：
  - `502 Bad Gateway`：Nginx 向上游转发时收到无效响应或连接被重置/拒绝（上游挂了、端口未开或半死连接复用到已关闭端口）；
  - `503 Service Unavailable`：服务端/网关主动限流、熔断或暂时不可用；
  - `504 Gateway Timeout`：上游建立了连接且正在处理，但超过 Nginx `proxy_read_timeout` 仍未返回（如慢 SQL、长耗时 LLM 推理超时）。

## 4. 常见误区
- **误区 1**：“客户端连上 Nginx 之后，数据包就直接透传到 Java 进程，整条链路只有一条 TCP 连接。” → **错误**，Nginx HTTP 反向代理是七层终止并重新发起两条独立 TCP 连接；四层透明转发才不终止应用层协议。
- **误区 2**：“Nginx 配置了 `keepalive`，所以上游连接就不会再有短连接了。” → **错误**，在 Nginx `upstream` 中若忘记同时配置 `proxy_http_version 1.1;` 和 `proxy_set_header Connection "";`，上游长连接复用依然不生效。

## 5. 自我检验问题
1. 在 `客户端 → Nginx → Java 服务` 的七层反向代理链路中，存在几条 TCP 连接？Nginx 如何复用上游连接？
2. 七层反向代理与四层透明转发在 TCP 连接和协议处理上的核心区别是什么？
3. 生产环境分别遇到 HTTP `502`、`503`、`504` 时，各自最先应该排查哪一段链路？
