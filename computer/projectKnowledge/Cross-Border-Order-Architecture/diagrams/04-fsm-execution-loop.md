# 图表 04：状态机任务步进主循环与分布式锁控制流

> 本图表对应状态机单任务执行循环流程图（已做结构化梳理）。

```mermaid
flowchart TD
    classDef startend fill:#eceff1,stroke:#455a64,stroke-width:2px;
    classDef proc fill:#e3f2fd,stroke:#1565c0,stroke-width:1px;
    classDef cond fill:#fff9c4,stroke:#fbc02d,stroke-width:1px;
    classDef unlock fill:#ffebee,stroke:#c62828,stroke-width:1px;

    START(["开始任务"]):::startend --> LOCK["锁定任务 (分布式加锁)"]:::proc
    LOCK --> GET_CFG["获取流程配置"]:::proc
    GET_CFG --> GET_STEP["获取当前处理步骤"]:::proc
    GET_STEP --> EXEC_STEP["执行步骤逻辑"]:::proc

    EXEC_STEP --> IS_OK{"是否执行成功？"}:::cond

    %% 失败路径：释放缓存与数据库锁后退出，等待定时任务重捞
    IS_OK -- "否" --> UNLOCK_CACHE["缓存 key 解锁"]:::unlock
    UNLOCK_CACHE --> UNLOCK_DB["数据库解锁"]:::unlock
    UNLOCK_DB --> END_FAIL(["结束 (异常退出)"]):::startend

    %% 成功路径：检查快照变更 -> 完成当前任务 -> 派生 nextStep -> 迭代执行
    IS_OK -- "是" --> GET_NEXT["获取配置的 nextStep 列表"]:::proc
    GET_NEXT --> IS_MOD{"订单是否被修改？"}:::cond

    IS_MOD -- "是" --> GEN_SNAP["生成订单快照"]:::proc
    GEN_SNAP --> UPD_DONE["更新任务状态: 完成"]:::proc
    IS_MOD -- "否" --> UPD_DONE

    UPD_DONE --> INS_NEXT["将 nextStep 列表插入到任务列表中"]:::proc
    INS_NEXT --> SAVE_SNAP["如果生成了订单快照，则保存"]:::proc
    SAVE_SNAP --> HAS_NEXT{"是否存在 NextStep 列表？"}:::cond

    HAS_NEXT -- "是" --> EXEC_NEXT["执行 NextStep 任务列表"]:::proc
    EXEC_NEXT -->|"循环步进"| LOCK

    HAS_NEXT -- "否" --> END_OK(["结束 (流程完结)"]):::startend
```
