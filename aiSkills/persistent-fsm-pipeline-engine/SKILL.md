---
name: persistent-fsm-pipeline-engine
domain: distributed-backend
source_type: architecture-pattern
description: "分布式后端持久化状态机与管道编排引擎规范。用于订单交易、支付清算、审批流、履约调度等后台长事务的多步骤编排、断点可恢复、分布式防重入与无状态 Handler 解耦；不适用于多轮对话意图识别与填槽管理，后者请加载 conversation-state-guard。"
version: 1.0.0
tags:
  - distributed-backend
  - state-machine
  - pipeline-pattern
  - outbox-pattern
  - idempotency
  - snapshot-checkpoint
  - dag-orchestration
target_stack:
  - Java 17+ / Spring Boot 3
  - Go
  - Python (FastAPI / Celery / Temporal-style)
---

# Skill: persistent-fsm-pipeline-engine (持久化状态机与管道编排引擎)

## 一、Skill 基本信息

- **适用场景**：核心交易下单、多阶段支付/清算、跨境履约拆单、复杂多步骤审批、自动化长周期任务编排等需要**高并发接入、强确定性步进、失败可断点续传、支持阶段性降级**的分布式后端系统。
- **不适用场景（互斥边界）**：若需构建面向用户的多轮对话记忆、意图识别路由、槽位填充与转人工熔断，请勿加载本 Skill，应使用 [conversation-state-guard](../conversation-state-guard/SKILL.md)。
- **解决的问题**：
  1. **同步大事务雪崩**：将“入参校验、库存锁定、账务初始化、履约推单、消息广播”全部塞进单个 `@Transactional` 方法中，导致数据库连接池长期被外部 RPC 占满，局部超时引起全链路回滚失败。
  2. **内存编排丢失与无法续传**：仅依赖内存线程或普通 MQ 串行调用多步骤，一旦容器重启或某个下游临时抖动，中间状态全丢且无法定位卡在哪个阶段。
  3. **并发重入引发脏写**：实时异步通知与兜底定时任务同时扫描并执行同一单据的同一步骤，造成库存重复扣减或账务双写。
  4. **流程硬编码难以扩展**：各业务线或国家站点的前置校验、打标、拆单规则耦合在巨型 `if-else` 服务中，增删流程步骤牵一发动全身。
- **关键词**：`Outbox Task Table`, `Step State Machine`, `Pipeline Dispatcher`, `DAG WorkStep`, `Distributed Lock + Fencing`, `Snapshot Checkpoint`, `Idempotency`

---

## 二、核心工程知识

### 1. 为什么“单体大事务同步调用”无法支撑高并发核心链路？

| 架构形态 | 并发接入延迟 | 下游 RPC 抖动影响 | 局部失败恢复能力 | 业务扩展性 |
| :--- | :--- | :--- | :--- | :--- |
| **单体同步大事务** | 高（全路径最长耗时的总和，常达秒级） | **连接池耗尽**（DB 事务持锁等待外部网络 IO） | **极差**（只能全量报错，已成功的外部 RPC 难以自动补偿） | 差（硬编码串行耦合） |
| **持久化状态机 + 管道编排** | **极低（仅单库落盘 + 异步唤醒，< 30ms）** | **局部隔离**（单步超时解锁等待兜底重试，不影响入口接单） | **极强**（精确记录当前 `WorkStep`，失败可断点重捞继续） | **极高**（配置化 DAG + 无状态 Handler） |

### 2. 三层解耦架构模型：接单 Outbox ➔ 状态机步进 ➔ 管道分发

> **事实边界声明**：三层核心骨架（入口与任务同库、状态机加锁步进主循环、Pipeline 处理器链与变更快照）提炼自真实大型交易系统架构图；图中未体现的**本地事务合并边界、分布式锁续期与 Fencing Token、步骤级幂等键**等生产细节，已在下文按工业级高可用标准予以工程补强。

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. 接单接入层 (Intake Layer)                                             │
│    • 入口携带【预分配唯一业务号】实现前置防重                             │
│    • 单库本地事务原子落盘：【业务主数据】 + 【Outbox 初始状态机任务】       │
│    • 异步预热热点分布式缓存 (如设置业务生命周期匹配的长 TTL)                │
├─────────────────────────────────────────────────────────────────────────┤
│ 2. 状态机编排层 (FSM Engine Layer)                                       │
│    • 双驱动触发：异步 notify() 实时推动 + 定时巡检任务兜底重捞             │
│    • 步进主循环：分布式加锁 ➔ 读取步骤配置 ➔ 调管道执行 ➔ 检查快照变更    │
│      ➔ 原子提交【完成当前步 + 写入 nextStep + 保存快照】 ➔ 迭代推进        │
├─────────────────────────────────────────────────────────────────────────┤
│ 3. 管道执行层 (Pipeline & Handler Layer)                                 │
│    • 统一 Dispatcher 执行前置身份校验与上下文(Context)构建                 │
│    • 面向不同业务动作拆分为正交的子流程 (Process) 与原子处理器 (Handler)    │
│    • 关键外部非核心依赖支持配置化开关降级 (跳过非关键调用并打降级标记)       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 三、设计原则

