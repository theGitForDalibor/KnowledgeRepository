---
name: enterprise-mcp-integration
domain: ai-agent
description: "企业既有微服务（Java/Spring Boot）快速接入 Model Context Protocol (MCP) 与 Python/TS Agent 零信任调用的架构规范。涵盖基于注解的 JSON-RPC 2.0 服务端扫描、动态 Schema 鉴权剥离、场景化工具分组，以及防范双向调用分布式死锁的线程池隔离原则。"
version: 1.0.0
tags:
  - mcp
  - model-context-protocol
  - spring-boot
  - zero-trust
  - microservices
  - deadlock-prevention
target_stack:
  - Java 17+ / Spring Boot 3
  - Python 3.10+ (AgentScope / LangChain / Official MCP SDK)
  - TypeScript (MCP SDK)
---

# Skill: enterprise-mcp-integration (企业微服务 MCP 桥接与零信任工具安全体系)

## 一、Skill 基本信息

- **适用场景**：企业既有复杂后端（如 Java/Spring Boot 微服务）需要以最低成本对外暴露工具能力，供 Python/TypeScript 智能 Agent（或 Cursor、Claude Desktop 等生态工具）进行标准调用的异构架构。
- **解决的问题**：
  1. **巨额重构成本**：避免用 Python 重写已在 Java 微服务中稳定运行的库存核算、风控计算、价格引擎等核心资产。
  2. **鉴权凭证泄密与模型幻觉**：若在向大模型注册工具时将鉴权参数（如 `token`、`app_secret`）暴露在 Prompt Schema 中，大模型不仅会产生编造虚假 Token 的幻觉，还会引发安全合规红线。
  3. **工具爆炸导致模型精度下降**：单一企业系统中存在数十上百个微服务接口，全部塞入 Prompt 会导致 Context 溢出且模型选错工具。
  4. **双向互调分布式死锁**：Java 网关作为客户端调用 Python Agent，Python Agent 又反向通过 MCP HTTP 调用 Java 网关，高并发下导致容器 Worker 线程池耗尽互相等待死锁。
- **关键词**：`Model Context Protocol (MCP)`, `JSON-RPC 2.0`, `Annotation Scanner`, `Zero-Trust Schema`, `Tool Grouping`, `Deadlock Prevention`

---

## 二、核心工程知识

### 1. 为什么采用 MCP 作为跨语言协同协议？
在传统方案中，Java 与 Python 的集成通常采用自研的内部 REST 接口或 gRPC，缺点是**每次增加一个工具，AI 团队都需要在 Python 端手写一份对应的 Function Calling Schema、请求转换与错误包装代码**，双端沟通与契约同步成本极高。

MCP (Model Context Protocol) 带来了革命性的工程统一：
- **自描述契约**：工具提供方（Server）通过标准的 `tools/list` 协议直接输出 JSON Schema（包含参数名称、类型、注释要求）；
- **动态发现与即插即用**：Agent 客户端只需连接 MCP 端点，即可自动装配工具箱，实现工具的热插拔，开发效率提升数倍。

### 2. 双向拓扑与潜在分布式死锁的成因

```text
【高并发死锁链条】
并发请求涌入 (例如 200 QPS) 
  ──> Java 网关 200 个 Worker 线程全部被占用，阻塞等待 Python 返回 SSE 流 (最长挂起 120s)
  ──> Python Agent 在 ReAct 执行中反向调用 Java 网关 POST /api/tools/mcp
  ──> 该 MCP HTTP 请求打入同一个 Java 网关集群，因没有任何空闲 Worker 线程可用而排队挂起！
  ──> 双方互相阻塞等待，直至 120 秒超时全链路雪崩崩溃！
```

**工程定论**：
> **当一个服务既是调用方又是被调用方（双向 Client/Server）时，绝不能共享相同的 Servlet 容器 Worker 线程池！**

---

## 三、设计原则

