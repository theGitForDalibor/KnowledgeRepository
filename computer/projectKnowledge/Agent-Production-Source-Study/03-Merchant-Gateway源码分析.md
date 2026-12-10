# 03 - Merchant-Gateway 深度源码分析

## 一、模块划分与工程全景

`merchant-gateway` 是基于 **Java 21** 与 **Spring Boot 3.x** 构建的生产级业务网关与工具聚合系统。它既承担着面向端侧 IM 的流量接入、风控过滤、协议编排与结果下发，又内嵌了面向 Python Agent 的标准 **MCP (Model Context Protocol) Server**。

### 1. 核心包结构及其职责

| 包名 (`com.autohome.skillengine`) | 核心职责 | 代表性类 |
|---|---|---|
| `controller` | Web 接入层，包含 IM 回调、通用 HTTP 接口 | `ImCallbackController`, `CarParamConfigController` |
| `controller.tool` | 工具与内嵌 MCP 服务端暴露层 | `ToolMcpController`, `StorePriceToolController` |
| `callback` | IM 回调总流程编排器及辅助模块 | `CallbackOrchestrator` |
| `callback.checker` | 前置校验与熔断检查器 | `EarlyExitChecker`, `SourceIgnoreChecker` |
| `callback.executor` | 回调流程具体执行单元与消息构建器 | `DialogueChatReqParser`, `ReplyDispatcher`, `AiReplyMessageBuilder` |
| `callback.context` | 会话状态机、事件记录器与上下文缓存 | `SessionContextManager`, `ConversationStateService` |
| `intent` | 意图识别前置守卫与上下文增强 | `IntentRouteGuard`, `ConversationContext` |
| `client` | 外部系统客户端 (IM 平台、文本风控、钉钉告警) | `ImMessageClient`, `TextAntispamClient`, `DingTalkAlertClient` |
| `thirdparty.client` | 异构通信客户端 (调用 Python Agent 流式接口) | `ThinkingStreamChatClient` |
| `service` | 核心业务领域服务与 MCP 协议动态解析引擎 | `ToolMcpService`, `ChatMessageService`, `AgentMerchantService` |
| `trace` / `observability` | 全链路追踪、AOP 切面与指标观测 | `DialogueRoundTraceService`, `AgentObserved` |

---

## 二、核心编排中枢：`CallbackOrchestrator` 深度剖析

`CallbackOrchestrator` 是整个网关最核心的类（代码位于 `com.autohome.skillengine.callback.CallbackOrchestrator`，全文 1043 行）。其设计严格遵循**组合而非继承**与**职责分离**原则，将回调全生命周期的 10 余个子步骤有序串联。

### 1. 编排流水线核心步骤拆解

```mermaid
flowchart TD
    Start["收到 ImCallbackRequest"] --> Step1["1. 来源检查 (sourceIgnoreChecker)"]
    Step1 -->|忽略| Exit1["返回 notSendButSuccess"]
    Step1 -->|正常| Step2["2. 请求标准化 (dialogueChatReqParser)"]
    Step2 --> Step3["3. 初始化会话上下文 (userMessageRecorder)"]
    Step3 --> Step4["4. 用户输入内容风控 (textAntispamClient)"]
    Step4 -->|命中违规| Exit2["记录风控事件并直接返回固定话术"]
    Step4 -->|正常| Step5["5. 早期退出检查 (人工接管/免打扰)"]
    Step5 -->|需退出| Exit3["返回 notSendButSuccess"]
    Step5 -->|继续| Step6["6. 消息路由分发 (messageRouteOrchestrator)"]
    Step6 -->|转发外部| Exit4["记录转发信息，返回成功"]
    Step6 -->|走本地Agent| Step7["7. 意图守卫前置决策 (intentRouteGuard)"]
    
    Step7 -->|欢迎卡/Mock直出| FastReply["跳过思维链，直接构建出卡结果"]
    Step7 -->|走大模型对话| ThinkingPath["8. 异步启动思维链流式调用 (callThinkingStreamAsync)"]
    
    ThinkingPath --> Step9["9. 等待思维链流结束 (awaitThinkingResponse)"]
    FastReply --> Step10
    Step9 --> Step10["10. AI 回复内容安全二次风控"]
    Step10 --> Step11["11. 会话上下文同步 (MySQL归档 + Redis缓存)"]
    Step11 --> Step12["12. 保证时序：下发完成态思考 (sendCompletedThinkBeforeReply)"]
    Step12 --> Step13["13. 延迟 300ms 避免乱序"]
    Step13 --> Step14["14. 下发最终回答与卡片 (replyDispatcher.dispatchReply)"]
    Step14 --> End["流程结束"]
```

### 2. 编排器中的核心工程设计亮点
1. **多级防御性编程**：在每一个关键分支（风控拦截、第三方转发、意图直出）均设计了对应的 Early-Return 逻辑，最大限度降低不必要的长链路调用开销。
2. **上下文自动丰富 (`enrichDefaultVehicleInterestContent`)**：
   当用户在端上通过商品卡片进入聊天时，默认发送的文本通常只是固定的“我对这辆车感兴趣，给我介绍一下”。如果直接传给大模型，由于提示词缺失具体车型，往往会导致大模型回答出现幻觉或反问。网关在此自动查询商品库与车型库，将具体车款（如 `【2026款 2.0T 尊贵型】`）注入消息文本，极大提升了模型生成的上下文精准度。

---

## 三、内嵌 MCP Server 架构实现 (`ToolMcpService` & `ToolMcpController`)

在传统认知中，网关往往只作为 RPC 调用的客户端。而在本项目中，**网关通过实现标准 Model Context Protocol (MCP 2025-06-18) 协议，摇身一变成为了 Python Agent 的内嵌 MCP Server！**

