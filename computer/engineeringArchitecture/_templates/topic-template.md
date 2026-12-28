# 统一知识主题文档模板（Engineering Architecture）

> **使用说明**：进入具体主题学习时，复制本模板到对应模块目录，按 `序号-主题.md` 命名。  
> **裁剪原则**：S 级主题尽量覆盖完整深度；A 级聚焦机制、选型与常见陷阱；B 级保留定位、核心特点与适用场景即可。

---

```markdown
---
title: <主题名称>
domain: <01-agent-architecture-runtime | 02-llmops-agent-evaluation | 03-advanced-backend-system-design | 04-cloud-native-production-engineering | 05-engineering-design-decisions>
priority: <P0 | P1 | P2>
depth: <S | A | B>
status: 未学习 # 未学习 | 学习中 | 已理解 | 已掌握 | 待复习
cs_prerequisites: [] # 引用 ../csFoundation/... 中的前置知识点
updated: YYYY-MM-DD
---

# <主题名称>

## 1. 学习目标
<!-- 学完本节后应具备什么设计、选型或排障能力？ -->

## 2. 前置知识（来自 `csFoundation`）
<!-- 直接链接 csFoundation 中的理论依据，不在本文重复展开基础原理 -->
- 

## 3. 核心概念
<!-- 界定 2~5 个核心概念与职责边界 -->

## 4. 底层工作机制
<!-- 内部状态流转、协议交互、调度或存储机制 -->

## 5. 架构设计与实现原理
<!-- 建议附架构图、时序图或状态机（Mermaid） -->

## 6. 工程应用场景
<!-- 在高并发后端或生产级 AI Agent 平台中的真实落地场景 -->

## 7. 方案对比与技术取舍
<!-- 明确各方案的适用边界、性能/成本/复杂度 Trade-off -->

## 8. 常见错误认知
<!-- 区分容易混淆的概念或常见反模式 -->

## 9. 异常边界
<!-- 超时、部分失败、并发竞争、资源耗尽或版本演进时的兜底设计 -->

## 10. 与 Java 后端及 Agent 工程的联系
<!-- 明确 Java Gateway 与 Python Agent Runtime 的职责边界与协同方式 -->

## 11. 需要掌握的能力
- [ ] 

## 12. 自测题
<!-- 2~4 道场景判断或选择/简答题，用于验收理解 -->
1. 
2. 

## 13. 参考资料与版本边界
<!-- 标注“稳定底层原理” vs “当前框架/规范版本实现” -->
- 
```