1. **前置预发号天然幂等原则 (Pre-allocated Business ID)**：
   - 严禁依赖接单落库时才由自增主键生成业务单号。应在结算/确认页前置由发号器预分配全局唯一 `bizId`，请求携带该 `bizId` 提单，通过数据库唯一索引彻底防堵前端连点与弱网重传。
2. **业务数据与初始任务同库原子落盘原则 (Transactional Outbox Task)**：
   - 接入层必须在**同一个本地数据库事务**内同时写入“业务初始数据”与“状态机待执行首条任务（Step 1）”；随后再发送异步通知唤醒状态机，并辅以定时任务扫描滞留待执行任务做绝对兜底（即使异步 RPC/MQ 丢失也不丢单）。
3. **分布式双锁与异常安全解锁原则 (Guarded Lock & Safe Release)**：
   - 状态机推进单据前必须施加分布式互斥锁（粒度为 `bizId:stepCode`）+ 数据库乐观锁状态校验（`WHERE id=? AND status='PENDING'`）。
   - **【工程补强】** 必须为分布式锁设置合理 TTL、异步看门狗续期（或足够裕量）以及 **Owner Token 防误删校验**（仅释放自己持有的锁，严禁无条件 `DEL` 导致释放了其他线程的新锁）。
4. **状态机单步原子推进原则 (Atomic Step Transition)**：
   - 当某一步骤执行成功并准备步进至下一步时，**“更新当前任务状态为完成”**、**“将配置的 `nextStep` 列表插入任务表”**与**“持久化变更快照”**，**必须包裹在同一个本地数据库事务中原子提交**。严禁拆成多个事务导致“任务已完结但下一步未生成”的流程悬空。
5. **变更触发式版本快照原则 (Diff-Driven Snapshot Checkpoint)**：
   - 步骤逻辑允许对共享业务上下文做增强修改（如拆单写入子节点、重算优惠后金额）。状态机在提交步进前检查“数据是否被修改”，仅当发生变更时才生成新版本快照落盘，兼顾完整可追溯性与存储开销控制。
6. **DAG 编排与无状态 Handler 责任链原则 (Stateless Pipeline Handlers)**：
   - 管道内的 `Process` 与 `Handler` 只关注上下文转换与下游领域动作（拆单、预占库存、建账、同步），自身无状态；所有下游强写型子流程必须携带 `bizId + stepCode` 幂等键，保证在锁超时重捞时具备可重入安全性。
7. **非核心步骤降级开关原则 (Degradable Pipeline Bypass)**：
   - 对于非资金/非履约阻塞型计算（如自动删单时间计算、辅助标签计算），必须在 Handler 入口设计配置化降级开关，触发降级时跳过外部 RPC 调用并显式打标，确保大促峰值期主链路不被边缘依赖拖垮。
8. **结构化特性标记替代固定位下标原则 (Structured Feature Flags)**：
   - 坚决摒弃传统用固定数组或字符串位下标（如 `flagMap[38] == 1`）存储数十种业务特性的历史做法；新设计必须采用**强类型布尔属性 / 语义化枚举集合 / 规范 JSON 扩展字段**，消除魔数冲突与不可检索隐患。

---

## 四、推荐实现方式

### 1. 状态机步进主循环与管道协同图