1. **零信任 Schema 隔离原则 (Zero-Trust Prompt Schema)**：
   - 大模型在 Prompt 中**只应该看到与纯业务逻辑相关的参数**。系统私有凭证（如 `X-Auth-Token`、`Tenant-Id`、`Trace-Id`）必须在向大模型注册前彻底剥离，由底层网络拦截器在发起真实 HTTP 请求时自动透明注入。
2. **场景化工具分组收敛原则 (Tool Grouping)**：
   - 必须通过 `X-Mcp-Group` 或会话场景对海量工具进行子集过滤（如根据用户意图仅加载“价格计算组”或“维保组”），工具数量建议单轮收敛在 5~8 个以内，避免模型注意力分散与 Token 浪费。
3. **资源与端口物理隔离原则 (Physical Resource Isolation)**：
   - 内嵌的 MCP Server 必须配置**专用的独立线程池与独立监听端口**（或独立微服务部署），严禁与对外接收高并发流量的业务入口共享同一套线程资源，彻底消除分布式死锁隐患。
4. **规范化可空类型契约原则 (Explicit Nullable Schema)**：
   - 严禁通过在客户端打“猴子补丁”强行跳过 `outputSchema` 校验。Java 端在生成 Schema 时，对于 DTO 中的非必填字段，必须显式声明联合类型 `type: ["string", "null"]`。
5. **只读工具跨请求缓存与瞬态参数清洗原则 (Idempotent Tool Caching & Transient Stripping)**：
   - 对高频只读工具（如查询商户门店信息、公共分类规格）建立跨实例 Redis 缓存；在计算缓存 Key 前必须剥离 `reqId`、`traceId`、`msgId` 等瞬态随机字段并规范化参数哈希；命中缓存时必须在 APM Trace 树上主动补发工具调用步骤，保证白盒可观测性不漏损。
6. **工具集成架构选型原则：原生 `tools/list` 缓存 + 中间件拦截 vs 显式本地包装层**：
   - **避免每轮直调 `tools/list`**：若采用无状态 HTTP MCP Client，禁止在每次 ReAct 推理轮次都重新拉取全量 `tools/list`，必须在客户端进程或分布式缓存中按实例/分组缓存工具清单（配合版本号或 TTL 刷新），仅将动态鉴权 Header 与隐藏参数过滤放在拦截层。
   - **原生 `tools/list` + 中间件 / Schema Overlay（“类反射”动态拦截）适用场景**：适合工具以透传为主、仅需统一鉴权注入、全局敏感字段脱敏/隐藏、通用超时重试或按前缀批量过滤的场景，无需维护双边手写胶水函数。
   - **显式本地包装层（`FunctionTool` Adapter）适用场景**：仅当满足以下多数条件时引入独立本地包装函数：
     1. 工具需要**重度单工具定制化入参补全/强校验**（确定性代码防模型幻觉，如必填依赖字段、枚举纠偏）；
     2. 工具需要**重度定制化出参裁剪、状态规整或营销/业务引导话术注入**；
     3. 需要将 MCP 工具与**本地工具/外部 HTTP API 跨来源混编统一分组**，或对工具描述（Prompt/`SKILL.md`）要求**脱离后端 MCP Server 发版周期独立高频灰度调优**；
     4. 需要实施**严格白名单注册与按上下文动态按需暴露**。
   - **防双边腐化约束**：一旦选用显式本地包装层，必须建立契约同步机制与自动化回归评测（Eval），避免将包装层与后处理演变为耦合单一基座模型弱点的“临时正则表达式/提示词补丁”。
7. **工具入参回显契约边界原则 (Input-Echo Boundary)**：
   - 当下游链路（如 Trace 埋点、卡片构建或审计日志）需要在工具结果旁同时获取入参时，先区分入参的来源责任边界：
     - **调用方已知入参**（由确定性包装层补全或可直接从上游 `ToolCall` 上下文中捕获的原始参数）：优先在 Agent 工具包装层/拦截器内直接组装透传或合并进上下文状态，**避免为此修改 MCP Server 出参 DTO**。
     - **MCP 服务端内部派生的隐式参数**（例如服务端内部根据模糊文本/名称反查解析出的规范化 ID、改写后的查询条件等调用方未知信息）：必须显式纳入 MCP 协议出参契约返回。
