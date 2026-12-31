# 20 - Fail-Closed 诊断分析卡与批量结构化抽取实践

> **源码审计区间**：`2026-12-10` ~ `2026-12-24`（`Merchant-agent-service` 合入 `ocr-1210` 分支至 `55ae805`；`merchant-gateway` 同期仅调整测试环境地址 `569f48aa`，无架构变更）  
> **核心定位**：剖析系统在「**严肃数值诊断（绝不能编造数字）**」与「**多模态/脏表格/自由文本批量结构化抽取**」两大新业务面上的硬核工程防线。

---

## 一、新增架构全景与模块定位

| 模块 | 文件路径 | 核心职责 |
| :--- | :--- | :--- |
| **AI 诊断分析卡路由** | [app/routes/bill_analysis.py](file:///D:/myProject/Merchant-agent-service/app/routes/bill_analysis.py) | `POST /api/bill/ai-analysis`（强制 `req_id`、关闭 ASCII 转义输出中文、精简对外 5 字段卡片与可选调试 `data_status`） |
| **AI 诊断分析卡核心服务** | [app/services/bill_ai_analysis_service.py](file:///D:/myProject/Merchant-agent-service/app/services/bill_ai_analysis_service.py)（4,625 行） | 账单拉取归一化 → 外部基准搜索与三重防幻觉校验 → 规则引擎（注册 22 条 / 当前启用 8 条） → 有界 LLM 预估与润色守恒校验 → 富文本渲染与异步推送 |
| **表格/文本结构化抽取** | [app/routes/ocr.py](file:///D:/myProject/Merchant-agent-service/app/routes/ocr.py) & [app/services/ocr_service.py](file:///D:/myProject/Merchant-agent-service/app/services/ocr_service.py) | 新增 `/api/ocr/extract-table`（xlsx/csv 有界分批并发抽取）与 `/api/ocr/extract-query`（自由文本抽取 + 防重复 DoS + 语义/数值清洗） |

```mermaid
flowchart TD
    subgraph AnalysisPipeline ["1. Fail-Closed 诊断分析卡管线 (/api/bill/ai-analysis)"]
        Req["请求: user_id / plate_no / bill_category / city / req_id"] --> Fetch["拉取账单与车辆档案快照<br/>(结果绝不缓存)"]
        Fetch --> BaseCache{"外部基准缓存命中?<br/>(24h TTL + _is_usable_baseline)"}
        BaseCache -->|否| Search["并发 Web Search<br/>(18个月时效性过滤)"]
        Search --> Verify["三重校验 verify_item:<br/>逐字quote + 中文数字区间 + URL归属"]
        Verify -->|失败项| FeedbackRetry["带失败原因反馈重抽"]
        FeedbackRetry -->|仍缺失 ≤3轮| AltQuery["换同义词/放宽约束重搜"]
        AltQuery -->|成功| SaveQuery["固化成功搜索词<br/>(30天 TTL)"]
        BaseCache -->|是| Rules["确定性规则引擎 run_rules<br/>(22条注册 / 8条启用)"]
        Verify -->|通过| Rules
        SaveQuery --> Rules
        Rules --> Est["有界 LLM 数值预估<br/>(fact<=1.0x / diff<=1.5x)"]
        Est --> Polish["LLM 文案润色 + 守恒校验<br/>(标记一致 + 数字集合一致 + 禁词否定豁免)"]
        Polish --> Out["有卡: 渲染富文本并推送<br/>无卡: 示例卡 + 可解释空态 brief"]
    end

    subgraph TableExtract ["2. 表格/文本批量抽取管线 (/api/ocr/extract-table & extract-query)"]
        File["xlsx / csv 上传"] --> Header["智能定位表头<br/>(非空列数最多行 + UTF-8-SIG/GB18030)"]
        Header --> Batch["限流截断 (≤200行)<br/>分批 (8行/批) 并发 (≤4线程)"]
        Batch --> Clean["确定性后处理:<br/>全额退款过滤 + 收入单号排除 + Decimal数值清洗"]
    end
```

---

## 二、核心机制一：「外部检索 + 证据回查 + 换词自愈」基准取数管线

在 [bill_ai_analysis_service.py](file:///D:/myProject/Merchant-agent-service/app/services/bill_ai_analysis_service.py#L924-L1550) 中，所有外部市场参考基准（如工时价、均价、电价等）**严禁写死默认值**，一律走联网检索并经过严格验证：

### 1. 时效性门控 (`_filter_by_publish_time`)
- 默认仅保留 `18` 个月内（`BILL_ANALYSIS_BASELINE_MAX_AGE_MONTHS = 18`）的网页结果；
- 若网页未返回发布时间则放行，由后续模型 `confidence` 与校验链路兜底。

### 2. 三重防幻觉强校验 (`verify_item`)
模型抽取的每一项基准必须同时通过三道硬校验，否则直接丢弃：
1. **逐字引用回查（`QUOTE_NOT_FOUND`）**：将 `quote` 与全部搜索结果的 `title/snippet/content` 去除空白后做子串匹配，杜绝模型改写、拼接或捏造原文；
2. **数值回查（`VALUE_NOT_IN_QUOTE`）**：抽取的单点值或区间上下界必须在 `quote` 中真实出现。为兼容中文网页表达，系统内置了 **`_cn_numbers_in_text()`**（可识别标准中文数字以及“一千三四百”“X千多”等模糊区间写法，按 ±2% 或区间边界校验）；
3. **来源 URL 归属校验（`URL_NOT_IN_RESULTS`）**：若输出 `source_url`，必须精确匹配本次搜索结果集中真实存在的 URL。

### 3. 失败反馈重抽 + 多轮换词 + 成功搜索词固化缓存
- **带反馈单次重抽 (`_extract_and_retry`)**：将失败项的 `{key, reason, quote}` 拼入反馈 Prompt，明确要求模型“只针对未通过校验的项重新抽取，且 `quote` 必须逐字复制原文连续片段”。
- **最多 3 轮换词重搜 (`_build_alt_queries`)**：仅针对仍未取到值的 `key`，按预设模板放宽地域/车型强约束或替换同义词重新并发搜索，并**用新一轮结果替换旧证据**，避免无关旧结果干扰抽取。
- **成功搜索词固化（30 天 TTL）**：某基准项经备选搜索词成功取到有效值后，调用 `_save_success_query()` 将其写入 Redis `baa:query:{env}:{category}:{md5}`（TTL 30 天）；下次缓存过期重搜时直接优先复用该高命中搜索词。

### 4. 三层差异化缓存策略
| 层级 | Redis Key / 策略 | TTL | 工程考量 |
| :--- | :--- | :--- | :--- |
| **最终诊断结论** | **不缓存** | `0` | 用户随时可能增删改账单，缓存会导致新账单读不到最新结论 |
| **外部参考基准** | `baa:base:{env}:{category}:{md5}` | `24h` | 读出后强制经 `_is_usable_baseline()` 检验，空壳基准直接判失效重搜 |
| **成功搜索词** | `baa:query:{env}:{category}:{md5}` | `30d` | 只在“取到且通过校验”时写入，失败不写，持续自愈提升首轮命中率 |

---

## 三、核心机制二：Fail-Closed 规则引擎优先 + 有界 LLM 护栏

系统贯彻 **Fail-Closed（数据不足即拒绝出结论）** 原则：任何缺失字段、外部基准缺失或模型校验不通过的情况，均返回空 `cards` + 6 类示例卡 `example_cards` + 精确原因，绝不用默认值或大模型猜测凑数。

### 1. 有界 LLM 数值预估护栏 (`_accept_estimate`)
位于 [bill_ai_analysis_service.py#L730-L745](file:///D:/myProject/Merchant-agent-service/app/services/bill_ai_analysis_service.py#L730-L745)。当 `BILL_ANALYSIS_COPY_MODE = "llm"` 时，模型可基于车辆档案对节省金额做二次预估，但必须通过硬边界验收：
- 必须为合法正数；
- 金额口径为 `fact`（账单事实金额）时：`saving_amount <= rule_amount + 0.01`；
- 金额口径为 `benchmark_diff`（同城基准差额）时：`saving_amount <= rule_amount * 1.5 + 0.01`；
- 未通过校验直接返回 `None` 拒收（Fail-Closed 不出卡）。

### 2. 四段文案润色守恒校验 (`verify_polish`)
位于 [bill_ai_analysis_service.py#L748-L780](file:///D:/myProject/Merchant-agent-service/app/services/bill_ai_analysis_service.py#L748-L780) 与 [#L3282-L3304](file:///D:/myProject/Merchant-agent-service/app/services/bill_ai_analysis_service.py#L3282-L3304)。LLM 仅负责把模板四段文案（`problem / evidence / impact / benefit`）改写得更口语化，最多尝试 2 次，每次必须同时满足：
1. **富文本标记集合一致**：`[[b:...]]` 与 `[[h:...]]` 标记内文字归一化后（`_marker_norm` 仅允许数字后补“元”）顺序与内容完全一致；
2. **数字集合绝对守恒**：`sorted(allowed_numbers(orig)) == sorted(allowed_numbers(new))`，严禁 LLM 新增、删除或改动任何数字；
3. **带否定式豁免的禁用词过滤**：`contains_banned_word()` 拦截绝对化/情绪化词（如“被坑”“必然”“保证”），但先剔除 `"无必然"`、`"不存在必然"`、`"不能保证"` 等否定表达，防止误杀正常严谨陈述。

### 3. 规则内串行 + 规则间并发 + 保序收割
在 `analyze()` 中（[bill_ai_analysis_service.py#L4490-L4506](file:///D:/myProject/Merchant-agent-service/app/services/bill_ai_analysis_service.py#L4490-L4506)），每条命中规则内部严格「AI 预估 → AI 润色」串行，多条命中规则之间通过 `ThreadPoolExecutor(max_workers=min(len(candidates), 5))` 并发执行，主线程按 `candidates` 排序顺序调用 `future.result()` 收割，既将多卡耗时压缩为单卡量级，又严格保留风险等级优先级。

---

## 四、核心机制三：可解释空态自查诊断 (`_resolve_empty_reason` & `_skip_explain`)

位于 [bill_ai_analysis_service.py#L4036-L4160](file:///D:/myProject/Merchant-agent-service/app/services/bill_ai_analysis_service.py#L4036-L4160)。为消除业务排查黑盒，不出卡时系统精确分类：
- `NO_BILL` / `VEHICLE_NOT_FOUND` / `COPY_FALLBACK`（命中但润色或校验拒收）/ `SEARCH_FAILED` / `INSUFFICIENT_DATA` / `NO_RULE_HIT`；
- 借助 `_SAMPLE_META` 与 `_MISSING_FIELD_LABELS`，将跳过原因翻译为人类可读的自查说明（例如：“近 90 天窗口过滤后仅剩 X 笔，不满足最小样本要求（需≥Y笔）”或“缺少字段「充电度数」”）；
- 当 `BILL_ANALYSIS_DEBUG_RESPONSE=True` 时，响应额外透出 `data_status`（`used_bill_ids`、`dropped_bills`、`skipped_rules`、`baseline_missing`、`city_source`）。

---

## 五、核心机制四：批量表格与自由文本结构化抽取加固 (`ocr_service.py`)

在 [ocr_service.py](file:///D:/myProject/Merchant-agent-service/app/services/ocr_service.py#L199-L585) 与 [#L880-L980](file:///D:/myProject/Merchant-agent-service/app/services/ocr_service.py#L880-L980) 中，新增的 `/api/ocr/extract-table` 与 `/api/ocr/extract-query` 补齐了面向真实脏输入的多项防线：

1. **脏表格智能表头与双编码兼容**：
   - 微信/支付宝等导出的账单顶部常带有大段说明文字；`_read_xlsx_rows` 与 `_read_csv_rows` 均自动选取**非空单元格数量最多**的行作为真实表头（至少 2 列非空）；
   - CSV 依次尝试 `utf-8-sig` 与 `gb18030` 解码；`openpyxl` 读取的 `datetime/date/time` 统一转为 JSON 安全字符串。
2. **有界分批并发抽取**：
   - 硬限制最大行数 `_TABLE_MAX_ROWS = 200`，先过滤明确为 `"收入"/"收款"` 的行并收集其 `交易单号`；
   - 按 `_TABLE_BATCH_ROWS = 8` 行切批，以 `ThreadPoolExecutor(max_workers=min(4, batch_count))` 并发调用纯文本 LLM，避免单次上下文过长导致 JSON 截断或串行超时。
3. **自由文本防重复 DoS 折叠**：
   - 在 `extract_query()` 中对连续重复 ≥20 次的相同汉字执行折叠：`前10字（连续重复N次）`，防御恶意/误粘贴超长文本耗尽 Token。
4. **退款语义防误杀与 `Decimal` 确定性清洗**：
   - `_is_full_refund()` 精确识别“全额退款成功/取消且未消费/交易关闭未消费”，同时在 Prompt 与正则中明确放行底部含“可申请退款”“退款须知”的正常消费账单；
   - 按 `交易单号` 二次过滤误混入的收入/收款记录；
   - `_sanitize_amounts()` 使用 `Decimal` 与 `ROUND_HALF_UP` 统一清洗币种符号、千分位、小数位、“万”单位换算、小时/分钟转整数分钟，并剔除误放入费用 `items` 列表的用量指标（电量/升数/里程）及“实付总额/合计”汇总行。

---

## 六、新识别技术债务与演进建议

1. **单文件超级膨胀（4,625 行）**：`bill_ai_analysis_service.py` 在一个文件内混杂账单取数、LLM 客户端、搜索验证、22 条规则函数、文案模板、推送与主流程编排（且顶部注释误写“23 条规则”，实际注册 22 条、其中 14 条在 `_DISABLED_RULE_IDS` 中未启用），建议按 `provider / search / rules / copy / pipeline` 拆包（已同步记入 `13-技术债务与架构改进建议.md`）。
2. **`extract_table` 整批原子失败风险**：当前任一批次调用或 JSON 解析失败会抛出 `OcrServiceError` 导致整张表格失败，缺乏“部分批次成功返回 + `failed_batches` 明细回报”的容错降级。
3. **LLM 底层调用样板重复**：`ocr_service.py` 与 `bill_ai_analysis_service.py` 各自实现了相似的 `requests.post` 重试、`reasoning_content` 回退与 Markdown JSON 围栏剥离逻辑，应下沉为公共模块。
