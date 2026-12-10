# 图表 01：跨境电商订单全生命周期与核心交易中台拓扑图

> 本图表为全面脱敏泛化与拓扑纠偏后的版本，对应「订单服务全生命周期」原始架构视图。

## 视觉图例说明
- **蓝色/青色节点**：用户终端 / 外部入口
- **靛蓝节点**：BFF 聚合接入层
- **橙黄节点**：订单域内部核心微服务（原图黄色框）
- **灰蓝节点**：外部上下游系统（原图黑色框）
- **玫红圆角/圆圈节点**：异步消息队列 MQ Topic
- **紫色圆柱节点**：持久化数据库 / 分布式缓存

## Mermaid 全景架构图

```mermaid
flowchart TD
    %% 样式定义
    classDef client fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef bff fill:#e8eaf6,stroke:#3f51b5,stroke-width:2px;
    classDef internal fill:#fff8e1,stroke:#f57f17,stroke-width:2px;
    classDef external fill:#eceff1,stroke:#455a64,stroke-width:2px;
    classDef db fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;
    classDef mq fill:#fce4ec,stroke:#c2185b,stroke-width:2px;

    %% ==========================================
    %% 1. 顶部：订单中台 (Order Middle Platform)
    %% ==========================================
    EXT_ORDER_BFF["订单 BFF"]:::external
    EXT_LEDGER_UP["台账系统"]:::external
    EXT_OFC_UP["履约中心 (OFC)"]:::external
    EXT_PAY_UP["支付系统"]:::external

    subgraph OrderMiddlePlatform ["订单中台 (Order Middle Platform)"]
        direction TB
        OMP_SDK["订单 SDK"]:::internal
        OMP_REL["订单关系"]:::internal
        OMP_STATUS["订单状态"]:::internal
        OMP_DETAIL["订单详情"]:::internal
        OMP_WORKER["订单详情 Worker"]:::internal
        OMP_LIST["订单列表"]:::internal

        DB_REL[("order_relation_db<br/>订单关系库")]:::db
        DB_INFO[("order_info_db<br/>订单详情主库")]:::db
        DB_LIST[("order_list_db<br/>订单列表宽表库")]:::db

        OMP_SDK <--> OMP_REL
        OMP_SDK <--> OMP_STATUS
        OMP_SDK <--> OMP_DETAIL
        OMP_SDK <--> OMP_WORKER
        OMP_SDK <--> OMP_LIST

        OMP_REL -.-> DB_REL
        OMP_REL -.-> DB_INFO
        OMP_STATUS -.-> DB_INFO
        OMP_DETAIL -.-> DB_INFO
        OMP_LIST -.-> DB_LIST

        OMP_DETAIL --> OMP_WORKER --> OMP_LIST
    end

    EXT_ORDER_BFF --> OMP_SDK
    EXT_LEDGER_UP --> OMP_SDK
    EXT_OFC_UP --> OMP_SDK
    EXT_PAY_UP --> OMP_SDK

    %% ==========================================
    %% 2. 中部：核心提单链路与状态机管道
    %% ==========================================
    USER_ORDER(["用户下单"]):::client --> BFF_SETTLE["结算 BFF"]:::external
    BFF_SETTLE --> CENTER_SETTLE["结算中台"]:::external
    CENTER_SETTLE --> SRV_INTAKE["接单服务<br/>(Order Intake)"]:::internal

    SRV_ORDERNUM["订单号服务"]:::internal --> CENTER_SETTLE
    SRV_ORDERNUM -.-> DB_ORDERNUM[("order_number_db<br/>发号器库")]:::db

    SRV_INTAKE -.-> DB_INTAKE[("order_intake_db<br/>接单与任务库")]:::db
    SRV_ENGINE["状态机服务<br/>(State Machine)"]:::internal -.-> DB_INTAKE

    SRV_INTAKE --> SRV_ENGINE
    SRV_ENGINE --> SRV_PIPE["管道服务<br/>(Pipeline)"]:::internal

    %% 订单核心域向订单中台写入
    SRV_INTAKE --> OMP_REL
    SRV_PIPE --> OMP_DETAIL

    %% ==========================================
    %% 3. 右侧：管道扇出 5 路与履约二拆回流
    %% ==========================================
    SRV_PIPE --> SRV_SPLIT1["一拆服务<br/>(前置业务拆单)"]:::external --> EXT_OCS["订单管控系统 (OCS)"]:::external
    SRV_PIPE --> SRV_STOCK["库存预占"]:::external
    SRV_PIPE -->|"写应付"| EXT_LEDGER["台账系统"]:::external

    SRV_PIPE --> SRV_HOLDER["履约暂存路由服务<br/>(Fulfillment Holder)"]:::internal
    SRV_HOLDER -.-> DB_HOLDER[("fulfillment_holder_db<br/>履约暂存库")]:::db
    SRV_HOLDER --> EXT_OFC["履约中心 (OFC)"]:::external
    EXT_OFC --> SRV_SPLIT2["二拆服务<br/>(仓网物理拆单)"]:::external
    SRV_SPLIT2 --> EXT_OCS
    SRV_SPLIT2 --> SRV_INTAKE

    SRV_PIPE --> MQ_ORDER(("MQ: 下单消息")):::mq

    %% 自动刷单 / 自动拉完成集群
    subgraph AutoWorkerCluster ["自动刷单 / 自动拉完成处理集群"]
        direction TB
        AW_MQ["自动处理 MQ"]:::internal
        AW_RPC["自动处理 RPC"]:::internal
        DB_AW[("order_auto_worker_db<br/>自动任务库")]:::db
        AW_TASK["自动处理 TASK"]:::internal
        AW_WEB["自动处理 WEB"]:::internal

        AW_MQ -.-> DB_AW
        AW_RPC -.-> DB_AW
        AW_TASK -.-> DB_AW
        AW_WEB -.-> DB_AW
    end

    MQ_ORDER -->|"自动刷单 / 自动拉完成"| AutoWorkerCluster

    %% ==========================================
    %% 4. 中下部：订单快照、订单中间件与任务服务化
    %% ==========================================
    SRV_SNAPSHOT["订单快照"]:::internal
    SRV_MID["订单中间件"]:::internal
    DB_SNAP[("order_snapshot_db<br/>版本快照库")]:::db
    DB_MID[("order_middleware_db<br/>中间件库")]:::db

    SRV_PIPE --> SRV_SNAPSHOT
    SRV_PIPE --> SRV_MID
    SRV_SNAPSHOT -.-> DB_SNAP
    SRV_MID -.-> DB_MID

    SRV_SNAPSHOT --> SRV_MID
    AW_TASK --> SRV_MID

    subgraph TaskPlatform ["任务服务化中心"]
        direction TB
        TP_WEB["任务服务化 WEB"]:::internal
        TP_MON["任务服务化监控中心"]:::internal
        DB_TP[("task_center_db<br/>任务中心库")]:::db
        TP_W1["任务服务化 Worker 1"]:::internal
        TP_W2["任务服务化 Worker 2"]:::internal
        TP_SDK["任务服务化 SDK"]:::internal
        TP_MQ["任务服务化 MQ"]:::internal

        TP_WEB -.-> DB_TP
        TP_MON -.-> DB_TP
        TP_W1 -.-> DB_TP
        TP_W2 -.-> DB_TP
        TP_SDK -.-> DB_TP
        TP_MQ -.-> DB_TP
    end

    SRV_MID -->|"生成任务"| TaskPlatform
    TaskPlatform -->|"订单同步任务"| SRV_STATUS_SYNC["订单状态同步"]:::internal
    SRV_STATUS_SYNC --> OMP_SDK
    TaskPlatform -->|"推履约暂存"| SRV_HOLDER
    TaskPlatform -->|"状态变更消息"| SRV_ODC["订单数据分发服务 (ODC)"]:::internal
    SRV_ODC --> MQ_STATUS(("MQ: 订单状态消息")):::mq

    %% ==========================================
    %% 5. 底部：跨境多元支付与台账双路闭环
    %% ==========================================
    USER_PAY(["用户支付"]):::client --> BFF_PAY["支付 BFF"]:::external
    BFF_PAY --> CORE_PAY["支付 CORE"]:::external

    subgraph CrossBorderPayments ["全球化跨境支付渠道矩阵"]
        direction LR
        PAY_WALLET["国际电子钱包<br/>(如 PayPal 类通道)"]:::external
        PAY_BNPL["先买后付 BNPL<br/>(如 Klarna 类分期)"]:::external
        PAY_BANK["本地银行收单通道<br/>(国际银行直连网关)"]:::external
        PAY_MOBILE1["移动钱包 A<br/>(如 Apple Pay 类)"]:::external
        PAY_MOBILE2["移动钱包 B<br/>(如 Google Pay 类)"]:::external

        PAY_BANK --> PAY_MOBILE1
        PAY_BANK --> PAY_MOBILE2
    end

    CORE_PAY --> PAY_WALLET
    CORE_PAY --> PAY_BNPL
    CORE_PAY --> PAY_BANK

    CORE_PAY -->|"写实付"| EXT_LEDGER
    CORE_PAY -->|"请款成功 修改订单状态"| SRV_MID
    EXT_LEDGER -->|"对账成功 修改订单状态"| SRV_MID
```
