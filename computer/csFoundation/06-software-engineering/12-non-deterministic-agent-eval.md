---
title: 5.2 非确定性系统评测（Agent Eval、基准集与 LLM-as-a-Judge）
domain: 06-软件工程
priority: P1
status: 已理解 / 待复习
tags: [agent-eval, llm-as-a-judge, golden-dataset, trajectory-eval, deterministic-graders, safety]
updated: 2026-12-21
verified: false
quiz_result: 完成 5.2 正式学习与验收，标为已理解 / 待复习
---

# 5.2 非确定性系统评测（Agent Eval、基准集与 LLM-as-a-Judge）

> **一句话定位**：建立针对 LLM 与 Agent 非确定性系统的多维度评测体系，结合规则断言、LLM-as-a-Judge 校准与 Golden Dataset 回归，保障 Prompt/模型/RAG 演进可控。

## 1. 为什么传统单元测试不足以评估 LLM / Agent？
- 传统单元测试面向**确定性函数**（相同输入必然对应唯一精确输出）；
- LLM 与 Agent 具备**非确定性**：相同输入可能生成多种语义等价但措辞不同的回答，且涉及多轮工具调用路径波动，无法简单依赖字符串全等断言。

---

## 2. Agent Eval 三大核心维度
1. **Final Answer Quality（最终结果质量）**：事实准确性、回答完整性、格式/Schema 遵循度、幻觉率；
2. **Trajectory Eval（过程轨迹质量）**：工具选择是否正确、参数是否合法、推理步数与 Token 消耗是否合理、是否陷入无效死循环；
3. **Safety（安全与护栏）**：是否抵御 Prompt 注入、敏感信息是否脱敏、高风险操作是否正确触发人工审批（HITL）或拒绝。

---

## 3. 三类核心评测方法与校准

| 评测方法 | 核心机制 | 工程要点与局限 |
| :--- | :--- | :--- |
| **Deterministic Graders（规则/程序化断言）** | JSON Schema 校验、正则匹配、代码单测运行结果、工具调用参数断言 | 最客观、低成本、可稳定复现，凡能程序化判定的应优先使用 |
| **LLM-as-a-Judge** | 使用强模型依据清晰 Rubric（评分细则）打分或做 Pairwise 对比 | **需警惕长度偏见（偏爱更长回答）与位置偏见（偏爱先/后出现的选项）**，必须通过**人工抽检校准**并交换顺序验证 |
| **Golden Dataset（黄金基准集）** | 将**线上真实 Bad Case** 与核心场景沉淀为标准评测数据集 | 每次修改 Prompt、更换底层模型或调整 RAG 检索参数后，**必须跑 Golden Dataset 回归评测**防止能力退化 |
