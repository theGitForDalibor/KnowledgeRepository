---
name: grounded-fact-verification
domain: ai-agent
description: "可信检索取证与 Fail-Closed 诊断分析管线规范。适用于财务、定价、风控、医疗、运维诊断等“严禁编造数字”的严肃 AI 分析场景：通过检索结果时效门控、逐字 quote 与中文数字区间回查、URL 归属校验、失败反馈重抽与成功搜索词固化缓存，结合 Fail-Closed 规则引擎优先、有界 LLM 数值预估、文案润色数字/标记集合守恒（含否定式禁词豁免）以及可解释空态自查诊断，彻底杜绝幻觉结论。"
version: 1.0.0
tags:
  - grounding
  - fact-verification
  - fail-closed
  - anti-hallucination
  - search-self-healing
  - copy-guard
  - explainable-empty-state
target_stack:
  - Python 3.10+ (ThreadPoolExecutor / Redis)
  - Any Search API + OpenAI-Compatible LLM
---

# Skill: grounded-fact-verification (可信检索取证与 Fail-Closed 诊断管线)

## 一、Skill 基本信息

- **证据等级**：`Source-Verified`（源自严肃诊断分析卡生产源码审计与通用化抽象）
- **适用场景**：
  任何对**数字准确性、事实可溯源性与合规表述**有零容忍要求的 AI 分析系统：
  1. 费用/账单诊断与异常审计（如“是否超出同城均价/合同标准”）；
  2. 定价与市场基准比对（需联网检索实时参考价，无可靠证据不得瞎猜）；
  3. 严肃诊断卡片生成（需要既口语化润色，又保证数字与富文本高亮标记 100% 不被篡改）；
  4. 合规/风控/医疗初筛报告（无充分样本或证据不足时必须拒出结论并给出可自查原因）。
- **解决的问题**：
  1. 联网搜索 + LLM 抽取基准值时，模型易过期引用、改写原文捏造数值或编造不存在的参考链接；
  2. 主搜索词冷门导致每次请求都搜不到，重复浪费检索额度与延迟；
  3. 数据不足时开发习惯写死“默认均价/默认次数”凑出结论，误导用户并引发严重信任/合规风险；
  4. LLM 在二次润色或预估金额时擅自修改数字、丢失前端高亮标记或吐出绝对化违规词；
  5. 不出结论时只返回模糊的“暂无数据”，研发和运营无法排查是缺字段、样本不足还是搜索失败。
- **互斥边界**：
  - 本 Skill 聚焦 **离线/准实时严肃数值诊断、外部检索证据校验与 Fail-Closed 文案/数值护栏**；
  - 若任务聚焦“在线聊天回复遗漏卡片占位符后的 500ms 无工具自愈”，请选 **`agent-self-correction`**；
  - 若任务聚焦“列表/详情页 1.5s 硬超时推荐短文案或只读表单/表格抽槽”，请选 **`high-sla-embedded-llm-service`**。
- **关键词**：`Grounded Extraction`, `Quote Verification`, `Chinese Number Parsing`, `Query Self-Healing`, `Fail-Closed Pipeline`, `Number Conservation`, `Explainable Empty State`

---

## 二、核心工程知识

### 1. Fail-Closed vs Fail-Open 选型边界

| 场景类型 | 推荐策略 | 理由与代价 |
| :--- | :--- | :--- |
| 体验增强（推荐导语、缓存异常、旁路埋点） | **Fail-Open** | 失败降级为模板或回源，优先保主流程可用性 |
| **严肃诊断/报价/合规结论（本 Skill）** | **Fail-Closed** | 证据缺失、基准过期、数值超界或润色篡改数字时**一律拒出结论**，展示示例说明与可自查原因 |

### 2. 三层差异化缓存原则
- **最终分析结论**：**严禁缓存**（用户输入/账单/业务状态随时变动，缓存会导致更新后看不到新结论）；
- **外部参考基准**：短期缓存（如 `24h`），读出时必须校验**非空壳可用性（`_is_usable_baseline`）**，无效立即判 miss 重搜；
- **成功搜索词（Self-Healing Query）**：长期固化缓存（如 `30d`），仅在某备选搜索词**成功取到并通过全部三重校验**后写入，持续提高后续首轮命中率。

---

## 三、设计原则

