# 图表 03：交易引擎底层（接单 ➔ 状态机 ➔ 管道编排）全景拓扑图

> 本图表为全面脱敏泛化与笔误修正后的版本，对应「接单、状态机与管道服务」原始细节视图。
> 说明：已根据管道进程清单修正原图复制标题笔误，将第二组预处理与打标流程正名为 `orderCommonProcess`。

## Mermaid 全景架构图

```mermaid
flowchart TD
    classDef srv fill:#fff8e1,stroke:#f57f17,stroke-width:2px;
    classDef db fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
    classDef cache fill:#e0f2f1,stroke:#00897b,stroke-width:2px;
    classDef step fill:#ede7f6,stroke:#512da8,stroke-width:2px;
    classDef pipe fill:#fff3e0,stroke:#e65100,stroke-width:2px;

    %% ==========================================
    %% 1. 接单服务 (order.intake)
    %% ==========================================
    subgraph SrvIntake ["接单服务 (order.intake)"]
        direction TB
        RPC_SUBMIT["接单接口<br/>OrderIntakeService#submitOrder"]:::srv
        STEP_PERSIST["1.2 订单数据落库"]:::srv
        STEP_ASYNC["1.5 异步执行任务 (订单任务执行)"]:::srv
        STEP_CACHE["1.6 触发写缓存 (订单缓存)"]:::srv

        RPC_SUBMIT -->|"1.2 数据落库"| STEP_PERSIST
        STEP_PERSIST -->|"1.3 保存订单数据<br/>1.4 保存订单任务"| DB_INTAKE[("order_intake_db")]:::db
        STEP_PERSIST -->|"1.5 异步执行任务"| STEP_ASYNC
        STEP_ASYNC -.->|"1.5.1 查询订单任务"| DB_INTAKE
        STEP_PERSIST -->|"1.6 触发写缓存"| STEP_CACHE
        STEP_CACHE -->|"1.6.1 存储至分布式缓存 (TTL 30天)"| CACHE_DIST[("分布式缓存 (Redis)")]:::cache
    end

    %% ==========================================
    %% 2. 订单关系服务 (orderrelation)
    %% ==========================================
    subgraph SrvRelation ["订单关系服务 (orderrelation)"]
        direction TB
        RPC_REL["保存订单关系<br/>OrderRelationWriteService#saveOrderRelationCache"]:::srv
        REL_ACT["存储订单号父子关系"]:::srv
        RPC_REL --> REL_ACT --> CACHE_DIST
    end

    %% ==========================================
    %% 3. 状态机服务 (engine.order)
    %% ==========================================
    subgraph SrvEngine ["状态机服务 (engine.order)"]
        direction TB
        RPC_NOTIFY["执行任务入口<br/>OrderStateMachineService#notify"]:::srv
        SCAN_JOB["定时任务扫描待执行任务"]:::srv
        PARSE_TASK["解析任务信息"]:::srv
        EXEC_TASK["执行任务"]:::srv

        SCAN_JOB -.-> DB_INTAKE
        DB_INTAKE -.-> PARSE_TASK
        RPC_NOTIFY --> PARSE_TASK
        PARSE_TASK -->|"执行任务"| EXEC_TASK

        subgraph WorkStepTree ["提单执行步骤编排树 (WorkStep DAG)"]
            direction TB
            WS_1["1 OrderUnionPrepareWorkStep 16-1"]:::step
            WS_21["21 OrderCommonWorkStep"]:::step
            WS_22["22 NewOrderOtherProcessWorkStep"]:::step
            WS_23["23 NewOrderCenterStep"]:::step
            WS_24["24 NewOrderSnapshotStep"]:::step
            WS_25["25 NewOrderSynchronizationWorkStep"]:::step
            WS_26["26 NewOrderLedgerStep"]:::step
            WS_27["27 NewOrderFulfillmentStep"]:::step
            WS_28["28 NewMQWorkStep"]:::step

            WS_1 --> WS_21
            WS_21 --> WS_22
            WS_21 --> WS_23
            WS_21 --> WS_24
            WS_21 --> WS_25
            WS_21 --> WS_26
            WS_25 --> WS_27
            WS_25 --> WS_28
        end

        EXEC_TASK --> WorkStepTree
    end

    STEP_ASYNC -->|"1.5.2 调用状态机服务执行任务"| RPC_NOTIFY

    %% ==========================================
    %% 4. 管道服务 (pipe.order)
    %% ==========================================
    subgraph SrvPipe ["管道分发服务 (pipe.order)"]
        direction TB
        RPC_PIPE["管道调度入口<br/>OrderPipelineDispatcher#execute"]:::srv
        PIPE_AUTH["数据转换 + 身份校验"]:::srv
        PIPE_CTX["构建上下文，分发逻辑"]:::srv

        RPC_PIPE --> PIPE_AUTH --> PIPE_CTX

        subgraph PipelineRegistry ["9 大标准管道子流程"]
            direction TB
            P1["1. 拆分: orderUnionPrepareProcess"]:::pipe
            P2["2. 订单处理: orderCommonProcess"]:::pipe
            P3["3. 库存预占: stockOccupyProcess"]:::pipe
            P4["4. 写订单中心: writeOrderInfoProcess"]:::pipe
            P5["5. 写订单快照: insertOrderSnapshotProcess"]:::pipe
            P6["6. 写订单中间件: insertOrderMiddlewareProcess"]:::pipe
            P7["7. 同步台账应收: syncLedgerPayableProcess"]:::pipe
            P8["8. 同步履约暂存: syncFulfillmentHolderProcess"]:::pipe
            P9["9. 发送下单MQ: sendOrderSubmitMqProcess"]:::pipe
        end

        PIPE_CTX --> PipelineRegistry
    end

    WorkStepTree -.->|"驱动管道子流程"| RPC_PIPE
```
