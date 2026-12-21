---
title: 4.1 分层架构、六边形/整洁架构与依赖方向控制
domain: 06-软件工程
priority: P0
status: 已理解 / 待复习
tags: [layered-architecture, hexagonal-architecture, clean-architecture, dependency-rule, ports-and-adapters]
updated: 2026-12-21
verified: false
quiz_result: 完成 4.1 正式学习与验收，标为已理解 / 待复习
---

# 4.1 分层架构、六边形/整洁架构与依赖方向控制

> **一句话定位**：看清传统三层架构因依赖穿透导致的腐化根源，掌握六边形架构（Ports & Adapters）的 Dependency Rule，以及复杂核心域与简单 CRUD 的工程权衡。

## 1. 传统三层架构的腐化根源
- **典型结构**：`Controller → Service → DAO / Mapper`；
- **依赖穿透问题**：业务 `Service` 直接依赖 **Web DTO、数据库 PO、ORM 注解/特性或第三方 SDK 类型**；
- **工程后果**：
  - 核心业务逻辑**难以脱离数据库、HTTP 容器或外部框架做独立单元测试**；
  - 底层表结构或中间件一旦调整，修改会直接波及业务核心。

---

## 2. 六边形架构（Ports & Adapters）与整洁架构

```text
[外部驱动: REST / gRPC / MQ] ──▶ Driving Ports (入站用例接口)
                                        │
                                        ▼
                               [Domain 业务核心]
                                        ▲
                                        │ (源码依赖只指向内层!)
[基础设施 Adapters: MyBatis / LLM HTTP] ──实现── Driven Ports (核心定义的出站接口)
```

- **Dependency Rule（依赖规则）**：**源码级依赖方向只能从外层（基础设施/框架）指向内层（业务核心）**，这是 **DIP（依赖倒置原则）在系统架构层面的直接落地**；
- **Driving Ports（入站端口）**：核心暴露的用例接口，外部入口（Controller/Consumer）通过它驱动业务核心；
- **Driven Ports（出站端口）**：**由业务核心定义**的外部能力需求接口（如 `OrderRepository`、`LlmClient`）；
- **Adapters（适配器）**：位于外层的基础设施实现核心定义的端口接口（如 `MyBatisOrderRepositoryAdapter`、`OpenAiLlmClientAdapter`）。

---

## 3. 工程权衡边界
- **简单 CRUD 不必强行引入完整六边形架构**：若业务几乎没有复杂规则、只是直通数据库增删改查，强行拆分多层 DTO/Domain/PO 转换器反而增加无意义样板代码；
- **重点保护复杂领域与易变外部依赖**：在订单/交易等复杂核心域，以及大模型 SDK、支付渠道等高度易变的外部依赖处，必须严守依赖边界；
- **核心准则**：架构抽象应服务于**控制变化**，而不是追求接口数量。