```mermaid
flowchart TD
    START(["入口接单: 同库事务写业务表 + 初始Task"]) --> NOTIFY["异步 notify() 实时唤醒"]
    SCAN(["定时任务: 定期扫描滞留 PENDING Task"]) --> LOCK

    NOTIFY --> LOCK["1. 获取分布式锁 (带 Owner Token) + DB 乐观状态抢占"]
    LOCK -->|抢锁失败| SKIP(["直接退出，防止并发重入"])
    LOCK -->|抢锁成功| EXEC["2. 按配置调度 PipelineDispatcher 执行当前 Step"]

    EXEC --> CHECK{"3. 步骤是否执行成功？"}
    CHECK -- "否" --> UNLOCK["4a. 校验 Owner Token 后释放缓存锁 + 重置 DB 执行锁/退避时间"]
    UNLOCK --> EXIT_FAIL(["退出等待兜底重试"])

    CHECK -- "是" --> TX_START["4b. 开启本地 DB 事务"]
    TX_START --> MOD{"上下文数据是否被修改？"}
    MOD -- "是" --> SNAP["生成版本快照记录"]
    MOD -- "否" --> NEXT
    SNAP --> NEXT["更新当前 Task=DONE + 插入配置化的 nextStep 列表 + 保存快照"]
    NEXT --> TX_COMMIT["提交本地事务 & 释放分布式锁"]
    TX_COMMIT --> HAS_NEXT{"是否存在后续 nextStep？"}
    HAS_NEXT -- "是" --> LOCK
    HAS_NEXT -- "否" --> DONE(["全流程完结"])
```

### 2. 状态机与管道工业级骨架 (Java 17 / Spring Boot)

```java
package com.commerce.workflow.engine;

import lombok.Data;
import org.springframework.stereotype.Service;
import org.springframework.transaction.support.TransactionTemplate;
import java.time.Duration;
import java.util.List;
import java.util.UUID;

/**
 * 持久化状态机步进引擎骨架（包含分布式锁 Token 防护与本地事务原子步进）
 */
@Service
public class PersistentStepStateMachine {

    private final StepTaskRepository taskRepo;
    private final StepDagConfigRegistry dagRegistry;
    private final PipelineDispatcher pipelineDispatcher;
    private final DistributedLockClient lockClient;
    private final TransactionTemplate txTemplate;

    public PersistentStepStateMachine(
            StepTaskRepository taskRepo,
            StepDagConfigRegistry dagRegistry,
            PipelineDispatcher pipelineDispatcher,
            DistributedLockClient lockClient,
            TransactionTemplate txTemplate) {
        this.taskRepo = taskRepo;
        this.dagRegistry = dagRegistry;
        this.pipelineDispatcher = pipelineDispatcher;
        this.lockClient = lockClient;
        this.txTemplate = txTemplate;
    }

    /**
     * 驱动指定单据步进执行（可由异步 notify 或定时扫描任务同时安全触发）
     */
    public void advance(String bizId, String stepCode) {
        String lockKey = "fsm:lock:" + bizId + ":" + stepCode;
        String lockToken = UUID.randomUUID().toString(); // 关键：Owner Token 防止锁过期后误删他人锁

        if (!lockClient.tryLock(lockKey, lockToken, Duration.ofSeconds(30))) {
            return; // 已有其他实例正在推进该步骤，安全退出
        }

        List<String> nextStepsToRun = List.of();
        try {
            StepTask task = taskRepo.findPendingTask(bizId, stepCode);
            if (task == null) {
                return; // 已被处理或不存在，幂等返回
            }

            // 1. 构建当前步骤上下文，并委派无状态管道执行业务逻辑（含幂等键）
            StepContext ctx = StepContext.fromTask(task);
            PipelineResult result = pipelineDispatcher.execute(stepCode, ctx);

            if (!result.isSuccess()) {
                // 失败路径：记录重试退避时间与错误原因，等待定时兜底重试
                taskRepo.markRetryPending(task.getId(), result.getErrorMsg());
                return;
            }

            // 2. 成功路径：必须在同一个本地 DB 事务中完成“完结当前步 + 生成快照 + 插入下一步”
            List<String> configuredNextSteps = dagRegistry.getNextSteps(task.getFlowType(), stepCode);
            nextStepsToRun = txTemplate.execute(status -> {
                int updated = taskRepo.compareAndMarkDone(task.getId(), task.getVersion());
                if (updated == 0) {
                    throw new ConcurrentStepStateException("Task state modified concurrently: " + task.getId());
                }
                if (result.isContextModified()) {
                    taskRepo.saveSnapshot(bizId, stepCode, result.getNextSnapshotVersion(), result.getUpdatedPayload());
                }
                if (!configuredNextSteps.isEmpty()) {
                    taskRepo.batchInsertPendingTasks(bizId, task.getFlowType(), configuredNextSteps, result.getUpdatedPayload());
                }
                return configuredNextSteps;
            });
        } finally {
            // 安全释放：校验 lockToken 一致后才解锁（如 Redis Lua compare-and-del）
            lockClient.unlockSafely(lockKey, lockToken);
        }

        // 3. 锁已安全释放且事务已提交后，继续就地推进 nextStep（支持平行分支异步派发）
        for (String nextStep : nextStepsToRun) {
            advance(bizId, nextStep);
        }
    }
}
```

