# 多租户生产级 AI Agent 平台（Multi-Tenant Production AI Agent Platform）

> **项目定位**：贯穿 `engineeringArchitecture` 五大学习阶段的实战工程项目。**先设计、再实现、再验证**，不追求一开始写完所有代码，而是随学习进度逐步沉淀真实交付物。  
> **全局项目路线**：见 [`../../PROJECT-ROADMAP.md`](../../PROJECT-ROADMAP.md)

---

## 一、目标技术栈与职责边界

| 组件 | 选型 | 核心职责 |
| :--- | :--- | :--- |
| **接入网关** | Java / Spring Boot / Netty | 鉴权、多租户上下文、限流背压、幂等控制、SSE 长连接转发、Task 生命周期管理 |
| **Agent Runtime** | Python / FastAPI / `asyncio` / LangGraph | Reasoning Loop、执行预算控制、Checkpoint 持久化、Context 装配、Model Routing、HITL |
| **持久层与缓存** | PostgreSQL + Redis | PG 存业务数据/Task State/Checkpoint/配额账务；Redis 存会话缓存/SSE 事件流/分布式锁 |
| **工具能力层** | MCP Tool Server | 对外提供受控业务工具与沙箱执行能力，负责 Schema 校验与权限隔离 |
| **模型与评测** | LLM Provider + Eval Suite | 多供应商适配与路由、Golden Dataset、Graders 与成本监控 |
| **交付与观测** | Docker / K8s + OTel / Prometheus / Grafana | 容器化隔离、灰度发布、全链路 Tracing（`TraceId` + `TaskId`）与压测恢复 |

---

## 二、目录结构与交付物归档规范

- [`requirements/`](./requirements/README.md) —— 需求分析、SLA/NFR 指标、多租户配额边界
- [`architecture/`](./architecture/README.md) —— 系统总体架构图、Java/Python 边界、全链路架构复盘
- [`adr/`](./adr/README.md) —— 关键架构决策记录（如选型、Checkpoint 存储、背压方案等）
- [`design/`](./design/README.md) —— 数据模型、状态机、API/gRPC 契约、MCP/Context/HITL/成本控制设计
- [`implementation/`](./implementation/README.md) —— Gateway、Runtime、MCP Server 代码或核心工程骨架索引
- [`testing/`](./testing/README.md) —— 契约测试、Agent Eval 评测集与报告、全链路压测与容量报告
- [`operations/`](./operations/README.md) —— Docker/K8s 部署清单、可观测性大盘、混沌注入与故障演练复盘