1. **时效门控与三重证据回查原则（Recency Gate & Triple Grounding）**：
   - 外部搜索结果先经发布时间门控（丢弃超出 `max_age_months` 如 18 个月的过期页面，时间缺失时放行）；
   - LLM 抽取的每条事实必须同时通过：**① 逐字 `quote` 子串回查**（去空白后存在于真实搜索正文）、**② 数值/区间回查**（支持阿拉伯数字及中文数字/模糊区间解析如“一千三四百”“X千多”）、**③ `source_url` 归属结果集校验**。
2. **失败反馈重抽 + 多轮换词 + 成功词固化原则**：
   - 校验未过项不直接丢弃整批：将 `{key, reason, quote}` 注入反馈 Prompt，仅针对失败项带约束重抽 1 次；
   - 仍缺失的项按备选搜索词（放宽地域/属性强约束、替换同义词）最多重搜 `N` 轮（推荐 3 轮），**每轮用新结果覆盖旧证据以防无关网页干扰**；成功命中的搜索词固化缓存 30 天。
3. **Fail-Closed 规则优先与有界 LLM 护栏原则**：
   - 核心判定必须由**确定性规则引擎**完成，严禁在代码中配置任何行业默认均价/默认频次凑数；
   - **有界数值预估**：若允许 LLM 修正/预估金额，必须强校验正数与口径上限（例如：基于事实金额 `≤ 1.0×规则额`，基于基准差额 `≤ 1.5×规则额`），超界即拒收不出结论；
   - **润色守恒校验**：LLM 改写自然语言后，必须断言 **① 富文本高亮标记集合归一化一致**、**② 排序后的数值集合完全一致（严禁增删改数字）**、**③ 禁用词检查（需内置“无必然”“不能保证”等否定式豁免防误杀）**。
4. **规则内串行 + 规则间并发 + 可解释空态原则**：
   - 多规则命中时，单规则内「预估 → 润色」串行，规则间用有界线程池并发执行，并按原优先级顺序收割结果；
   - 无结论时返回结构化空态码（`NO_DATA / COPY_FALLBACK / SEARCH_FAILED / INSUFFICIENT_DATA / NO_RULE_HIT`）、示例卡，以及精准到规则 ID、时间窗口过滤后样本数、缺失字段标签的可自查 `brief`（调试开关控制透出 `skipped_rules` 与 `baseline_missing`）。

---

## 四、推荐实现方式

### 1. 可信检索取证与 Fail-Closed 诊断管线

```mermaid
flowchart TD
    In["业务事实输入 + 目标规则集"] --> Cache{"外部基准缓存<br/>(24h + 非空壳校验)"}
    Cache -->|Miss| Search["并发 Web Search<br/>(发布时间门控 ≤18月)"]
    Search --> Extract["LLM 抽取候选基准<br/>(附 quote + source_url)"]
    Extract --> Verify{"三重校验:<br/>quote逐字 + 中英数字 + URL归属"}
    Verify -->|部分失败| Retry["携带失败原因反馈重抽 1 次"]
    Retry -->|仍缺失 ≤3轮| Alt["换同义词/放宽约束重搜<br/>(新证据替换旧证据)"]
    Alt -->|成功| Pin["固化成功搜索词 (30d TTL)"]
    Verify -->|通过| Rules["确定性规则引擎<br/>(禁用默认魔数凑数)"]
    Pin --> Rules
    Cache -->|Hit| Rules
    Rules -->|命中| Guard["有界 LLM 预估护栏<br/>(正数 + 口径倍比上限)"]
    Guard --> Polish["文案润色 + 守恒校验<br/>(标记一致 + 数字集合一致 + 否定豁免禁词)"]
    Polish -->|全部通过| Emit["输出正式诊断卡"]
    Rules -->|未命中/缺字段| Empty["Fail-Closed 空态:<br/>示例卡 + 可自查原因 brief"]
    Guard -->|越界拒收| Empty
    Polish -->|守恒失败| Empty
```

### 2. 生产级 Python 通用代码模板（脱敏 · 开箱即用）

