---
name: mv3-extension-security-and-lifecycle
domain: browser-extension
source_type: source-verified
description: "Chrome Manifest V3 企业级扩展安全边界、零依赖 ESM 架构、Service Worker 休眠恢复与跨平台强置顶通知规范。适用于内部效能工具、Web 控制台增强插件及需要安全注入目标页面的浏览器扩展；不适用于纯后端长事务编排（后者请加载 persistent-fsm-pipeline-engine）。"
version: 1.0.0
tags:
  - chrome-extension
  - manifest-v3
  - security
  - service-worker
  - native-messaging
  - zero-dependency
target_stack:
  - Chrome Manifest V3 (Chrome 120+)
  - Vanilla ES Modules (.mjs)
  - Native Messaging (Windows / macOS JXA)
---

# Skill: mv3-extension-security-and-lifecycle (MV3 扩展安全边界与生命周期治理)

## 一、Skill 基本信息

- **适用场景**：需要接入企业内部 Web 系统、复用浏览器会话、向目标页面注入脚本、并在后台持续执行轮询或跨窗口提醒的 Chrome Manifest V3 扩展。
- **不适用场景（互斥边界）**：若需构建服务端独立运行的分布式长事务状态机，请勿加载本 Skill，应使用 [persistent-fsm-pipeline-engine](../persistent-fsm-pipeline-engine/SKILL.md)。
- **解决的问题**：
  1. **权限过大与供应链风险**：滥用 `<all_urls>`、第三方打包依赖黑盒及宽松 CSP 引发的 XSS/数据泄露。
  2. **跨上下文消息伪造**：页面脚本或第三方 iframe 冒充扩展 UI/内容脚本向后台发送高危指令。
  3. **账号切换与凭证泄露**：多账号切换导致旧任务在新账号会话下误执行，或日志/弹窗中暴露 `tokenId` / `Cookie`。
  4. **Service Worker 休眠丢失上下文 & 通知被遮挡**：MV3 后台随时被浏览器回收，以及普通弹窗在全屏或切窗口后被压在底层。

---

## 二、核心工程知识

### 1. 纵深防御安全边界（Defense in Depth）

#### (1) 最小权限与严格 CSP
- `manifest.json` 的 `extension_pages` 锁定为 `script-src 'self'; object-src 'none'; base-uri 'none'`。
- `host_permissions` 精确到具体域名与路径前缀，非核心增强能力（如 `downloads`）放入 `optional_permissions`，用户拒绝时主流程必须优雅降级。

#### (2) 存储隔离与接口白名单
- 敏感会话凭证只存入 `chrome.storage.session`（浏览器生命周期），并同时对 `local` 与 `session` 调用 `setAccessLevel({ accessLevel: 'TRUSTED_CONTEXTS' })`，禁止非受信任页面上下文读取。
- 后台所有 `fetch` 必须经过统一的域名白名单校验（校验 `protocol`、`hostname` 及无内嵌 `username/password`）。
- 对特定内部接口若遇到浏览器强行携带跨站 Cookie 导致 CORS 报错时，显式设置 `credentials: 'omit'` 并使用显式 Token 鉴权。

#### (3) 双重身份与消息来源校验
```javascript
// 1. 扩展内部 UI 页面来源校验（防第三方页面/iframe 伪造）
export function trustedUi(sender, origin, allowedPaths = ['/ui/index.html']) {
  try {
    const u = new URL(sender.url);
    return (
      sender.id === new URL(origin).hostname &&
      (sender.frameId === undefined || sender.frameId === 0) &&
      u.protocol === 'chrome-extension:' &&
      u.host === new URL(origin).host &&
      allowedPaths.includes(u.pathname)
    );
  } catch {
    return false;
  }
}

// 2. 注入目标网页（MAIN world）的表单桥接校验（绑定 tabId + 顶级帧 + 一次性 nonce）
export function trustedInjectedPage(sender, ctx, nonce, isExpectedUrl) {
  return (
    !!ctx &&
    !ctx.done &&
    ctx.tabId === sender.tab?.id &&
    sender.frameId === 0 &&
    ctx.nonce === nonce &&
    isExpectedUrl(sender.url)
  );
}
```
- **不同 UI 页面分权**：主工作台页面与弹窗提醒页面（如 `notice.html`）必须按路径隔离可调用的 RPC 方法白名单，弹窗页不得拥有触发业务写操作的权限。

