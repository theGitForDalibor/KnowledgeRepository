---
name: high-sla-embedded-llm-service
domain: ai-agent
description: "高并发严苛 SLA 嵌入式 AI 微能力（推荐语、表单抽槽、票据多模态 OCR）工程规范。通过离散特征元组跨用户语义缓存、冷热双轨 Prompt + 1.5s 硬超时规则瞬时降级、关闭 thinking 及国产推理模型 reasoning_content 空正文兼容防御，以及只读置信度抽槽契约，兼顾效果与极致响应稳定性。"
version: 1.1.0
tags:
  - embedded-ai
  - feature-tuple-cache
  - strict-sla
  - circuit-breaker
  - schema-extraction
  - multimodal-ocr
target_stack:
  - Python 3.10+ (requests / httpx / Redis)
  - OpenAI-Compatible Inference Gateways
---

# Skill: high-sla-embedded-llm-service (高并发严苛 SLA 嵌入式 AI 微能力与特征级缓存)

## 一、Skill 基本信息

- **证据等级**：`Source-Verified`（源自生产级嵌入式微能力源码审计与泛化抽象）
- **适用场景**：
  嵌入在传统 App 页面、商品列表、表单录入或票据上传链路中的**非聊天框短耗时 AI 微能力**：
  1. **千人千面推荐导语/卖点气泡生成**（高 QPS 列表/详情页曝光）；
  2. **自然语言语音/文本表单抽槽**（填表辅助，如“上周刚做完保养，花了600多”）；
  3. **多模态票据/证件/报告结构化 OCR**（账单、小票、检测单提取）。
- **解决的问题**：
  1. **按 `user_id` 缓存命中率极低**：高并发页面每次曝光都打大模型，Token 账单爆炸且延迟不可控；
  2. **模型偶发慢响应拖垮主页面渲染**：列表页或详情页无法容忍 5~10 秒的 LLM 等待；
  3. **推理型模型关闭思考后仍偶发吐字错位**：部分 OpenAI 兼容网关（尤其国产推理模型）即使传入关闭 `thinking` 参数，仍偶发把正文 JSON 写入 `reasoning_content` 而 `content` 为空，导致解析全盘崩溃；
  4. **抽槽/OCR 幻觉直接脏写主数据库**：未加置信度标记和人工确认屏障。
- **互斥边界**：
  - 本 Skill 聚焦 **非对话式的单次短耗时无状态 AI 微能力**；
  - 若任务涉及“多轮聊天对话中的预加载与双轨 ReAct 轮次压缩”，请改用 **`speculative-preloading-workflow`**。
- **关键词**：`Embedded LLM`, `Feature-Tuple Caching`, `Cold/Warm Dual-Track`, `Hard Timeout Fallback`, `reasoning_content Compatibility`, `Read-Only Slot Extraction`

---

## 二、核心工程知识

### 1. 为什么高并发嵌入式场景严禁按 `user_id` 缓存？
在推荐导语场景中，不同用户虽拥有唯一 `user_id`，但其收敛后的商业偏好往往高度重合（例如同为“预算 20-30 万 + 家用 SUV + 纯电”）。

| 缓存维度 | 缓存键示例 | 预估命中率 | 成本与延迟影响 |
| :--- | :--- | :--- | :--- |
| **按用户 ID（反模式）** | `rec:{user_id}:{item_id}` | 极低（< 5%，新客/首访全 Miss） | 几乎每次曝光都调用 LLM |
| **按离散特征元组（推荐）** | `rec:{md5(canonical({tags, filtered_item}))}` | **极高（可达 60%~90%+）** | 相同偏好人群跨用户共享同一条高质量文案 |

### 2. 硬超时降级与“无副作用只读”契约
- 嵌入式 AI 微能力属于**体验增强层（Enhancement）**而非核心阻断层：超过硬 SLA（推荐语 `1.5s`）立即切回确定性规则模板，宁可展示朴素模板也不让用户看到加载转圈或白屏。
- 表单抽槽与票据 OCR 必须保持**纯无状态只读接口**，返回 `{key, value, confidence}` 由调用方前端展示确认后才允许提交写库。

---

## 三、设计原则

1. **离散特征元组跨用户语义缓存原则（Feature-Tuple Semantic Caching）**：
   - 将原始画像压缩为有限离散标签 `tags`（如价格档位、核心品类、偏好标签），并用 `tags` 对标的字段进行相关性裁剪后，按 `md5(json.dumps({"tags": tags, "item": filtered_item}, sort_keys=True))` 写入缓存（TTL 1~7 天）。
