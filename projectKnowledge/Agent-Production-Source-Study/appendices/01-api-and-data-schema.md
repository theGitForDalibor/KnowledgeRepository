# 附录 01：跨项目 API 接口与数据契约对照手册

本手册基于 `merchant-gateway`（Java）与 `merchant-agent-service`（Python）两端源码真实实现，对核心接口的请求结构、响应结构及字段映射进行精确定义与跨工程对照。

---

## 一、核心接口清单总览

| 接口标识 | 提供方 (Server) | 调用方 (Client) | 通信协议 | 核心用途 |
|---|---|---|---|---|
| `POST /api/im/callback` | `merchant-gateway` | 外部企业 IM 平台 | HTTP Form (`application/x-www-form-urlencoded`) | 接收端上用户发起的聊天回调 |
| `POST /api/im/chat/stream/thinking` | `merchant-agent-service` | `merchant-gateway` | HTTP SSE (`application/json` -> `text/event-stream`) | Agent 智能流式推理与业务思考进度输出 |
| `POST /api/tools/mcp` | `merchant-gateway` | `merchant-agent-service` | HTTP JSON-RPC 2.0 (`application/json`) | Agent 调用网关暴露的 MCP 工具集与卡片服务 |
| `POST /api/im/message/send` (抽象) | 外部企业 IM 平台 | `merchant-gateway` | HTTP JSON (`application/json`) | 向用户下发思考进度、卡片和最终回复 |

---

## 二、端上 IM 回调接口契约

### 1. 接口基本信息
- **URL**：`/api/im/callback`
- **Method**：`POST`
- **Content-Type**：`application/x-www-form-urlencoded`
- **Java 源码类**：`com.autohome.skillengine.controller.ImCallbackController`
- **入参 DTO**：`com.autohome.skillengine.dto.ImCallbackRequest`

### 2. 请求字段说明
```properties
fromUserId=210984123               # 消息发送人（即客户/买家用户 ID）
userId=88019234                   # 消息接收人（即商家/4S店顾问 ID）
msgType=1                         # 消息类型（1-普通文本，10001-首次进线，20001-意向留资等）
msgContent={"content":"我想看看这台车落地多少钱","extra":"{\"merchantNo\":\"M10023\",\"sessionId\":\"sess_M10023_210984123\",\"deviceId\":\"dev_abc123\",\"version\":\"1.2.6\"}"}
channelId=1001                    # 渠道标识
source=autohome_app               # 客户端来源
```

### 3. 网关改写与规范化逻辑（SessionId 注入）
在 `ImCallbackController.normalizeSessionAndResolveMeta` 中：
- 抽取 `msgContent.extra` 中的 `merchantNo` 与 `fromUserId`。
- 强制改写会话 ID 为：`sessionId = "sess_" + merchantNo + "_" + fromUserId`。
- 重新序列化后写回 `request.setMsgContent(...)`，确保下游全链路使用统一幂等会话标识。

---

## 三、Java 网关调用 Python Agent 接口契约

### 1. 接口基本信息
- **URL**：`/api/im/chat/stream/thinking`
- **Method**：`POST`
- **Headers**：
  - `Content-Type: application/json`
  - `Accept: text/event-stream`
  - `X-Trace-Id: <全局链路追踪ID>`
- **Java 发送端**：`com.autohome.skillengine.thirdparty.dto.ImSyncChatRequest`
- **Python 接收端**：`app.context.RequestContext` / `app.routes.agent._parse_request_context`

### 2. 字段级跨项目对照表

| 业务含义 | Java 字段 (`ImSyncChatRequest`) | Python 字段 (`RequestContext`) | 类型 | 说明与源码依据 |
|---|---|---|---|---|
| 用户ID | `userId` | `user_id` | Integer / String | 客户唯一标识，Java 端从 `fromUserId` 转换 |
| 消息ID | `msgId` | `msg_id` | String | 本轮消息唯一标识，用于幂等与卡片缓存键 |
| 消息类型 | `msgType` | `msg_type` | String | 1=文本, 10001=首次进线, 10002=带车进线等 |
| 消息正文 | `msgContent` | `msg_content` | String | 用户原始提问或网关补充后的车型兴趣引导语 |
| 会话ID | `sessionId` | `session_id` | String | 格式 `sess_{merchantNo}_{userId}` |
| 商户编号 | `merchantNo` | `merchant_no` | String | 4S 店/经销商编号 |
| 设备ID | `deviceId` | `device_id` | String | 客户端设备号（防刷/风控） |
| 客户端版本 | `version` | `version` | String | 例如 `1.2.6`，用于版本特性降级判断 |
| 业务类型 | `businessType` | `business_type` | Integer | 1-买车 / 2-卖车 / 3-用车 |
| 车辆类型 | `vehicleType` | `vehicle_type` | Integer | 1-新车 / 2-二手车 |
| 车型规格ID | `specId` | `spec_id` | Integer | 汽车具体年款配置车型 ID |
| SPU ID | `spuId` | `spu_id` | Long / Integer | 标准产品单元 ID（商城商品层级） |
| SKU ID | `skuId` | `sku_id` | Long / Integer | 销售库存单元 ID |
| 城市ID | `cityId` | `city_id` | Integer | 用户所在城市编码 |
| 经度 | `longitude` | `longitude` | Double | 用户地理位置 |
| 纬度 | `latitude` | `latitude` | Double | 用户地理位置 |
| 启用记忆 | `enableMemory` | `enable_memory` | Boolean | 是否加载长期会话记忆（默认 true） |
| 业务透传包 | `payload` (扩展属性) | `context` (字典属性) | Map / Dict | 携带金融计算器参数、渠道追踪参数等 |

