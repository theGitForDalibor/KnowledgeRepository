---
title: 2.1 整数编码（补码、溢出与位运算）
domain: 02-计算机组成原理
priority: P1
status: 已理解 / 待复习
tags: [integer-encoding, twos-complement, overflow, bitmask, signed-shift, unsigned-shift, hashmap]
updated: 2026-12-23
verified: false
quiz_result: 完成 2.1 正式学习与验收，标为已理解 / 待复习
---

# 2.1 整数编码（补码、溢出与位运算）

> **一句话定位**：理解计算机统一采用补码的原因与范围不对称性，规避 Java 整数静默溢出、负数取模下标陷阱，并掌握常见位运算与 Bitmask 用法。

## 1. 原码、反码与补码（Two's Complement）
- **为什么统一用补码**：
  1. **消除 `+0` 与 `-0` 的二义性**（`0` 只有唯一编码 `0000...0`）；
  2. **将减法统一转换为加法**（$A - B = A + (-B)_{\text{补}}$），极大简化 CPU ALU 加法器硬件设计。
- **$n$ 位有符号补码范围**：**$[-2^{n-1},\; 2^{n-1} - 1]$**；
  - 范围**正负不对称**（负数多 1 个）：在 Java 32 位 `int` 中，`Integer.MIN_VALUE` 为 $-2^{31}$，而 `Integer.MAX_VALUE` 为 $2^{31} - 1$；
  - **经典坑点**：**`Math.abs(Integer.MIN_VALUE)` 依然返回负数**（因为 $+2^{31}$ 超出 `int` 正数上限发生补码溢出，结果仍为 `Integer.MIN_VALUE`）。

---

## 2. Java 整数溢出与移位 / 取模陷阱
- **静默溢出**：**Java 普通整数运算（`+`、`-`、`*`）发生溢出时不会自动抛异常**（如需检测需使用 `Math.addExact` 等）；
- **二分中点安全写法**：`(left + right) / 2` 在 `left + right` 超过 `Integer.MAX_VALUE` 时会溢出为负数；应写为 **`left + ((right - left) >>> 1)`**；
- **`>>` vs `>>>`**：
  - **`>>`（算术右移）**：高位补**符号位**（保持正负号）；
  - **`>>>`（无符号/逻辑右移）**：高位统一补 **`0`**。
- **负数 `%` 取模陷阱**：Java 中对负数执行 `%` 可能得到**负数结果**（如 `-5 % 8 == -5`），直接作为数组下标会触发 `ArrayIndexOutOfBoundsException`；
- **`HashMap` 位运算优化**：Java `HashMap` 通过 **`h ^ (h >>> 16)`** 将高位特征混入低位，并保证容量为 $2^k$ 时用 **`(capacity - 1) & hash`** 替代取模，同时自然避免了负下标问题。

---

## 3. Bitmask（位掩码）常用操作
用单个整数的不同比特位组合表示多组布尔状态或权限标志：
- **设置某位（Set）**：`flags |= MASK`（**`OR`**）；
- **检查某位（Check）**：`(flags & MASK) != 0`（**`AND`**）；
- **清除某位（Clear）**：`flags &= ~MASK`（**`AND NOT`**）；
- **翻转某位（Toggle）**：`flags ^= MASK`（**`XOR`**）。