2. **冷热双轨 Prompt 与严苛硬超时降级原则（Dual-Track & Hard Timeout）**：
   - 按核心 `P0` 标签有无自动分流：**有 P0 标签**走个性化切入模板；**无 P0 标签**走冷启动模板并注入全局热门/销量榜背书。
   - 强制设置硬超时阈值（如推荐文案 `1.5s`）；超时、异常或空响应瞬间降级为规则拼接模板。文案中约定轻量标记（如 `**亮点**`），后端正则剥离星号后结构化输出 `{"desc": 正文, "highlights": [...]}` 供前端渲染高亮胶囊。
3. **显式关闭思考链与 `reasoning_content` 双字段兼容防御原则**：
   - 对于单次短文本生成/结构化抽槽接口，显式传入 `"thinking": {"type": "disabled"}` 压榨延迟。
   - **必配线上怪癖防御**：解析 OpenAI 兼容响应时，若 `message.content` 为空白，必须自动回退读取 `message.reasoning_content`，再做 Markdown 代码块（```` ```json ````）剥离与 JSON 解析。
4. **只读零副作用抽槽与置信度确认原则**：
   - 抽槽 Prompt 必须注入基准日期 `today`（用于归一化“上周/上个月/明天”等相对时间），强制要求 Schema 内**每个 key 必须出现，未识别置 `null`**，并为每项输出置信状态（`RECOGNIZED` / `PENDING_CONFIRM`）；
   - 多模态票据提取应同时输出归一化结构字段（金额强制正数、日期统一 `YYYY-MM-DD`）与 `raw_text` 全文兜底，绝不直接修改业务数据库。
5. **批量表格与自由文本结构化抽取加固原则（Dirty Input Hardening & Batched Concurrency）**：
   - **脏表格智能表头与双编码兼容**：导出的 Excel/CSV 顶部常混杂说明行，须选取**非空单元格数量最多**的行作为真实表头；CSV 依次尝试 `utf-8-sig` 与 `gb18030` 解码，日期/时间对象统一转为 JSON 安全字符串。
   - **有界分批并发抽取**：设定总行数上限（如 `max_rows=200`）与小批切片（如 `batch_rows=8`），以有界 `ThreadPoolExecutor`（如 `max_workers=4`）并发调用模型，避免单批输出超长截断或串行超时；进阶应支持**部分批次成功返回 + `failed_batches` 明细回报**。
   - **防重复 DoS 折叠与确定性 `Decimal` 清洗**：自由文本入模前折叠超长连续重复字符（如 ≥20 次重复汉字）；业务后处理必须区分“真实全额退款/未消费取消”与“底部含退款须知说明的正常消费”，并使用 `Decimal`（`ROUND_HALF_UP`）清洗币种、千分位、万单位换算与时长分钟化，剔除混入明细的用量/汇总行。

---

## 四、推荐实现方式

### 1. 执行时序图（特征级缓存 + 硬超时降级）

```mermaid
sequenceDiagram
    autonumber
    participant Page as 业务列表 / 详情页
    participant Svc as 嵌入式微能力服务
    participant Cache as Redis 特征元组缓存
    participant LLM as 推理网关 (thinking=disabled)
    participant Fallback as 规则模板降级器

    Page->>Svc: 请求个性化推荐语 (user_id, item_id)
    Svc->>Svc: 提取离散 P0 标签 tags + 裁剪标的特征 item
    Svc->>Svc: 计算 key = md5(canonical({tags, item}))
    Svc->>Cache: GET key
    alt 缓存命中 (跨用户共享)
        Cache-->>Svc: 返回已生成文案
        Svc-->>Page: ~5ms 返回 {desc, highlights}
    else 缓存未命中
        Svc->>Svc: 分流 Prompt (有P0=个性化 / 无P0=冷启动热销榜)
        Svc->>LLM: POST /chat/completions (timeout=1.5s, thinking=disabled)
        alt 按时返回且 content/reasoning_content 有效
            LLM-->>Svc: 返回带 **亮点** 文案
            Svc->>Cache: SET key value TTL=7d
            Svc-->>Page: 解析 {desc, highlights} 返回
        else 超时 (>1.5s) / 异常 / 空响应
            Svc->>Fallback: build_rule_fallback(tags, item)
            Fallback-->>Svc: 确定性兜底模板
            Svc-->>Page: 瞬间降级返回（不写缓存，避免脏覆盖）
        end
    end