### 3. 无状态管道分发与结构化特性标记 (Pipeline & Feature Flags)

```java
package com.commerce.workflow.pipeline;

import lombok.Data;
import java.util.List;
import java.util.Map;

/**
 * 管道统一分发入口：负责身份校验、上下文转换与 Handler 链调度
 */
public interface PipelineHandler {
    String getHandlerName();
    void handle(PipelineContext ctx);
}

/**
 * 现代替代方案：用强类型结构化特性模型取代魔法数组下标 (如 flagMap[38])
 */
@Data
public class OrderFeatureFlags {
    private boolean paymentDecoupled;       // 替代魔数下标 [38]：支付解耦开关
    private boolean afterSaleOrder;         // 替代魔数下标 [17]：售后标记
    private boolean luxuryClearance;        // 替代魔数下标 [19]：高价值清关
    private boolean bulkyLogistics;         // 替代魔数下标 [23]：大件物流
    private boolean preStockAllowModify;    // 替代魔数下标 [27]：先货允许改单
    private boolean skipCancelTimeCalc;     // 降级标记：跳过自动删单时间计算
}

/**
 * 可降级 Handler 范式：外围依赖故障时降级打标，保护核心提单主路径
 */
public class CancelTimeCalculationHandler implements PipelineHandler {
    private final FeatureToggleService toggleService;
    private final CancelTimeRpcClient cancelTimeClient;

    public CancelTimeCalculationHandler(FeatureToggleService toggleService, CancelTimeRpcClient cancelTimeClient) {
        this.toggleService = toggleService;
        this.cancelTimeClient = cancelTimeClient;
    }

    @Override
    public String getHandlerName() { return "cancelTimeHandler"; }

    @Override
    public void handle(PipelineContext ctx) {
        if (!ctx.needAutoCancel() || toggleService.isDegraded("cancel_time_calc")) {
            ctx.getFlags().setSkipCancelTimeCalc(true); // 显式降级打标，不阻塞主流程
            return;
        }
        try {
            ctx.setCancelDeadline(cancelTimeClient.calculateDeadline(ctx.getBizId()));
        } catch (Exception ex) {
            // 超时/异常按预设降级策略打标兜底，避免雪崩
            ctx.getFlags().setSkipCancelTimeCalc(true);
        }
    }
}
```

---

## 五、常见反模式

- **反模式 A：单一大事务串联多个外部系统 RPC**
  - *后果*：在 `@Transactional` 中直接调拆单、锁库存、建账、推履约。一个外部服务 RT 飙升至 2 秒即可打满全部数据库连接池，触发全平台雪崩，且部分外部调用成功后主事务回滚造成严重数据不一致。
- **反模式 B：仅靠内存线程池或单一 MQ 推进多步骤，无 DB Outbox 任务表兜底**
  - *后果*：一旦节点 OOM 重启、MQ 抖动丢失消息或线程被杀死，处于半途状态的单据永久停滞，线上排查必须人工捞数重跑。
- **反模式 C：将“完成当前步骤”与“插入 `nextStep`”拆分在两个事务中提交**
  - *后果*：若第一步提交完成、第二步插入前进程崩溃，当前步已是 `DONE`，后续步尚未生成，定时任务再也扫描不到该单据（静默丢单）。
- **反模式 D：使用固定下标数组/字符串掩码（如 `flagMap[38] == 1`）硬编码业务特性**
  - *后果*：魔数含义严重脱离代码上下文，极易出现多人并行开发撞下标覆盖的灾难性 Bug，且完全丧失数据库索引与静态类型检查能力。
- **反模式 E：只加分布式锁不做 DB 状态版本校验，或下游不带幂等键**
  - *后果*：遇到 GC Stop-The-World 导致锁过期、定时扫描捞起同一任务并发执行时，锁失效后的第二个线程会重复调用外部扣库存/记账接口，造成资损。

---

## 六、Coding Agent 执行指导

