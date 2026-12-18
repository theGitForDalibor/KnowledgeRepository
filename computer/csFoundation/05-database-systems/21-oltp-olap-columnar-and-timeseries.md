---
title: 7.3 时序/列式存储直觉：OLTP vs OLAP 与 ClickHouse 概念
domain: 05-数据库系统原理
priority: P2
status: 已理解 / 待复习
tags: [oltp, olap, columnar-storage, row-storage, clickhouse, timeseries, downsampling]
updated: 2026-12-18
verified: false
quiz_result: 完成 7.3 正式学习与验收，标为已理解 / 待复习
---

# 7.3 时序/列式存储直觉：OLTP vs OLAP 与 ClickHouse 概念

> **一句话定位**：区分 OLTP 与 OLAP 两类截然不同的工作负载，理解行存储与列存储（如 ClickHouse）的物理布局差异，以及时序数据库在日志、Tracing 与 Agent Eval 大盘中的定位。

## 1. OLTP vs OLAP 负载对比

| 维度 | OLTP（在线事务处理） | OLAP（在线分析处理） |
| :--- | :--- | :--- |
| **典型负载** | 高并发短事务、单行/少量行 CRUD、交易订单 | 海量历史数据全表/分区扫描、少数列聚合统计（`SUM`/`COUNT`/`AVG`） |
| **典型代表** | MySQL、PostgreSQL | ClickHouse 等列式分析数据库 |

---

## 2. 行存储（Row）vs 列存储（Columnar）

- **行存储（Row-Oriented）**：
  - 同一行的所有字段在磁盘上**物理连续存放**；
  - **优势**：**适合整行读取与单行事务更新/插入**（如按订单 ID 查完整订单或修改状态）。
- **列存储（Column-Oriented，如 ClickHouse）**：
  - **同一列的数据在物理上连续组织在一起**；
  - **只读取目标列，大幅减少 I/O**：分析查询通常只关心表中 2~3 列，列存可直接跳过无关列；
  - **极高压缩率**：同一列数据类型相同、值域相近，更容易获得高压缩比；
  - **适合向量化批处理**：连续同类型数组天然契合 CPU 缓存与 SIMD 向量化批处理计算。

---

## 3. 时序数据库概念与 AI 工程应用
- **核心机制特征**：
  - **时间分区（Time Partitioning）**：按天/小时切分存储分区，便于快速按时间窗口裁剪扫描范围与过期数据直接整区清理；
  - **追加写为主（Append-Only）**：监控指标与事件流几乎只增不改；
  - **降采样（Downsampling）**：将历史高频原始点（如秒级）聚合归档为低频统计点（如分钟/小时级均值、P99），控制长期存储成本。
- **典型工程场景**：系统日志聚合、基础设施监控、分布式 **Tracing** 指标统计，以及 **AI Agent Eval 大盘分析**（Token 消耗、延迟分位数、工具调用成功率趋势）。