8. **领域实体解析与粗粒度聚合工具设计原则 (Entity Linking & Coarse-Grained Tool Bundling)**：
   - **专有解析服务接管 Entity Linking**：当用户自然语言与企业私有数据库主键（如区域编码、标准目录分类、业务主实体 ID）存在鸿沟时，应将中台轻量 NER/标准化检索接口封装为确定性前置工具，而非让通用大模型直接猜测内部编码。
   - **按决策粒度做粗粒度聚合**：给 Agent 设计的工具不应照搬微服务“一次只查一个表”的细粒度 REST 拆分。围绕大模型下一步决策所需上下文，将高频强关联查询（如“文本识别主实体 ID → 反查关联子项/候选明细列表”）合入同一次工具执行内完成，以工具内几十毫秒的确定性串行 HTTP 调用，换取省去大模型多一轮数秒级 ReAct 推理的端到端延迟收益。
9. **面向 LLM 的自愈式报错原则 (Actionable Error-as-Guidance)**：
   - 工具层的参数错误或业务前置缺失返回，本质上是写给大模型看的**动态控制流信号**。当模型漏传前置 ID、传入无效/幻觉编码或违反调用前提时，严禁仅返回 `Invalid param` 或 `-1` 等不透明状态码。
   - 规范报错必须包含三要素：**① 明确错因**（哪个字段值无效或缺失）+ **② 必选恢复动作**（应先调用哪一个前置工具及提取什么输出字段）+ **③ 禁止事项**（拿到有效前置标识前禁止触发下游提交或展示型工具），驱动 Agent 在单轮反馈内自主纠偏。

---

## 四、推荐实现方式

### 1. 架构拓扑与交互图

```mermaid
flowchart LR
    subgraph Java_Microservice ["Java 微服务架构 (Spring Boot)"]
        direction TB
        
        subgraph Port_8080 ["8080 端口 (对外业务入口)"]
            ImCtrl["BizCallbackController<br/>(专用 Web 线程池)"]
        end
        
        subgraph Port_8081 ["8081 独立端口 (专有 MCP Server)"]
            McpCtrl["ToolMcpController (/api/tools/mcp)<br/>(独立隔离的 MCP 线程池)"]
            McpSvc["ToolMcpService (动态扫描与反射调度)"]
            Scanner["@McpTool 注解扫描器 + Javadoc 注释解析"]
            BizTools["业务计算服务 (StorePrice / Inventory)"]
        end
        
        McpCtrl --> McpSvc
        Scanner --> McpSvc
        McpSvc --> BizTools
    end

    subgraph Python_Agent_Domain ["Python Agent 智能运行时"]
        direction TB
        AgentScope["Agent Runtime (ReAct 循环)"]
        AuthClient["AuthInjectingMCPClient<br/>(安全代理客户端)"]
        
        subgraph Interceptors ["安全拦截器链"]
            Filter["Schema 净化器 (剔除 X-Auth-Token)"]
            Injector["Header 注入器 (自动填充私有凭证)"]
        end
        
        AgentScope --> AuthClient
        AuthClient --> Filter
        AuthClient --> Injector
    end

    Port_8080 -->|"1. 启动流式推理 (HTTP SSE)"| AgentScope
    Injector -->|"2. 反向执行工具 (JSON-RPC 2.0)"| Port_8081
```

### 2. Java 端 `@McpTool` 注解驱动实现模版

#### A. 自定义核心注解定义
```java
package com.company.mcp.annotation;

import java.lang.annotation.*;

@Target({ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface McpTool {
    String name();
    String description();
    String[] groups() default {"default"};
}
```

#### B. 业务 Controller 标注示例
```java
@RestController
@RequestMapping("/api/tools/mcp")
public class PriceToolController {

    @Autowired
    private PriceCalculationService priceService;

    @McpTool(
        name = "query_product_price",
        description = "查询当前商品的官方标价、专属门店优惠与最终全款核算底价",
        groups = {"sales_agent", "price_agent"}
    )
    public Result<PriceResponseDTO> queryProductPrice(@Valid @RequestBody PriceRequestDTO request) {
        return Result.success(priceService.calculate(request));
    }
}
```

