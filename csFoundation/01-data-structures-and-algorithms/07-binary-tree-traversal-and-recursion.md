---
title: 4.1 二叉树遍历与递归思维
domain: 01-数据结构与算法
priority: P0
status: 已理解 / 待复习
tags: [binary-tree, traversal, recursion, dfs, bfs, iterative-traversal]
updated: 2026-12-01
verified: false
quiz_result: 完成互动学习，迭代中序和后序的完整实现仍需复习，标为已理解/待复习
---

# 4.1 二叉树遍历与递归思维

> **一句话定位**：掌握树的基本度量与四种遍历的信息流向，理解递归调用栈与显式栈/队列迭代之间的等价转换关系。

## 1. 树的基本概念
- **基本组成**：节点（Node）、边（Edge）、根节点（Root，无父节点）、叶子节点（Leaf，无子节点）。
- **深度（Depth）**：从**根节点**到当前节点的**边数**，规定根节点深度为 `0`。
- **高度（Height）**：从当前节点到**最深叶子节点**的最长**边数**，规定叶子节点高度为 `0`；整棵树的高度等于根节点的高度。

## 2. 四种核心遍历与工程语义
| 遍历方式 | 访问顺序 | 核心工程语义与典型场景 |
| :--- | :--- | :--- |
| **前序（Pre-order）** | `根 → 左 → 右` | **自顶向下**传递与处理（如目录树打印、AST 抽象语法树复制与上下文下传） |
| **中序（In-order）** | `左 → 根 → 右` | 在**二叉搜索树（BST）**中，中序遍历结果严格按 Key **有序递增** |
| **后序（Post-order）** | `左 → 右 → 根` | 依赖子节点结果的**自底向上**聚合（如统计目录总大小、释放子树资源、表达式/依赖求值） |
| **层序（Level-order）** | 按层从左到右 | 使用 **FIFO 队列**进行广度优先搜索（BFS），适合最短步数与分层展开 |

### 2.1 具体二叉树三种遍历逐步推演
以如下二叉树为例：
```text
      1
     / \
    2   3
   / \
  4   5
```
- **递归栈帧与执行顺序的关系**：每次递归调用子函数都会在调用栈上压入一个新的栈帧（记录当前节点与返回断点）；当遇到 `null` 触发 Base Case 返回时，控制权回到上一层栈帧继续执行后续语句。**访问当前节点的代码放在递归左/右子树之前、之间还是之后，直接决定了前/中/后序**：
  - **前序（`根 → 左 → 右`）**：进入 `1` 访问 `1` → 进入 `2` 访问 `2` → 进入 `4` 访问 `4`（左右 `null` 返回）→ 回 `2` 进入 `5` 访问 `5`（返回）→ 回 `1` 进入 `3` 访问 `3` → 结果 **`[1, 2, 4, 5, 3]`**。
  - **中序（`左 → 根 → 右`）**：从 `1` 一路向左压栈 `1 → 2 → 4` → `4` 左 `null` 返回后访问 `4`（右 `null` 返回）→ 回到 `2` 访问 `2` 再进入 `5` 访问 `5` → 回到 `1` 访问 `1` 再进入 `3` 访问 `3` → 结果 **`[4, 2, 5, 1, 3]`**。
  - **后序（`左 → 右 → 根`）**：必须等待左右子树全部返回后才访问根：`4`（左右完）→ `5`（左右完）→ `2`（`4,5` 完）→ `3`（左右完）→ `1`（`2,3` 完）→ 结果 **`[4, 5, 2, 3, 1]`**。

## 3. 递归与迭代实现
- **递归三要素**：
  1. **Base Case（终止条件）**：如 `node == null` 直接返回；
  2. **当前层逻辑**：在进入子树前（前序）、两子树之间（中序）或子树返回后（后序）处理当前节点；
  3. **子问题递归**：将问题拆解为左子树与右子树的同构子问题。
- **时空复杂度**：
  - 递归/迭代 DFS 遍历：时间复杂度 **$O(n)$**（每个节点进出栈各一次、访问常数次），辅助栈空间 **$O(h)$**（$h$ 为树高，即最大递归调用栈深度；平衡树为 $O(\log n)$，退化为单链表时最坏 $O(n)$）。
  - 层序遍历（BFS）：时间复杂度 **$O(n)$**，辅助队列空间 **$O(w)$**（$w$ 为树的最大宽度）。
- **三种 DFS 迭代思路**：
  - **前序迭代**：使用显式栈，弹出并访问根后，**先压入右子树，再压入左子树**（确保左子树先出栈）。
  - **中序迭代**：沿左子树一路不断压栈，到达空节点后弹出栈顶访问，再转向其右子树。
  - **后序迭代**：根节点必须等待左右子树全部完成才能访问；可通过逆序遍历思路（`根 → 右 → 左` 收集后再反转得到 `左 → 右 → 根`）或记录上一次访问节点来实现。

### 3.1 递归三种 DFS 遍历代码（Java）
三种递归遍历使用相同的递归结构，区别只在于**访问当前节点 `res.add(root.val)` 放置的位置**。下面三个方法分别对应“进入节点时访问”“左子树返回后访问”“左右子树都返回后访问”。

```java
class TreeNode {
    int val;
    TreeNode left, right;
}

void preorderRecursive(TreeNode root, List<Integer> res) {
    if (root == null) return;           // Base Case
    res.add(root.val);                  // 根：先访问
    preorderRecursive(root.left, res);
    preorderRecursive(root.right, res);
}

void inorderRecursive(TreeNode root, List<Integer> res) {
    if (root == null) return;
    inorderRecursive(root.left, res);   // 左
    res.add(root.val);                  // 根：左子树返回后访问
    inorderRecursive(root.right, res);  // 右
}

void postorderRecursive(TreeNode root, List<Integer> res) {
    if (root == null) return;
    postorderRecursive(root.left, res);
    postorderRecursive(root.right, res);
    res.add(root.val);                  // 根：左右子树都返回后访问
}
```

对上文示例树调用三个方法，结果分别是：
- 前序：`[1, 2, 4, 5, 3]`
- 中序：`[4, 2, 5, 1, 3]`
- 后序：`[4, 5, 2, 3, 1]`

**递归栈帧如何对应遍历顺序**：调用 `preorderRecursive(2)` 时，会先执行节点 2 的访问语句，再调用左子树；调用 `inorderRecursive(2)` 时，先进入左子树，左子树返回后才访问 2；调用 `postorderRecursive(2)` 时，要等左右子树调用都返回后才访问 2。每次调用尚未完成时，其当前节点和后续执行位置都保留在该调用的栈帧中，因此返回时能从正确位置继续。

### 3.2 迭代遍历代码（Java）
```java
List<Integer> inorderIterative(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = root;
    while (curr != null || !stack.isEmpty()) {
        while (curr != null) {         // 沿左子树一路压栈
            stack.push(curr);
            curr = curr.left;
        }
        curr = stack.pop();            // 左子树已空，弹出访问根
        res.add(curr.val);
        curr = curr.right;             // 转向右子树
    }
    return res;
}

// 2. 层序遍历（BFS 队列）
List<Integer> levelOrder(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    if (root == null) return res;
    Deque<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        TreeNode node = queue.poll();
        res.add(node.val);
        if (node.left != null) queue.offer(node.left);
        if (node.right != null) queue.offer(node.right);
    }
    return res;
}
```

## 4. 重点复习清单
- [ ] **迭代中序遍历**与**迭代后序遍历**的完整代码推演与边界实现（本轮重点待复习项）。
- [ ] 树深度、树高度（以边数为定义时根深度 0、叶高度 0）的准确区分。