```python
"""
grounded_verification_blueprint.py
可信检索取证（逐字 quote + 中文数字区间 + 换词自愈）与 Fail-Closed 数值/文案守恒护栏
"""

from __future__ import annotations

import hashlib
import json
import re
from concurrent.futures import ThreadPoolExecutor, wait
from datetime import date, datetime, timedelta
from typing import Any, Callable, Dict, List, Optional, Tuple

# ------------------------------------------------------------------------------
# 1. 时效门控与中文数字区间回查校验器
# ------------------------------------------------------------------------------

_CN_DIGITS = {
    "零": 0, "〇": 0, "一": 1, "二": 2, "两": 2, "三": 3, "四": 4,
    "五": 5, "六": 6, "七": 7, "八": 8, "九": 9,
}
_CN_UNITS = {"十": 10, "百": 100, "千": 1000, "万": 10000}
_CN_RUN_RE = re.compile(r"[零〇一二两三四五六七八九十百千万]+")


def _normalize_ws(text: str) -> str:
    return re.sub(r"\s+", "", text or "")


def filter_recent_results(
    results: List[Dict[str, Any]], max_age_months: int = 18
) -> List[Dict[str, Any]]:
    """丢弃超过 max_age_months 的过期检索结果；publish_time 缺失时放行"""
    if max_age_months <= 0:
        return results
    cutoff = date.today() - timedelta(days=int(max_age_months * 30))
    fresh: List[Dict[str, Any]] = []
    for item in results:
        raw = str(item.get("publish_time") or "").strip()
        m = re.search(r"(\d{4})[-/年](\d{1,2})[-/月](\d{1,2})", raw)
        if not m:
            fresh.append(item)
            continue
        try:
            pub = date(int(m.group(1)), int(m.group(2)), int(m.group(3)))
            if pub >= cutoff:
                fresh.append(item)
        except ValueError:
            fresh.append(item)
    return fresh


def _parse_cn_int(run: str) -> Optional[int]:
    total, section, num = 0, 0, 0
    for ch in run:
        if ch in _CN_DIGITS:
            num = _CN_DIGITS[ch]
        elif ch in _CN_UNITS:
            unit = _CN_UNITS[ch]
            if unit == 10000:
                section = (section + num) * unit
                total += section
                section = 0
            else:
                section += (1 if num == 0 else num) * unit
            num = 0
        else:
            return None
    return total + section + num


def _cn_numbers_in_text(text: str) -> List[Any]:
    """提取中文数字及常见模糊区间（如“一千三四百”“两千多”）"""
    found: List[Any] = []
    for m in _CN_RUN_RE.finditer(text or ""):
        run = m.group(0)
        if not any(u in run for u in "十百千万"):
            continue
        fuzzy = False
        for fm in re.finditer(
            r"([一二两三四五六七八九])([千万])([一二三四五六七八九])([一二三四五六七八九])([百十])",
            run,
        ):
            base = _CN_DIGITS[fm.group(1)] * _CN_UNITS[fm.group(2)]
            sub = _CN_UNITS[fm.group(5)]
            found.append((base + _CN_DIGITS[fm.group(3)] * sub, base + _CN_DIGITS[fm.group(4)] * sub))
            fuzzy = True
        for fm in re.finditer(r"([一二两三四五六七八九])([千万])多", run):
            base = _CN_DIGITS[fm.group(1)] * _CN_UNITS[fm.group(2)]
            found.append((base, base * 2))
            fuzzy = True
        if not fuzzy:
            val = _parse_cn_int(run)
            if val is not None and val > 0:
                found.append(val)
    return found


def quote_contains_number(quote: str, target: float) -> bool:
    if f"{target:g}" in quote or str(int(target)) in quote:
        return True
    for cn in _cn_numbers_in_text(quote):
        if isinstance(cn, tuple) and (cn[0] - 1 <= target <= cn[1] + 1):
            return True
        if isinstance(cn, (int, float)) and abs(cn - target) <= max(1.0, abs(target) * 0.02):
            return True
    return False


def verify_grounded_item(item: Dict[str, Any], search_results: List[Dict[str, Any]]) -> Tuple[bool, str]:
    """三重防幻觉校验：逐字 quote + 数值回查 + 来源 URL 归属"""
    quote = _normalize_ws(item.get("quote") or "")
    if not quote:
        return False, "EMPTY_QUOTE"

    haystack = "".join(
        _normalize_ws(r.get("title", "")) + _normalize_ws(r.get("snippet", "")) + _normalize_ws(r.get("content", ""))
        for r in search_results
    )
    if quote not in haystack:
        return False, "QUOTE_NOT_FOUND"

    if item.get("value_type") == "range":
        bounds = item.get("range") or []
        if len(bounds) != 2 or any(b is None for b in bounds):
            return False, "INVALID_RANGE"
        for b in bounds:
            if not quote_contains_number(quote, float(b)):
                return False, "VALUE_NOT_IN_QUOTE"
    else:
        val = item.get("value")
        if isinstance(val, (int, float)) and not isinstance(val, bool):
            if not quote_contains_number(quote, float(val)):
                return False, "VALUE_NOT_IN_QUOTE"

    url = item.get("source_url") or ""
    if url and not any(url == r.get("url") for r in search_results):
        return False, "URL_NOT_IN_RESULTS"
    return True, ""


# ------------------------------------------------------------------------------
# 2. 失败反馈重抽 + 换词自愈 + 成功词固化缓存执行器
# ------------------------------------------------------------------------------

class SelfHealingBaselineFetcher:
    """并发搜索 → 校验 → 反馈重抽 → 多轮换词 → 成功搜索词固化（30d TTL）"""

    def __init__(
        self,
        search_fn: Callable[[str], List[Dict[str, Any]]],
        extract_fn: Callable[[Dict[str, str], Dict[str, List[Dict[str, Any]]], str], List[Dict[str, Any]]],
        alt_query_fn: Callable[[Dict[str, Any]], List[str]],
        cache_get: Callable[[str], Any],
        cache_set: Callable[[str, Any, int], bool],
        *,
        baseline_ttl: int = 86400,
        query_ttl: int = 30 * 86400,
        max_alt_rounds: int = 3,
        max_workers: int = 4,
    ):
        self.search_fn = search_fn
        self.extract_fn = extract_fn
        self.alt_query_fn = alt_query_fn
        self.cache_get = cache_get
        self.cache_set = cache_set
        self.baseline_ttl = baseline_ttl
        self.query_ttl = query_ttl
        self.max_alt_rounds = max_alt_rounds
        self.max_workers = max_workers

    @staticmethod
    def _hash_key(prefix: str, namespace: str, key: str) -> str:
        digest = hashlib.md5(f"{namespace}:{key}".encode("utf-8")).hexdigest()
        return f"{prefix}:{namespace}:{digest}"

    def _is_usable(self, item: Any) -> bool:
        if not isinstance(item, dict):
            return False
        v = item.get("value")
        if isinstance(v, (int, float)) and not isinstance(v, bool):
            return True
        b = item.get("range")
        return isinstance(b, list) and len(b) == 2 and all(isinstance(x, (int, float)) for x in b)

    def fetch(self, namespace: str, plan: List[Dict[str, Any]]) -> Tuple[Dict[str, Dict[str, Any]], List[str]]:
        resolved: Dict[str, Dict[str, Any]] = {}
        pending: List[Dict[str, Any]] = []

        for entry in plan:
            k = entry["key"]
            cached = self.cache_get(self._hash_key("gf:base", namespace, k))
            if self._is_usable(cached):
                resolved[k] = cached
                continue
            saved_q = self.cache_get(self._hash_key("gf:query", namespace, k))
            if isinstance(saved_q, dict) and saved_q.get("query"):
                entry = {**entry, "query": saved_q["query"]}
            pending.append(entry)

        def _search_many(entries: List[Dict[str, Any]]) -> Dict[str, List[Dict[str, Any]]]:
            out: Dict[str, List[Dict[str, Any]]] = {}
            with ThreadPoolExecutor(max_workers=max(1, self.max_workers)) as pool:
                futs = {pool.submit(self.search_fn, e["query"]): e["key"] for e in entries}
                done, _ = wait(futs, timeout=10.0)
                for f in done:
                    k = futs[f]
                    try:
                        out[k] = filter_recent_results(f.result() or [])
                    except Exception:
                        out[k] = []
                for k in futs.values():
                    out.setdefault(k, [])
            return out

        def _run_round(entries: List[Dict[str, Any]], evidence: Dict[str, List[Dict[str, Any]]]) -> None:
            subset = {e["key"]: e["desc"] for e in entries}
            feedback = ""
            for attempt in (1, 2):
                items = self.extract_fn(subset, {k: evidence.get(k, []) for k in subset}, feedback) or []
                failures = []
                for it in items:
                    k = it.get("key")
                    if k not in subset:
                        continue
                    ok, reason = verify_grounded_item(it, evidence.get(k, []))
                    if ok and self._is_usable(it):
                        resolved[k] = it
                    else:
                        failures.append((k, reason, (it.get("quote") or "")[:80]))
                if not failures or attempt == 2:
                    break
                feedback = (
                    "以下基准项未通过校验，请仅重抽失败项并逐字复制原文 quote：\n"
                    + "\n".join(f"- key={k} reason={r} quote={q}" for k, r, q in failures)
                )

            for e in entries:
                if e["key"] in resolved:
                    self.cache_set(self._hash_key("gf:base", namespace, e["key"]), resolved[e["key"]], self.baseline_ttl)
                    self.cache_set(self._hash_key("gf:query", namespace, e["key"]), {"query": e["query"]}, self.query_ttl)

        if pending:
            ev = _search_many(pending)
            _run_round(pending, ev)

        alt_idx: Dict[str, int] = {}
        for _ in range(self.max_alt_rounds):
            still_missing = [e for e in pending if e["key"] not in resolved]
            if not still_missing:
                break
            alt_entries = []
            for e in still_missing:
                cands = self.alt_query_fn(e)
                i = alt_idx.get(e["key"], 0)
                if i < len(cands):
                    alt_entries.append({**e, "query": cands[i]})
                    alt_idx[e["key"]] = i + 1
            if not alt_entries:
                break
            # 用新一轮搜索证据替换旧证据，防止无关结果干扰
            alt_ev = _search_many(alt_entries)
            _run_round(alt_entries, alt_ev)

        missing = [e["key"] for e in plan if e["key"] not in resolved]
        return resolved, missing


# ------------------------------------------------------------------------------
# 3. 有界数值预估护栏 & 文案润色数字/标记守恒校验
# ------------------------------------------------------------------------------

_MARKER_RE = re.compile(r"\[\[([bh]):(.+?)\]\]")
_NEGATION_EXEMPTIONS = ("无必然", "不存在必然", "并非必然", "不一定", "不能保证", "无法保证")


def accept_bounded_estimate(
    estimate: Optional[Dict[str, Any]],
    *,
    rule_amount: float,
    basis: str = "fact",
    diff_multiplier: float = 1.5,
) -> Optional[float]:
    """Fail-Closed 验收 LLM 预估金额：必须为正数且不超过口径上限"""
    if not estimate or rule_amount <= 0:
        return None
    try:
        val = float(estimate.get("saving_amount"))
    except (TypeError, ValueError):
        return None
    if val <= 0:
        return None
    upper = rule_amount if basis == "fact" else rule_amount * diff_multiplier
    return round(val, 2) if val <= upper + 0.01 else None


def verify_copy_conservation(
    original: Dict[str, str],
    polished: Dict[str, Any],
    banned_words: Tuple[str, ...] = ("必然", "保证", "最优", "绝对"),
) -> bool:
    """校验润色后：富文本标记集合一致 + 数字集合绝对守恒 + 无禁用词（豁免否定表达）"""
    for field, orig_text in original.items():
        new_text = polished.get(field)
        if not isinstance(new_text, str) or not new_text.strip():
            return False

        norm_markers = lambda s: [re.sub(r"(?<=\d)\s*元(?=$|/)", "", m.group(2).strip()) for m in _MARKER_RE.finditer(s)]
        if norm_markers(orig_text) != norm_markers(new_text):
            return False

        nums = lambda s: sorted(float(x) for x in re.findall(r"\d+(?:\.\d+)?", s or ""))
        if nums(orig_text) != nums(new_text):
            return False

        cleaned = new_text
        for neg in _NEGATION_EXEMPTIONS:
            cleaned = cleaned.replace(neg, "")
        if any(w in cleaned for w in banned_words):
            return False
    return True
```