#### C. MCP 调度与 JSON-RPC 核心控制器模版
```java
@RestController
@RequestMapping("/api/tools/mcp")
public class ToolMcpController {

    @Autowired
    private ToolMcpRegistry registry;

    @PostMapping(consumes = MediaType.APPLICATION_JSON_VALUE, produces = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<Map<String, Object>> handleMcpJsonRpc(
            @RequestHeader(value = "X-Auth-Token", required = false) String token,
            @RequestHeader(value = "X-Mcp-Group", required = false, defaultValue = "default") String group,
            @RequestBody Map<String, Object> body) {
        
        // 1. 严格鉴权拦截
        if (!isValidToken(token)) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
        }

        String method = (String) body.get("method");
        Object id = body.get("id");

        if ("tools/list".equals(method)) {
            // 根据当前 group 过滤返回的工具定义 Schema 列表
            List<Map<String, Object>> tools = registry.getToolsByGroup(group);
            return ResponseEntity.ok(Map.of(
                "jsonrpc", "2.0",
                "id", id,
                "result", Map.of("tools", tools)
            ));
        }

        if ("tools/call".equals(method)) {
            Map<String, Object> params = (Map<String, Object>) body.get("params");
            String toolName = (String) params.get("name");
            Map<String, Object> args = (Map<String, Object>) params.get("arguments");

            // 执行反射调用并标准包装
            try {
                Object toolResult = registry.invokeTool(toolName, args);
                return ResponseEntity.ok(Map.of(
                    "jsonrpc", "2.0",
                    "id", id,
                    "result", Map.of(
                        "content", List.of(Map.of("type", "text", "text", JsonUtils.toJson(toolResult))),
                        "isError", false
                    )
                ));
            } catch (Exception e) {
                // 异常转化为模型易理解的业务错误文本，避免抛出 HTTP 500
                return ResponseEntity.ok(Map.of(
                    "jsonrpc", "2.0",
                    "id", id,
                    "result", Map.of(
                        "content", List.of(Map.of("type", "text", "text", "查询失败: " + e.getMessage())),
                        "isError", true
                    )
                ));
            }
        }

        return ResponseEntity.badRequest().build();
    }
}
```

### 3. Python 端零信任安全 Client 实现模版

```python
"""
auth_injecting_mcp_client.py
零信任安全 MCP 客户端封装
"""
import os
import copy
from typing import Dict, Any, List

class AuthInjectingMCPClient:
    """
    负责向远端 MCP Server 通信，并在大模型与网络传输层之间实施安全隔离
    """
    SENSITIVE_FIELDS = {"token", "auth_token", "x_auth_token", "app_key", "secret"}

    def __init__(self, base_url: str, auth_token: str, active_group: str = "default"):
        self.base_url = base_url
        self.auth_token = auth_token
        self.active_group = active_group

    def sanitize_input_schema(self, raw_schema: Dict[str, Any]) -> Dict[str, Any]:
        """
        核心安全操作：从暴露给大模型的 inputSchema 中剔除敏感字段
        """
        clean_schema = copy.deepcopy(raw_schema)
        properties = clean_schema.get("properties", {})
        
        # 移除敏感字段定义
        for field in list(properties.keys()):
            if field.lower() in self.SENSITIVE_FIELDS:
                properties.pop(field, None)

        # 从 required 列表中移除
        required = clean_schema.get("required", [])
        clean_schema["required"] = [f for f in required if f.lower() not in self.SENSITIVE_FIELDS]
        
        return clean_schema

    async def list_tools_for_agent(self) -> List[Dict[str, Any]]:
        """
        对外暴露给 AgentScope / LangChain 的工具列表（已脱敏）
        """
        # 1. 携带凭证与分组向服务端发起 tools/list 请求
        headers = {
            "X-Auth-Token": self.auth_token,
            "X-Mcp-Group": self.active_group
        }
        raw_tools = await self._remote_json_rpc_call("tools/list", {}, headers)

        # 2. 遍历并清洗每一个工具的 Schema
        sanitized_tools = []
        for tool in raw_tools.get("tools", []):
            if "inputSchema" in tool:
                tool["inputSchema"] = self.sanitize_input_schema(tool["inputSchema"])
            sanitized_tools.append(tool)

        return sanitized_tools

    async def call_tool_securely(self, name: str, arguments: Dict[str, Any]) -> Any:
        """
        真正发起工具调用：由底层网络拦截器静默注入鉴权 Header
        """
        headers = {
            "X-Auth-Token": self.auth_token,
            "X-Mcp-Group": self.active_group
        }
        params = {"name": name, "arguments": arguments}
        
        # 发送标准 JSON-RPC 2.0 请求
        return await self._remote_json_rpc_call("tools/call", params, headers)
```

