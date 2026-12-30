# 学习路线（Learning Roadmap）

> **设计原则**：以「Java 后端 → AI Agent Systems Engineering」为主线，**先打通 Agent Runtime 核心，再补齐 LLMOps 质量/成本闭环，接着拉高后端分布式系统设计高度，随后落地云原生生产运维，最后沉淀方法论与技术决策**；同时用「多租户生产级 AI Agent 平台」项目贯穿始终。

---

## 全局五阶段推进路线

```text
阶段一：AI Agent 系统架构与 Runtime（01 核心主干 + 项目需求/架构/Runtime）
   │   前置调优：需提前串用 03-1.1/5.1（边界与 gRPC/SSE 契约）
   ▼
阶段二：LLMOps 与 Agent 质量工程（02 全模块 + 项目 Eval/Tracing/成本控制）
   │
   ▼
阶段三：高级后端架构与系统设计（03 高并发/分布式/业务架构 + 项目网关/多租户/可靠性）
   │
   ▼
阶段四：云原生与生产环境工程（04 容器/K8s/CI-CD/可观测/排障 + 项目部署压测）
   │
   ▼
阶段五：工程设计与技术决策能力（05 设计方法/ADR/AI Coding + 项目架构复盘）
```

> **为什么不机械按目录从头学到尾？**  
> 1. 在进入 **阶段一（Agent Runtime）** 时，设计 Java Gateway 与 Python Runtime 通信边界需要用到 **`03-5.1`（REST vs gRPC/Protobuf 契约）** 和 **`03-1.1`（六边形边界）** 的工程视角，建议在 `01-1.1` 之后提前联动阅读或参考这两节，避免 Runtime 与 Gateway 职责纠缠。  
> 2. 在设计 **阶段一 `01-2.3`（Checkpoint/Resume）** 和 **`01-5.3`（Tool 幂等/重试）** 时，会直接依赖 `csFoundation` 的数据库事务与幂等知识，后续在 **阶段三（`03-3.1/3.2`）** 再系统升华为分布式 Saga/Outbox 与账务级状态机。  
> 3. **阶段五（`05-4.x` AI Coding Engineering）** 虽然归在第五阶段做系统总结，但从第一阶段写项目设计文档、ADR 和测试开始就可以日常实战应用。

---

## 阶段一：AI Agent 系统架构与 Runtime（优先主线）

> **当前进度**：`01` 模块已完成 `6 / 20`（`30.00%`），全局总进度 `6 / 78`（`7.69%`）。其中 `1.1`～`1.2` 与第 2 章核心 `P0`（`2.1`～`2.4`）已全部完成，下一步进入 `01-3.1`（Planning 模式）与 `01-4.1`～`4.3`（Context Engineering）。

- **目标**：摆脱只会调框架 API 的阶段，掌握设计生产级 Agent Runtime、状态机、预算防护、Context/Memory、MCP 工具体系与安全沙箱的能力。
- **核心顺序**：
  1. `01-1.1`～`1.2`（Agent 整体架构、Gateway/Runtime/Tool Server 边界）→ 联动 `03-5.1`（跨语言 API 契约）
  2. `01-2.1`～`2.4`（生命周期、State Machine、预算/防死循环、Checkpoint/Resume、并发任务调度）
  3. `01-3.1`（ReAct / Plan-and-Execute / Reflection）→ `01-4.1`～`4.3`（Context 装配/压缩、长短期 Memory、多租户隔离）
  4. `01-5.1`～`5.3`（Tool Schema、MCP 架构、幂等/超时/沙箱/HITL）→ `01-6.1`～`6.3`（Prompt Injection 防御、零信任权限、沙箱审计）
  5. 补齐 `P1` 扩展：`01-1.3`、`2.5`、`3.2`、`3.3`（Multi-Agent 协作与何时不用 Multi-Agent）。
- **对应项目里程碑**：[PROJECT-ROADMAP](./PROJECT-ROADMAP.md) 步骤 1～10（需求与 NFR → 架构与数据模型 → Gateway/Runtime/MCP/Memory/Checkpoint/HITL 落地）。

---

## 阶段二：LLMOps 与 Agent 质量工程