```

### 2. 生产级 Python 通用代码模板（脱敏 · 开箱即用）

```python
"""
embedded_llm_blueprint.py
高并发严苛 SLA 嵌入式 AI 微能力模板：
1. 离散特征元组语义缓存 + 冷热双轨 + 硬超时降级
2. 只读 Schema 抽槽 + thinking 关闭 + reasoning_content 双字段兼容
"""

from __future__ import annotations

import hashlib
import json
import re
from datetime import date
from typing import Any, Callable, Dict, List, Optional, Tuple

import requests

_HIGHLIGHT_RE = re.compile(r"\*\*(.+?)\*\*")
_FENCE_RE = re.compile(r"```(?:json)?\s*(.*?)\s*```", re.DOTALL)


def extract_model_text(response_json: Dict[str, Any]) -> str:
    """双字段兼容提取：防御关闭 thinking 后正文仍偶发落入 reasoning_content"""
    message = (response_json.get("choices") or [{}])[0].get("message") or {}
    content = (message.get("content") or "").strip()
    if not content:
        content = (message.get("reasoning_content") or "").strip()
    return content


def parse_json_safely(raw_text: str) -> Optional[Dict[str, Any]]:
    """剥离可能存在的 Markdown 代码围栏并安全解析 JSON"""
    text = (raw_text or "").strip()
    if not text:
        return None
    match = _FENCE_RE.search(text)
    if match:
        text = match.group(1).strip()
    try:
        parsed = json.loads(text)
        return parsed if isinstance(parsed, dict) else None
    except json.JSONDecodeError:
        return None


def parse_highlighted_copy(raw_copy: str) -> Dict[str, Any]:
    """将带 **亮点** 的生成文案拆解为前端可直接渲染的 {desc, highlights}"""
    text = raw_copy or ""
    highlights = [h.strip() for h in _HIGHLIGHT_RE.findall(text) if h.strip()]
    clean_desc = text.replace("*", "").strip()
    return {"desc": clean_desc, "highlights": highlights}


# ------------------------------------------------------------------------------
# 1. 离散特征元组语义缓存推荐语生成器
# ------------------------------------------------------------------------------

class FeatureTupleCachedGenerator:
    """按离散画像标签 + 标的特征组合跨用户共享缓存，并配备硬超时规则降级"""

    def __init__(
        self,
        cache_get: Callable[[str], Optional[str]],
        cache_set: Callable[[str, str, int], None],
        llm_call: Callable[[str, float], str],
        p0_keys: Tuple[str, ...] = ("price_band", "category", "core_pref"),
        timeout_sec: float = 1.5,
        cache_ttl: int = 7 * 24 * 3600,
    ):
        self.cache_get = cache_get
        self.cache_set = cache_set
        self.llm_call = llm_call
        self.p0_keys = p0_keys
        self.timeout_sec = timeout_sec
        self.cache_ttl = cache_ttl

    def build_cache_key(self, tags: Dict[str, Any], item_features: Dict[str, Any]) -> str:
        canonical = json.dumps(
            {"tags": tags, "item": item_features},
            sort_keys=True,
            ensure_ascii=False,
        )
        digest = hashlib.md5(canonical.encode("utf-8")).hexdigest()
        return f"emb_llm:rec:{digest}"

    def generate(
        self,
        tags: Dict[str, Any],
        item_features: Dict[str, Any],
        *,
        warm_prompt_fn: Callable[[Dict[str, Any], Dict[str, Any]], str],
        cold_prompt_fn: Callable[[Dict[str, Any]], str],
        fallback_fn: Callable[[Dict[str, Any], Dict[str, Any], bool], str],
    ) -> Dict[str, Any]:
        is_cold_start = not any(tags.get(k) for k in self.p0_keys)
        cache_key = self.build_cache_key({} if is_cold_start else tags, item_features)

        # 1. 跨用户特征元组缓存读取（Fail-Open）
        try:
            cached = self.cache_get(cache_key)
            if cached:
                return {**parse_highlighted_copy(cached), "source": "cache"}
        except Exception:
            pass

        # 2. 冷热双轨 Prompt 构建 + 硬超时调用
        prompt = cold_prompt_fn(item_features) if is_cold_start else warm_prompt_fn(tags, item_features)
        try:
            raw = (self.llm_call(prompt, self.timeout_sec) or "").strip()
            if not raw:
                raise ValueError("empty llm response")
            try:
                self.cache_set(cache_key, raw, self.cache_ttl)
            except Exception:
                pass
            return {**parse_highlighted_copy(raw), "source": "llm"}
        except Exception:
            # 3. 降级结果不写缓存，防止瞬时抖动把兜底模板固化 7 天
            fb = fallback_fn(tags, item_features, is_cold_start)
            return {**parse_highlighted_copy(fb), "source": "fallback"}


