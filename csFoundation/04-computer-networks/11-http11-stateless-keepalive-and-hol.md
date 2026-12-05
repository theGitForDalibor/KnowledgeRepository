---
title: 4.2 HTTP/1.1 无状态特性、认证基础、Keep-Alive 与队头阻塞
domain: 04-计算机网络
priority: 必须深入掌握
status: 已理解 / 待复习
tags: [http1.1, stateless, cookie, session, jwt, keep-alive, pipelining, hol-blocking]
updated: 2026-12-05
verified: false
---

# 4.2 HTTP/1.1 无状态特性、认证基础、Keep-Alive 与队头阻塞

> **一句话定位**：HTTP 本质是无状态协议，工程上依靠 Cookie/Session/JWT 补足状态连续性，并依托 HTTP/1.1 Keep-Alive 复用 TCP 连接，但仍受限于应用层串行与 Pipelining 队头阻塞。

> **学习范围说明**：本笔记覆盖当前阶段正式学习的 HTTP 无状态性、Session/Cookie/JWT 基础作用、HTTP/1.1 Keep-Alive 与 pipelining 应用层队头阻塞。CORS/CSRF/SameSite 及 `502`/`503`/`504` 属于后续审计扩展范围，暂不计入本篇正式学习正文。

## 1. HTTP 无状态特性与 Session / Cookie / JWT
- **HTTP 无状态（Stateless）**：协议本身不记忆前后两次请求之间的关系；服务端处理完当前请求后，不会自动知道下一个请求是不是同一个用户发来的。
- **工程上维持用户身份状态的三类基础机制**：
  | 机制 | 存储位置与携带方式 | 核心特点 |
  | :--- | :--- | :--- |
  | **Cookie** | **浏览器/客户端本地保存**，同域请求时自动通过 `Cookie` 请求头带回服务端 | 本质是客户端的一小段键值凭证，是浏览器自动回传状态（如 `sessionId`）的载体 |
  | **Session** | **服务端内存 / Redis 等集中存储** | 服务端生成唯一 `sessionId` 保存会话状态，并通过 `Set-Cookie` 下发 `sessionId` 给客户端；服务端可控性强（可随时主动踢下线），但多实例部署需共享存储 |
  | **JWT（JSON Web Token）** | **客户端保存**（常见放 `Authorization: Bearer ...` 或 Cookie），**服务端无状态验签** | Token 自包含用户声明（Payload）与防篡改签名（Signature），服务端无需查集中 Session 存储即可校验身份；但签发后在过期前难以单方面立即吊销 |

## 2. HTTP/1.1 Keep-Alive 与连接复用
- **短连接痛点**：早期 HTTP/1.0 默认每请求一次就新建一次 TCP 连接并在响应后关闭，导致每次请求都要额外付出 TCP 三次握手（及 HTTPS TLS 握手）延迟与 `TIME_WAIT` 消耗。
- **HTTP/1.1 Keep-Alive**：HTTP/1.1 默认开启持久连接（`Connection: keep-alive`）。客户端与服务端在完成一次请求-响应后**保持底层 TCP 连接不断开**，后续多个 HTTP 请求可以直接**复用同一条 TCP 连接**，显著降低建连 RTT 与系统开销。

## 3. HTTP/1.1 Pipelining 与应用层队头阻塞（HOL Blocking）
- **常规请求-响应串行**：在一条 HTTP/1.1 Keep-Alive 连接上，默认必须“发 Req1 → 等 Resp1 → 发 Req2 → 等 Resp2”。
- **HTTP Pipelining（管线化）**：允许客户端在同一条 TCP 连接上连续发送多个请求（Req1、Req2、Req3）而不用等前一个响应回来；
- **应用层队头阻塞（Head-of-Line Blocking）**：HTTP/1.1 协议要求服务端**必须严格按照请求的发送顺序依次返回响应**（先完整回完 Resp1，才能开始发送 Resp2）。只要队头的 Req1 在服务端处理极慢（如慢查询或长耗时生成），即使 Req2 早已准备好，也会被死死堵在后面——这就是 **HTTP/1.1 的应用层队头阻塞**（也是后续 HTTP/2 引入二进制分帧与多路复用的核心动因）。

## 4. 自我检验问题
1. 为什么 HTTP 被设计成无状态协议？Session、Cookie、JWT 在解决用户登录态维持时各自承担什么角色、有什么权衡？
2. HTTP/1.1 Keep-Alive 解决了什么问题？它为什么依然存在性能瓶颈？
3. 什么是 HTTP/1.1 Pipelining 下的应用层队头阻塞？
