---
title: 4.2 HTTP/1.1 无状态特性、认证基础、Keep-Alive 与队头阻塞
domain: 04-计算机网络
priority: 必须深入掌握
status: 已理解 / 待复习
tags: [http1.1, stateless, cookie, session, jwt, keep-alive, pipelining, hol-blocking]
updated: 2026-12-07
verified: false
quiz_result: 完成 4.2（含 4.2.1 状态码与幂等性、4.2.2 HTTP 缓存、4.2.3 Web 安全），标为已理解 / 待复习；保留 4 项薄弱点待后续复习
---

# 4.2 HTTP/1.1 无状态特性、认证基础、Keep-Alive 与队头阻塞

> **一句话定位**：HTTP 本质是无状态协议，工程上依靠 Cookie/Session/JWT 补足状态连续性，并依托 HTTP/1.1 Keep-Alive 复用 TCP 连接，但仍受限于应用层串行与 Pipelining 队头阻塞。

> **学习范围说明**：本笔记已合并涵盖 HTTP/1.1 核心语义（无状态性、Session/Cookie/JWT、Keep-Alive、Pipelining 队头阻塞）、`4.2.1 HTTP 状态码与幂等性`、`4.2.2 HTTP 缓存` 与 `4.2.3 Web 安全`（CORS/CSRF/SameSite/XSS）。网关层 `502`/`503`/`504` 排障归入第 6 章（`6.1`/`6.3`）学习。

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

## 4. 4.2.1 HTTP 状态码与幂等性

### 4.1 状态码五大类别与常见状态码
| 类别 | 含义 | 典型状态码 |
| :--- | :--- | :--- |
| `1xx` | 信息性响应（请求已接收，继续处理） | `100 Continue`、`101 Switching Protocols`（WebSocket 升级） |
| `2xx` | 成功 | `200 OK`、`201 Created`、`204 No Content` |
| `3xx` | 重定向 / 缓存协商 | `301 Moved Permanently`、`302 Found`、`304 Not Modified` |
| `4xx` | 客户端错误 | `400 Bad Request`、`401 Unauthorized`、`403 Forbidden`、`404 Not Found`、`409 Conflict`、`429 Too Many Requests` |
| `5xx` | 服务端错误 | `500 Internal Server Error`、`502 Bad Gateway`、`503 Service Unavailable`、`504 Gateway Timeout` |

- **`401` vs `403`**：
  - **`401 Unauthorized`**：**未认证**（缺少有效身份凭据，如未登录或 Token 失效/缺失），客户端应先完成认证再重试；
  - **`403 Forbidden`**：**已认证但无权限**（服务端已识别身份，但拒绝访问该资源）。

### 4.2 HTTP 幂等性与常见方法
- **幂等性定义**：同一请求执行 **1 次** 与重复执行 **N 次**，对服务端资源状态产生的最终副作用相同（不要求每次返回的响应体完全一致）。
- **常见方法默认幂等性**：
  - **`GET` / `HEAD`**：安全且幂等（只读不改状态）；
  - **`PUT`**：幂等（全量替换目标资源，多次覆盖结果一致）；
  - **`DELETE`**：幂等（首次删除成功，后续再删资源依然处于已删除状态）；
  - **`POST`**：**非幂等**（通常用于创建新资源或触发非幂等业务动作，重复提交可能创建多条记录或重复扣款）。

### 4.3 分布式幂等工程设计（`Idempotency-Key` 与支付场景）
- **核心前提**：**请求超时不代表业务执行失败**（可能请求已到达服务端并执行成功，仅响应在网络中丢失或超时），因此客户端重试必须依赖幂等保障。
- **`Idempotency-Key` 机制**：
  - 客户端为同一业务操作生成唯一 `Idempotency-Key` 放入请求头，重试时携带相同 Key；
  - **参数冲突处理**：若服务端发现相同 `Idempotency-Key` 却携带了**不同的业务参数**，必须拒绝请求并返回冲突错误（如 `409 Conflict` / `422`），防止误返回旧结果掩盖参数篡改或调用错误。
- **状态机与并发防重**：
  - 典型状态流转：**`PROCESSING` → `SUCCESS` / `FAILED`**；
  - 依靠**数据库唯一约束（Unique Key）**与**原子占用**实现多实例并发防重；
  - **单机锁边界**：**JVM `synchronized` 无法协调多个 JVM 实例**，分布式多实例环境下必须使用数据库唯一约束或分布式协调机制；
  - **外部渠道与本地事务一致性**：调用外部支付渠道与本地数据库事务之间不能指望单一本地事务保证原子性，需结合幂等表状态机、异步对账/回调与补偿机制处理中间态。

