---
name: mybatis-data-interceptors
domain: distributed-backend
source_type: source-verified
description: "零侵入 MyBatis 数据治理拦截器规范：涵盖业务表行级 Before/After 变更快照与事务级 Diff（含一级缓存脏读清理、ObjectProvider 破循环依赖、ThreadLocal 防自循环重入），以及纯注解驱动的字段透明加解密与确定性 Hash 索引列同步拦截器。"
version: 1.0.0
tags:
  - distributed-backend
  - mybatis-interceptor
  - audit-changelog
  - row-level-diff
  - field-encryption
  - transaction-synchronization
target_stack:
  - Java 8+ / 17+ / Spring Boot
  - MyBatis / MyBatis-Plus
  - MySQL / Redis / MQ
---

# Skill: mybatis-data-interceptors (零侵入 MyBatis 数据治理拦截器)

## 一、Skill 基本信息

- **证据等级**：`Source-Verified`（源自生产级 Spring Boot + MyBatis-Plus 多工程源码审计）
- **适用场景**：
  1. **零代码改动业务变更审计/事件广播**：对核心业务表（档案、合同、余额、状态）自动捕获 `before / after` 行级快照与净变更字段，事务提交后异步落库审计表或投递 MQ；
  2. **合规字段透明加解密与密文检索**：对手机号、身份证、银行卡、地址等敏感字段按 `@EncryptField` 注解在写库前加密（同步写确定性 Hash 列供等值查询）、读库后自动解密。
- **解决的问题**：
  1. 散落在各个 Service 里的“手工记审计日志/发变更 MQ”容易漏写，且跨表/批量 `Wrapper` 更新难以统一覆盖；
  2. 业务代码先查实体、原地改字段再 `updateById`，若拦截器未清理 MyBatis 一级缓存，**Diff 永远判不出变更且 MQ 丢失**；
  3. 拦截器内直接 `@Autowired` Mapper/Service 导致 `SqlSessionFactory ↔ Mapper` 循环依赖，或落快照本身再次触发拦截形成死循环；
  4. 字段加解密硬编码全局字段名映射引发跨表误加密，或 Service 手动加密后被拦截器二次加密。
- **互斥边界**：
  - 本 Skill 聚焦 **ORM 拦截层的数据审计快照与敏感字段透明加解密**；
  - 若任务涉及“跨服务多步持久化业务状态机与 Outbox 步进”，请协同参考 **`persistent-fsm-pipeline-engine`**。
- **关键词**：`MyBatis Interceptor`, `Row-Level Diff`, `TransactionSynchronization`, `clearLocalCache`, `ObjectProvider`, `Field Encryption`, `Hash Index Column`

---

## 二、核心工程知识

### 1. 两类零侵入 MyBatis 拦截器对比

| 拦截器类型 | 拦截点 (`@Signature`) | 核心执行时机 | 关键防坑点 |
| :--- | :--- | :--- | :--- |
| **行级 Before/After Diff 快照** | `Executor.update` | 写前预查 `before` → 事务提交前 `after` 合并对比 → 提交后异步落库/发 MQ | `executor.clearLocalCache()` 防脏读；`maxRows+1` 防大更新打爆内存；`ObjectProvider` 延迟注入；`ThreadLocal` 抑制重入 |
| **纯注解字段透明加解密** | `Executor.update`, `Executor.query`, `ResultSetHandler.handleResultSets` | 写/查 Bean 入参前加密（同步写 `hash` 列）→ 结果集映射后解密 | 按 `Class<?>` 缓存元数据（遍历父类）；`ThreadLocal SKIP_ENCRYPT` 防二次加密；区分 `sourceField` 与 `encryptField` |

### 2. 为什么必须清理 MyBatis 一级缓存？
MyBatis 默认在同一个 Spring 事务（同一 `SqlSession`）内开启一级缓存：
```text
1. Entity e = mapper.selectById(id);  // 一级缓存存入对象引用 e (field="old")
2. e.setField("new");                  // 原地改写了缓存里的对象引用!
3. mapper.updateById(e);               // 触发拦截器
4. 拦截器 beforeExecute 查库加载 before → 命中一级缓存 → 拿到 field="new"!
5. 提交前加载 after → field="new" → diff 为空! 审计快照与 MQ 彻底丢失!
```
因此，在预查受影响主键后、`loadBefore` 之前，**必须执行 `executor.clearLocalCache()`** 强制回表读取真正的数据库旧值！

