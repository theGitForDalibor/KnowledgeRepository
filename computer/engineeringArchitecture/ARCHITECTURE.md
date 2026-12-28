# 知识库架构总览（Architecture）

> **核心定位**：定义 `engineeringArchitecture` 的边界、五大模块职责、与 `csFoundation` 的理论-工程映射关系，以及综合项目的串联方式。

---

## 一、双知识库定位与边界

| 维度 | `csFoundation`（计算机基础） | `engineeringArchitecture`（工程架构与系统设计） |
| :--- | :--- | :--- |
| **核心问题** | 底层原理是什么？为什么这样工作？ | 如何基于原理设计、构建、治理并运营复杂系统？ |
| **知识视角** | 算法复杂度、CPU/内存/OS、网络协议、DB 内核、软工原则 | Agent Runtime、LLMOps、分布式业务架构、云原生交付、技术决策 |
| **处理重复原则** | 负责沉淀基础原理与底层机制 | **不重复讲基础**，显式声明前置 `csFoundation` 依赖并聚焦工程架构设计 |

### 典型能力映射示例

```text
csFoundation 底层基石                      engineeringArchitecture 工程落地
─────────────────────────────────────────────────────────────────────────────
TCP 滑动窗口 / epoll / 跨层背压 (X.2)   ──► 高并发 Netty SSE Gateway + Python Runtime 流控
ACID / MVCC / Outbox / Saga (05-DB)    ──► 订单/支付/退款状态机 + Agent Tool 可靠副作用链路
进程 / 协程 / GIL / 沙箱隔离 (X.4)      ──► Python Agent Runtime 并发调度、多租户隔离与配额
非确定性系统评测 / 容错 (06-SE / X.5)   ──► LLMOps Eval 体系、Model Routing、预算与故障闭环
```

---

## 二、五大模块职责与内部依赖图

```text
        ┌──────────────────────────────────────────────────────┐
        │   05. 工程设计与技术决策 (贯穿全流程的方法论与 AI Coding)   │
        └──────────────────────────┬───────────────────────────┘
                                   │ 指导方案对比、ADR 与质量门禁
      ┌────────────────────────────┼────────────────────────────┐
      ▼                            ▼                            ▼
┌───────────────┐          ┌───────────────┐          ┌────────────────────┐
│ 01. Agent 架构 │◄────────►│ 02. LLMOps 与  │          │ 03. 高级后端架构    │
│   与 Runtime  │  反馈调优 │   质量工程     │          │    与系统设计       │
└───────┬───────┘          └───────┬───────┘          └─────────┬──────────┘
        │                          │                            │
        └──────────────────────────┼────────────────────────────┘
                                   ▼
                ┌──────────────────────────────────────┐
                │   04. 云原生与生产环境工程 (交付/监控/排障) │
                └──────────────────────────────────────┘
                                   │
                                   ▼
           ┌────────────────────────────────────────────────┐
           │  projects/multi-tenant-agent-platform (实战闭环) │
           └────────────────────────────────────────────────┘
```

### 模块边界说明
1. **`01-agent-architecture-runtime`（第一优先级核心）**：聚焦 Agent Platform 与 Runtime 内核，解决状态机、循环/预算控制、Checkpoint 恢复、Context/Memory 治理、MCP 工具生态与安全隔离。
2. **`02-llmops-agent-evaluation`**：聚焦非确定性 AI 系统的生产可控性，解决多模型路由、Prompt 版本/回归、Golden Dataset 评测、LLM Tracing、Token 成本控制与线上韧性。
3. **`03-advanced-backend-system-design`**：把 3–4 年 Java 后端经验升级为复杂系统架构设计能力，聚焦六边形/DDD、高并发网关、分布式事务、核心交易/多租户 SaaS 业务架构与系统设计方法论。
4. **`04-cloud-native-production-engineering`**：聚焦系统上线后的生命周期，覆盖容器/K8s 核心机制、GitOps/灰度回滚、OTel/Prometheus 可观测性、全链路压测、OOM/Profiling 与生产排障。
5. **`05-engineering-design-decisions`**：沉淀工程抽象、技术选型 Trade-off、ADR 评审、分层测试策略，以及如何把 AI Coding Agent 融入设计、审查、测试和重构而不丧失架构主导权。

---

## 三、目录结构规范

```text
engineeringArchitecture/
├── README.md                                  # 知识库总入口与双维度规范
├── ARCHITECTURE.md                            # 本文件：架构定位与模块依赖
├── LEARNING-ROADMAP.md                        # 跨模块五阶段学习路线
├── MASTERY-TRACKER.md                         # 78 个知识点掌握度追踪表
├── PROJECT-ROADMAP.md                         # 综合实战项目 18 步演进规划
├── _templates/
│   └── topic-template.md                      # 标准知识点文档模板
├── 01-agent-architecture-runtime/             # 模块 01 索引与后续按需建档笔记
├── 02-llmops-agent-evaluation/                # 模块 02 索引与后续按需建档笔记
├── 03-advanced-backend-system-design/         # 模块 03 索引与后续按需建档笔记
├── 04-cloud-native-production-engineering/    # 模块 04 索引与后续按需建档笔记
├── 05-engineering-design-decisions/           # 模块 05 索引与后续按需建档笔记
└── projects/
    └── multi-tenant-agent-platform/           # 贯穿全流程的多租户 AI Agent 平台项目
```