- **目标**：让非确定性的 Agent 系统变得可评估、可追踪、可降级、成本可控。
- **核心顺序**：
  1. `02-1.1`～`1.3`（模型抽象、大小模型路由、Fallback/限流/超时）
  2. `02-4.1`～`4.2`（LLM Tracing、`TaskId` vs `TraceId`、TTFT/TPOT/Cost per Task）
  3. `02-3.1`～`3.3`（Golden Dataset、Deterministic Graders + LLM-as-a-Judge + Trajectory Eval）
  4. `02-5.1`～`5.3`（Token 预算、Prompt/Semantic Cache、降级策略）→ `02-6.1`～`6.2`（故障分类与评估驱动改进）
  5. 补齐 `P1`：`02-2.1`～`2.2`（Prompt 版本化、实验与回归）。
- **对应项目里程碑**：[PROJECT-ROADMAP](./PROJECT-ROADMAP.md) 步骤 11～13（Agent Eval + Observability + Token 成本控制）。

---

## 阶段三：高级后端架构与系统设计

- **目标**：把 Java 后端经验升维为可支撑高并发 Gateway、强一致交易/多租户 SaaS 与复杂业务状态机的系统架构能力。
- **核心顺序**：
  1. `03-1.1`～`1.2`（六边形架构、DDD 限界上下文/聚合/CQRS）→ `03-6.1`～`6.2`（系统设计方法论与 ADR）
  2. `03-2.1`～`2.3`（高并发网关、多级缓存/热点治理、异步削峰与跨层背压）
  3. `03-3.1`～`3.2`（Saga/Outbox 最终一致性、幂等、分布式锁与任务调度）
  4. `03-4.1`～`4.3`（订单/支付/退款/账务一致性、多租户 SaaS 与权限系统）
  5. 补齐 `P1`：`03-1.3`、`3.3`、`5.2`、`5.3`（模块化单体 vs 微服务、契约测试、Deadline/Cancellation 传播）。
- **对应项目里程碑**：加固项目 Gateway 的多租户鉴权、高并发限流背压、配额扣减账务一致性与接口契约测试。

---

## 阶段四：云原生与生产环境工程

- **目标**：具备将 Java + Python + DB + Redis + MCP 混合架构完整部署上线、压测、监控并排查线上故障的能力。
- **核心顺序**：
  1. `04-1.2` + `1.1`（容器安全与资源限制、Docker 镜像分层与网络）
  2. `04-2.1`～`2.3`（K8s 核心架构、Deployment/StatefulSet、HPA/Probe、滚动更新与回滚）
  3. `04-3.2` + `3.1`（Canary/Blue-Green 灰度回滚、CI/CD 制品一致性与 GitOps）
  4. `04-4.1`～`4.3`（OpenTelemetry 三支柱、Prometheus/Grafana、SLI/SLO/Error Budget）
  5. `04-5.1`～`5.3`（容量规划、压测、混沌工程、OOM/Profiling 与生产排障 SOP）→ 按需了解 `04-6.1`～`6.2`（云基础设施与 FinOps）。
- **对应项目里程碑**：[PROJECT-ROADMAP](./PROJECT-ROADMAP.md) 步骤 14～17（Docker 化 → K8s 部署 → 压测与容量规划 → 故障注入与恢复）。

---

## 阶段五：工程设计与技术决策能力

- **目标**：沉淀高级工程师/架构师的通用决策模型与 AI 时代研发工程化能力。
- **核心顺序**：
  1. `05-1.1`～`1.3`（复杂需求拆解、克制使用设计模式、可扩展/可测试架构）
  2. `05-2.1`～`2.3`（多维技术选型 Trade-off、技术债管理、ADR 编写与架构评审）
  3. `05-3.1`～`3.2`（Code Review、重构与分层测试门禁）
  4. `05-4.1`～`4.3`（AI Coding Context Engineering、AI 辅助设计/测试/重构、安全边界与 HITL Review）。
- **对应项目里程碑**：[PROJECT-ROADMAP](./PROJECT-ROADMAP.md) 步骤 18（平台全链路架构复盘、ADR 归档与优化路线）。