---

## 5. 4.2.2 HTTP 缓存

### 5.1 强缓存与 `Cache-Control`
在强缓存有效期内，浏览器/客户端**直接使用本地缓存，不向服务端发送 HTTP 请求**；过期后可转入协商缓存。

| 指令 | 核心语义 |
| :--- | :--- |
| `max-age=<seconds>` | 资源在多少秒内新鲜有效，可直接使用强缓存 |
| `no-cache` | **允许本地存储缓存副本，但每次使用前必须向服务端验证**（走协商缓存） |
| `no-store` | **彻底禁止存储**任何缓存副本（适用于极高敏感数据） |
| `public` | 允许所有中间代理（CDN/共享缓存）及浏览器缓存 |
| `private` | 仅允许终端用户浏览器私有缓存，禁止共享代理缓存 |
| `must-revalidate` | 一旦缓存过期，必须回源验证后才能使用，不允许使用陈旧缓存 |

### 5.2 协商缓存：`ETag` 与 `Last-Modified`
- **`ETag` / `If-None-Match`**：
  - 服务端下发 `ETag` 作为资源版本验证器（可由**内容哈希、版本号**等生成）；
  - 缓存过期后客户端携带 `If-None-Match: <etag>` 询问服务端；
  - 资源未变化时服务端返回 **`304 Not Modified`**（无响应体，续期/复用缓存）；变化时返回 **`200 OK` 及新资源**。
- **`Last-Modified` / `If-Modified-Since`**：
  - 基于资源最后修改时间戳进行协商，**存在秒级时间精度局限**（1 秒内多次修改无法感知，或内容未变但时间戳刷新导致误失效）。
- **优先级**：当请求同时存在 `If-None-Match` 与 `If-Modified-Since` 时，**通常优先使用 `If-None-Match`（`ETag`）**。
- **常见配合**：`Cache-Control` 与 `ETag` 配合使用，兼顾强缓存命中与过期后的精确校验。

### 5.3 典型业务缓存策略选型
| 场景 | 推荐策略 |
| :--- | :--- |
| **带文件指纹的静态资源**（如 `app.a1b2c3.js`） | 长效强缓存：`Cache-Control: public, max-age=31536000, immutable`（变更即换文件名） |
| **用户头像 / 可变资源** | 短 `max-age` + `ETag` 或 `Cache-Control: no-cache` + `ETag`（保证及时验证又省流量） |
| **支付、订单状态等强实时/敏感接口** | `Cache-Control: no-store`（或至少 `private, no-cache`，禁止中间代理与陈旧复用） |

---

## 6. 4.2.3 Web 安全

### 6.1 CORS（跨源资源共享）
- **同源策略（SOP）与 Origin 三元组**：**`Scheme`（协议）+ `Host`（域名/IP）+ `Port`（端口）** 三者完全一致才同源。
- **关键响应头**：
  - `Access-Control-Allow-Origin`：允许读取响应的源；
  - `Access-Control-Allow-Methods`：允许的 HTTP 方法；
  - `Access-Control-Allow-Headers`：允许携带的自定义请求头；
  - `Access-Control-Allow-Credentials`：是否允许携带 Cookie/认证凭据。
- **简单请求 vs 非简单请求**：
  - 满足特定方法（`GET`/`HEAD`/`POST`）、特定安全头部及特定 `Content-Type` 的为简单请求；
  - 不满足条件的**非简单请求**会先由浏览器发送 **`OPTIONS` 预检请求（Preflight）**；**预检失败时通常不会发送后续实际请求**。
- **安全边界（重要）**：
  - **CORS 控制的是浏览器对跨域响应的读取权限，而不是身份认证或服务端防火墙**；
  - **简单请求可能已经到达服务端并产生副作用**，即便浏览器拦截并禁止前端 JS 读取响应；
  - **携带凭据（`Credentials: true`）时，不能使用 `Access-Control-Allow-Origin: *`**，必须指定明确来源。

### 6.2 CSRF（跨站请求伪造）
- **攻击原理**：利用**浏览器在发起跨站请求时会自动携带符合条件的目标站点 Cookie** 的特性，恶意网站诱导用户浏览器向目标网站发起有副作用的请求。
- **为什么 CORS 不能代替 CSRF 防护**：简单表单提交、`<img>`/`<form>` 或简单 `POST` 即使被 CORS 阻止读取响应，请求本身依然可能已经到达服务端并执行业务变更。
- **防护机制**：
  - **CSRF Token**：随机不可预测令牌，**不应放入 URL**（防 Referer/日志泄露）；常见模式包括 **Synchronizer Token Pattern**（服务端存储校验）与 **Double Submit Cookie**（Cookie 与请求头/表单同时提交比对）；
  - **`SameSite` Cookie 属性**；
  - **校验 `Origin` / `Referer` 请求头**。

