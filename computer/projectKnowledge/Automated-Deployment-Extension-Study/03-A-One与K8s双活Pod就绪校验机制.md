# 03 - A-One 与 K8s 双活 Pod 就绪校验机制

> **核心源码**：`engine/rollout.mjs`、`engine/platform.mjs`、`engine/batch.mjs`

---

## 一、 为什么不能只看“发布接口返回成功”？

在 A-One 发布流程中，平台发布接口返回成功或作业状态完成，并不代表线上容器已经真正完成滚动更新并对外提供服务（可能存在镜像拉取慢、健康检查失败、`Pending` 卡死或双活集群只更新了一侧的情况）。因此插件在发布提交后进入 `rollingout` 阶段，持续核对**部署记录绑定**与 **Pod 实例级就绪**。

---

## 二、 部署记录绑定（`deploymentBinding`）

在读取流水线历史执行视图 `historyExecuteList` 时，`engine/rollout.mjs` 通过多重身份对齐提取本次发布对应的真实部署记录：
1. **构建与版本对齐**：匹配 `row.group?.logId === task.build?.mainlogId`、`version`、`branchName` 与 `executor`。
2. **发布作业对齐**：筛选 `jobType === 'deployReleaseToDocker'`、`status === 0`，且在指定 `attemptId` 时严格校验 `job.id === task.releaseAttempt.logId` 且不等于历史基线 `releaseBaseline?.id`。
3. **产物与环境对齐**：解析 `executeParams`，核对 `deploy_id`、`cluster_id`、`app_id`、`envId` 与 `image_tag`，防止串联到旧部署记录。
4. **虚拟集群识别**：若 `info.cluster_id !== params.cluster_id`，校验 `jobParam.profile.virtual === true`，并提取物理集群 ID（`physicalClusterId`）与主集群名称（`primaryClusterName`）。

---

## 三、 实例级就绪判定（`assessInstances`）

获取环境运行配置（`profile`、`run`、`records`）与 Pod 列表（`pods`）后，执行以下硬性校验：

1. **环境与副本基线校验**：
   - 校验 `profile.infrastructure === 'k8s'` 及 `appId`/`appName`/`profileId`/`profileName`/`profileLevel` 一致性，若发生变化直接抛出 `ROLLOUT_IDENTITY` 错误。
   - `replicas` 必须为正整数；若为虚拟集群，校验 `run.single` 必须为 `0`（双活，期望集群数 `expectedClusters = 2`）或 `1`（单活，`expectedClusters = 1`）。
2. **部署记录与镜像一致**：`record.image_tag === binding.expectedImage`、`record.id === binding.deployRecordId`。
3. **单集群 Pod 就绪条件**：
   - `pod.status === 'Running'`、`pod.deploy_id === binding.deployRecordId`、`pod.tag === binding.expectedImage`、`pod.app === "${appName}-${profileName}-${profileId}"`。
   - `pod.container_statuses` 中必须包含业务容器（`businessContainer`）且 `ready === true`，同时**所有容器**均需 `ready === true`。
   - 满足上述条件的 Pod 数量需等于总 Pod 数，且不少于 `expected`（`replicas * expectedClusters`）。
4. **虚拟集群双活校验**：
   - 按 `pod.cluster_name` 分组，校验集群总数等于 `expectedClusters`（2 个）、包含 `primaryClusterName`、每个集群 Pod 数量 `>= replicas` 且全部就绪。
   - **基线隔离（`baselineValid`）**：在 `attemptId` 模式下，校验新产生的 `deploy_id` 不在历史 `deploymentBaseline.clusterBaseline` 的旧 ID 集合中，避免把上一次发布的旧集群 Pod 误判为本次就绪。

---

## 四、 跨域 Cookie 兼容与 10 分钟 Pending 兜底预警

- **Ayena 接口去 Cookie**：在 [README.md](file:///D:/myProject/AutomatedDeployment/README.md) 4.2.4 与 `platform.mjs` 中，针对 `runtime`（`ayena-prod.openapi.corpautohome.com`）请求显式设置 `credentials: 'omit'`，只通过 URL 参数 `tokenId` 鉴权，避免浏览器强行携带跨站 Cookie 触发跨域响应失败。
- **10 分钟 Pending 超时预警**：`batch.mjs` 的 `aggregate()` 持续检查处于 `rollingout` 状态且 `clock() - task.pendingSince > 10 * 60000` ms 的任务，触发一次 `stage: 'pending'` 警报通知（置顶弹窗 + 系统通知），提醒人工介入排查，同时继续保持后台监测不中断任务。
