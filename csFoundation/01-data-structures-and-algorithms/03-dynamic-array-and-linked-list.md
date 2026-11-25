---
title: 2.1 动态数组与链表
domain: 01-数据结构与算法
priority: P0
status: 已理解 / 待复习
tags: [array, dynamic-array, linked-list, amortized-analysis, cache-locality, lru, arraylist, linkedlist]
updated: 2026-11-25
verified: false
quiz_result: 完成互动学习与推导检验，标为已理解/待复习
---

# 2.1 动态数组与链表

> **一句话定位**：理解连续内存随机访问与离散节点指针串联的底层差异，建立“不能只看局部理论复杂度，必须结合查找成本、内存布局与缓存局部性选型”的工程直觉。

## 1. 数组的内存模型与随机访问
- **连续布局**：数组元素在进程的虚拟地址空间中连续排列。
- **随机访问原理**：已知首地址 `Base` 与单个元素步长 `stride` 后，任意索引 `index` 的地址可通过一次常数时间算术直接定位：
  $$\text{Address} = \text{Base} + \text{index} \times \text{stride}$$
  因此数组支持 **$O(1)$ 随机访问**。
- **Java 存储差异**：
  - `int[]`：连续存储原始 32 位基本类型 `int` 值。
  - `Integer[]` 与 `ArrayList<Integer>`：底层连续存储的是**对象引用**，并不代表堆上的 `Integer` 对象本身在内存中连续。

## 2. 链表的内存模型与访问性能
- **离散串联**：链表由堆上的 `Node` 节点及 `next`/`prev` 引用构成，节点在内存中不要求连续分配。
- **按索引查找**：必须从头节点（或双向链表从距离目标更近的一端）顺着指针逐个追踪，渐进时间复杂度仍为 **$O(n)$**。
- **Pointer Chasing 与预取**：链表的指针追踪会形成前后地址依赖（必须先解引用当前节点才能知道下一节点的地址），会降低 CPU 硬件预取效率，因此遍历通常不如连续数组缓存友好（但不能绝对断言每个节点都必然发生 Cache Miss）。

## 3. 动态数组扩容与均摊复杂度
以**容量翻倍模型**理解动态数组扩容过程：
1. 当容量已满时，申请一块更大的新数组；
2. 将原数组已有元素复制到新数组；
3. 写入新元素。

- **单次 vs 均摊**：普通尾部追加为 $O(1)$；触发扩容的那一次尾部追加为 $O(n)$；连续 $N$ 次尾部追加中，容量翻倍导致的扩容复制总量构成几何级数：
  $$1 + 2 + 4 + \dots + 2^k < 2N$$
  总成本为 $O(N)$，因此尾部追加的**均摊时间复杂度为 $O(1)$**。
- **关键边界**：
  - 均摊分析是确定性总成本平摊，**不是概率平均**；
  - **不应将单次扩容操作说成 $O(1)$**；
  - Java `ArrayList` 的实际扩容策略不保证每次翻倍，常见实现采用约 **1.5 倍**增长（`oldCapacity + (oldCapacity >> 1)`）。

## 4. 数组 vs 双向链表操作复杂度对比

| 操作 | 动态数组 (`ArrayList`) | 双向链表 (`LinkedList`) | 说明 |
| :--- | :---: | :---: | :--- |
| 按索引查询 | $O(1)$ | $O(n)$ | 数组直接计算地址；链表需从头/尾追踪 |
| 尾部追加 | 均摊 $O(1)$（单次扩容 $O(n)$） | $O(1)$ | 双向链表直接挂到 `tail` 后 |
| 头部 / 中间插入 | $O(n)$ | 已知节点引用：$O(1)$<br>按索引/Key：$O(n)$ | 数组需整体搬移后续元素；链表需区分查找与修改 |
| 头部 / 中间删除 | $O(n)$ | 已知节点引用：$O(1)$<br>按索引/Key：$O(n)$ | 同上 |
| 尾部删除 | $O(1)$（不计缩容等额外操作） | $O(1)$ | 两者均直接更新尾边界 |

## 5. 双向链表插入与删除（含边界处理）
在**已持有目标节点引用**的前提下，修改相邻节点的 `prev`/`next` 指针即可完成 $O(1)$ 插入或删除；若只有索引或业务 Key，则仍需先 $O(n)$ 查找节点。

