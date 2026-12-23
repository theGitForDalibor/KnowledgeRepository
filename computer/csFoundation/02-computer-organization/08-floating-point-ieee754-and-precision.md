---
title: 2.2 浮点数表示（IEEE 754）与精度丢失
domain: 02-计算机组成原理
priority: P1
status: 已理解 / 待复习
tags: [ieee754, floating-point, precision-loss, bigdecimal, javascript-number, snowflake-id]
updated: 2026-12-23
verified: false
quiz_result: 完成 2.2 正式学习与验收，标为已理解 / 待复习
---

# 2.2 浮点数表示（IEEE 754）与精度丢失

> **一句话定位**：理解 IEEE 754 二进制浮点数的组成与舍入误差根源，牢记金融金额与前后端大整数 ID（Java `long` → JS `Number`）的工程精度避坑规范。

## 1. IEEE 754 结构与精度边界
IEEE 754 浮点数由三部分组成：**Sign（符号位）+ Exponent（指数位）+ Fraction（尾数位）**，且规格化数带有**隐含前导 `1`**：

| 类型 | 总位宽 | Sign / Exponent / Fraction | 指数偏置（Bias） | 十进制有效精度 |
| :--- | :---: | :---: | :---: | :---: |
| **`float`** | 32 位 | `1 / 8 / 23` | `127` | 约 **6～7 位** |
| **`double`** | 64 位 | `1 / 11 / 52` | `1023` | 约 **15～17 位** |

- **为什么 `0.1 + 0.2 != 0.3`**：十进制小数 `0.1` 和 `0.2` 在二进制下是**无限循环小数**，受限于有限尾数位截断，必然产生**浮点舍入误差**。

---

## 2. 工程红线与避坑规范

### 2.1 金融与支付金额计算
- **禁止直接使用 `float` / `double` 表示或计算金额**；
- **规范做法 1（`BigDecimal`）**：必须使用**字符串构造**（`new BigDecimal("0.1")`，禁止 `new BigDecimal(0.1)`），并在除法等运算中显式指定 **`scale`（小数位数）与 `RoundingMode`（舍入模式）**；
- **规范做法 2（最小货币单位整数）**：统一用“分”等整数存储与计算（如 `long`），但**仍需评估大额累计时的整数溢出风险**。

### 2.2 跨语言 JSON 大整数精度丢失（Java `long` → JavaScript `Number`）
- JavaScript 的 `Number` 本质是 IEEE 754 64 位双精度浮点数（尾数 52 位 + 隐含 1 位 = 53 位），其**安全整数范围仅为 $[-(2^{53} - 1),\; 2^{53} - 1]$**（约 16 位十进制数）；
- **典型故障**：Java 后端 64 位 `long` 类型的 **Snowflake ID**（可达 19 位十进制）若以 JSON `number` 直接返回给前端浏览器，JS 解析后会丢失低位精度导致末尾变成 `0` 甚至串号——**工程上必须序列化为 `String` 传输**。
