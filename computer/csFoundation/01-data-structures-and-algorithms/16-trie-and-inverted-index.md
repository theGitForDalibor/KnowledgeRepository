---
title: 4.5 前缀树（Trie）与倒排索引直觉
domain: 01-数据结构与算法
priority: P1
status: 已理解 / 待复习
tags: [trie, radix-tree, inverted-index, posting-list, bm25, skiplist, bitmap]
updated: 2026-12-23
verified: false
quiz_result: 完成 4.5 正式学习与验收，标为已理解 / 待复习
---

# 4.5 前缀树（Trie）与倒排索引直觉

> **一句话定位**：掌握 Trie（前缀树）如何实现 $O(L)$ 前缀检索及压缩优化，以及倒排索引如何通过 Posting List 与跳表/位图支撑高性能关键词搜索与 BM25 相关性评分。

## 1. 前缀树（Trie / 字典树）
- **核心结构**：节点代表路径前缀状态，**字符存放在边上**，节点通过布尔标记 **`isEnd`** 标识是否为完整词尾，天然**共享公共前缀**。
- **时间复杂度**：插入与查询仅取决于**目标字符串长度 $L$**（即 **$O(L)$**），与词库总词数 $N$ 无关。
- **空间局限与工程优化**：
  - 若每个节点使用固定大小字符集数组（如 ASCII 128/256 或 Unicode），稀疏分支会造成极大内存浪费；
  - **工程优化**：使用**哈希表 / 有序数组**替代固定数组存子节点，或使用**压缩前缀树（Radix Tree / Patricia Trie）**把单分支链合并为单个字符串边，大幅压缩节点数与指针跳数。
- **典型场景**：搜索框**自动补全（Auto-Complete）**、HTTP 路由树前缀匹配、**IP 最长前缀匹配**直觉。

---

## 2. 倒排索引（Inverted Index）与 Posting List

### 2.1 正排索引 vs 倒排索引
- **正排索引（Forward Index）**：`DocID → 文档内容 / 字段`，适合按主键取完整文档，不适合按关键词反查文档；
- **倒排索引（Inverted Index）**：`Term（词项） → Posting List（倒排列表）`，是全文搜索引擎（如 Elasticsearch / Lucene）的核心数据结构。
- **Posting List 典型内容**：
  - **`DocID`**：包含该词项的文档 ID（通常有序存储）；
  - **`TF`（Term Frequency）**：词项在文档中出现的词频；
  - **`Position`**：词项在文档中的偏移位置（用于短语检索与邻近度匹配）。

### 2.2 倒排索引构建与查询流程
1. **分词（Tokenization）**：将文本切分为标准化词项（Term）；
2. **索引构建**：汇总 `Term → 有序 Posting List`；
3. **查询与集合运算**：多关键词查询分别定位各自 Posting List，执行**求交集（`AND`）或并集（`OR`）**；
4. **Posting List 优化**：利用**跳表（Skip List）**或**位图（Bitmap / RoaringBitmap）**在有序 `DocID` 列表上实现快速跨步跳跃求交；
5. **相关性评分**：基于 **TF-IDF / BM25** 对命中文档打分并取 Top-K（配合堆/优先队列）。

### 2.3 为什么全文关键词检索不适合直接依赖 B+ 树 `LIKE '%keyword%'`？
- B+ 树索引按字段值从左到右的字典序组织，**只能利用最左前缀匹配**（如 `LIKE 'prefix%'`）；
- 前导通配符 **`LIKE '%keyword%'`** 无法利用 B+ 树有序边界剪枝，只能退化为全索引/全表扫描，且无法原生支持中文分词与 BM25 相关性排序。