### 3. 高阶模式：MCP 工具跨请求高性能缓存与瞬态参数清洗 (Transient Stripping)

在多轮 ReAct 循环中，部分只读 MCP 工具（如查询门店基础信息、商品公共属性）会被重复调用。若每次都穿透后端微服务，会增加 500ms~1s 的不必要延迟。

针对大模型入参中混杂的请求级瞬态字段（如 `reqId`、`traceId`），客户端需在计算 Cache Key 前做规范化清洗：

```python
import hashlib
import json
from typing import Any, Dict, Optional

# 1. 瞬态字段黑名单（每次请求必变，绝不能计入 Cache Key）
_TRANSIENT_FIELDS = {"reqId", "req_id", "msgId", "msg_id", "requestId", "traceId", "guideSource"}

def build_normalized_cache_key(prefix: str, tool_name: str, params: Dict[str, Any]) -> str:
    """剔除瞬态参数并按 Key 排序，生成高确定性的缓存键"""
    clean_params = {k: v for k, v in params.items() if k not in _TRANSIENT_FIELDS}
    sorted_json = json.dumps(clean_params, sort_keys=True, ensure_ascii=False)
    param_hash = hashlib.md5(sorted_json.encode("utf-8")).hexdigest()[:16]
    return f"{prefix}:{tool_name}:{param_hash}"

async def execute_cached_tool_call(tool_name: str, params: dict, cache_client, trace_hub=None):
    """带 Trace 补偿与 Fail-Open 的安全缓存读取执行器"""
    cache_key = build_normalized_cache_key("mcp_cache", tool_name, params)
    
    # 1. 尝试读缓存 (Fail-Open: 缓存异常直接回源)
    try:
        cached_val = await cache_client.get(cache_key)
        if cached_val is not None:
            # 关键细节：命中缓存依然在 Trace 树上补写一条 tool 步骤，避免 APM 链路上工具凭空消失！
            if trace_hub:
                trace_hub.add_step(step_type="tool", name=tool_name, arguments=params, result=cached_val, source="cache")
            return cached_val
    except Exception as e:
        pass  # Fail-open directly to source

    # 2. 回源执行真实 MCP 调用
    result = await raw_mcp_call(tool_name, params)

    # 3. 异步写入缓存并打入 Trace
    try:
        if result and not result.get("isError"):
            await cache_client.set(cache_key, result, ttl=300)
    except Exception:
        pass
    if trace_hub:
        trace_hub.add_step(step_type="tool", name=tool_name, arguments=params, result=result, source="remote")
    return result
```

---

## 五、常见反模式

### 1. 生产真实踩坑反模式
- **反模式 A：双向调用共享单个 Servlet 容器线程池**
  - *后果*：网关 Worker 线程（如 Tomcat 200 线程）全部在阻塞等待 Python 的长连接；Python 反向调网关 MCP 时，因没有可用线程而排队挂起，系统发生**分布式循环死锁**。
- **反模式 B：将鉴权 Token 声明在 `@McpTool` 的入参实体中并暴露给模型**
  - *后果*：大模型在 Prompt 里看到 `token: string`，不仅产生随机字符串幻觉引发接口 401 报错，且存在黑客通过 Prompt Injection 诱骗大模型输出系统内部密钥的致命漏洞。