### 1. 控制器接口定义 (`ToolMcpController`)
- **源码文件**：`com.autohome.skillengine.controller.tool.ToolMcpController` (行 24-72)
- 暴露单一统一入口 `POST /api/tools/mcp`，支持标准 JSON-RPC 2.0 方法分发：

```java
// ToolMcpController.java 行 46-53
return switch (request.getMethod()) {
    case "initialize" -> McpResponse.success(request.getId(), toolMcpService.initialize());
    case "notifications/initialized" -> McpResponse.success(request.getId(), Map.of());
    case "tools/list" -> McpResponse.success(request.getId(), toolMcpService.listTools(activeGroup));
    case "tools/call" -> handleToolCall(request, token, activeGroup);
    default -> McpResponse.error(request.getId(), -32601, "不支持的MCP方法: " + request.getMethod());
};
```

### 2. 动态扫描与 Schema 自动生成 (`ToolMcpService`)
- **源码文件**：`com.autohome.skillengine.service.ToolMcpService` (全文 810 行)
- **核心实现原理**：
  1. **Spring 上下文扫描**：启动时扫描容器中所有带有自定义注解 `@McpTool` 的 Controller 和 Service 方法。
  2. **Javadoc 动态读取**：通过工具类 `JavaSourceCommentReader`，在运行时直接读取 Java 源码中的注释，将其作为 MCP 工具的参数描述（`description`），免去了开发者重复编写 Swagger/OpenAPI 注解的繁琐。
  3. **反射构建 JSON Schema**：递归解析入参 DTO 的属性类型（String, Integer, List, 自定义对象），生成符合 JSON Schema 标准的 `inputSchema` 和 `outputSchema`。
  4. **分组与权限隔离**：支持 `groups = {McpTool.BUY_CAR_AGENT_GROUP}`，允许不同的 Agent（买车助手/卖车助手/用车助手）只加载自身权限范围内的工具子集。

### 3. 工具动态调用与参数校验
当 Python 触发 `tools/call` 时：
```java
// ToolMcpService.java 中执行反射调用
Object bean = definition.bean();
Method method = definition.method();
// 利用 Jackson 将 Map 转换为目标 DTO
Object requestArg = objectMapper.convertValue(arguments, definition.targetParamType());
// 执行 JSR-303 参数校验 (Validator)
Set<ConstraintViolation<Object>> violations = validator.validate(requestArg);
if (!violations.isEmpty()) {
    return McpResponse.error(id, -32602, "参数校验失败: " + buildViolationMessage(violations));
}
// 反射执行业务方法并包装为 CallToolResult
Object result = method.invoke(bean, requestArg);
return McpResponse.success(id, buildMcpContentResult(result));
```

---

## 四、思维链流式客户端 (`ThinkingStreamChatClient`) 深度实现

`ThinkingStreamChatClient` 负责与 Python Agent 保持长连接，并将复杂的中间执行过程平滑映射为 IM 平台能够理解的交互事件。

### 1. 过滤重复心跳的“进度指纹”算法
上游 Python 在长时间等待时会每隔 10s 发送心跳文案，或者连续多个小工具命中同一映射词。为了防止 IM 端频繁收到相同通知导致界面闪烁，网关设计了**进度指纹去重算法**：

```java
// ThinkingStreamChatClient.java 行 304-321
static String buildProgressFingerprint(JsonNode eventNode) {
    if (eventNode == null) return null;
    StringBuilder sb = new StringBuilder();
    for (JsonNode item : eventNode.path("content")) {
        JsonNode msgNode = item.path("msg");
        if (sb.length() > 0) sb.append(';');
        sb.append(extractStepField(msgNode, "id"))
          .append('|')
          .append(extractStepField(msgNode, "status"))
          .append('|')
          .append(extractStepField(msgNode, "text"));
    }
    return sb.length() == 0 ? null : sb.toString();
}
```
*实现逻辑*：将当前事件中的 `id`、`status` 与 `text` 组合为唯一指纹串。若与上一条一致，则通过 `continue` 丢弃，不再重复调用 IM 发送接口。

### 2. 完成态思考（`completed`）的暂存与分阶段下发
在流式消费过程中，如果读到 `status == "completed"` 的事件，网关**刻意不在长连接中实时透传**，而是暂存至 `lastCompletedEventData`。其深层工程原因在于：
**HTTP 长连接与底层 IM 消息队列的物理传输延迟存在网络抖动差异。若流式刚结束就推送 completed，而随后主线程推送的正式回答消息因网络快于或慢于前者到达，端上极易发生“已完成思考”掉在“正式回答”下方的严重 UI 倒挂。**
暂存后，由编排器在正式回答发送前显式控制时序，完美规避了这一痛点。

---

## 五、消息结果组装与分发 (`ReplyDispatcher` & `AiReplyMessageBuilder`)

- **源码位置**：`com.autohome.skillengine.callback.executor.AiReplyMessageBuilder`
- **协议转换核心**：
  Java 网关最终下发给端上的是一个包含了多个阶段的符合消息结构体 `AiReplyMsg`。
  - 文本阶段：转化为 `stage: "response"`，类型 `type: "text"`。
  - 卡片阶段：转化为 `stage: "card"`，类型 `type: "card"`，其内部内容是一段标准化的 JSON 字符串。
  - 标识属性：在消息的 `extra.replySource` 中注入当前商户配置的 AI 标识（例如名称：“AI 销售顾问”、文本颜色与背景气泡色），端侧 IM 收到后能够自动在消息气泡上方渲染出官方 AI 认证徽章。
