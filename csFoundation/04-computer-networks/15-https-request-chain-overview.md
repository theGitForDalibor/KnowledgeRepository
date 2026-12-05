---
title: 5.2 HTTPS 请求基本链路（DNS → TCP → TLS → HTTP）
domain: 04-计算机网络
priority: 必须深入掌握
status: 学习中
tags: [https, dns, tcp, tls, http, request-chain]
updated: 2026-12-05
verified: false
---

# 5.2 HTTPS 请求基本链路（`DNS → TCP → TLS → HTTP`）

> **一句话定位**：一次完整的冷启动 HTTPS 请求必须严格按 `DNS 解析 → TCP 三次握手 → TLS 握手 → HTTP 请求响应` 四个阶段串行建立通道后，才能真正收发应用层报文。

> **学习范围说明**：本笔记记录当前阶段正式学习的 HTTPS 请求基本链路与四阶段严格先后依赖关系；TLS 1.2/1.3 内部签名、ECDHE、前向保密及会话复用优化留待后续正式学习补充。

## 1. 四阶段标准链路与先后依赖
```text
[1. DNS 解析] ──▶ [2. TCP 三次握手] ──▶ [3. TLS 握手] ──▶ [4. HTTP 加密传输]
 (域名→目标IP)      (建立可靠传输通道)     (协商加密通道与验身份)   (发送GET/POST报文)
```

1. **阶段一：DNS 解析**
   - 浏览器/客户端先通过本地缓存或 DNS 服务（常用 UDP 53）将域名解析为目标服务器的 IP 地址。
   - *依赖关系*：没有目标 IP，网络层无法封装 IP 首部，后续 TCP 建连无法启动。
2. **阶段二：TCP 三次握手**
   - 客户端向目标 IP 和端口（HTTPS 默认 `443`）发起 `SYN → SYN+ACK → ACK`，建立起端到端的可靠字节流传输通道。
   - *依赖关系*：TLS（基于 TCP 的常规 HTTPS）跑在 TCP 字节流之上，必须先完成 TCP 建连才能收发 TLS 握手报文。
3. **阶段三：TLS 握手**
   - 客户端与服务端完成协议版本与加密套件协商、服务器身份验证及会话密钥协商，建立安全加密信道。
   - *依赖关系*：在加密信道未建立完成前，应用层 HTTP 报文（含 URL Path、Header、Cookie/Token、Body）尚未开始加密发送。
4. **阶段四：HTTP 请求与响应**
   - 通过已经协商好的 TLS 加密隧道发送 HTTP 请求并接收加密后的 HTTP 响应（若开启 HTTP/1.1 Keep-Alive 或连接池复用，后续请求可直接跳过阶段一～三）。

## 2. 自我检验问题
1. 一次全新的 HTTPS 请求中，DNS、TCP、TLS、HTTP 四个阶段为什么必须按固定顺序执行？
2. 为什么说 HTTPS 中 URL 路径、Header 和 Body 对中间网络运营商也是不可见的？这与 TLS 阶段和 HTTP 阶段的先后顺序有什么关系？
