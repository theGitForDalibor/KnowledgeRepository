# 06 - MCP 与 Tools 完整机制

## 一、MCP 在本系统中的落地全貌

在绝大多数开源 Agent Demo 中，MCP（Model Context Protocol）往往仅被用于让 Agent 调用本地文件系统或简单的命令行脚本。而在本系统中，**MCP 被真正作为企业级跨语言微服务间通信的标准协议**。

系统形成了独特的双向协作拓扑：
- **服务端 (Server)**：由 Java 编写的 `merchant-gateway` 实现标准 MCP HTTP 协议接口（`/api/tools/mcp`，完整支持 `initialize` / `tools/list` / `tools/call`）。
- **客户端 (Client)**：由 Python 编写的 `merchant-agent-service` 使用 `AuthInjectingMCPClient` 连接 Java 端，但在**线上主推理链路中并未直接把 MCP `tools/list` 暴露给大模型**（`assistant.py` 中 `# mcps=[_mcp_client]` 已注释），而是由 Python 侧维护一层工具包装层（`mcp_tools.py` + `SkillToolLoader` + `SKILL.md`）来面向模型声明和执行工具。

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Python Agent (AgentScope)
    participant Wrapper as Python 工具包装层 (mcp_tools.py)
    participant AuthClient as AuthInjectingMCPClient
    participant McpCtrl as Java ToolMcpController (/api/tools/mcp)
    participant McpSvc as Java ToolMcpService
    participant Scanner as JavaSourceCommentReader & Reflection
    participant BizTool as 业务 Tool Controller (如 StorePrice/CarConfig)

    Note over McpSvc,Scanner: 网关启动阶段：反射扫描带有 @McpTool 注解的方法，<br/>解析方法参数/返回值，读取源码 Javadoc 构建 Input/Output Schema

    rect rgb(240, 248, 255)
        Note over Agent,McpCtrl: 阶段一：模型看到的工具定义来源 (非直接 tools/list)
        Note over Agent,Wrapper: 1) 正常对话：SkillToolLoader 扫描本地 mcp_tools.py / my_tools.py<br/>与 common_tools 生成 FunctionTool Schema，配合 SKILL.md 喂给模型<br/>2) tools/list 仅用于首次 get_tool 缓存远端元信息或测试脚本(test_mcp.py)对齐 Schema
        AuthClient->>McpCtrl: POST {"jsonrpc":"2.0","method":"tools/list"} (Header: X-Auth-Token, X-Mcp-Group)
        McpCtrl->>McpSvc: listTools(activeGroup)
        McpSvc-->>AuthClient: 缓存远端 Tool 列表；get_tool() 剥离隐藏字段并挂载 McpAuthMiddleware
    end

    rect rgb(255, 250, 240)
        Note over Agent,BizTool: 阶段二：运行时工具执行 (Wrapper -> Tools Call)
        Agent->>Wrapper: 模型调用 Python 包装工具 (如 query_price_detail)
        Note over Wrapper: 前置确定性处理：按门店类型补全 infoId/specId/经纬度，缺参直接短路指引
        Wrapper->>AuthClient: call_mcp_tool_with_trace -> get_tool(name) & call
        Note over AuthClient: 中间件自动注入 X-Auth-Token Header 与 reqId/userId/merchantNo/pcpopclub
        AuthClient->>McpCtrl: POST {"jsonrpc":"2.0","method":"tools/call","params":{"name":"queryPriceDetail","arguments":{...}}}
        
        McpCtrl->>McpSvc: callTool(id, name, arguments, token, group)
        Note over McpSvc: 参数类型转换 (Jackson) + JSR-303 参数校验 (Validator)
        McpSvc->>BizTool: 动态反射调用目标 Controller 方法
        BizTool-->>McpSvc: 返回 Result<BuyCarPriceDTO>
        Note over McpSvc: 格式化为 MCP 标准 CallToolResult (content 数组)
        McpSvc-->>McpCtrl: McpResponse.success(content)
        McpCtrl-->>AuthClient: JSON-RPC Result
        Note over AuthClient: Workaround: 客户端放行 outputSchema 校验，<br/>防止服务端返回 null 时由于类型不严格一致导致抛错
        AuthClient-->>Wrapper: 返回原始业务 JSON
        Wrapper-->>Agent: 后置清洗/抹除预售税费/注入回答规则备注/写入车源缓存
    end
