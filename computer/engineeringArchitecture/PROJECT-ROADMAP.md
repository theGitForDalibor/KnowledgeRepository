# 综合项目路线（Project Roadmap）

> **项目名称**：**多租户生产级 AI Agent 平台（Multi-Tenant Production AI Agent Platform）**  
> **项目目录**：[`./projects/multi-tenant-agent-platform/`](./projects/multi-tenant-agent-platform/README.md)  
> **核心原则**：先设计、再实现、再验证；不追求一次性写完所有代码，而是伴随五大理论模块逐步演进、产出真实工程交付物。

---

## 一、参考技术架构

```text
Client (Web / CLI)
   │  HTTP / SSE (携带 Token, Idempotency-Key, Last-Event-ID)
   ▼
Java / Spring Boot / Netty Gateway
   │  鉴权、多租户上下文、限流背压、幂等控制、Task 生命周期管理
   ├──► PostgreSQL (业务状态 / Task State / Checkpoint / 账务配额 / 审计)
   ├──► Redis (会话缓存 / SSE 事件流缓冲 / 分布式锁 / 限流计数)
   │
   │  gRPC / Protobuf (传递 TraceId, TaskId, TenantId, Remaining Deadline)
   ▼
Python / FastAPI / asyncio / LangGraph Agent Runtime
   │  Reasoning Loop、预算控制、Context 装配、Model Routing、HITL 中断
   ├──► LLM Provider (Multi-Model Router + Fallback)
   └──► MCP Tool Server (Sandboxed Tool Execution + Schema Validation)

观测与交付支撑：Docker / Kubernetes + OpenTelemetry / Prometheus / Grafana
```

---

## 二、18 步分阶段演进与交付物规划

| 阶段 | 步数 | 演进任务 | 关联知识模块 | 核心交付物（放入 `projects/multi-tenant-agent-platform/`） | 状态 |
| :---: | :---: | :--- | :--- | :--- | :---: |
| **Phase A：设计底座** | 1 | 需求分析与非功能性需求定义（TTFT/TPOT/SLA/成本/租户隔离） | `03-6.1`, `01-1.1` | `requirements/01-prd-and-nfr.md` | 未开始 |
| | 2 | 系统总体架构设计与 Java/Python 职责边界划分 | `01-1.1`～`1.2`, `03-1.1` | `architecture/01-system-architecture.md` + 核心 ADR | 未开始 |
| | 3 | 数据模型与 Agent Task / HITL 状态机设计 | `01-2.1`, `03-6.1` | `design/01-data-model-and-state-machine.md` | 未开始 |
| **Phase B：核心执行链路** | 4 | Java Gateway 实现（鉴权、SSE 流式转发、限流与背压） | `03-2.1`～`2.3`, `03-5.1` | `design/02-gateway-api-contract.md` + Gateway 实现 | 未开始 |
| | 5 | Python Agent Runtime 实现（`asyncio` 执行器、预算与防死循环） | `01-2.1`～`2.4` | `design/03-runtime-execution-design.md` + Runtime 实现 | 未开始 |
| | 6 | Tool / MCP 执行体系（Registry、Schema 校验、幂等、超时、沙箱） | `01-5.1`～`5.3`, `01-6.2` | `design/04-mcp-tool-governance.md` + MCP Server | 未开始 |
| | 7 | Memory / Context 管理（装配、压缩、长期记忆与安全边界） | `01-4.1`～`4.3` | `design/05-context-and-memory-design.md` | 未开始 |
| | 8 | 多租户与权限系统（租户上下文透传、工具权限、数据隔离） | `01-4.3`, `01-6.2`, `03-4.3` | `design/06-multi-tenant-isolation-and-rbac.md` | 未开始 |
| | 9 | 任务持久化、Checkpoint 与断点/崩溃恢复 | `01-2.3`, `03-3.1`～`3.2` | `design/07-checkpoint-and-recovery.md` | 未开始 |
| | 10 | HITL 审批体系（暂停挂起、人工确认、安全继续执行） | `01-2.3`, `01-5.3`, `01-6.2` | `design/08-hitl-approval-workflow.md` | 未开始 |
| **Phase C：LLMOps 闭环** | 11 | Agent Evaluation 体系（Golden Dataset + Graders + Judge） | `02-3.1`～`3.3` | `testing/01-agent-eval-suite-and-report.md` | 未开始 |
| | 12 | Observability 体系（OTel Tracing、`TaskId`/`TraceId`、指标大盘） | `02-4.1`～`4.2`, `04-4.1`～`4.2` | `operations/01-observability-and-dashboards.md` | 未开始 |
| | 13 | Token 成本控制（大小模型路由、租户配额、语义/Prompt 缓存、降级） | `02-1.2`, `02-5.1`～`5.3` | `design/09-token-budget-and-cost-control.md` | 未开始 |
| **Phase D：云原生与生产验证** | 14 | Docker 容器化与安全加固（多阶段构建、非 root、Resource Limits） | `04-1.1`～`1.2` | `operations/02-dockerization-and-security.md` | 未开始 |
| | 15 | Kubernetes 部署与灰度发布（Deployment、HPA、Probe、Canary） | `04-2.1`～`2.3`, `04-3.2` | `operations/03-k8s-deployment-and-canary.md` | 未开始 |
| | 16 | 压测与容量规划（SSE 并发连接、Runtime 队列、DB 连接池瓶颈） | `04-5.1`～`5.2`, `03-2.3` | `testing/02-load-test-and-capacity-report.md` | 未开始 |
| | 17 | 故障注入与恢复演练（LLM 超时、MCP 挂起、Redis/Pod 故障） | `04-5.1`, `04-5.3`, `02-6.1` | `operations/04-chaos-and-incident-drill.md` | 未开始 |
| **Phase E：复盘收束** | 18 | 全链路架构复盘、技术债梳理与优化路线 | `05-1`～`05-4` | `architecture/02-architecture-retrospective.md` + 复盘 ADR | 未开始 |
