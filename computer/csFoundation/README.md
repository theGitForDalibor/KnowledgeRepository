# Computer Science Foundation（个人计算机基础知识体系）

> **定位**：个人长期维护的计算机基础理论与核心工程原理知识库。  
> **职业演进路径**：`Java Backend` → `AI Agent Engineering` → `AI Agent Systems Engineering`  
> **边界**：这不是软件项目知识库（见 `../projectKnowledge`），也不是 AI Skills 知识库（见 `../aiSkills`），不以考研 408、应试或纯学术研究为目标。

---

## 一、知识库导航

### 全局管理文档
- [学习路线（LEARNING-ROADMAP）](./LEARNING-ROADMAP.md) —— 面向六门课程的跨学科学习顺序与阶段里程碑
- [知识掌握度追踪表（MASTERY-TRACKER）](./MASTERY-TRACKER.md) —— 全局章节、知识点（P0/P1/P2）与五态掌握度追踪
- [统一文档模板（topic-template）](./_templates/topic-template.md) —— 新建具体知识主题文档的标准模板

### 六大一级知识域 + 跨领域目录

| 编号 | 知识域 | 课程大纲与索引 | 规划章节 / 知识点 | 核心工程迁移方向 |
| :---: | :--- | :--- | :---: | :--- |
| 01 | 数据结构与算法 | [01-data-structures-and-algorithms](./01-data-structures-and-algorithms/README.md) | 7 章 / 22 点（1.1~1.2、2.1~2.2、3.1~3.2、4.1~4.3、5.1~5.2、6.2 已理解，待复习；P0 11/11 全完成） | 内存布局、哈希/索引、DAG 编排、HNSW 向量检索 |
| 02 | 计算机组成原理 | [02-computer-organization](./02-computer-organization/README.md) | 6 章 / 16 点（1.1、3.1、5.1～5.4 已理解，待复习） | CPU/Cache 局部性、MMU/DMA、GPU 推理带宽直觉 |
| 03 | 操作系统 | [03-operating-systems](./03-operating-systems/README.md) | 7 章 / 21 点（1.1、2.1～2.3、3.1～3.2、4.1～4.3、5.1～5.3、7.1～7.4 已理解，待复习） | 线程/协程/Loom、`epoll` 多路复用、OOM、沙箱隔离 |
| 04 | 计算机网络 | [04-computer-networks](./04-computer-networks/README.md) | 6 章 / 18 点（1.1～6.3 全部完成，18/18 已理解，待复习） | TCP 状态机、HTTP/2/SSE/WebSocket、TLS、背压容错 |
| 05 | 数据库系统原理 | [05-database-systems](./05-database-systems/README.md) | 7 章 / 21 点（1.1～7.3 全部完成，21/21 已理解，待复习） | B+Tree/LSM、MVCC/锁、WAL、分布式一致性与 RAG 存储 |
| 06 | 软件工程 | [06-software-engineering](./06-software-engineering/README.md) | 7 章 / 19 点（1.2、2.2、3.1～3.2、4.1～4.3、5.1、6.1、7.1 已理解，待复习；P0 10/10 全完成） | 模块边界、状态机/Workflow、容错、可观测性与 Eval |
| 07 | 跨领域综合知识 | [07-cross-domain](./07-cross-domain/README.md) | 5 个综合主题 | 全链路资源拆解、跨层背压、一致性谱系、沙箱边界 |

---

## 二、课程体系与学习方法论

### 1. 十大建设原则
1. **原理导向，拒绝照搬教材**：参考经典大学课程体系保证完整性，但不照搬考研 408 大纲或全量搬运教材。
2. **核心原理为主，工程应用为辅**：先讲清“要解决什么问题”和“底层机制”，再映射到代码与系统架构。
3. **三级优先级控制投入产出比**：
   - **`P0`（必须深入掌握）**：直接影响计算机系统理解、工程正确性、性能、可靠性和架构决策。
   - **`P1`（需要理解机制）**：理解核心原理、工作过程、设计目的和应用边界，不要求深入实现。
   - **`P2`（按需了解）**：当前职业方向 ROI 较低，仅了解基本概念，遇到具体需求再深挖。
4. **跨课程唯一主归属**：跨领域知识点在主归属课程沉淀正文，其他课程通过内部链接关联，严禁重复建档。
5. **双向工程映射**：结合 Java（JVM/Spring/Netty/并发）、Python（`asyncio`/GIL）、微服务与 AI Agent（LLM、RAG、Workflow、MCP、Sandbox）举例。
6. **克制精炼**：不堆砌术语和与工程无关的繁琐数学证明。
7. **禁止伪掌握**：AI 辅助整理的草稿不能直接标记为`已掌握`，必须通过自检问题或工程实践验证后才可升级。
8. **存疑显式标注**：存在争议、版本差异或尚未亲自验证的细节，明确使用 `[待验证]` 或 `[存在争议]` 标注。
9. **权威信源**：关键技术事实标注经典教材章节、RFC/官方规范或源码出处。
10. **渐进式按需建档**：不提前生成空白主题文件，学到哪个主题再按模板创建对应 `.md` 文件。

### 2. 五态掌握度流转

| 状态 | 含义 | 晋升条件 |
| :--- | :--- | :--- |
| `未学习` | 已列入课程大纲规划，尚未开始学习 | — |
| `学习中` | 正在阅读经典资料、梳理笔记或做代码实验 | 完成主题文档初稿并标注权威信源 |
| `已理解` | 能用自己的话讲清“问题 + 底层机制 + 技术取舍” | 能不看笔记回答文末自我检验问题 |
| `已掌握` | 能在 Java/Python/Agent 工程中主动识别、应用与排障 | 有真实代码验证、线上排障或架构复盘支撑 |
| `待复习` | 曾经理解或掌握，但发现遗忘或出现新认知偏差 | 复习并修订笔记后恢复为`已理解`/`已掌握` |

---

## 三、新建知识主题操作规范

1. 在目标课程的 `README.md` 与 [`LEARNING-ROADMAP.md`](./LEARNING-ROADMAP.md) 中确认待学习的知识点及前置依赖。
2. 复制 [`_templates/topic-template.md`](./_templates/topic-template.md) 到对应课程目录，按 `章节-主题.md` 或 `序号-主题.md` 命名。
3. 填写 YAML Frontmatter（`priority: P0/P1/P2`、`status: 学习中`），按需裁剪正文栏目。
4. 学习完成后同步更新课程 `README.md` 与全局 [`MASTERY-TRACKER.md`](./MASTERY-TRACKER.md) 中的状态。