---

## 三、设计原则

1. **事务同生共死与异常零侵入原则**：
   - 变更快照与 MQ 必须挂载在 `TransactionSynchronization` 上：事务提交前合并同一 `table#rowId` 的多次写操作并回查最终 `after`，**事务提交后再异步落库/发送**，回滚不产生任何记录；
   - 审计/快照拦截器内部任何异常仅记错误日志，**严禁阻断正常业务写库**（安全加解密拦截器相反：加密失败必须阻断写入，防明文落库）。
2. **大语句熔断降级原则**：
   - 写前预查 `before` 整行必须包裹 `LIMIT (maxRows + 1)`；一旦命中超过阈值（如 500 行），停止逐行加载内存，降级为记录一条 `summary` 批量变更摘要日志，避免批量运维 SQL 引发 OOM。
3. **循环依赖与重入双隔离原则**：
   - 拦截器内依赖任何 Spring Bean（Mapper/Service/Processor）必须使用 `ObjectProvider<T>` 延迟获取，避免启动期 `SqlSessionFactory` 循环依赖；
   - 必须提供 `try (var _ = suppressForCurrentThread())` 风格的 `ThreadLocal` 抑制钩子，并在 `finally` 中严格 `remove()`。
4. **纯注解驱动按类隔离原则（加解密）**：
   - 严禁配置全局字段名黑名单（如把所有表的 `name`、`code` 一刀切加密）；
   - 元数据必须通过 `ConcurrentHashMap<Class<?>, List<Meta>>` 按实体类隔离缓存（含父类字段），并支持配置配套的 `hashField` 用于等值精确检索与唯一约束。

---

## 四、推荐实现方式

### 1. 行级变更快照与事务级 Diff 流转图

```mermaid
flowchart TD
    Write["业务执行 INSERT / UPDATE / DELETE"] --> Guard{"是否被 ThreadLocal 抑制<br/>或非监听表/非监听列?"}
    Guard -->|是| Pass["直接放行 invocation.proceed()"]
    Guard -->|否| Pre["写前: 复用 WHERE 预查受影响 rowIds/before<br/>(LIMIT maxRows+1, 超限降级 summary)"]
    Pre --> Clear["若需回查状态: executor.clearLocalCache()<br/>(根除原地修改实体导致的一级缓存脏读)"]
    Clear --> Exec["执行真实 SQL: invocation.proceed()"]
    Exec -->|异常| Discard["discard() 丢弃本次待提交记录并上抛"]
    Exec -->|成功| After["INSERT 提取自增主键;<br/>事务内按 table#rowId 合并 PendingRowChange"]
    After --> Commit{"事务生命周期"}
    Commit -->|beforeCommit| Diff["按主键回查最终 after 整行<br/>计算净变更字段 diff"]
    Diff --> AfterCommit["afterCommit: 异步落审计表 + 可选投递 MQ"]
    Commit -->|afterCompletion 回滚| Drop(["回滚不产生任何快照与消息"])
```

### 2. 行级 Diff 快照拦截器骨架（Java）

