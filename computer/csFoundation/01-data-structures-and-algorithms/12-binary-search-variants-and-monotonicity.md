---
title: 6.2 二分查找及其变体（边界条件与单调性抽象）
domain: 01-数据结构与算法
priority: P0
status: 已理解 / 待复习
tags: [binary-search, lower-bound, upper-bound, monotonicity, binary-search-on-answer]
updated: 2026-12-18
verified: false
quiz_result: 完成 6.2 正式学习与验收，标为已理解 / 待复习
---

# 6.2 二分查找及其变体（边界条件与单调性抽象）

> **一句话定位**：通过严格守住搜索区间不变量消除二分边界 Bug，掌握 Lower/Upper Bound 计数，并将二分抽象为“利用单调性/二段性寻找可行边界（二分答案）”。

## 1. 区间不变量与防溢出
- **防止中点计算溢出**：始终使用 `mid = left + ((right - left) >>> 1)`（或 `left + (right - left) / 2`），避免 `left + right` 整数溢出。
- **两套主流区间不变量**：
  | 写法 | 循环条件 | 命中/收缩更新 |
  | :--- | :---: | :--- |
  | **左闭右闭 `[left, right]`** | `while (left <= right)` | `left = mid + 1`；`right = mid - 1` |
  | **左闭右开 `[left, right)`** | `while (left < right)` | `left = mid + 1`；`right = mid` |

---

## 2. Lower Bound / Upper Bound 与区间计数
- **Lower Bound**：查找有序序列中**第一个 `>= target`** 的位置（若全小于 `target`，返回 `n`）；
- **Upper Bound**：查找有序序列中**第一个 `> target`** 的位置（若全小于等于 `target`，返回 `n`）；
- **区间内 `target` 出现次数**：`upperBound - lowerBound`（直接得到精确频次）。

```java
// 左闭右开 [0, n) 求 Lower Bound（第一个 >= target）
int lowerBound(int[] nums, int target) {
    int left = 0, right = nums.length;
    while (left < right) {
        int mid = left + ((right - left) >>> 1);
        if (nums[mid] >= target) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }
    return left;
}
```

---

## 3. 二分本质抽象：单调性与“二分答案”
- **本质认知**：二分查找的本质是**利用单调性（或二段性：`false ... false | true ... true`）寻找分界点**，**并不局限于物理上的有序数组**。
- **二分答案（Binary Search on Answer）**：
  - 当直接构造最优解很困难，但给定一个候选值 $x$ 后，判断“$x$ 是否满足条件（`check(x)`）”相对容易，且 `check(x)` 在答案空间上具有**单调性**（例如 $x$ 可行则所有 $> x$ 都可行）时；
  - 就可以在答案的值域 `[minAns, maxAns]` 上直接二分搜索**最小可行答案**或**最大可行答案**（常见于最小化最大负载、限流/分片阈值求解）。