```

---

## 二、Python 端 MCP Client 核心设计 (`AuthInjectingMCPClient`)

- **源码位置**：`merchant-agent-service/app/skills/auth_mcp_client.py` (全文 58 行)
- **核心定位**：继承自 `agentscope.mcp.MCPClient`，解决**鉴权隔离**与**服务端弱 Schema 兼容**两大痛点。

### 1. 鉴权 Token 零泄露与 Schema 剥离
如果直接把带鉴权字段（如 `X-Auth-Token`）的工具 Schema 暴露给大模型，会产生两大严重缺陷：
1. 模型可能出现幻觉，编造随机 Token 导致调用失败；
2. 存在系统私有凭证泄露风险。

`AuthInjectingMCPClient` 的解决方案：
```python
# app/skills/auth_mcp_client.py 行 41-57
async def get_tool(self, name: str):
    tool = await super().get_tool(name)

    # 1. 在工具上注入中间件：在真正发送 HTTP 请求时，自动在 Header 附带 Token
    existing = getattr(tool, "_middlewares", []) or []
    tool._middlewares = [*existing, self._auth_middleware]

    # 2. 从 input_schema 中彻底剥离 X-Auth-Token，让大模型在 Prompt 中完全看不到！
    if hasattr(tool, "input_schema") and tool.input_schema:
        tool.input_schema = strip_hidden_fields_from_schema(dict(tool.input_schema))

    return tool
```

### 2. OutputSchema 校验放行 Workaround
在标准 MCP 客户端规范中，收到服务端返回的数据时会用 `outputSchema` 进行 JSON Schema 严格校验。但在生产实践中，Java 服务端 DTO 的部分非必填字段常返回 `null`，这会导致 Python 端 `jsonschema` 抛出验证异常中断流程。
代码采用了猴子补丁机制进行防御性放行（行 23-28）：
```python
async def _skip_validate_tool_result(self, name: str, result: Any) -> None:
    """跳过 outputSchema 校验，避免服务端返回 null 值时校验失败"""
    pass

ClientSession._validate_tool_result = _skip_validate_tool_result
```

---

## 三、Java 端 MCP Server 核心实现 (`ToolMcpService`)

- **源码位置**：`merchant-gateway/src/main/java/com/autohome/skillengine/service/ToolMcpService.java` (全文 810 行)

### 1. `@McpTool` 注解驱动体系
开发者只需在任何 Spring Controller/Service 方法上标注 `@McpTool`，该方法即可秒级转变为标准的 MCP 工具：

```java
// StorePriceToolController.java
@McpTool(
    name = "queryStorePrice",
    description = "查询当前商户门店的真实报价、包牌落地价及专项补贴明细",
    groups = {McpTool.BUY_CAR_AGENT_GROUP}
)
public Result<StorePriceRespDTO> queryStorePrice(@Valid @RequestBody StorePriceReqDTO request) {
    return Result.success(storePriceService.calculatePrice(request));
}
```

### 2. 动态源码注释解析 (`JavaSourceCommentReader`)
通常生成工具参数说明需要开发者手工维护 `@McpProperty(description="...")`。为了追求极致的开发体验与代码自解释性，网关引入了 `JavaSourceCommentReader`：
- 在工具扫描阶段，读取对应 Java 类源文件中的 Javadoc 注释；
- 自动提取字段和方法的中文解释，自动填充至 MCP `inputSchema` 的 `description` 属性中！

### 3. 多领域分组隔离 (`groups`)
汽车业务涉及买车、卖车置换、用车等多个业务线。网关支持工具分组：
- `buy_car_agent`：买车报价、车系口碑、竞品对比、库存查询；
- `sell_car_agent`：二手车估值、历史成交参考、卖车订单查询；
- `use_car_agent`：洗车门店、充电场站、用车优惠与订单查询。
当 Python 端在 HTTP Header 中传入 `group` / `X-Mcp-Group` 时，`tools/list` 按分组返回对应工具定义（如在 `test_mcp.py` 导出或 `AuthInjectingMCPClient` 首次 `get_tool` 懒加载缓存远端元信息时生效；具体暴露给模型的工具列表则由 Python 侧 `mcp_tools.py` 与 `_MCP_ENABLE_TOOLS` 进一步按场景收敛）。

---

## 三.5、为什么 Python 侧还要单独维护一套 `mcp_tools.py` 包装层？

虽然 Java 网关已经实现了完整的 `tools/list`，但实际上 `app/agents/assistant.py`（行 197）和 `livestream_assistant.py`（行 138）中都**注释掉了 `# mcps=[_mcp_client]`**。模型选择工具真正依赖的是 **`SkillToolLoader` 扫描 Python 包装函数生成的 `FunctionTool` Schema + `SKILL.md` 技能指导**，而非远端 `tools/list` 的注解描述。