```java
@Slf4j
@Component
@Intercepts(@Signature(type = Executor.class, method = "update", args = {MappedStatement.class, Object.class}))
public class RowChangeDiffInterceptor implements Interceptor {

    private static final ThreadLocal<Boolean> SUPPRESS = new ThreadLocal<>();

    @Autowired
    private ObjectProvider<RowStateLoader> stateLoaderProvider; // ObjectProvider 破循环依赖

    @Autowired
    private ObjectProvider<RowChangeAsyncWriter> writerProvider;

    /** 供已自行处理同步/事件的修改服务在 try/finally 中抑制重复触发 */
    public static Runnable suppressForCurrentThread() {
        SUPPRESS.set(Boolean.TRUE);
        return SUPPRESS::remove;
    }

    @Override
    public Object intercept(Invocation invocation) throws Throwable {
        if (Boolean.TRUE.equals(SUPPRESS.get())) {
            return invocation.proceed();
        }
        Capture capture = null;
        try {
            capture = beforeExecute(invocation);
        } catch (Throwable t) {
            log.error("[row-diff] beforeExecute failed", t);
        }
        Object result;
        try {
            result = invocation.proceed();
        } catch (Throwable t) {
            if (capture != null) capture.discard();
            throw t;
        }
        if (capture != null) {
            try {
                afterExecute(capture);
            } catch (Throwable t) {
                log.error("[row-diff] afterExecute failed", t);
            }
        }
        return result;
    }

    private void loadBeforeSafely(Executor executor, List<Long> affectedIds, PendingSync sync) {
        if (!affectedIds.isEmpty()) {
            // 关键：清除一级缓存，防止命中被业务代码原地改写的脏实体对象
            executor.clearLocalCache();
        }
        for (Long id : affectedIds) {
            sync.registerBeforeIfAbsent(id, () -> stateLoaderProvider.getObject().load(id));
        }
    }

    // 事务同步器：beforeCommit 回查 after 计算 diff；afterCommit 交由有界线程池异步落库/发 MQ
    private void registerTxSyncIfActive(PendingSync sync) {
        if (TransactionSynchronizationManager.isSynchronizationActive()
                && !TransactionSynchronizationManager.isCurrentTransactionReadOnly()) {
            TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
                @Override
                public void beforeCommit(boolean readOnly) {
                    sync.computeDiffWithAfterSnapshot(stateLoaderProvider.getObject());
                }
                @Override
                public void afterCommit() {
                    writerProvider.getObject().writeAsync(sync.getFinalRecords());
                }
            });
        }
    }
}
```

### 3. 纯注解透明字段加解密 + Hash 列拦截器骨架（Java）

```java
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface EncryptField {
    /** 密文存储字段名；为空表示原地覆盖当前字段 */
    String encryptField() default "";
    /** 可选：确定性 Hash 索引字段名（用于等值查询与唯一索引） */
    String hashField() default "";
}

@Component
@Intercepts({
    @Signature(type = Executor.class, method = "update", args = {MappedStatement.class, Object.class}),
    @Signature(type = Executor.class, method = "query", args = {MappedStatement.class, Object.class, RowBounds.class, ResultHandler.class}),
    @Signature(type = Executor.class, method = "query", args = {MappedStatement.class, Object.class, RowBounds.class, ResultHandler.class, CacheKey.class, BoundSql.class}),
    @Signature(type = ResultSetHandler.class, method = "handleResultSets", args = {Statement.class})
})
public class AnnotationFieldEncryptInterceptor implements Interceptor {

    private static final Map<Class<?>, List<FieldMeta>> META_CACHE = new ConcurrentHashMap<>();
    private static final ThreadLocal<Boolean> SKIP_ENCRYPT = new ThreadLocal<>();

    public static void markSkipEncrypt() { SKIP_ENCRYPT.set(Boolean.TRUE); }
    public static void clearSkipEncrypt() { SKIP_ENCRYPT.remove(); }

    private void encryptBean(Object bean) {
        if (Boolean.TRUE.equals(SKIP_ENCRYPT.get()) || bean == null) return;
        MetaObject meta = SystemMetaObject.forObject(bean);
        for (FieldMeta f : getFieldMetas(bean.getClass())) {
            Object val = meta.getValue(f.sourceField);
            if (!(val instanceof String) || !StringUtils.hasText((String) val)) continue;
            String plain = (String) val;
            meta.setValue(f.encryptField, cryptoService.encrypt(plain)); // 失败直接上抛，严禁明文落库
            if (StringUtils.hasText(f.hashField)) {
                meta.setValue(f.hashField, cryptoService.hash(plain));
            }
        }
    }

    private void decryptBean(Object bean) {
        if (bean == null) return;
        MetaObject meta = SystemMetaObject.forObject(bean);
        for (FieldMeta f : getFieldMetas(bean.getClass())) {
            Object val = meta.getValue(f.encryptField);
            if (val instanceof String && StringUtils.hasText((String) val)) {
                String plain = cryptoService.decrypt((String) val);
                meta.setValue(f.sourceField, plain);
                if (!f.sourceField.equals(f.encryptField)) {
                    meta.setValue(f.encryptField, plain);
                }
            }
        }
    }

    private List<FieldMeta> getFieldMetas(Class<?> clazz) {
        return META_CACHE.computeIfAbsent(clazz, this::scanHierarchy); // 按类隔离，含父类字段
    }
}
```

