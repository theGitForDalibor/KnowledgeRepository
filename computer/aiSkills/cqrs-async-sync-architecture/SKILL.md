---
name: cqrs-async-sync-architecture
domain: distributed-backend
source_type: architecture-pattern
description: "分布式后端高并发 CQRS 读写分离与多源异步投影架构规范。用于解决 B 端后台多维复杂检索拖垮交易主库、多路 MQ/CDC Binlog 并发更新检索宽表时的乱序覆盖，以及第三方异步回调接单失败时的独立重试队列与死信治理。"
version: 1.1.0
tags:
  - distributed-backend
  - cqrs
  - elasticsearch-sync
  - cdc-binlog
  - message-ordering
  - retry-queue
  - eventual-consistency
target_stack:
  - Java 17+ / Spring Boot 3
  - Elasticsearch / OpenSearch
  - Kafka / RocketMQ
  - Go / Python
---

# Skill: cqrs-async-sync-architecture (高并发 CQRS 读写分离与多源异步投影架构)

## 一、Skill 基本信息

- **适用场景**：电商商家后台工作台、大型运营控制台、物流追踪中台、金融账单多维检索门户等具有**“高频写入 + 重度多维筛选分页导出”**混合负载的分布式后端系统。
- **解决的问题**：
  1. **复杂查询拖垮 OLTP 主库**：运营/商家后台高频执行多表 JOIN、模糊搜索与跨月批量导出，导致慢 SQL 锁表，直接击穿核心交易下单接口。
  2. **同步双写耦合与雪崩**：业务写代码同步向 DB 和搜索引擎（如 Elasticsearch）双写，一旦 ES 集群抖动或 GC，直接导致核心交易写失败或长时间阻塞。
  3. **多路异步消息乱序覆盖**：同一份业务单据的数据同时受创建消息、支付对账消息、风控锁定消息、取消消息及数据库 Binlog 多路驱动，网络延迟导致旧事件晚于新事件到达并覆写 ES 文档，引发“已取消单据复活”等严重错乱。
  4. **外部回调或消费失败无限阻塞**：下游系统偶发超时时，消费端若在原地无限重试会形成毒丸（Poison Pill）阻塞整条 MQ 分区，直接丢弃又导致永久漏单。
- **关键词**：`CQRS`, `Read/Write Isolation`, `Elasticsearch Projection`, `CDC Binlog`, `Monotonic Version Guard`, `Dead Letter & Retry Queue`, `Fulfillment Callback Idempotency`

---

## 二、核心工程知识

### 1. 为什么传统“主从读写分离”解决不了复杂工作台问题？

| 查询架构方案 | 应对多条件模糊检索与统计 | 应对跨多表聚合分页 | 对核心交易库的影响 |
| :--- | :--- | :--- | :--- |
| **MySQL 主从复制读写分离** | 差（`LIKE '%xxx%'` 与多列任意组合直接打穿索引，从库同样出现 CPU 100% 与主从延迟飙升） | 差（跨分库分表无法高效 JOIN 与全局排序） | 高风险（从库延迟拖累读自己写逻辑，运维成本高） |
| **CQRS + ES 宽表异步投影** | **极强**（倒排索引原生支撑多维组合过滤、分词检索与毫秒级聚合） | **极强**（经转换聚合服务预先拉平为单索引文档） | **零穿透**（写路径只走 OLTP 主库，读路径全部止步于 ES 代理） |

### 2. CQRS 双平面与多源投影拓扑模型

> **事实边界声明**：读写平面隔离、ES 代理读库、多路 MQ + CDC Binlog 汇入同步服务并经聚合转换层落 ES，以及消费失败转入独立重试队列和履约 4.1~4.8 回调闭环均源自真实跨境商家架构图；原图未显式标出的**多源更新单调版本防乱序控制、重试次数上限与死信转移、外部回调幂等键**，已在下文补齐为工业级落地方案。

```text
【Query Side 读平面】
  控制台 BFF ──▶ 查询服务 ──▶ 检索代理服务 (ES Proxy) ──▶ ES 宽表检索库 (毫秒级多维过滤)

【Command Side 写平面】
  控制台 BFF ──▶ 修改服务 ──┐
  上游领域事件 (5路 MQ) ────┼─▶ 核心写服务 (基础服务) ──▶ OLTP 事务主库
  外部履约回调 (4.1~4.8) ───┘          │ (事务成功后发 Binlog / 领域 MQ)
                                       ▼
【Async Projection & Retry 异步投影与重试平面】
  (多路领域 MQ + DB Binlog) ──▶ 异步数据同步服务 ──▶ [工程补强: 版本号/状态秩防乱序校验]
                                       │
                                  (调聚合转换服务补全关联数据)
                                       ▼
                                  写入 ES 宽表索引
  消费失败单据 ──▶ 独立延迟重试队列 (指数退避) ──▶ 回流 MQ 消费 / 达上限进死信队列 (DLQ)
```