# ------------------------------------------------------------------------------
# 2. 只读零副作用 Schema 抽槽器（含置信度标签）
# ------------------------------------------------------------------------------

class ReadOnlySchemaExtractor:
    """从自然语言或 OCR 文本中抽取结构化字段，仅返回待确认结果，不写业务库"""

    ALLOWED_CONFIDENCE = {"RECOGNIZED", "PENDING_CONFIRM"}

    def __init__(self, endpoint_url: str, api_key: str, model: str, timeout_sec: float = 15.0):
        self.endpoint_url = endpoint_url
        self.api_key = api_key
        self.model = model
        self.timeout_sec = timeout_sec

    def extract(
        self,
        query: str,
        field_defs: List[Dict[str, Any]],
        rules: str = "",
        today: Optional[date] = None,
    ) -> Dict[str, Any]:
        ref_date = (today or date.today()).isoformat()
        schema_str = json.dumps(field_defs, ensure_ascii=False, indent=2)
        prompt = (
            f"请根据用户输入抽取 schema 中定义的字段。\n基准日期：{ref_date}\n"
            f"Schema：\n{schema_str}\n{rules}\n"
            "仅输出 JSON：{\"fields\":[{\"key\":\"...\",\"value\":值或null,"
            "\"confidence\":\"RECOGNIZED\"或\"PENDING_CONFIRM\"}]}\n"
            "每个 key 必须出现，未识别置 null，不得编造。\n"
            f"用户输入：{query}"
        )
        body = {
            "model": self.model,
            "temperature": 0,
            "thinking": {"type": "disabled"},  # 显式关闭思考链压低延迟
            "messages": [{"role": "user", "content": prompt}],
        }
        headers = {
            "Content-Type": "application/json",
            "Authorization": f"Bearer {self.api_key}",
        }
        resp = requests.post(
            self.endpoint_url, json=body, headers=headers, timeout=self.timeout_sec
        )
        resp.raise_for_status()
        text = extract_model_text(resp.json())
        parsed = parse_json_safely(text)
        if not parsed or not isinstance(parsed.get("fields"), list):
            raise ValueError("LLM output cannot be parsed as schema fields JSON")

        # 归一化补齐所有 schema key，防御模型漏键或编造非法置信度
        by_key = {item.get("key"): item for item in parsed["fields"] if isinstance(item, dict)}
        normalized = []
        for fd in field_defs:
            key = fd["key"]
            raw_item = by_key.get(key) or {}
            conf = raw_item.get("confidence")
            if conf not in self.ALLOWED_CONFIDENCE:
                conf = "PENDING_CONFIRM"
            normalized.append({
                "key": key,
                "label": fd.get("label", key),
                "value": raw_item.get("value"),
                "confidence": conf,
            })

        values = {i["key"]: i["value"] for i in normalized if i["value"] not in (None, "")}
        return {"today": ref_date, "fields": normalized, "values": values}


# ------------------------------------------------------------------------------
# 3. 批量表格与自由文本抽取加固工具（脏表头/分批并发/防重复DoS/Decimal清洗）
# ------------------------------------------------------------------------------

from concurrent.futures import ThreadPoolExecutor
from decimal import Decimal, ROUND_HALF_UP

_REPEAT_CHAR_RE = re.compile(r"([\u4e00-\u9fff])\1{19,}")
_FULL_REFUND_RE = re.compile(
    r"(?:全额退款|退款全额)(?:成功|完成|已到账)|已全额退(?:款|回)|"
    r"(?:订单(?:已)?取消|已取消).{0,20}(?:未消费|退款|退回)|"
    r"未消费.{0,20}(?:退款|(?:订单)?已?取消)|交易关闭.{0,20}(?:未消费|退款)"
)


def collapse_repeated_text(text: str) -> str:
    """折叠超长连续重复汉字，防御误粘贴/恶意文本耗尽 Token"""
    return _REPEAT_CHAR_RE.sub(lambda m: m.group(1) * 10 + f"（连续重复{len(m.group(0))}次）", text or "")