```java
class DoublyLinkedList<T> {
    static class Node<T> {
        T val;
        Node<T> prev, next;
        Node(T val) { this.val = val; }
    }

    private Node<T> head, tail;

    // 在已知节点 target 之前插入 newNode
    void insertBefore(Node<T> target, Node<T> newNode) {
        if (target == null) return;
        Node<T> prev = target.prev;
        newNode.next = target;
        newNode.prev = prev;
        target.prev = newNode;
        if (prev != null) {
            prev.next = newNode;
        } else {
            head = newNode; // target 原为头节点
        }
    }

    // 删除已知节点 target（处理空链表、头节点、尾节点边界）
    void remove(Node<T> target) {
        if (target == null) return;
        Node<T> prev = target.prev;
        Node<T> next = target.next;

        if (prev != null) prev.next = next;
        else head = next; // 删除的是头节点

        if (next != null) next.prev = prev;
        else tail = prev; // 删除的是尾节点

        target.prev = null;
        target.next = null;
    }
}
```

## 6. LRU 缓存：`HashMap` + 双向链表

```mermaid
flowchart LR
    Map["HashMap: Key -> Node 引用 (平均 O(1) 定位)"] -->|"命中后直接拿到 Node 引用"| List
    subgraph List["双向链表（维护访问顺序）"]
        H["Head（最近访问）"] <--> N1["Node A"] <--> N2["Node B"] <--> T["Tail（最久未访问，淘汰端）"]
    end
```

- **职责分工**：
  - **`HashMap`**：根据 Key 快速定位对应 `Node` 引用（平均 $O(1)$），省去链表查找开销。
  - **双向链表**：维护访问顺序；命中缓存后通过已取得的 `Node` 引用直接摘除并移动到链表头部（$O(1)$），容量满时直接淘汰链表尾部节点（$O(1)$）。

## 7. Java 内存开销与工程选型

| 维度 | `ArrayList` | `LinkedList` |
| :--- | :--- | :--- |
| **底层结构** | `Object[]` 连续引用槽位 | 每个元素对应一个独立 `Node` 对象（含 `item`、`next`、`prev`） |
| **内存与 GC** | 额外对象开销较低 | 需承担大量 `Node` 的对象头、对齐、分配成本与 GC 压力 |
| **缓存性能** | 连续槽位利于 Cache Line、空间局部性与硬件预取 | Pointer Chasing 易造成更多 Cache Miss |

*(注：具体对象与引用字节大小受 JVM 配置、压缩指针及对象对齐等因素影响，不作固定字节数标准。)*

- **工程选型结论**：
  - 普通业务列表、频繁遍历、随机访问 → 优先 **`ArrayList`**；
  - **已知节点位置**且需要频繁执行节点级插入/删除的特殊场景（如自实现 LRU / 调度链表）→ 考虑双向链表；
  - 切勿仅凭链表“理论插入删除 $O(1)$”就误判 `LinkedList` 性能优于 `ArrayList`。

## 8. 学习表现与重点复习清单
**本次掌握表现**：已能正确推导容量翻倍（8 元素复制 7 次、16 元素复制 15 次）与均摊 $O(1)$、区分单次扩容与均摊代价、分析数组/双向链表增删查复杂度与边界指针、解释 `LinkedList` Node 开销与缓存差异，并理解 LRU 的结构分工。

**重点复习清单**：
- [ ] 容量翻倍与几何级数推导（$1+2+4+\dots+2^k < 2N$）。
- [ ] 单次 $O(n)$ 与均摊 $O(1)$ 的区别（及与概率平均的区别）。
- [ ] 已知节点引用与按索引查找的复杂度区别。
- [ ] 双向链表插入、删除时的指针维护和边界处理（空链表、头节点、尾节点）。
- [ ] `ArrayList` 与 `LinkedList` 的真实内存布局及缓存性能差异。

## 9. 延伸阅读与权威信源
- OpenJDK `java.util.ArrayList`、`java.util.LinkedList`、`java.util.LinkedHashMap` 源码。
- *Introduction to Algorithms* (CLRS)：第 10 章（基本数据结构）、第 17 章（摊还分析）。