#### (4) 错误日志自动脱敏
所有抛出到 UI、通知弹窗或本地日志的异常，必须经过统一脱敏管道：
```javascript
export const cleanError = error =>
  String(error?.message || error || '操作未完成，请核对平台')
    .replace(/tokenId_[\w-]+/gi, '[REDACTED]')
    .replace(/((?:tokenId|authorization|cookie|password)\s*[=:]\s*)[^\s&;,]+/gi, '$1[REDACTED]')
    .slice(0, 1500);
```

---

### 2. 账号切换同步熔断（Account Fencing）

在多账号场景下，若检测到页面登录账号变化或用户主动登出，**必须在第一个 `await` 之前同步撤销内存中的发送许可**：
```javascript
export function fenceAccountChange({ manager, platform, forms, onError = () => {} }) {
  platform?.clearSession();
  forms?.clear();
  // stopAll() 必须在第一个 await 前同步递增全局 epoch，立刻阻断在途异步任务发起新请求
  const pending = manager?.stopAll();
  if (pending) void pending.catch(onError);
}
```

---

### 3. Service Worker 休眠恢复与预加载防白屏通知

1. **休眠恢复**：MV3 禁止依赖常驻内存定时器维持跨休眠状态。必须使用 `chrome.alarms.create(ALARM, { periodInMinutes: 0.5 })` 周期唤醒后台，在 `onStartup` / `onAlarm` 时从 `chrome.storage.local` 重建运行态。
2. **预加载防白屏弹窗**：
   - 先在最近使用的普通非无痕窗口中创建非活动标签页（`active: false`）预渲染通知页面，通过 `chrome.storage.session` 传递脱敏载荷。
   - 若预加载页面回传消息缺少 `sender.tab`，使用 `chrome.runtime.getContexts({ documentIds: [sender.documentId] })` 核对精确 `tabId` 后再移入独立 `popup` 窗口；超时（如 3s）则清理准备页并降级直接弹窗。
3. **跨平台强置顶（Native Messaging 最小权限原则）**：
   - 本机 Host 只接收“置顶指令”或“脱敏后的展示文本”，**绝不读取登录凭证、不发网络请求、不执行业务逻辑**。
   - macOS 可直接使用系统内置 `osascript -l JavaScript`（JXA）引入 `ObjC.import('Cocoa')` 创建 `NSWindowStyleMaskNonactivatingPanel` 悬浮面板，无需编译原生二进制；Windows 使用原生 Host 展开最小化或移出屏幕的弹窗并置顶后立即退出。

---

## 三、反模式红牌预警 (Anti-Patterns)

| 反模式 | 风险后果 | 正确做法 |
| :--- | :--- | :--- |
| **将凭证或历史会话明文存在 `localStorage` / 普通 `chrome.storage.local`** | 同源脚本或未受信任上下文可窃取凭证 | 会话凭证放 `chrome.storage.session` 并设置 `TRUSTED_CONTEXTS` |
| **只校验 `sender.id === chrome.runtime.id` 就放行所有 RPC** | 任何注入页面或弹窗子页均可越权调用核心写接口 | 按 `pathname` + `frameId === 0` + 方法白名单精确鉴权 |
| **在错误堆栈中直接透传 URL 或 HTTP 请求参数** | `tokenId` 等 query 参数直接暴露在 UI Toast 或截图中 | 统一经过 `cleanError()` 正则脱敏并限制长度 |
| **Native Messaging Host 承担业务请求或持久化逻辑** | 扩大本机提权与安全审计面，企业终端策略易拦截 | Host 仅负责窗口置顶/展示，所有业务逻辑留在扩展沙箱内 |

---

## 四、Coding Agent 交付前验证清单 (Checklist)

- [ ] `manifest.json` 的 `content_security_policy` 是否禁止了 `unsafe-inline` / `unsafe-eval` 与外部脚本？
- [ ] 所有后台 `fetch` 是否经过域名白名单与协议校验？是否对需去 Cookie 的接口显式设置了 `credentials: 'omit'`？
- [ ] `chrome.storage.local` 与 `chrome.storage.session` 是否配置了 `TRUSTED_CONTEXTS`？
- [ ] `chrome.runtime.onMessage` 是否校验了 `sender.id`、`frameId === 0`、页面路径白名单与参数数量上限？
- [ ] 注入目标页面的通信是否绑定了 `tabId` 与一次性 `nonce`？
- [ ] 账号切换或登出时，是否在第一个 `await` 前同步撤销了在途任务的发送许可？
- [ ] 未安装本机置顶组件或系统通知被拒时，是否仍保留可用的降级提醒路径？