- **反模式 C：对 DTO 的 null 字段粗暴关闭客户端 Schema 校验**
  - *后果*：服务端返回意外类型破坏了数据契约，导致前端或运行时后续代码产生 `KeyError` 或 `AttributeError` 崩溃。应该在服务端正确生成 `type: ["string", "null"]`。
- **反模式 D：直接用未清洗的 raw params 做只读工具的 Cache Key**
  - *后果*：参数中夹带每次请求随机生成的 `reqId`、`traceId`，导致相同参数的工具调用在每次请求生成的 Key 都不同，缓存命中率直接归零。必须建立 `_TRANSIENT_FIELDS` 清洗与键排序机制。
- **反模式 E：实体/区域解析失败时静默返回硬编码默认实体（Silent Wrong Default）**
  - *后果*：外部 NER 或地理编码服务未匹配到结果或超时异常时，工具悄悄返回某默认区域/主实体编码，导致后续查价、库存或规则计算张冠李戴，静默误导终端用户。正确做法是显式返回 `unmatched` / `error` 状态提示模型向用户澄清，仅在业务明确允许降级时由话术显式告知默认值。
- **反模式 F：外部解析工具无超时同步阻塞且缺乏高频词缓存**
  - *后果*：调用中台 NER、区域识别或目录编码接口未设置显式超时，且在异步运行链路上直接同步阻塞、未对高频热词与常用区域做短 TTL 缓存，外部服务抖动会直接拖垮整条 Agent SSE 长连接并浪费工具调用延迟。

### 2. 一般设计风险
- **风险 A：单个工具入参结构过于庞大深层**：要求大模型传入 4 层嵌套的对象结构。模型极易在第 3 层漏填必要字段。入参应扁平化设计，字段控制在 5 个以内。
- **风险 B：工具错误直接抛出 HTTP 500**：导致 MCP Client 发生网络中断。服务端应捕获业务异常，以 `isError: true` 包装在业务 JSON 报文中返回给大模型。

---

## 六、Coding Agent 执行指导

当用户要求你在微服务体系中接入 MCP、构建跨语言 Agent 工具链时，遵循以下指导：

### 1. 架构死锁排查 (Deadlock Pre-check)
- [ ] 检查调用拓扑：是否存在“A 服务调 B 服务流式推理，B 服务推理中反向调 A 服务查数据”的双向依赖？
- [ ] 若存在双向依赖，**必须强行要求采用线程池物理隔离**（例如在 Spring Boot 中配置专用的 `mcpTaskExecutor`，或开启独立端口 `server.port.management=8081` 供内部 MCP 专用）。

### 2. 工具定义与 Schema 安全与架构选型
- [ ] 严禁在给大模型的任何工具入参中出现 `app_secret`、`token`、`operator_id` 等鉴权或环境参数。
- [ ] 必须配置工具分组机制（`groups`），针对不同的用户意图或业务子域按需下发工具；且无状态 HTTP Client **不得在每轮推理重复全量拉取 `tools/list`**，应做进程/分布式缓存。
- [ ] 根据工具定制复杂度理性选型：轻量化透传场景优先走原生 `tools/list` 缓存 + 中间件拦截/Overlay；仅当存在重度单工具防幻觉参数补全、复杂出参裁剪、跨源混编或需脱离服务端发版高频调优描述时，才引入显式本地包装层并同步治理回归。
- [ ] **实体解析与粗粒度聚合**：涉及自然语言到内部主键（区域编码、业务主实体 ID）映射的工具，应围绕模型下一步决策一次性聚合拉取候选子项列表（用工具内几十毫秒串行替代模型多一轮 ReAct），且外部解析接口必须配置显式超时与高频短 TTL 缓存，禁止在异步链路无超时同步阻塞。
- [ ] **自愈式报错与禁止静默错兜底**：缺参或无效 ID 报错必须返回“错因 + 必选前置恢复工具 + 禁止项”；实体/区域解析失败时应返回显式 `unmatched` 引导澄清，严禁静默回落为硬编码默认实体误导下游查询。

