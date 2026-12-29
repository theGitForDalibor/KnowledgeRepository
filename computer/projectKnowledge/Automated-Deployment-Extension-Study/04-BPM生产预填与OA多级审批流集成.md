# 04 - BPM 生产预填与 OA 多级审批流集成

> **核心源码**：`production-forms.mjs`、`production-form-page.mjs`、`requirement-picker.mjs`、`form-guards.mjs`、`engine/production.mjs`、`engine/approval.mjs`

---

## 一、 生产环境半自动护栏与版本递增规则

1. **强制半自动模式**：生产发布默认且强制为 `semi`（半自动）。`canRunProduction(batch)` 要求批次下所有生产任务均满足 `status === 'awaiting_run'`、`!stopRequested`、`approval.state === 'approved'` 且拥有合法 `orderCode`，才允许用户在工作台点击“运行本批生产发布”。
2. **当前版本 +1 规则（`nextProductionVersion`）**：
   - 使用正则 `/^(.*?)(\d+)$/` 拆分版本号前缀与末尾数字，通过 `BigInt` 加 `1n` 并 `padStart` 保留前导零（例如 `1.9.4 -> 1.9.5`、`1.0.09 -> 1.0.10`）。
   - 支持用户在预填单中手填尚未使用的目标版本；格式校验不通过或已被占用时明确拦截，不私自替换为其他建议版本。

---

## 二、 BPM 官方表单页注入与一次性安全保存

`production-forms.mjs` 通过后台创建/管理 `bpm.corpautohome.com/formVersion.html` 标签页，实现官方表单的自动预填与后台提交：

1. **双世界隔离与 `nonce` 通信**：
   - 仅当官方页加载完成且当前账号与工作台一致时，向页面 `MAIN` world 注入 `installProductionBridge`（携带一次性 `nonce`）和 `productionFormPage`。
   - 页面回传的所有 `AO_BPM` 消息必须通过 `trustedForm(sender, ctx, message.nonce)` 校验 `tabId`、`frameId === 0`、`nonce` 及精确 URL（`officialFormUrl`）。
2. **单次点击刷新并保存草稿**：
   - 用户点击“保存预填单”时，`production-forms.mjs` 先 `snapshot` 读取表单内容，调用 `refreshAutomaticDraft` 实时复核平台最新构建方案；若有变更则原地 `refreshPlan` 更新版本方案并保留用户填写的业务描述、负责人与需求列表，再校验 `selectedBinding` 一致性后生成一次性 `token` 存入内存 `drafts`（有效期 30 分钟）。
3. **需求分页选择器（`requirement-picker.mjs`）**：
   - 针对候选需求较多（如上百条）的场景，前端每页仅渲染 10 条，支持按需求 ID（含 `#` 前缀）或名称片段搜索及跨页勾选，草稿仅持久化实际勾选项（`cleanApplication` 限制最多 500 条）。
4. **后台提交与不可重发边界**：
   - 构建完成后，后台无感打开官方表单页执行 `snapshot` -> `validateSubmission` -> `beforeSend()` -> `canSendNow()`，标记 `ctx.claimed = true` 后在官方页面上下文执行 `networkSubmit`（保留官方 Origin 的 Cookie 与 CSRF/JWT 头），发送后无论成功或 503 超时均锁定，绝不自动重发。

---

## 三、 OA 多级审批流解析（`engine/approval.mjs`）

插件通过 `platform.mjs` 的 `readWorkflow` 请求 OA 流程中心预览接口（`POST https://oa.corpautohome.com/BPM/PreviewManage/Preview/GetWorkFlowMapPreview`，`credentials: 'include'`），由 `assessWorkflow(orderCode, payload)` 解析多级审批状态：

1. **边界节点识别**：
   - 过滤掉 `ActivityName === '申请人'` 以及后置节点 `上线成功确认`（`postRelease`），仅评估发布前审批门禁（`gates`）。
   - **防止前缀误放行**：必须同时看到 `上线成功确认` 边界节点存在且处于 `ing` 状态或 `ProcessState === 'Finished'`，且所有前置 `gates` 均处于 `Approve`/`AddApprove`，才判定为 `approved`——防止条件分支尚未展开时因前面节点已通过而提前放行。
2. **当前审批人精准提取（`currentReviewers`）**：
   - 仅提取 `Operate === 'ing' || Operate === 'Add'` 的当前激活节点中的 `ApproveName` / `ProxyName`。
   - 过滤掉“人员待同步”、“人员待平台同步”、“待同步”、“undefined”、“null”等无效占位字符串。
3. **签名去重通知**：`batch.mjs` 对所有 `awaiting_approval` 任务的 `(taskId, orderCode, reviewers)` 排序后生成 `applicationNoticeSignature`；只有当有效审批人集合发生变化时才触发一次 `stage: 'application'` 提醒，避免后续节点补全或轮询重复弹窗。