---

## 五、常见反模式

### 1. 生产真实踩坑反模式
- **反模式 A：检索失败或缺字段时使用写死的“默认均价/默认次数”凑结论**
  - *后果*：输出看似专业实则凭空编造的财务/诊断建议，直接损害业务公信力并带来合规客诉。必须贯彻 Fail-Closed。
- **反模式 B：仅凭 LLM 输出的 `confidence: "high"` 信任抽取数字**
  - *后果*：大模型对编造的数字同样会自信地打 `high`。必须强制回查逐字 `quote` 子串、数值（含中文表达）与 URL 归属。
- **反模式 C：将最终诊断结论长期缓存**
  - *后果*：用户刚更新或补录一条新单据，页面却继续展示昨天的旧结论，造成“数据明明改了但 AI 不认账”。
- **反模式 D：文案润色只用 Prompt 叮嘱“不要改数字”而不做代码后验**
  - *后果*：LLM 在口语化改写时极易把 `1,250` 写成 `1200` 或把单价差额改写成总差额。必须执行 `verify_copy_conservation()` 硬校验。

### 2. 一般设计风险
- **风险 A：换词重搜时把旧搜索结果和新结果混杂喂给 LLM**：噪声翻倍干扰抽取，每轮应替换对应 `key` 的证据集合。
- **风险 B：禁用词拦截不做否定式豁免**：把严谨提示“无必然因果关系”“不能保证一定节省”误判为违规词拦截。
- **风险 C：规则逻辑、检索、模板与推送堆进单文件（如 4,000+ 行上帝服务）**：难以单测和分阶段灰测，应按 `providers / baseline_search / rules / copy_guard / pipeline` 模块化拆分。

