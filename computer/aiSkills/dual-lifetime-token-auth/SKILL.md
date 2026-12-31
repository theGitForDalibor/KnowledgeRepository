---
name: dual-lifetime-token-auth
domain: distributed-backend
source_type: source-verified
description: "分布式 Redis 双寿命令牌鉴权（滑动过期 + 绝对寿命上限 + 双检查锁刷新）、SSE 自适应 HTTP 200 业务码鉴权 AOP，以及原子 Lua 固定窗口限流规范。规避网关/CDN/axios 对 HTTP 401 的劫持，并防止长期活跃会话永不过期。"
version: 1.0.0
tags:
  - distributed-backend
  - token-auth
  - redis-lua
  - sliding-ttl
  - absolute-lifetime
  - rate-limit
  - sse-auth
target_stack:
  - Java 8+ / 17+ / Spring Boot
  - Redis (StringRedisTemplate + Lua)
  - Spring AOP
---

# Skill: dual-lifetime-token-auth (双寿命 Redis 令牌、SSE 鉴权 AOP 与 Lua 限流)

## 一、Skill 基本信息

- **证据等级**：`Source-Verified`（源自生产级导购 API 网关鉴权与限流模块源码审计）
- **适用场景**：
  1. **轻量集群共享会话令牌**：H5 用户会话、内部服务调用、压测临时令牌等无需引入重型 OAuth2/SSO 集群但要求服务端可主动踢下线/失效的场景；
  2. **混合 JSON 与 SSE 流式接口的统一鉴权**：同一服务内既有普通 JSON 接口又有 `StreamingResponseBody / SseEmitter` 流式端点；
  3. **高并发接口固定窗口频控**：按用户/IP/业务键执行的分布式原子限流。
- **解决的问题**：
  1. 纯滑动过期令牌导致高频活跃用户在被盗用后**永不过期**；
  2. 并发请求同时调 `generate` 为同一身份签发多个令牌互相覆盖；刷新后旧反向查找 key 残留仍能通过校验；
  3. 返回 HTTP `401` 触发反向代理、CDN、浏览器弹窗或 axios 拦截器的异常自动重试/劫持；
  4. SSE 流式接口返回类型是 `ResponseEntity<StreamingResponseBody>`，AOP 切面若直接返回错误 DTO 会抛出 `ClassCastException`；
  5. Redis `INCR` 与 `EXPIRE` 分两次调用造成永久无 TTL 的死键竞态。
- **关键词**：`Dual-Lifetime Token`, `Sliding TTL`, `Absolute Max Lifetime`, `Bidirectional Redis Key`, `SSE-Aware AOP`, `HTTP 200 Auth Code`, `Lua Rate Limiter`

---

## 二、核心工程知识

### 1. Redis 双向存储与双寿命数据结构

```text
正向 Hash:  auth:token:{typeCode}:{subjectId}  ──▶  { token, issuedAt, maxLifetime }   (TTL = 滑动窗口)
反向 String: auth:lookup:{token}               ──▶  "{typeCode}:{subjectId}"           (TTL = 滑动窗口)
生成锁:     auth:lock:token:{typeCode}:{subjectId} ──▶ UUID                            (TTL = 10s, Lua释放)
```

- **正向 Hash**：同时保存 `issuedAt`（签发秒级时间戳）与 `maxLifetime`（绝对寿命上限，如 H5 用户 `24h`）；
- **反向 Lookup**：支持仅凭 `token` 在 `O(1)` 时间内反查身份；`refresh` 时**必须先删旧反向 key 再写新 Hash**，彻底杜绝旧令牌继续可用；
- **校验与续期双保险**：每次请求校验通过后，同时对正向与反向 key 续期滑动 TTL；若 `now - issuedAt > maxLifetime`，立刻双删并拒绝续期。

### 2. 细分业务码契约（HTTP 200 承载）

| 业务码 | 语义 | 前端标准动作 |
| :---: | :--- | :--- |
| `4010` | 令牌缺失 | 跳转登录 |
| `4011` | 令牌无效/滑动窗过期/被踢 | 静默调 `refresh`，失败再跳登录 |
| `4012` | 声明的 `type` 不支持 | 客户端排错，**不重试** |
| `4013` | `type + value` 与令牌归属不匹配（越权/串号） | 提示并强制重新登录 |
| `4014` | **已达绝对寿命上限** | **强制重新登录，禁止 refresh** |

---

## 三、设计原则