工程上之所以宁愿承担双边同步成本（借助 `test_mcp.py` 与 `/api/test/mcp-tools` 对齐两端 Schema），也要维护这层 Python 包装，核心有 6 个原因：
1. **避免无状态客户端每轮重拉 `tools/list`**：AgentScope `Agent._prepare_model_input` 每轮推理都会调用 `Toolkit.get_tool_schemas()`；若直接挂 `mcps=[_mcp_client]` 且 `is_stateful=False`，`MCPClient.list_raw_tools()` 每轮都会新建 HTTP 会话重发 `initialize + tools/list`。包装为内存 `FunctionTool` 后获取 Schema 零网络开销。
2. **多场景隔离、跨组借用与本地工具融合**：买车内部还分 5 类门店 + 直播，卖车需要跨 group 借用 `buy_car_agent` 的 `queryHistoryDealPrice`，且需把 `get_card_info`、`recognize_entity` 等非 MCP 本地工具纳入同一 `Toolkit`。
3. **业务级入参确定性补全与防幻觉拦截**：例如 `merchant/mcp_tools.py` 在之家二手车/新车场景自动从上下文补 `infoId` / `specId` 并剔除冲突的 `spuId/skuId`；缺前置参数时直接短路返回操作指引，不发无效远程调用。
4. **出参清洗、脱敏与规则备注注入**：如预售车抹除估算税费（`_sanitize_presale_price_data`）、洗车按座位数过滤（`_apply_seat_filter`）、卖车计算月度成交同环比趋势、`simple_query_discount` 注入展示互斥规范、`search_new_cars` 顺带写 Redis 会话车源缓存。
5. **内部降级减少 ReAct 轮次**：如 `search_used_cars` 查空时内部自动 `_fallback_car_search` 重查，省去一次大模型重试往返。
6. **Tool Description 独立高频迭代主权**：调优 ReAct 经常要修改工具描述与参数约束，维护在 Python docstring 中即可独立发版，无需等 Java 网关改注解并重新发布。

> **跨端入参回显协作约定**：若下游出参处理或跨轮对话需要用到入参条件，**属于 Python 已知的原始入参**（如 `specId`、`cityId`）可直接由 `mcp_tools.py` 包装层回填进出参；**只有经 MCP 服务端内部二次解析/推导的真实生效值**（如文本解析出的实际坐标/匹配 ID），才需要由 Java MCP 服务端放到出参中返回。

> **⚠️ `SkillToolLoader` Docstring 细节提醒**：`app/skills/skill_loader.py`（行 243）在构造 `FunctionTool` 时传入了 `description=func_doc.split("\n")[0]`。若函数 docstring 在 `"""` 后先换行（如 `mcp_tools.py` 风格），首行为空串，`FunctionTool` 会回退解析完整多行描述；若在 `"""` 同行直接写字（如 `get_card_info`），则 `description` 仅取第一行。

---

## 四、内部 Tools 与外部依赖调用关系

除 MCP 工具外，Python 端还包含部分非 MCP 的本地/第三方外部 Tools（位于 `app/skills/common_tools.py`、`app/skills/merchant/my_tools.py`、`baidu_search.py`、`car_agent.py`）：

| 工具名称 | 工具类型 | 核心职责 | 调用下游/依赖 |
|---|---|---|---|
| `recognize_location` | Python 外部 HTTP Tool | 从用户口语（如“北京”“望京”）提取标准省市编码 `cityId` | 外部 NLP 定位服务 `MainLocationRecog` |
| `recognize_entity` | Python 外部 HTTP Tool | 识别品牌、车系、车型并拉取在售车型列表 `specId` | 新版汽车实体识别模型服务 `llm-ner-ai` + `car.api.autohome.com.cn` |
| `get_specId_by_series` | Python 外部 HTTP Tool | 根据车系 ID 列表查询车型明细与在售状态 | `car.api.autohome.com.cn` + 商城/MCP 车源接口 |
| `get_card_info` | Python 本地业务 Tool | 校验卡参数、版本/频控过滤，获取卡片并写入 Redis 占位符 | Java 卡片 HTTP 接口 `POST /api/cards/getcard`（不走 MCP） |
| `car_agent_chat` | Python 外部 Agent Tool | 承接多车对比与单车用车体验问答 | 外部看车选车 AI 引擎 `CAR_AGENT_URL` (`/local/chat/v2`) |
| `baidu_search` | Python 外部搜索 Tool | 内部工具无法覆盖时补充地方政策/口碑检索 | 百度全网搜索 API (`open.feedcoopapi.com`) |
| `query_price_detail`（包装 `queryPriceDetail`） | MCP 包装 Tool | 查询指导价、优惠、购置税、车船税、保险落地总价 | Java MCP 网关 `queryPriceDetail` |
| `query_goods_gifts`（包装 `queryGoodsGifts`） | MCP 包装 Tool | 查询商品随车购车礼信息 | Java MCP 网关 `queryGoodsGifts` |
| `calculate_installment_plan`（包装 `calculateInstallmentPlan`） | MCP 包装 Tool | 计算分期首付比例、月供与方案 | Java MCP 网关 `calculateInstallmentPlan` |