---

## 六、Coding Agent 执行指导

当用户需求涉及“联网检索基准比对”、“AI 财务/账单/定价/医疗/运维诊断卡”或“严肃文案润色与空态说明”时：

1. **架构前检查 (Pre-check)**：
   - [ ] 明确该场景属于 **Fail-Closed**（绝不编造）还是 **Fail-Open**（体验增强）。若涉及真实金额、合同、法规或风险诊断，必须采用本 Skill 的 Fail-Closed 管线。
   - [ ] 拆分三层缓存策略：最终结论禁缓存、外部基准短期缓存（带非空壳检查）、成功搜索词长期固化。
2. **实现约束**：
   - [ ] 外部检索抽取项必须落地三重校验（逐字 `quote` + 数值含中文区间解析 + `source_url` 归属）。
   - [ ] LLM 数值预估必须加口径硬上限；LLM 文案润色必须通过标记与数字集合守恒校验（带否定式豁免），失败 2 次即拒收。
   - [ ] 无结论路径必须输出结构化空态码、`brief`（精确到窗口样本数/缺失字段/跳规原因）与可选调试 `data_status`。
   - [ ] 按职责拆分模块，严禁写出几千行单文件大杂烩。
3. **何时向用户确认 (Clarification Triggers)**：
   - [ ] 确认外部参考基准允许的最大陈旧时长（默认建议 `18` 个月）以及搜索失败后的换词轮数上限（默认 `3` 轮）。
   - [ ] 确认 LLM 数值预估相对于规则测算值的硬上限倍数（如事实口径 `1.0x`、估算差额口径 `1.5x`）。

