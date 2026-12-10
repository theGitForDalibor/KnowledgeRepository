# 图表 02：B 端商家订单 CQRS 读写分离与履约出库拓扑图

> 本图表为全面脱敏泛化与拓扑纠偏后的版本，对应「商家订单架构（跨境）」原始架构视图。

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
    %% 1. 前端接入与 B 端读写分离查询链路
    %% ==========================================
    FE(["前端 (商家控制台)"]):::client --> BFF_OPC["商家订单 BFF<br/>(merchant-order-bff)"]:::external
    BFF_OPC --> SRV_QUERY["B 端查询服务"]:::internal
    BFF_OPC --> SRV_MODIFY["修改服务"]:::internal

    SRV_QUERY --> SRV_ES_PROXY["ES 代理服务"]:::internal
    SRV_ES_PROXY -.-> DB_ES[("ES 宽表检索库<br/>(Elasticsearch)")]:::db

    %% ==========================================
    %% 2. 商家订单数据同步服务 (5 路 MQ + Binlog)
    %% ==========================================
    MQ_ORDER_CREATE(("MQ: 下单消息")):::mq -->|"1.1 接下单消息"| SRV_SYNC["商家订单数据同步服务"]:::internal
    MQ_LEDGER_RECON(("MQ: 台账对账消息")):::mq -->|"2.1 接收对账完成消息"| SRV_SYNC
    MQ_STATE_TRANS(("MQ: 转移状态消息")):::mq --> SRV_SYNC
    MQ_LOCK(("MQ: 锁定/解锁消息")):::mq -->|"订单状态锁定"| SRV_SYNC
    MQ_CANCEL(("MQ: 取消消息")):::mq -->|"订单取消消息"| SRV_SYNC

    SRV_SYNC -->|"1.2 保存数据 / 2.2 更新状态<br/>加锁解锁 / binlog 同步"| SRV_SYNC

    SRV_SYNC -->|"落 ES 库"| SRV_ES_PROXY
    SRV_SYNC <-->|"聚合查询"| SRV_DB_CONV["数据库转换服务"]:::internal
    SRV_DB_CONV <-.->|"查询"| DB_MERCHANT[("商家订单 DB 主库")]:::db
    MQ_BINLOG(("MQ: binlog 消息")):::mq -.->|"binlog 同步"| SRV_SYNC
    DB_MERCHANT -.-> MQ_BINLOG

    %% ==========================================
    %% 3. 商家订单 MQ 处理、接单与重试队列闭环
    %% ==========================================
    MQ_OFC(("MQ: OFC 消息")):::mq -->|"3.1 接 OFC 消息"| SRV_MQ["商家订单 MQ 服务"]:::internal
    MQ_ORDER_CHG(("MQ: 订单状态变更消息")):::mq -->|"3.4 接订单变更消息"| SRV_MQ
    MQ_STATE_TRANS --> SRV_MQ

    SRV_MQ -->|"3.2 调用接单服务"| SRV_M_INTAKE["商家接单服务"]:::internal
    SRV_M_INTAKE -->|"接单失败"| QUEUE_RETRY(("MQ: 重试队列")):::mq
    QUEUE_RETRY -->|"发重试消息"| SRV_MQ

    SRV_M_INTAKE -->|"3.3 保存订单数据"| SRV_BASE["基础服务"]:::internal
    SRV_MQ -->|"3.5 更新订单状态"| SRV_BASE

    SRV_M_INTAKE -->|"3.4 发送接单消息"| MQ_RECV(("MQ: 接单消息")):::mq
    MQ_RECV --> SRV_MSG_DIST["订单消息分发服务"]:::internal
    SRV_MSG_DIST --> MQ_TRANS_OUT(("MQ: 订单转移消息")):::mq

    %% ==========================================
    %% 4. 基础服务、履约对接与出库发货闭环 (4.1 ~ 4.8)
    %% ==========================================
    SRV_BASE <-.->|"落 DB 库 / 查库"| DB_MERCHANT

    EXT_FULFILL["履约对接层"]:::external -->|"4.1 调用出库发货接口"| SRV_OUTBOUND["出库发货服务"]:::internal

    SRV_OUTBOUND -->|"4.2 ORDER 查询"| SRV_BASE
    SRV_OUTBOUND -->|"4.3 保存订单出库信息"| SRV_BASE
    SRV_OUTBOUND -->|"4.4 更新订单中间件状态"| EXT_MID["订单中间件"]:::external
    SRV_OUTBOUND -->|"4.5 同步出库消息"| MQ_OUTBOUND(("MQ: 出库消息")):::mq
    SRV_OUTBOUND -->|"4.6 发货消息"| MQ_SHIPPED(("MQ: 发货消息")):::mq
    SRV_OUTBOUND -->|"4.7 同步订单中心物流信息"| EXT_SDK["订单 SDK"]:::external
    SRV_OUTBOUND -->|"4.8 发货完成消息"| MQ_SHIP_DONE(("MQ: 发货完成消息")):::mq
```