def locate_header_row(all_rows: List[List[Any]], min_cols: int = 2) -> int:
    """智能定位真实表头：选取非空列数最多的行（跳过导出账单顶部说明行）"""
    best_idx, best_cnt = -1, -1
    for idx, row in enumerate(all_rows):
        cnt = sum(1 for cell in row if cell is not None and str(cell).strip())
        if cnt > best_cnt:
            best_idx, best_cnt = idx, cnt
    return best_idx if best_cnt >= min_cols else -1


def decode_csv_text(file_bytes: bytes) -> str:
    """CSV 双编码回退：兼容 UTF-8 BOM 与国内表格常见的 GB18030"""
    try:
        return file_bytes.decode("utf-8-sig")
    except UnicodeDecodeError:
        return file_bytes.decode("gb18030")


def normalize_currency_decimal(raw: Any, places: int = 2) -> Any:
    """使用 Decimal 安全清洗人民币金额（去符号/千分位/取绝对值/拒绝外币误剥离）"""
    if isinstance(raw, bool) or not isinstance(raw, (str, int, float)):
        return raw
    text = str(raw).strip()
    if re.search(r"[$€£]|USD|EUR|GBP|美元|欧元|英镑", text, re.IGNORECASE):
        return raw
    m = re.fullmatch(r"(?:[¥￥]\s*)?([+\-]?(?:\d{1,3}(?:,\d{3})+|\d+)(?:\.\d+)?)(?:\s*(?:元|人民币))?", text)
    if not m:
        return raw
    num = Decimal(m.group(1).replace(",", "")).copy_abs()
    return format(num.quantize(Decimal(1).scaleb(-places), rounding=ROUND_HALF_UP), "f")


def extract_table_in_batches(
    rows: List[Dict[str, Any]],
    batch_extract_fn: Callable[[List[Dict[str, Any]]], List[Dict[str, Any]]],
    *,
    max_rows: int = 200,
    batch_size: int = 8,
    max_workers: int = 4,
) -> Dict[str, Any]:
    """有界分批并发抽取：支持部分批次成功降级并回报 failed_batches 明细"""
    truncated = rows[:max_rows]
    batches = [truncated[i:i + batch_size] for i in range(0, len(truncated), batch_size)]
    if not batches:
        return {"items": [], "failed_batches": []}

    items: List[Dict[str, Any]] = []
    failed_batches: List[Dict[str, Any]] = []
    with ThreadPoolExecutor(max_workers=min(max_workers, len(batches))) as pool:
        futs = [(idx, pool.submit(batch_extract_fn, b)) for idx, b in enumerate(batches, 1)]
        for idx, fut in futs:
            try:
                batch_items = fut.result() or []
                items.extend(x for x in batch_items if isinstance(x, dict) and not _FULL_REFUND_RE.search(str(x.get("raw_text") or "")))
            except Exception as exc:
                failed_batches.append({"batch": idx, "error": str(exc)})
    return {"items": items, "failed_batches": failed_batches, "truncated_from": len(rows) if len(rows) > max_rows else None}
