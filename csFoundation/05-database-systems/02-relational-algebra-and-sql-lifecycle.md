---
title: 1.2 关系代数直觉与 SQL 执行生命周期
domain: 05-数据库系统原理
priority: P1
status: 已理解 / 待复习
tags: [relational-algebra, sql-lifecycle, parser, optimizer, executor, logical-order]
updated: 2026-12-08
verified: false
quiz_result: 完成 1.2 正式学习与验收，标为已理解 / 待复习
---

# 1.2 关系代数直觉与 SQL 执行生命周期

> **一句话定位**：理解 SQL 语句背后的关系代数语义、SQL 逻辑求值顺序，以及数据库内部从解析、优化到物理执行计划调度的生命周期。

## 1. 关系代数与 SQL 算子映射
- **选择（$\sigma$）**：按条件筛选行，对应 SQL 中的 **`WHERE`**；
- **投影（$\pi$）**：提取指定列，对应 SQL 中的 **`SELECT` 指定列**；
- **连接（$\bowtie$）**：按连接条件合并多表元组，对应 SQL 中的 **`JOIN`**。

> **关键差异**：经典关系代数中的投影（$\pi$）基于集合语义，会自动**消除重复元组**；而 SQL 基于多重集（Bag）语义，**`SELECT` 默认保留重复记录**，只有显式使用 **`DISTINCT`** 时才去重。

---

## 2. SQL 逻辑执行顺序 vs 书写顺序

SQL 书写时以 `SELECT` 开头，但语义求值遵循严格的**逻辑执行顺序**：

```text
FROM / JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

```sql
-- 示例：WHERE 中不能引用 SELECT 里定义的别名 total_amt，但 ORDER BY 可以
SELECT user_id, SUM(amount) AS total_amt
FROM orders
WHERE status = 'PAID'
GROUP BY user_id
HAVING SUM(amount) > 100
ORDER BY total_amt DESC
LIMIT 10;
```

---

## 3. SQL 执行生命周期与“逻辑 vs 物理”区分

一条 SQL 从客户端发出到返回结果集，在数据库内部经历如下生命周期：
1. **客户端协议连接**：建立连接、身份认证与连接管理；
2. **Parser（解析器）**：进行词法分析、语法分析，生成抽象语法树（**AST**）；
3. **Preprocessor（预处理器）**：校验表、列是否存在以及访问权限等语义检查；
4. **Optimizer（优化器）**：基于成本模型选择索引、`JOIN` 顺序与物理执行计划；
5. **Executor（执行器）**：按执行计划调度算子执行；
6. **Storage Engine（存储引擎）**：通过存储引擎接口实际访问与修改底层数据页；
7. **返回结果集**给客户端。

| 维度 | SQL 逻辑执行顺序 | 数据库物理执行计划 |
| :--- | :--- | :--- |
| **作用** | 决定查询的**最终语义与结果集正确性** | 决定数据库如何**以最低成本读取与处理数据** |
| **执行次序** | 固定为 `FROM → WHERE → ... → LIMIT` | **由优化器决定，不一定按逻辑/书写顺序死板执行**（如提前下推过滤条件、直接利用索引有序性省去 `ORDER BY` 排序、提前 `LIMIT` 短路等） |