---

## 七、验证清单 (Verification Checklist)

- [ ] **逐字 Quote 与中文数字回查测试**：构造改写过的 `quote` 断言被 `QUOTE_NOT_FOUND` 拦截；构造原文含 `"一千三四百元"` 与抽取 `value=1350` 断言通过；构造伪造 URL 断言被 `URL_NOT_IN_RESULTS` 拦截。
- [ ] **空壳基准拒绝与成功词固化测试**：向缓存注入 `{"value": null, "range": null}` 断言触发重搜；模拟备选词命中后断言写入 30 天查询词缓存。
- [ ] **有界预估拒收测试**：Mock `basis="fact"` 且 LLM 返回 `1.2 × rule_amount`，断言被 `accept_bounded_estimate` 拒收返回 `None`。
- [ ] **润色守恒与否定豁免测试**：模拟润色改动任意一位数字或丢失 `[[h:...]]` 标记，断言校验返回 `False`；模拟包含 `"不能保证完全省下"` 断言不被禁用词误杀。
- [ ] **可解释空态测试**：模拟样本不足（如 90 天窗口内仅 1 笔、要求 ≥3 笔），断言输出 `INSUFFICIENT_DATA` 与准确解释文案，且未返回任何编造结论。

---

## 八、来源与依据

- **原始文档依据**：
  - `20-Fail-Closed诊断分析卡与批量结构化抽取实践.md`（§二~§四）：时效门控、三重防幻觉校验（含中文数字区间解析）、失败反馈重抽与成功词固化、Fail-Closed 规则优先、有界 LLM 数值预估、润色守恒校验与可解释空态诊断。
- **经验属性**：
  - **已验证经验（Source-Verified）**：逐字 `quote` + 数字守恒彻底堵住了严肃诊断场景中模型编造基准值和润色篡改金额的高危漏洞；成功搜索词固化持续降低后续重搜失败率。
  - **架构升维**：彻底剥离特定垂类账单与规则阈值，泛化为跨行业可信诊断管线，并警示避免单文件数千行职责耦合。