### 6.3 `SameSite` 与跨域 vs 跨站
- **三种取值对比**：
  - **`Strict`**：完全禁止跨站请求携带 Cookie（连从外部链接点击跳转也不带）；
  - **`Lax`**：允许部分**跨站顶层安全方法导航**（如点击 `<a>` 链接的 `GET` 跳转）携带 Cookie，拦截跨站 `POST` 表单与子资源请求（现代浏览器默认）；
  - **`None`**：允许跨站请求携带 Cookie，**但 `SameSite=None` 必须配合 `Secure`（仅限 HTTPS）**。
- **跨域（Cross-Origin）不一定跨站（Cross-Site）**：例如同一注册域名（eTLD+1）下的不同子域名（`api.example.com` 与 `app.example.com`）属于**跨源（Cross-Origin）但同站（Same-Site）**。
- **`SameSite` 与 CORS 是不同机制**：`SameSite` 控制跨站请求是否**发送** Cookie，CORS 控制跨域响应是否允许**读取**；此外，浏览器的**第三方 Cookie 策略**仍可能进一步限制跨站 Cookie。

### 6.4 XSS（跨站脚本攻击）
- **三大类型**：
  - **存储型 XSS**：恶意脚本存入服务端数据库，其他用户访问页面时触发；
  - **反射型 XSS**：恶意脚本经 URL 参数提交后被服务端原样拼入响应 HTML 返回并执行；
  - **DOM 型 XSS**：前端 JS 不安全地读取输入并直接操作 DOM（如写入 `innerHTML`）触发，无需经过服务端拼接。
- **安全输出与防护**：
  - `innerHTML` 会将不可信数据作为 HTML 解析并可能执行脚本，应优先使用 **`textContent`** 作为普通文本输出；
  - 核心防线：**上下文输出编码（Output Encoding）**、富文本场景的 **HTML Sanitization（白名单清洗）**，以及 **CSP（Content Security Policy）** 限制脚本来源与执行。
- **Cookie 安全属性与 `HttpOnly` 边界**：
  - `HttpOnly`（禁止 JS 读取）、`Secure`（仅 HTTPS 传输）、`SameSite`（防跨站携带）；
  - **关键边界**：**`HttpOnly` 只能阻止 JavaScript 直接读取 Cookie（防直接窃取凭证），不能阻止 XSS 攻击者利用浏览器当前登录态直接发起同源 API 请求**。

---

## 7. 仍需复习的薄弱点

- [ ] **CORS 拒绝与服务端是否收到请求之间的区别**：区分预检失败（实际请求未发出）与简单请求被浏览器拦截响应（请求已到达服务端并可能已产生副作用）。
- [ ] **Cross-Origin 与 Cross-Site 的判断边界**：明确 Origin 三元组（Scheme + Host + Port）与 Site（Scheme + eTLD+1）的差异。
- [ ] **相同 `Idempotency-Key` 配合不同业务参数时的冲突拒绝**：防止幂等键复用导致错误返回历史结果或掩盖参数不一致。
- [ ] **XSS 与 `HttpOnly` 的防护边界**：`HttpOnly` 保护 Cookie 不被 JS 读取，但无法阻止同源 XSS 直接调用业务接口。

---

## 8. 自我检验问题
1. 为什么 HTTP 被设计成无状态协议？Session、Cookie、JWT 在解决用户登录态维持时各自承担什么角色、有什么权衡？
2. HTTP/1.1 Keep-Alive 解决了什么问题？它为什么依然存在性能瓶颈？
3. 什么是 HTTP/1.1 Pipelining 下的应用层队头阻塞？
4. 为什么请求超时不能直接判定业务失败？分布式环境下 `Idempotency-Key` 为何需要校验参数一致性，且不能用 JVM `synchronized` 替代数据库唯一约束？
5. `Cache-Control: no-cache` 与 `no-store` 有什么本质区别？同时存在 `If-None-Match` 与 `If-Modified-Since` 时如何优先级处理？
6. 为什么说 CORS 不能替代 CSRF 防护，`HttpOnly` 也不能完全免疫 XSS 危害？