```

---

## 五、常见反模式

### 1. 生产真实踩坑反模式
- **反模式 A：按 `user_id` 缓存个性化短文案**
  - *后果*：新客与长尾用户缓存命中率趋近于 0，高并发列表页直接将上游 LLM 网关打爆且 Token 成本飙升。
- **反模式 B：只读 `message.content` 忽视推理模型的 `reasoning_content`**
  - *后果*：即便请求参数传了 `"thinking": {"type": "disabled"}`，部分推理模型仍偶发将结果写入 `reasoning_content` 导致业务端误判“模型返回为空”。
- **反模式 C：将降级兜底文案写入长期缓存**
  - *后果*：上游模型仅抖动 10 秒，却把干巴巴的规则模板写进 7 天缓存，导致后续一整周的用户都只能看到降级文案。
- **反模式 D：抽槽/OCR 识别结果未经确认直接覆写业务主表**
  - *后果*：图像反光或语音转写错字（如金额多一个 0）直接污染客户正式档案或财务台账。

### 2. 一般设计风险
- **风险 A：列表页微能力不设硬超时或超时设成 30s**：主页面体验被旁路文案彻底拖垮，应按场景设定 `1.0s ~ 2.0s` 硬上限。
- **风险 B：缓存键混入原始高精度数值（如精确浏览得分 `590.612`）**：导致几乎无人命中同一键，必须先离散化为有限枚举档位（如 `"20-30万"`）。
- **风险 C：表格抽取假定首行即表头且单批全量送入 LLM**：遇到顶部含说明行的导出账单直接解析错乱，行数过多会导致 JSON 输出截断或整表超时失败；且需防止将底部“可申请退款”提示误判为全额退款记录。

---

## 六、Coding Agent 执行指导

当用户需求涉及“列表/详情页 AI 推荐语”、“自然语言表单自动填槽”或“票据图片 OCR 提取”时：

1. **设计前排查 (Pre-check)**：
   - [ ] 确认该微能力的硬 SLA 上限（如列表页建议 `≤ 1.5s`）以及超时降级模板文案。
   - [ ] 确认用户画像标签中哪些属于可离散化缓存键，哪些是冷启动判断所需的 `P0` 核心标签。
2. **实现约束**：
   - [ ] 生成类微能力必须采用**特征元组 MD5 缓存**，且降级结果绝不写入缓存。
   - [ ] 所有 OpenAI 兼容短耗时调用必须传 `"thinking": {"type": "disabled"}` 并统一经过 `extract_model_text()` 双字段兼容提取器。
   - [ ] 抽槽与 OCR 接口必须保持只读无副作用，逐字段返回 `RECOGNIZED / PENDING_CONFIRM` 置信度与全量 Schema key。
3. **何时向用户确认 (Clarification Triggers)**：
   - [ ] 确认冷启动无画像时，是否有全局热门榜单/默认亮点字段可供背书？
   - [ ] 确认 OCR / 抽槽字段中哪些允许自动预填，哪些需要前端高亮强制人工二次核对？

---

## 七、验证清单 (Verification Checklist)

- [ ] **跨用户缓存命中测试**：构造两个 `user_id` 不同但离散 `tags` 与 `item_features` 完全相同的请求，断言第二次请求命中缓存且 LLM 调用次数仅为 1。
- [ ] **硬超时与不脏写缓存测试**：Mock LLM 睡眠超过 `timeout_sec`（如 2s），断言接口在阈值内返回规则降级模板（`source="fallback"`），且断言 `cache_set` 未被调用。
- [ ] **`reasoning_content` 兼容测试**：Mock 响应 `{"choices":[{"message":{"content":"","reasoning_content":"{\"fields\":[]}"}}]}`，断言仍能正确提取 JSON 而不报空响应错。
- [ ] **相对日期归一化与补全测试**：传入 `today=2026-12-21` 与口语 `"上周"`，断言输出标准 `YYYY-MM-DD`；验证模型漏返回某 key 时，输出仍包含该 key 且 `value=None`。
- [ ] **高亮标记拆解测试**：输入 `"主打**超长续航**和**大空间**，快来看看"`，断言解析出 `desc="主打超长续航和大空间，快来看看"` 与 `highlights=["超长续航", "大空间"]`。
- [ ] **脏表格表头与双编码测试**：构造前 5 行为说明文字、第 6 行为真实表头的 Excel 及 GB18030 编码 CSV，断言准确识别表头并完成解析。
- [ ] **分批并发局部降级与退款防误杀测试**：模拟 3 批中第 2 批抛错，断言仍返回第 1/3 批结果并在 `failed_batches` 标记第 2 批；构造含 `"如需退款请联系客服"` 的正常消费断言不被过滤，构造 `"订单取消，全额退款成功"` 断言被剔除。
- [ ] **重复字符折叠与 Decimal 清洗测试**：输入连续 100 个重复汉字断言被折叠；输入 `"¥1,234.567元"` 与 `"USD 50"` 断言前者清洗为 `"1234.57"`、后者保留原币种不被错误剥离。

---

## 八、来源与依据

- **原始文档依据**：
  - `19-主动式Agent、流式直出卡片与离线预计算架构演进.md`（第五节）：特征级推荐语语义缓存、1.5s 硬超时规则降级、无副作用 Schema 抽槽、`thinking=disabled` 与 `reasoning_content` 兼容防御、多模态票据 OCR。
  - `20-Fail-Closed诊断分析卡与批量结构化抽取实践.md`（第五节）：脏表格智能表头与 CSV 双编码、有界分批并发抽取、防重复字符折叠、`Decimal` 数值清洗与全额退款防误杀（模板已升维补充 `failed_batches` 局部降级回报）。
- **经验属性**：
  - **已验证经验（Source-Verified）**：按离散标签组合而非按 `user_id` 缓存大幅提升命中率；`reasoning_content` 回退机制有效消除了推理模型偶发空正文故障；只读置信度抽槽守住了数据写入安全底线。