---

## 三、设计原则

1. **读写物理模型彻底隔离原则 (Strict Read/Write Segregation)**：
   - 所有面向 B 端/运营端的多维分页列表、导出及全文检索请求，**必须路由至专用只读检索引擎（如 Elasticsearch）**，并经由独立的“检索代理服务”访问；严禁在业务列表接口中直连 OLTP 事务库执行跨表 JOIN 或全模糊查询。
2. **主库单一访问层与转换服务解耦原则 (Single Write Gateway & Projection Assembler)**：
   - 底层 OLTP 主库应由单一的“基础服务”封装 CRUD 读写，避免多个上游服务直连同一批表造成 Schema 演进死锁。
   - 异步投影构造宽表时，若单条 MQ 消息载荷缺少完整关联字段，应通过专用的**“数据转换聚合服务”**批量回查基础服务拼装完整文档后再写入 ES，保持上游 MQ 载荷轻量化。
3. **双轨驱动（领域 MQ + CDC Binlog）优势互补原则 (Domain MQ + CDC Dual-Track Sync)**：
   - 领域 MQ 负责高时效状态事件（下单、对账、锁单、取消）与履约推进；DB CDC Binlog（如 Canal/Debezium）作为底盘数据变更的最后一道保险网，确保任何绕过 MQ 的后台修数或直接 DB 更新最终仍能自动刷新到检索宽表。
4. **多源并发更新单调版本防乱序原则 (Monotonic Version / Status Rank Guard)**：
   - **【关键工程补强】** 当多路 MQ 与 Binlog 异步写同一张 ES 文档时，**绝不可无条件全量覆盖（Upsert）**。
   - 写入 ES 必须携带来源于 OLTP 主库的单调递增 **`version`（或 `update_time` + 状态机单向流转秩）**，利用 ES 的 `version_type=external` 或乐观锁脚本拒绝一切版本号低于当前索引值的陈旧消息。
5. **独立重试队列与毒丸封顶隔离原则 (Isolated Retry Queue & DLQ Cap)**：
   - 消费业务消息（如自动接单、写基础库）遭遇下游瞬态故障时，**禁止在主消费线程内循环阻塞重试**。必须立即确认当前主通道位点，将失败消息投入独立的**延迟重试队列**（支持指数退避如 5s / 30s / 2m / 10m），达到最大重试上限（如 5 次）后自动转入 **死信队列（DLQ）** 并触发人工告警，确保主消费通道永远畅通。
6. **外部履约回调全链路幂等与状态联动原则 (Idempotent Fulfillment Callback)**：
   - 外部仓储/物流回调出库发货接口时，必须以`履约单号 + 回调动作类型`做幂等防护，并严格划分四类下游动作边界：**① 保存出库明细至主库 ➔ ② 驱动交易中间件推进主状态 ➔ ③ 同步物流轨迹至订单中台 SDK ➔ ④ 广播出库/发货领域事件**，各动作失败独立可补偿。
7. **宽表数据漂移定期对账兜底原则 (Periodic Drift Reconciliation)**：
   - 异步投影系统在极端网络分区下仍存在极小概率的漏同步风险，必须配套 T+1 或近实时滑动窗口（如过去 15 分钟更新单据）的 DB vs ES 差异巡检脚本自动修复漂移。
8. **ES + 向量库双写并行投影与孤儿清理原则 (Hybrid Index Sync & Orphan Cleanup)**：
   - 对于 AI 检索混合底座（倒排 ES + 向量库如 Milvus），应在同一分页内使用**独立固定线程池**并行写入双索引，并在单次同步会话内对共享实体的 Embedding 文本做全局去重缓存，避免重复调用向量化模型；
   - 对于**万级以下小规模全量集合**，可在全量翻页完成后对比源端主键全集与 ES 全量主键，批量清除两侧孤儿文档（大规模数据仍须走增量 tombstones / CDC 删除事件）。
