---
title: 2.2 逻辑建模与领域建模（DDD 限界上下文、实体与值对象）
domain: 06-软件工程
priority: P0
status: 已理解 / 待复习
tags: [ddd, bounded-context, ubiquitous-language, entity, value-object, aggregate-root, domain-modeling]
updated: 2026-12-18
verified: false
quiz_result: 完成 2.2 正式学习与验收，标为已理解 / 待复习
---

# 2.2 逻辑建模与领域建模（DDD 限界上下文、实体与值对象）

> **一句话定位**：摆脱“贫血模型 + 表结构直译”，借助限界上下文划定语义边界，并用 Entity、Value Object 与 Aggregate Root 守住核心业务不变量。

## 1. 贫血模型痛点与限界上下文
- **贫血模型的常见问题**：领域对象只是纯 Getter/Setter 的数据袋，核心业务规则与状态校验散落在各个庞大的 `Service` 方法里，导致**业务不变量极易被绕过、重复校验或遗漏**。
- **限界上下文（Bounded Context）**：
  - 划定领域模型的**语义边界与独立演进边界**；
  - 在同一个上下文内部，业务人员与开发人员使用一致的**统一语言（Ubiquitous Language）**；
  - **同一现实概念在不同上下文可以拥有完全不同的领域模型**：
    - 交易上下文中的 **`Product`**：关注售价、库存锁定、营销优惠快照；
    - 物流上下文中的 **`Product`**：关注重量、体积、温控与仓储货位；
    - RAG 检索上下文中的 **`Product`**：关注文档切片、Embedding 向量与检索元数据。
  - **协作边界**：上下文之间通过**明确接口或领域事件**协作，**不直接读取或修改对方的内部模型**。

---

## 2. 核心领域构造块：Entity、Value Object 与 Aggregate Root

| 构造块 | 核心特征 | 典型工程示例 |
| :--- | :--- | :--- |
| **Entity（实体）** | 具有**唯一身份标识（ID）**与连续生命周期，属性可变但身份不变 | `Order`、`User`、`AgentTask` |
| **Value Object（值对象）** | **没有独立身份**，完全由属性值共同定义；**通常设计为不可变（Immutable）**，并可在构造时封装**合法性校验** | `Money(amount, currency)`、`Address`、`TimeRange` |
| **Aggregate Root（聚合根）** | 将一组强相关的 Entity 与 Value Object 封装为一致性边界；**作为聚合对外的唯一入口**，负责维护聚合内部的**一致性与业务不变量** | `Order` 聚合根统一管理 `OrderItem` 增删与总金额重算，外部不能直接绕过 `Order` 修改明细 |