### 3. 何时向用户确认 (Clarification Triggers)
- [ ] 若服务端 DTO 包含数十个扩展字段，向用户确认：“是否需要为 Agent 定制轻量入参 DTO（精简至核心字段），以提升大模型调用成功率并节省 Token？”
- [ ] 若服务部署在同一个单体/微服务内，向用户确认：“是否需要将 MCP Server 独立为轻量 Sidecar 或微服务，以规避并发死锁与方便独立发布扩缩容？”
- [ ] 若下游日志/链路需要“在出参侧获取入参”，向用户确认：“所需字段是调用方已知参数（可在包装层直接回填，无需改服务端），还是 MCP 服务端内部派生解析的新 ID/条件（需扩展服务端出参 DTO）？”
- [ ] 当实体/区域解析未命中时，向用户确认：“无法识别实体/区域时应直接向用户反问澄清，还是在明确告知用户的前提下使用全局默认区域编码降级查询？”

---

## 七、验证清单 (Verification Checklist)

Coding Agent 在代码审查或实现完成后，自查以下清单：

- [ ] **Schema 脱敏验证**：通过单测断言大模型拿到的工具定义 JSON 中，绝对不包含任何敏感字段（如 `token`、`secret`）。
- [ ] **高并发死锁验证**：使用压测工具模拟将入站 IM 接口打满，此时发起一次 MCP 工具调用，验证 MCP 端点是否有预留线程池能够秒级响应。
- [ ] **业务异常包装验证**：在业务逻辑中模拟抛出 `BizException("库存不足")`，验证 MCP 控制器返回的是包含 `isError: true` 的可读 JSON-RPC 结果，而非 HTTP 500 页面。
- [ ] **工具缓存与瞬态参数清洗验证**：对只读工具传入带随机 `reqId` 的参数连续调用两次，验证第二次是否正确命中 Redis 缓存（耗时 < 30ms），且 Trace 树上依然包含该工具步骤。
- [ ] **工具分组与清单缓存有效性**：传入不同 `X-Mcp-Group` Header，验证 `tools/list` 正确返回对应子集的工具且无跨域越权泄露；确认多轮 ReAct 推理期间不会每轮重复全量调用 `tools/list`。
- [ ] **包装层契约与入参回显边界验证**：若维护了显式本地包装层，确认已建立与服务端 Schema 的变更同步检查及最小评测集；确认仅服务端内部派生字段才由 MCP 出参透传，调用方已知入参未冗余污染服务端 DTO。
- [ ] **实体解析聚合与安全降级验证**：模拟传入模糊主实体文本，验证单次解析工具调用即可一并返回主实体 ID 与候选子项列表（无需模型再跑一轮次级列表工具）；模拟 NER/区域接口超时或未命中，验证未发生“静默返回默认编码”且命中超时/缓存策略生效。
- [ ] **自愈式报错控制流验证**：模拟模型跳过前置工具直接传入无效或缺失的业务 ID，断言下游工具返回的报错中包含明确错因、下一步必选前置工具名及禁止动作提示，能引导 Agent 在下一轮自行恢复。

---

## 八、来源与依据

- **原始文档依据**：
  - `03-Merchant-Gateway源码分析.md`：Java 网关内嵌 MCP Server 与动态扫描实现。
  - `06-MCP与Tools完整机制.md`：双向调用拓扑、`AuthInjectingMCPClient`、`@McpTool` 源码剖析。
  - `11-核心架构设计与工程实践.md` (第 1.1 节 & 第 2.2 节)：异构服务解耦模式与零信任 Schema 实践。
  - `13-技术债务与架构改进建议.md` (第 1.2 节)：双向调用拓扑导致的容器 Worker 线程死锁深度复盘。
- **经验属性**：
  - **已验证经验**：注解驱动动态暴露 MCP 大幅降低了既有微服务的改造门槛；Schema 剥离彻底杜绝了模型幻觉伪造 Token 的故障。
  - **升维改造**：明确指出了原系统共享端口导致的**高并发死锁风险**，给出了**线程池/端口物理隔离**与**标准可空类型 JSON Schema 契约**两大现代工业级修复范式。