1. **双寿命共存原则**：滑动 TTL 兼顾活跃用户体验，绝对寿命 `maxLifetime` 兜底安全上限；达上限时服务端必须立即销毁双向 key。
2. **双检查锁生成与安全刷新原则**：`generate` 先无锁快查 → 加 `UUID` 分布式锁 → 锁内二次检查 → 生成（`SecureRandom` 32 字节 Base64URL）并落双向 key → `finally` 用 Lua 校验 `UUID` 释放；`refresh` 先删旧反向 lookup key 与旧 Hash 确保 `issuedAt` 重置。
3. **鉴权失败返回类型自适应原则（SSE-Safe）**：统一 HTTP 200 输出 JSON 业务码 `4010~4014`；切面反射检查目标方法返回类型：普通 DTO 直接返回，**`ResponseEntity<StreamingResponseBody>` / `StreamingResponseBody` 必须直接向 `HttpServletResponse` 写出 JSON 并返回 `null`**。
4. **单脚本原子限流与 Fail-Open 原则**：固定窗口计数器必须用单段 Lua 完成 `INCR + 首次 EXPIRE + 阈值比较` 杜绝死键；Redis 异常或配置参数非法时默认 Fail-Open 放行（高安全敏感写接口可按需改为 Fail-Closed）。

---

## 四、推荐实现方式

### 1. 双寿命令牌生成、校验与续期流程

```mermaid
sequenceDiagram
    autonumber
    participant Client as 客户端 (H5 / SSE)
    participant Aspect as RequireTokenAspect
    participant Auth as AuthTokenService
    participant Redis as Redis 集群

    Client->>Aspect: 请求接口 (带 sessionToken 或 Header)
    Aspect->>Auth: lookup(token)
    Auth->>Redis: GET auth:lookup:{token}
    alt 未命中 / 为空
        Aspect-->>Client: HTTP 200 {code: 4011, msg: "令牌无效或已过期"}
    else 命中身份 (type, value)
        Aspect->>Aspect: 核对请求声明的 type+value 与令牌归属一致 (不一致→4013)
        Aspect->>Auth: slideExpire(token, identity)
        Auth->>Redis: HMGET token issuedAt maxLifetime
        alt now - issuedAt > maxLifetime
            Auth->>Redis: DEL 正向Hash & 反向Lookup
            Aspect-->>Client: HTTP 200 {code: 4014, msg: "已达绝对寿命，请重登"}
        else 合法有效
            Auth->>Redis: EXPIRE 正向Hash & 反向Lookup (滑动续期)
            Aspect->>Client: 放行进入业务逻辑 / SSE 流
        end
    end
```

### 2. 核心实现骨架（Java / Spring Boot）

```java
// 1. 分布式锁安全释放 Lua 脚本（防止误删他人锁）
private static final RedisScript<Long> RELEASE_LOCK_SCRIPT = new DefaultRedisScript<>(
    "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end",
    Long.class
);

// 2. 滑动续期 + 绝对寿命强制销毁
public long slideExpire(String token, TokenIdentity identity) {
    String tokenKey = "auth:token:" + identity.getType().getCode() + ":" + identity.getValue();
    String lookupKey = "auth:lookup:" + token;
    List<String> fields = redis.<String, String>opsForHash()
            .multiGet(tokenKey, Arrays.asList("token", "issuedAt", "maxLifetime"));
    String current = fields.get(0);
    if (!token.equals(current)) {
        return -1L;
    }
    long now = System.currentTimeMillis() / 1000L;
    long issuedAt = parseLongSafe(fields.get(1), -1L);
    long maxLifetime = parseLongSafe(fields.get(2), identity.getType().getMaxLifetimeSeconds());
    if (issuedAt > 0 && (now - issuedAt) > maxLifetime) {
        redis.delete(Arrays.asList(tokenKey, lookupKey));
        return SLIDE_EXPIRE_LIFETIME_EXCEEDED; // -2L -> AOP 映射为 4014
    }
    long ttl = identity.getType().getTtlSeconds();
    Boolean ok1 = redis.expire(tokenKey, ttl, TimeUnit.SECONDS);
    Boolean ok2 = redis.expire(lookupKey, ttl, TimeUnit.SECONDS);
    return (Boolean.TRUE.equals(ok1) && Boolean.TRUE.equals(ok2)) ? ttl : -1L;
}

// 3. 原子 Lua 固定窗口限流器（Fail-Open）
private static final RedisScript<Long> RATE_LIMIT_SCRIPT = new DefaultRedisScript<>(
    "local c = redis.call('INCR', KEYS[1])\n" +
    "if c == 1 then redis.call('EXPIRE', KEYS[1], tonumber(ARGV[2])) end\n" +
    "if c > tonumber(ARGV[1]) then return 0 end\n" +
    "return 1",
    Long.class
);

public boolean tryAcquire(String key, long limit, long windowSeconds) {
    if (!StringUtils.hasText(key) || limit <= 0 || windowSeconds <= 0) {
        return true; // 参数非法默认放行，防配置失误打死全站
    }
    try {
        Long ok = redis.execute(RATE_LIMIT_SCRIPT, Collections.singletonList(key),
                String.valueOf(limit), String.valueOf(windowSeconds));
        return ok != null && ok == 1L;
    } catch (Exception e) {
        log.warn("[RateLimit] Redis 异常，降级放行 key={}", key, e);
        return true;
    }
}
```

