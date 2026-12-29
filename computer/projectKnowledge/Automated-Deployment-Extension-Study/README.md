# AOTO-TECH 傲之科技（Chrome MV3 自动化发布插件）源码架构研究

> **研究资产定位**：面向企业内部 A-One / BPM / OA / K8s 体系的 Chrome Manifest V3 自动化部署插件（v4.5.5）源码级深度解构。  
> **研究来源**：`D:\myProject\AutomatedDeployment` 完整工程源码（零第三方运行时依赖、原生 ESM + 跨平台 Native Messaging 组件）。  
> **核心价值**：展示如何在**无独立后端、无第三方构建框架**的纯浏览器扩展形态下，实现**10 并发批量构建、同流水线串行互斥、生产级防重发与半自动门控、K8s 双活 Pod 就绪校验、OA 多级审批实时解析及跨平台强置顶提醒**。

---

## 一、 核心架构总览

```mermaid
flowchart TB
    subgraph Browser["Google Chrome (MV3 Extension)"]
        UI["工作台 UI (ui/app.mjs · ui/index.html)"]
        SW["后台调度中心 (service-worker.mjs)"]
        Engine["核心引擎 (engine/)<br/>batch.mjs · platform.mjs · production.mjs<br/>rollout.mjs · approval.mjs"]
        Session["会话与安全 (session.mjs · security.mjs · lifecycle.mjs)"]
        Forms["BPM 表单注入 (production-forms.mjs · production-form-page.mjs)"]
        Notify["通知与预加载 (notifications.mjs · notice-preparation.mjs · notice-window.mjs)"]
        Storage[("chrome.storage.local / session")]
    end

    subgraph Native["本机置顶组件 (auto-top/)"]
        Win["Windows: AoNoticeHost.exe"]
        Mac["macOS: mac-host -> osascript(mac-notice.js / Cocoa NSPanel)"]
    end

    subgraph Internal["企业内网平台"]
        AOne["A-One / AppCenter / Pipeline-Pro"]
        Ayena["Ayena K8s 实例接口"]
        BPM["BPM 上线申请表单"]
        OA["OA 流程中心 (GetWorkFlowMapPreview)"]
    end

    UI <-->|"AO_UI RPC"| SW
    SW --> Engine
    SW --> Session
    SW --> Forms
    SW --> Notify
    Engine <--> Storage
    Forms <-->|"MAIN world 注入 & AO_BPM"| BPM
    Engine -->|"白名单 fetch + tokenId"| AOne
    Engine -->|"credentials: omit"| Ayena
    Engine -->|"credentials: include"| OA
    Notify <-->|"NativeMessaging (com.ao_technology.release_notice)"| Win
    Notify <-->|"NativeMessaging"| Mac
```

---

## 二、 文档目录与导航索引

| 文档 | 核心内容 | 重点源码范围 |
| :--- | :--- | :--- |
| **[01-MV3扩展架构与会话安全边界.md](./01-MV3扩展架构与会话安全边界.md)** | 零依赖 ESM 结构、白名单与来源校验、账号切换围栏（`fenceAccountChange`）、日志脱敏与会话复用 | `manifest.json`, `service-worker.mjs`, `security.mjs`, `session.mjs`, `lifecycle.mjs` |
| **[02-多应用并发引擎与防重发状态机.md](./02-多应用并发引擎与防重发状态机.md)** | 10 并发调度、同流水线 `lockKey` 串行锁、双 epoch 授权与发送前二次门控、中断 `attention` 恢复 | `engine/batch.mjs`, `engine/platform.mjs`, `engine/shared/controller.mjs` |
| **[03-A-One与K8s双活Pod就绪校验机制.md](./03-A-One与K8s双活Pod就绪校验机制.md)** | `deployReleaseToDocker` 绑定、`assessInstances` 容器就绪、虚拟集群双活基线校验、10 分钟 Pending 预警 | `engine/rollout.mjs`, `engine/batch.mjs`, `engine/platform.mjs` |
| **[04-BPM生产预填与OA多级审批流集成.md](./04-BPM生产预填与OA多级审批流集成.md)** | `MAIN` world 表单注入、需求分页选择器、版本号 +1（`BigInt`）、OA 审批节点与后置边界识别 | `production-forms.mjs`, `engine/production.mjs`, `engine/approval.mjs` |
| **[05-跨平台NativeMessaging强置顶通知架构.md](./05-跨平台NativeMessaging强置顶通知架构.md)** | 非活动标签页预加载防白屏、Windows 原生置顶与 macOS JXA `NSPanel` 实现、4 字节二进制帧协议 | `notifications.mjs`, `notice-preparation.mjs`, `auto-top/mac-notice.js` |
| **[06-工程亮点与技术债务复盘.md](./06-工程亮点与技术债务复盘.md)** | 工程亮点提炼、MV3 休眠与内部接口强耦合风险、未启用模块（钉钉）与代码演进建议 | `README.md`, `dingtalk.mjs`, 全局结构 |