9. **MQ 消费精准确认与敏感载荷脱敏原则 (`ACK_BUSINESS_SKIP` vs `NACK`)**：
   - 消费端必须严格区分“参数非法 / 目标记录已不存在”（`basicAck` 安全跳过并标记 `ACK_BUSINESS_SKIP`，避免无效重试阻塞）与“状态异常 / 依赖超时”（`basicNack(requeue=false)` 进入重试队列或 DLQ）；消费日志仅打印 `deliveryTag / recordId / outcome / elapsedMs` 等元数据，禁止打印完整消息正文。

---

## 四、推荐实现方式

### 1. 多源异步投影与失败重试流转图

```mermaid
flowchart TD
    classDef mq fill:#fce4ec,stroke:#c2185b,stroke-width:2px;
    classDef srv fill:#fff8e1,stroke:#f57f17,stroke-width:2px;
    classDef db fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
    classDef guard fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;

    MQ1(("领域 MQ: 下单/对账/锁单/取消")):::mq --> SYNC["异步数据同步服务"]:::srv
    MQ2(("CDC Binlog 消息")):::mq --> SYNC

    SYNC --> CHECK_VER{"1. 校验事件完整性<br/>需要回查聚合完整字段？"}:::guard
    CHECK_VER -- "是" --> ASSEMBLE["调数据转换聚合服务反查最新 DB 行记录"]:::srv
    ASSEMBLE --> VER_EXTRACT["2. 提取主库单调 version & statusRank"]:::guard
    CHECK_VER -- "否" --> VER_EXTRACT

    VER_EXTRACT --> ES_WRITE["3. ES 代理写入<br/>(version_type=external 乐观并发控制)"]:::srv
    ES_WRITE -->|"版本号落后 (409 Conflict)"| DROP(["安全忽略陈旧乱序消息"])
    ES_WRITE -->|"写入成功"| ES[("ES 宽表检索库")]:::db
    ES_WRITE -->|"ES 网络抖动/超时"| RETRY_Q(("独立延迟重试队列")):::mq

    RETRY_Q -->|"退避延迟后重投"| SYNC
    RETRY_Q -->|"超出最大重试次数"| DLQ(("死信队列 DLQ + 监控告警")):::mq
```

### 2. 防乱序 ES 投影写入与独立重试队列骨架 (Java 17 / Spring Boot)

```java
package com.commerce.cqrs.sync;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import java.util.Optional;

/**
 * 带单调版本防乱序与聚合回查的 ES 异步投影同步器
 */
@Slf4j
@Service
public class VersionedProjectionSyncService {

    private final BaseOrderReadClient baseOrderClient;
    private final EsSearchProxyClient esProxyClient;
    private final RetryQueueProducer retryProducer;

    public VersionedProjectionSyncService(
            BaseOrderReadClient baseOrderClient,
            EsSearchProxyClient esProxyClient,
            RetryQueueProducer retryProducer) {
        this.baseOrderClient = baseOrderClient;
        this.esProxyClient = esProxyClient;
        this.retryProducer = retryProducer;
    }

    /**
     * 消费多路 MQ 或 Binlog 事件同步 ES 宽表
     */
    public void onOrderEvent(OrderSyncEvent event) {
        try {
            // 1. 关键防乱序策略：若事件只含局部字段或可能乱序，回查基础主库获取最新权威快照与单调版本号
            Optional<OrderAggregateDoc> latestDocOpt = baseOrderClient.assembleLatestAggregate(event.getOrderId());
            if (latestDocOpt.isEmpty()) {
                log.warn("Order not found in base DB, skip projection: {}", event.getOrderId());
                return;
            }
            OrderAggregateDoc latestDoc = latestDocOpt.get();

            // 2. 利用 ES external_version (version_type = external) 阻断陈旧消息覆盖新文档
            //    只有 latestDoc.getVersion() > ES当前docVersion 时才允许写入成功
            EsWriteResult writeResult = esProxyClient.upsertWithExternalVersion(
                    latestDoc.getOrderId(),
                    latestDoc.getVersion(),
                    latestDoc
            );

            if (writeResult.isVersionConflict()) {
                // 409 版本冲突说明 ES 中已有更新版本，直接丢弃旧事件，保证最终状态单调收敛
                log.info("Stale event ignored safely. orderId={}, attemptedVersion={}",
                        latestDoc.getOrderId(), latestDoc.getVersion());
            }
        } catch (TransientEsException ex) {
            // 3. 瞬态网络/ES抖动：不阻塞主消费线程，转入带指数退避的独立重试队列
            retryProducer.sendToDelayRetry(event, event.getRetryCount() + 1);
        }
    }
}
```

### 3. 消费者独立重试与死信上限守卫 (Retry & DLQ Cap)