当用户需要设计或开发“高并发订单提单”、“支付清结算”、“多阶段审批/履约”或“分布式任务流引擎”时，严格遵循以下指导：

### 1. 开发前必查 (Pre-check)
- [ ] 识别接口耗时：是否存在超过 2 个外部 RPC 调用、或需要跨系统最终一致性的流程？若是，禁止单体同步事务，必须引入状态机任务表 + 管道编排。
- [ ] 核查防重边界：业务主键 `bizId` 是否支持前置预发号或在接入层即建立唯一防重键？

### 2. 代码实现硬性约束
- [ ] 接入层必须使用**本地单事务**完成「业务主数据落库 + 初始待执行任务落库」；严禁先写主数据再靠无事务保障的内存异步发任务。
- [ ] 分布式锁必须携带唯一 **Owner Token** 并在 `finally` 中原子对比释放；DB 更新必须附带乐观锁版本号（`version`）或严格前驱状态条件。
- [ ] 状态机单步推进时，“完结当前任务 + 插入 `nextStep` 任务 + 写快照”必须在同一个本地事务内完成。
- [ ] 所有外部写操作（扣库存、入账、发核心事件）传递给下游时必须显式组装并传递确定性幂等键（`bizId:stepCode`）。
- [ ] 严禁在新代码中引入数字下标数组（如 `extMap[23]`）表征业务属性，必须采用强类型语义字段或结构化枚举。

### 3. 何时向用户确认 (Clarification Triggers)
- [ ] “各管道子流程中的外部依赖（如库存预占、台账、自动删单计算）里，哪些属于强阻塞必须重试成功，哪些允许在大促期间配置开关降级跳过？”
- [ ] “步骤失败后的定时兜底重试，需要采用固定间隔重试，还是指数退避并在达到最大次数后转入人工告警/死信表？”

---

## 七、验证清单 (Verification Checklist)

Coding Agent 交付代码前必须验证以下测试场景：

- [ ] **接入层事务原子性测试**：模拟在写入业务主表与写入初始任务之间抛出数据库异常，断言两张表均回滚，无“有订单无任务”的孤儿数据。
- [ ] **并发重入与防重复扣减测试**：模拟异步 `notify()` 与定时扫描任务同时触发同一 `(bizId, stepCode)`，断言分布式锁 + DB 乐观锁拦截并发执行，下游管道只执行一次。
- [ ] **锁过期与下游幂等测试**：模拟步骤执行超过锁 TTL 导致第二个 Worker 介入，验证分布式锁释放时因 Owner Token 不匹配未误删他人锁，且下游借助 `bizId:stepCode` 幂等键未产生重复副作用。
- [ ] **步进原子性崩溃恢复测试**：模拟在事务提交前发生异常，验证当前任务仍保持 `PENDING` 且无重复 `nextStep`，重新触发后能正常从断点继续。
- [ ] **变更触发快照测试**：连续执行两个步骤，第 1 步未修改上下文、第 2 步修改金额后，断言快照表仅在第 2 步新增了版本号快照。
- [ ] **单节点降级测试**：开启非核心步骤的降级开关，断言外部 RPC 未被调用、降级标记被正确置位、主流程顺利流转至完结状态。
- [ ] **死循环与无限回调防护测试**：若存在下游逆向回调创建子单的链路，断言系统能区分“原始提单”与“下游拆分子单”，不会触发无限循环建单。

---

## 八、来源与依据

- **来源资产**：[Cross-Border-Order-Architecture/03-交易引擎底层-接单状态机与管道编排.md](../../projectKnowledge/Cross-Border-Order-Architecture/03-交易引擎底层-接单状态机与管道编排.md) 与 [04-核心架构模式与工程权衡复盘.md](../../projectKnowledge/Cross-Border-Order-Architecture/04-核心架构模式与工程权衡复盘.md)。
- **证据等级声明**：**架构范式实证 + 工业级事务/锁边界补强**。其中三层拆解、Outbox 任务共用库、定时扫描兜底、状态机步进主循环、变更快照触发、DAG `WorkStep` 树与可降级 Handler 骨架均直接证实自大型跨境电商核心交易架构图；分布式锁 Owner Token 防误删、本地单事务原子步进边界及下游幂等键约束为针对原图缺失边界（见[附录 01](../../projectKnowledge/Cross-Border-Order-Architecture/appendices/01-fact-boundaries-and-gaps.md)）所作的工业级工程补全。