### 3. AOP 失败响应适配 SSE 流端点

```java
if (ResponseEntity.class.isAssignableFrom(returnType)) {
    if (isStreamingResponseEntity(method)) { // 泛型是否为 StreamingResponseBody
        writeJsonToServletResponse(HttpStatus.OK, errorBody);
        return null; // 让 Spring 视为响应已处理，避免 ClassCastException
    }
    return ResponseEntity.ok().contentType(MediaType.APPLICATION_JSON).body(errorBody);
}
if (StreamingResponseBody.class.isAssignableFrom(returnType)) {
    writeJsonToServletResponse(HttpStatus.OK, errorBody);
    return null;
}
```

---

## 五、常见反模式

- **反模式 A：只设滑动 TTL 不设绝对寿命上限 `maxLifetime`**
  - *后果*：客户端轮询保活或泄露令牌被持续调用时，凭证生命周期无限拉长。
- **反模式 B：`refresh` 生成新令牌时未删除旧的 `auth:lookup:{oldToken}`**
  - *后果*：旧令牌在 TTL 到期前依然可以通过 `lookup` 校验，导致踢下线/刷新失效。
- **反模式 C：鉴权切面对 SSE 接口直接返回 `ApiDataRes`**
  - *后果*：Spring MVC 触发 `ClassCastException`，将鉴权失败变成 HTTP 500 告警风暴。
- **反模式 D：Redis `INCR` 后在 Java 端单独调 `if (c == 1) expire()`**
  - *后果*：进程在两条命令间崩溃或超时会留下永不过期的限流键，永久封禁该用户。

---

## 六、Coding Agent 执行指导

1. **设计前检查**：
   - [ ] 确认各 `TokenType` 的滑动 TTL 与绝对寿命上限 `maxLifetime`（如 H5：滑动 2h / 绝对 24h）。
   - [ ] 若项目内使用 HTTP 200 业务码体系，确认客户端 axios/fetch 拦截器按 `4010~4014` 区分静默刷新与强制重登。
2. **实现约束**：
   - [ ] 令牌生成必须使用 `SecureRandom`（≥32 字节 Base64URL），日志打印令牌必须掩码脱敏。
   - [ ] 生成/刷新锁释放必须使用 Lua 校验 UUID；`refresh` 先删旧反向 key 与旧 Hash。
   - [ ] 鉴权 AOP 必须显式适配 `ResponseEntity<StreamingResponseBody>` / `StreamingResponseBody`。
   - [ ] 固定窗口限流必须使用单段 Lua 保证 `INCR + EXPIRE` 原子性。
3. **何时向用户确认**：
   - [ ] Redis 故障时，限流器应采用默认 Fail-Open（保可用）还是针对短信/支付等高危接口改为 Fail-Closed？

---

## 七、验证清单 (Verification Checklist)

- [ ] **双寿命失效测试**：将 `issuedAt` 回拨超过 `maxLifetime` 但未超过滑动 TTL，断言校验返回 `4014` 且正向/反向 key 均被删除。
- [ ] **刷新旧 Token 立即失效测试**：调用 `refresh` 后立即用旧 token 请求接口，断言返回 `4011`。
- [ ] **并发签发一致性测试**：10 线程并发对同一 `(type, value)` 调用 `generate`，断言全部返回同一个 token。
- [ ] **SSE 流式鉴权失败测试**：无 token 调用 `ResponseEntity<StreamingResponseBody>` 端点，断言返回 HTTP 200 + JSON `{returncode: 4010}` 且无 `ClassCastException`。
- [ ] **Lua 限流原子性测试**：窗口 60s 限制 3 次，并发 10 请求断言恰好放行 3 次、拦截 7 次且 key 存在 TTL（>0）。

---

## 八、来源与依据

- **原始文档依据**：
  - `21-外围支撑服务核心工程实践汇总.md`（§四）：源自生产 `AuthTokenServiceImpl`、`RequireTokenAspect` 与 `RedisRateLimiter` 源码实证。
- **经验属性**：
  - **已验证经验（Source-Verified）**：双向 Hash + 绝对寿命上限彻底解决长会话安全风险与踢下线难题；HTTP 200 细分码适配 SSE 消除了 CDN/网关 401 劫持与流式 AOP 强转崩溃。