---

## 五、MCP 工具调用异常与熔断处理

在分布式生产环境下，工具调用可能面临超时、网络抖动或业务报错。系统构建了多重防御机制：
1. **统一超时控制**：Python 端 `HttpMCPConfig(timeout=30.0)` 限制单次 MCP 工具调用最大等待 30 秒。
2. **错误响应标准化**：Java 端捕获底层 `BizException` 后，不会返回 HTTP 500，而是返回合法的 JSON-RPC 错误对象：
   ```json
   {
     "jsonrpc": "2.0",
     "id": "3",
     "result": {
       "content": [{"type": "text", "text": "暂未查询到该车型的当前库存报价，请建议用户咨询其他配置"}],
       "isError": true
     }
   }
   ```
3. **模型友好提示**：将错误转化为大模型易于理解的自然语言上下文，使 Agent 能够委婉地向用户解释，例如：“当前门店该车型现车紧张，不过我可以为您推荐配置相当的另一款车型”，避免了接口报错直接引发系统崩溃。

---

## 六、高阶生产实践：MCP 工具跨请求缓存与瞬态参数清洗

在多轮 ReAct 对话与高频用户问答中，部分只读 MCP 工具（如查询门店基础信息的 `queryMerchantInfo`、查询在售新车的 `queryStoreNewCars`）会被极其高频地重复调用。如果每次都穿透打到底层微服务，不仅拖慢端到端耗时（TTFT/TTFA），更会压垮后端数据库。

为此，系统在 [`app/services/mcp_tool_cache.py`](file:///d:/myProject/Merchant-agent-service/app/services/mcp_tool_cache.py) 与 [`app/context.py#L235-L318`](file:///d:/myProject/Merchant-agent-service/app/context.py#L235-L318) 中实现了一套**专门针对大模型工具调用的高性能跨请求缓存体系**：

### 1. 核心痛点：为什么传统工具缓存命中率永远为 0？

大模型在调用工具时，参数往往是由 Prompt 上下文动态生成的，并且在实际微服务通信中，客户端拦截器通常会隐式注入链路标识（如 `reqId`、`traceId`、`msgId`）。如果直接使用 `hash(params)` 作为缓存 Key，因为每次会话的 `reqId` 都是全新随机 UUID，**会导致同一商户、相同车型的缓存 Key 永远不相等，缓存命中率直接归零！**

### 2. 瞬态参数剥离算法与分级 TTL

系统建立了严格的“参数规范化摘要”机制：

```python
# 1. 瞬态字段黑名单（每次请求必变的随机标识）
_TRANSIENT_FIELDS = {"reqId", "req_id", "msgId", "msg_id", "requestId", "traceId", "guideSource"}

# 2. 读语义白名单分级 TTL（秒）
_DEFAULT_TOOL_TTL = {
    "queryMerchantInfo": 3600,   # 商户静态门店名、地址（低频变动，缓存 1 小时）
    "queryStoreNewCars": 300,    # 在售新车列表（相对动态，缓存 5 分钟）
    "queryStoreUsedCars": 300,   # 在售二手车列表（缓存 5 分钟）
}
```

- **规范化摘要 Key**：`key = mcpcache:{env}:{gateway_group}:{tool_name}:{md5(clean_sorted_params)}`。在计算摘要前，递归剔除所有 `_TRANSIENT_FIELDS`，并将参数字典按照 Key 升序重新排列，确保不同请求相同语义的入参生成唯一相同的 Cache Key。
- **Fail-Open 优雅降级**：Redis 异常、超时或反序列化失败一律打印 warning 并视为 Cache Miss，直接穿透回源调用微服务，严格杜绝由于缓存中间件抖动导致 Agent 停止响应。

### 3. Trace 可观测性补偿（极关键细节）

普通缓存拦截器在命中后往往直接 `return cached_data`，但这会导致在全链路 APM（如 `TraceDataHub`）中，排查人员看到“大模型做出了决策，但没有任何工具调用记录”的诡异断层。

系统在 [`app/context.py`](file:///d:/myProject/Merchant-agent-service/app/context.py#L254-L259) 中实现了**观测性补偿**：

```python
if cached is not None:
    service_logger.info(f"[mcp_tool_cache] HIT tool={tool_name}, params={params}, req_id={req_id}")
    if trace:
        # 命中缓存时，依然主动往 Trace 树上打入一个 tool 步骤
        trace.add_thinking_step(
            step_type="tool",
            name=tool_name,
            arguments=params,
            result=cached,
            error=None,
        )
    return cached
```

既获得了缓存带来的 20ms 极速响应，又保持了全链路追踪日志的 100% 完整与透明。