### 3. 典型 JSON 请求 Payload 示例
```json
{
  "userId": 210984123,
  "msgId": "msg_893247891234",
  "msgType": "1",
  "msgContent": "我对【2026款 尊贵版】这辆车感兴趣，给我介绍一下落地价",
  "msgTimestamp": 1730304000000,
  "source": "autohome_app",
  "merchantNo": "M10023",
  "sessionId": "sess_M10023_210984123",
  "deviceId": "dev_99881122",
  "deviceType": 1,
  "version": "1.2.6",
  "vehicleType": 1,
  "businessType": 1,
  "spuId": 10086,
  "skuId": 20088,
  "specId": 45120,
  "cityId": 110100,
  "enableMemory": true,
  "workflow_car_quote_result": true
}
```

---

## 四、Python Agent 调用 Java 网关 MCP 协议契约

### 1. 协议规范
- **协议标准**：JSON-RPC 2.0 (Model Context Protocol 2025-06-18)
- **Endpoint**：`POST /api/tools/mcp`
- **Headers**：
  - `X-Auth-Token`: 鉴权密钥 (由 `AuthInjectingMCPClient` 自动注入)
  - `X-Mcp-Group`: 工具分组过滤头 (如 `buy_car_agent`, `use_car_agent`)

### 2. 方法一：初始化 (`initialize`)
**Request**:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "method": "initialize",
  "params": {}
}
```
**Response**:
```json
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "protocolVersion": "2025-06-18",
    "capabilities": {
      "tools": { "listChanged": false }
    },
    "serverInfo": {
      "name": "merchant-gateway-tools",
      "version": "2.0.0"
    }
  }
}
```

### 3. 方法二：工具列表发现 (`tools/list`)
**Request**:
```json
{
  "jsonrpc": "2.0",
  "id": "2",
  "method": "tools/list",
  "params": {}
}
```
**Response (精简)**:
```json
{
  "jsonrpc": "2.0",
  "id": "2",
  "result": {
    "tools": [
      {
        "name": "queryBuyCarPrice",
        "description": "查询买车价格(全款/分期落地价预算与底价明细)",
        "groups": ["buy_car_agent"],
        "inputSchema": {
          "type": "object",
          "properties": {
            "specId": { "type": "integer", "description": "车型规格ID" },
            "cityId": { "type": "integer", "description": "城市编码" },
            "merchantNo": { "type": "string", "description": "门店商户号" }
          },
          "required": ["specId", "merchantNo"]
        }
      }
    ]
  }
}
```

### 4. 方法三：工具执行调用 (`tools/call`)
**Request**:
```json
{
  "jsonrpc": "2.0",
  "id": "3",
  "method": "tools/call",
  "params": {
    "name": "queryBuyCarPrice",
    "arguments": {
      "specId": 45120,
      "cityId": 110100,
      "merchantNo": "M10023"
    }
  }
}
```
**Response**:
```json
{
  "jsonrpc": "2.0",
  "id": "3",
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\"guidePrice\":\"21.98万\",\"bareCarPrice\":\"19.48万\",\"discountAmount\":\"2.50万\",\"purchaseTax\":\"1.72万\",\"insurance\":\"6500\",\"totalPrice\":\"21.90万\",\"cardPlaceholder\":\"[(card_0:到店享专属2.5万限时直降)]\"}"
      }
    ],
    "isError": false
  }
}
```

---

## 五、IM 消息下发协议契约 (网关 -> IM 平台)

### 1. 结构化多阶段图文消息 (`AiReplyMsg`)
- **msgType**：`20002` (`MSG_TYPE_BUY_CAR_TEXT_CARD`)
- **内容模型**：由若干 `AiReplyStage` 构成的集合，支持文本与卡片混合。

```json
{
  "content": [
    {
      "stage": "response",
      "content": [
        {
          "type": "text",
          "msg": "您好！为您核算到该车型的最新落地报价为 21.90 万元，详情可参考下方卡片："
        }
      ]
    },
    {
      "stage": "card",
      "content": [
        {
          "type": "card",
          "msg": "{\"cardType\":\"new_car_price_card\",\"cardData\":{\"specName\":\"2026款 尊贵版\",\"guidePrice\":\"21.98万\",\"floorPrice\":\"19.48万\",\"aiDesc\":\"到店享专属2.5万限时直降\"}}"
        }
      ]
    }
  ],
  "extra": {
    "replySource": {
      "name": "AI销售顾问",
      "textColor": "#1A73E8",
      "backgroundColor": "#E8F0FE"
    }
  }
}
```