---

## 五、常见反模式

- **反模式 A：事务内查实体原地修改后更新，拦截器未调 `clearLocalCache()`**
  - *后果*：`before` 加载命中一级缓存中的已改写对象，`before == after`，审计表与变更 MQ 静默全丢。
- **反模式 B：大批量 `UPDATE ... WHERE status = 0` 不设 `maxRows + 1` 上限**
  - *后果*：一次运维批处理更新数万行，拦截器把整表 `before/after` 全部塞进 JVM 堆内存直接 OOM。
- **反模式 C：加解密异常捕获后“记日志并继续写明文”或未设 `SKIP_ENCRYPT` 钩子**
  - *后果*：前者造成合规事故明文泄露；后者导致 Service 手动加密 `@Param` 后被拦截器二次加密变成永久不可逆乱码。
- **反模式 D：`ThreadLocal` 抑制标记未在 `finally` 中 `remove()`**
  - *后果*：Tomcat 线程池复用后，后续毫不相关的业务请求被永久跳过审计或加密。

---

## 六、Coding Agent 执行指导

1. **开发前检查**：
   - [ ] 确认拦截目标是“审计快照（异常 fail-open 不阻断主业务）”还是“安全加解密（异常 fail-closed 阻断明文落库）”。
   - [ ] 若项目存在自定义 SQL/Wrapper 更新且含 `@EncryptField` `@Param` 字符串查询，提醒调用方显式传加密/Hash 值并使用 `SKIP_ENCRYPT`。
2. **实现约束**：
   - [ ] 行级 Diff 拦截器必须使用 `ObjectProvider` 延迟依赖、调用 `clearLocalCache()`、限制 `maxRows + 1` 降级 summary、挂载 `TransactionSynchronization`。
   - [ ] 所有 `ThreadLocal` 标记必须封装为成对 `try { ... } finally { remove(); }`。
   - [ ] 审计落库/MQ 发送在 `afterCommit()` 后交由有界线程池执行。
3. **何时向用户确认**：
   - [ ] 确认加解密采用“原地覆盖同一字段”还是“明文/密文/Hash 三列分离”的表结构方案。
   - [ ] 确认批量变更超过 `maxRows` 时仅记录 summary 摘要即可，还是需要改用 DB CDC Binlog 采集全量明细。

---

## 七、验证清单 (Verification Checklist)

- [ ] **一级缓存脏读测试**：在同一 `@Transactional` 方法内执行“查出实体 → `entity.setField(newVal)` → `updateById(entity)`”，断言 `before` 快照仍为旧值且准确产出 diff 与提交后 MQ。
- [ ] **事务回滚隔离测试**：写库后主动抛异常回滚事务，断言审计表零记录且下游未收到变更 MQ。
- [ ] **大语句降级测试**：一次更新超过 `maxRows` 行，断言拦截器未 OOM 且写入 1 条 `summary` 记录。
- [ ] **自循环抑制测试**：在 `suppressForCurrentThread()` 作用域内更新监听表，断言不触发二次拦截，退出 `finally` 后下一请求正常恢复拦截。
- [ ] **加解密与防二次加密测试**：验证插入后 DB 为密文+正确 Hash 列、查询返回明文；验证手动加密并开启 `SKIP_ENCRYPT` 后不会出现二次加密乱码。

---

## 八、来源与依据

- **原始文档依据**：
  - `21-外围支撑服务核心工程实践汇总.md`（§二 & §五）：源自生产 `BizRowChangeInterceptor`、`CarArchiveChangeInterceptor` 与 `FieldEncryptInterceptor` 源码实证。
- **经验属性**：
  - **已验证经验（Source-Verified）**：`clearLocalCache()` 解决原地修改丢 diff 故障；`ObjectProvider` 与 `ThreadLocal` 隔离根除循环依赖与重复广播；按类缓存的 `@EncryptField` 元数据兼顾了安全合规与等值检索性能。
