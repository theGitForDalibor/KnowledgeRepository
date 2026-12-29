# 05 - 跨平台 Native Messaging 强置顶通知架构

> **核心源码**：`notifications.mjs`、`notice-preparation.mjs`、`notice-window.mjs`、`auto-top/mac-notice.js`、`auto-top/mac-host`、`auto-top/Install-macOS.command`

---

## 一、 为什么需要“预加载 + 独立弹窗 + Native Messaging”？

Chrome 扩展的系统通知（`chrome.notifications`）受操作系统勿扰模式和通知中心权限限制，容易被忽略；而普通浏览器弹窗（`chrome.windows.create({ type: 'popup' })`）在用户切换到 IDE、终端或全屏应用后会被压在底层。为此，该项目设计了三层互补的提醒体系：

1. **非活动标签页预加载（`notice-preparation.mjs`）**：
   - 弹窗内容先在最近使用的普通窗口（非无痕窗口）中创建一个非活动标签页（`active: false`）加载 `ui/notice.html`，通过 `chrome.storage.session` 传递脱敏后的精简载荷 `aoNoticePreparation`。
   - 页面就绪后发送 `completionPrepared`，由 `service-worker.mjs` 通过 `chrome.runtime.getContexts({ documentIds })` 核对精确的 `tabId`（解决预加载阶段部分消息缺少 `sender.tab` 的问题），再将该标签页移入独立弹窗窗口，消除新建弹窗时的白屏加载过程。
   - 若 3 秒超时或无普通窗口可用，自动降级为直接打开独立弹窗，保证提醒不丢失。
2. **多批次聚合窗口**：多个批次的审批提醒、Pending 预警和结束结果共用同一个提醒窗口，按时间倒序展示，避免桌面弹窗泛滥。

---

## 二、 跨平台 Native Messaging 置顶实现

扩展通过 `chrome.runtime.connectNative('com.ao_technology.release_notice')` 与本机注册的 Host 通信，**权限边界极小**（不传登录凭证、不发网络请求、不执行发布操作）：

| 平台 | 宿主实现 | 置顶与交互原理 |
| :--- | :--- | :--- |
| **Windows** | `AoNoticeHost.exe` / `Install-Windows.exe` | 扩展仅发送置顶指令；EXE 展开隐藏或最小化的 Chrome 弹窗、将跑到屏幕外（多显示器/分辨率变化）的窗口拉回可用屏幕内，确认置顶后立即退出进程。 |
| **macOS** | `mac-host` -> `osascript -l JavaScript ./mac-notice.js` | 使用 macOS 自带 **JXA（JavaScript for Automation）** 引入 `ObjC.import('Cocoa')`，创建 `NSWindowStyleMaskNonactivatingPanel` 类型的 `NSPanel`，设置 `NSFloatingWindowLevel` 与 `CanJoinAllSpaces \| FullScreenAuxiliary`（可跨越全屏空间与多桌面显示且不抢占焦点）。 |

---

## 三、 macOS JXA 原生通信细节（`auto-top/mac-notice.js`）

- **Native Messaging 帧协议**：严格实现 Chrome 标准的 **4 字节小端序长度头 + UTF-8 JSON 体**，通过 `NSFileHandle` 读写标准输入输出（`frameSize` / `frameHeader`）。
- **无编译依赖**：macOS 端不需要 Xcode 编译 Swift/ObjC 二进制，仅靠系统内置 `osascript` 即可绘制完整的原生 `NSScrollView`、`NSTextField`、`NSButton` 交互面板，通过 `--remove` 参数即可清理用户目录下的注册清单（`~/Library/Application Support/Google/Chrome/NativeMessagingHosts/`）。
- **安全降级**：当本机组件未安装、目录不匹配或被企业终端策略拦截时，弹窗界面会明确提示“自动置顶未生效”，但保留普通窗口前置请求与系统横幅通知作为兜底。
