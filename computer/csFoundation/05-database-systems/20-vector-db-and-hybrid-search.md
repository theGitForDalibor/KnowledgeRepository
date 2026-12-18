---
title: 7.2 向量数据库与混合检索存储架构（RAG / Agent Memory 选型）
domain: 05-数据库系统原理
priority: P1
status: 已理解 / 待复习
tags: [vector-db, ann, hnsw, ivf, pq, hybrid-search, bm25, rrf, rerank, pgvector, rag]
updated: 2026-12-18
verified: false
quiz_result: 完成 7.2 正式学习与验收，标为已理解 / 待复习
---

# 7.2 向量数据库与混合检索存储架构（RAG / Agent Memory 选型）

> **一句话定位**：理解为什么高维向量相似度检索需要 ANN 索引（HNSW/IVF/PQ）、RAG 生产环境为什么依赖 Hybrid Search（BM25 + Dense Vector + Metadata + RRF + Rerank），以及 `pgvector` 与专用向量库的架构选型权衡。

## 1. 为什么传统 B+Tree 不擅长向量检索？
- 传统关系型数据库的 **B+Tree** 擅长**标量精确查询（`=`）**与**一维有序范围查询（`>`/`<`）**；
- 面对大模型 Embedding 产出的高维稠密向量（如 768 / 1536 维），余弦相似度或欧氏距离计算无法映射到一维全序区间进行剪枝，无法直接利用 B+Tree 高效检索。

---

## 2. 精确扫描（Flat）vs 近似最近邻（ANN）

- **Flat 精确扫描**：暴力计算查询向量与全库所有向量的距离，召回率 100%，但时间复杂度随数据量线性增长，百万级以上延迟不可接受；
- **ANN（Approximate Nearest Neighbor）**：通过空间划分或图索引**牺牲极小的召回率，换取毫秒级高并发检索**。

| 索引 / 压缩技术 | 核心思想 | 工程特征与权衡 |
| :--- | :--- | :--- |
| **HNSW**（Hierarchical Navigable Small World） | 构建多层可导航小世界图，从顶层稀疏图逐层贪心跳转到底层精细图 | **检索极快、召回率高**，但图边结构与全量向量驻留导致**内存开销较高** |
| **IVF**（Inverted File，倒排聚类桶） | 先通过 K-Means 等聚类划分若干中心桶，查询时只检索最相近的少数桶 | **大幅缩小搜索范围**，内存相对图索引更可控 |
| **PQ**（Product Quantization，乘积量化） | 将高维向量切分为多段低维子向量并聚类编码为紧凑码本 ID | **显著降低向量存储与内存开销**，但会引入**量化近似误差**，通常配合重算/重排 |

---

## 3. Hybrid Search（混合检索）架构

纯稠密向量检索擅长语义理解，但对**精确专有名词、订单号、错误码、严格权限范围**表现较弱。生产级 RAG / Agent Memory 通常采用 **Hybrid Search** 流水线：

```text
用户 Query
   ├──▶ 1. BM25 关键词检索 (精确字面匹配)
   ├──▶ 2. Dense Vector 语义检索 (语义召回，结合 Metadata Filter 权限/租户过滤)
   │
   ▼
3. RRF (Reciprocal Rank Fusion) 倒数排名融合多路候选集
   │
   ▼
4. Rerank (Cross-Encoder 重排序) ──▶ 输出高相关性 Top-K 上下文给 LLM
```

- **Metadata Filter（结构化过滤）**：按 `tenant_id`、`user_id`、`doc_type`、时间范围等属性做权限与业务范围隔离；
- **RRF（排名融合）**：不依赖不同检索器原始打分尺度（BM25 分数 vs 余弦相似度），仅按名次倒数融合多路结果；
- **Rerank（重排序）**：用计算代价更高但精度更高的 Cross-Encoder 对召回后的几十条候选做精排。

---

## 4. RAG / Agent Memory 存储底座选型

| 方案 | 核心优势 | 适用场景与代价权衡 |
| :--- | :--- | :--- |
| **PostgreSQL + `pgvector`** | **关系业务数据、权限 Metadata 与向量在同一个数据库内统一管理**，天然强一致与事务支持 | **适合中小规模场景**（运维简单，无跨库同步延迟与权限不一致风险） |
| **专用向量数据库**（Milvus / Qdrant / ES Vector） | 分布式水平扩展、海量向量高吞吐、专用过滤与混合索引优化 | **适合大规模、独立检索、高吞吐场景**；但需承担**额外运维成本、主库与向量库的数据同步延迟以及权限状态一致性维护成本** |