```java
package com.commerce.cqrs.consumer;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

/**
 * 商家接单 / 下游处理消费者：失败剥离主队列，带重试封顶转 DLQ
 */
@Slf4j
@Component
public class RetryableOrderConsumer {

    private static final int MAX_RETRY_ATTEMPTS = 5;
    private final OrderAcceptBusinessService businessService;
    private final RetryQueueProducer retryQueueProducer;
    private final DeadLetterAlertService dlqAlertService;

    public RetryableOrderConsumer(
            OrderAcceptBusinessService businessService,
            RetryQueueProducer retryQueueProducer,
            DeadLetterAlertService dlqAlertService) {
        this.businessService = businessService;
        this.retryQueueProducer = retryQueueProducer;
        this.dlqAlertService = dlqAlertService;
    }

    public void consume(OrderMessage msg) {
        try {
            // 下游处理必须基于 msg.getOrderId() + msg.getEventType() 幂等
            businessService.processIdempotently(msg);
        } catch (NonRetryableBizException bizEx) {
            // 参数错误等不可重试异常：直接送入死信队列，避免无意义重试
            dlqAlertService.sendToDlqAndAlert(msg, "NON_RETRYABLE_BIZ_ERR", bizEx);
        } catch (Exception transientEx) {
            int nextAttempt = msg.getRetryCount() + 1;
            if (nextAttempt <= MAX_RETRY_ATTEMPTS) {
                long delaySeconds = (long) Math.pow(2, nextAttempt) * 5L; // 指数退避：10s, 20s, 40s, 80s, 160s
                retryQueueProducer.scheduleRetry(msg.withRetryCount(nextAttempt), delaySeconds);
            } else {
                // 达到上限转 DLQ + 运维告警，防止无限死循环阻塞
                dlqAlertService.sendToDlqAndAlert(msg, "MAX_RETRY_EXCEEDED", transientEx);
            }
        }
    }
}
```

---

## 五、常见反模式

- **反模式 A：B 端后台分页列表直接对 OLTP 交易主库执行多条件动态 SQL**
  - *后果*：商家高频检索买家姓名、物流单号模糊匹配、跨三个月导出账单，直接产生大量全表扫描与临时表磁盘排序，引发核心交易下单 DB CPU 飙红不可用。
- **反模式 B：业务写接口同步执行 `db.save() + es.index()` 双写，无异步同步与补偿**
  - *后果*：ES 偶发刷新超时或主分片切换导致主业务写报错回滚，或者 DB 成功而 ES 失败产生永久性数据缺失（用户下单成功但后台查不到单）。
- **反模式 C：消费多路 MQ 同步 ES 时“收到谁就按当前字段直接覆盖（Upsert）”，不做版本号或状态校验**
  - *后果*：在网络乱序或失败重试场景下，1 分钟前的“待付款”重试消息晚于最新的“已取消”消息到达并直接覆盖 ES 文档，造成已取消订单重新出现在“待发货”列表，引发商家错发货物资损。
- **反模式 D：MQ 消费失败后直接抛异常触发 Broker 原地死循环无限重试，或无限吞异常静默丢弃**
  - *后果*：原地无限重试会使单条坏消息（Poison Pill）卡死整个分区队列，导致全盘所有正常订单延迟积压；直接吞掉异常则导致商家漏接单引发客诉赔偿。

---

## 六、Coding Agent 执行指导

当用户需要设计“运营/商家后台列表查询”、“多系统数据聚合同步到 ES”、“复杂事件消费容错”或“仓储履约出库回调”时，遵循以下规范：

### 1. 架构选型前排查 (Pre-check)
- [ ] 查询接口是否存在 3 个以上可选筛选维度、模糊检索或跨实体表聚合导出？若是，立即启用 CQRS 模式，隔离只读检索模型与 OLTP 写模型。
- [ ] 写模型是否存在超过 1 个上游来源更新同一张宽表文档？若是，强制设计单调版本号（`version`）防乱序校验。

### 2. 代码实现硬性约束
- [ ] **禁止同步双写**：业务写服务只负责提交 OLTP 主库（配合 Outbox/MQ 或 CDC Binlog）；写入 Elasticsearch 必须异步化执行。
- [ ] **禁止无版本无条件覆盖 ES**：每次同步 ES 文档必须提取主库权威版本号并使用 `external` 版本控制；遇到 `409 Conflict` 必须识别为安全陈旧冲突并吞掉告警（记 `INFO` 日志），不得重试。
- [ ] **强制重试封顶与分级队列**：异步消费者必须配置独立延迟重试队列、明确的最大重试次数（如 `<= 5` 次）以及超限自动投递 DLQ + 监控告警。
- [ ] **出库/外部回调幂等隔离**：外部物理回调进入后先查后写必须具备唯一业务幂等键；更新主库状态、驱动交易中间件、更新中台物流与广播 MQ 需有清晰的失败补偿边界。

### 3. 何时向用户确认 (Clarification Triggers)
- [ ] “读库（ES）与主库（DB）之间的同步延迟容忍度是多少（秒级近实时 vs 分钟级）？在刚提交修改后的极短窗口内（Read-Your-Writes），详情页是否需要强制穿透走 DB 主库？”
- [ ] “对于超过最大重试次数进入死信队列（DLQ）的订单消息，业务上需要提供后台一键重放界面，还是直接触发运维钉钉/飞书告警？”

---

## 七、验证清单 (Verification Checklist)

Coding Agent 交付实现前必须完成以下测试断言：

- [ ] **多路 MQ 乱序最终一致性测试**：先向同步服务投递高版本事件（`version=5`，状态“已取消”），随后再投递延迟到达的低版本事件（`version=2`，状态“待发货”），断言 ES 返回 `409` 拒绝旧事件，最终检索文档仍保持“已取消”且版本号为 `5`。
- [ ] **ES 抖动隔离与重试补偿测试**：模拟 Elasticsearch 写入接口连续超时 2 次后第 3 次恢复，断言核心业务 DB 写入响应时间零波动，失败同步事件进入延迟重试队列并在第 3 次成功补齐 ES 文档。
- [ ] **毒丸消息上限熔断测试**：构造一条必抛业务异常或依赖持续不可用的消息，断言消费者按预设次数重试后自动将该消息迁入 DLQ 并触发告警，后续正常订单消息处理延迟不受阻塞。
- [ ] **B 端复杂检索隔离测试**：对查询接口发起多字段组合与模糊分页查询，断言全部查询请求命中 ES 代理服务，OLTP 主库无对应慢查询 SQL 产生。
- [ ] **外部回调幂等与多下游联动测试**：使用相同的外部出库回调报文连续调用 3 次，断言主库仅写入 1 条出库记录，MQ 下游广播不产生重复业务副作用（或下游消费可幂等吞并）。
- [ ] **数据漂移兜底巡检测试**：人为破坏 ES 某条测试文档后运行定时巡检对齐任务，断言系统能自动侦测 DB 与 ES 版本差并修复一致。
- [ ] **混合索引双写与孤儿清理测试**：模拟源端删除某记录后执行小规模全量对齐，断言 ES 与向量库两侧孤儿文档均被批量清除，且同一批次内共享实体的 Embedding 仅计算一次。
- [ ] **MQ 精准确认边界测试**：投递缺少 ID 或指向不存在记录的消息断言返回 `ACK_BUSINESS_SKIP` 不进死循环重试，且日志不含敏感消息体内容；模拟下游异常断言走 `NACK` / 重试队列。

---

## 八、来源与依据

- **来源资产**：[Cross-Border-Order-Architecture/02-B端商家订单CQRS与履约出库架构.md](../../projectKnowledge/Cross-Border-Order-Architecture/02-B端商家订单CQRS与履约出库架构.md) 与 [04-核心架构模式与工程权衡复盘.md](../../projectKnowledge/Cross-Border-Order-Architecture/04-核心架构模式与工程权衡复盘.md)；以及 `v1.1.0` 源码实证补充 [Agent-Production-Source-Study/21-外围支撑服务核心工程实践汇总.md](../../projectKnowledge/Agent-Production-Source-Study/21-外围支撑服务核心工程实践汇总.md)（ES+Milvus 双路并行同步与孤儿清理、MQ `ACK_BUSINESS_SKIP` vs `NACK` 确认边界）。
- **证据等级声明**：**架构范式实证 + 工业级防乱序/重试边界补强**。其中 B 端读写隔离架构、5 路 MQ + Binlog 双轨汇入、聚合转换服务补全宽表、独立重试队列回流及 4.1~4.8 履约出库闭环均直接证实自原跨境商家端架构图；ES `external_version` 防乱序写覆盖、指数退避重试次数上限与 DLQ 死信转移、以及外部回调幂等键均为针对原图缺失边界（见[附录 01](../../projectKnowledge/Cross-Border-Order-Architecture/appendices/01-fact-boundaries-and-gaps.md)）所作的工业级工程补全。
