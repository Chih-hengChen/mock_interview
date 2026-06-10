# Vue 2 vs Vue 3 Diff 算法对比分析

> slug: zhfdneqc3xi0quc1

在面试中应该从 **实现原理 、优化策略 、性能差异 、面试可问点**，去叙述这个问题。假如你简历又有vue又有react，那可能这两个你都要上排列组合了哈哈哈

## 一、核心对比概览

|  |  |  |
| --- | --- | --- |
| 维度 | Vue 2 (vdom diff) | Vue 3 (vdom diff) |
| **算法模型** | 双端比较（Head-Tail 双指针） | 双端比较 + **最长递增子序列 (LIS)** 优化 |
| **VNode 标识** | `key`  作为唯一标识（无 key 用位置） | 同样使用 `key`  ，但增加 **Fragment、PatchFlag** 优化 |
| **静态节点处理** | 每次重新 diff，无法跳过 | **静态提升（Static Hoisting）**，复用静态节点 |
| **Block Tree** | 无，所有节点平等 diff | **Block Tree** 优化，动态节点分组，减少无关 diff |
| **Diff 复杂度** | O(n) ~ O(n^2)（无 LIS） | O(n) ~ O(n log n)（LIS 优化减少移动开销） |
| **静态标记** | 无 | PatchFlag 标记静态/动态节点，跳过不必要 diff |
| **Fragment 支持** | 无 | 支持 Fragment，减少不必要 wrapper |

## 二、Vue 2 Diff 细节

### **1. 算法特点**

- **核心思路：双端对比（head-tail）**

- 新旧 children 数组，设置 `oldStartIdx / oldEndIdx` 和 `newStartIdx / newEndIdx`。
- 逐步移动指针，判断是否可以复用节点。

- **处理逻辑：**

- `key` 存在 → 基于 key 复用
- `key` 不存在 → 按顺序对比，可能触发 **位置移动**

- **时间复杂度：**

- O(n) ~ O(n^2)，取决于 `key` 是否合理。

#### **核心伪代码**

```
while (oldStartIdx <= oldEndIdx && newStartIdx <= newEndIdx) {
  if (sameVNode(oldStartVNode, newStartVNode)) {
    patch(oldStartVNode, newStartVNode);
    oldStartIdx++; newStartIdx++;
  } else if (sameVNode(oldEndVNode, newEndVNode)) {
    patch(oldEndVNode, newEndVNode);
    oldEndIdx--; newEndIdx--;
  } else {
    // 移动逻辑：找 key 或插入新节点
    moveOrInsertNode();
  }
}
```

## 三、Vue 3 Diff 细节

### **1. 主要优化**

- **Block Tree + PatchFlag**

- 编译时分析动态节点，运行时只 diff **动态节点组**。

- **静态提升（Hoist Static）**

- 静态节点只创建一次，不参与 diff。

- **LIS 算法减少移动**

- 在新旧 children 对比时，使用 **最长递增子序列 (Longest Increasing Subsequence)** 优化节点移动，减少 DOM 操作。

### **2. LIS 在 Diff 的作用**

- Vue 3 在对比 children 时，找到**新 children 中保持相对顺序的最长子序列**，这些节点不需要移动，其他节点才移动。
- 算法复杂度：O(n log n)

#### **LIS 核心逻辑**

```
function getLIS(arr) {
  const p = arr.slice();
  const result = [0];
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] > arr[result[result.length - 1]]) {
      p[i] = result[result.length - 1];
      result.push(i);
    } else {
      let u = 0, v = result.length - 1;
      while (u < v) {
        const c = ((u + v) / 2) | 0;
        if (arr[result[c]] < arr[i]) u = c + 1; else v = c;
      }
      if (arr[i] < arr[result[u]]) {
        if (u > 0) p[i] = result[u - 1];
        result[u] = i;
      }
    }
  }
  return result;
}
```

### **3. Vue 3 Diff 核心流程**

- **比较前后 children**
- 匹配相同节点 → patch
- **构建新索引映射表**
- 基于映射表生成移动序列 → 通过 LIS 减少 DOM 移动

## 四、性能对比

- **Vue 2**

- 全量 diff，无法跳过静态部分，频繁 DOM 操作。
- 移动节点多时性能差。

- **Vue 3**

- 静态节点跳过 diff → 减少对比。
- LIS 优化 → 移动节点最少。
- **PatchFlag** 避免不必要的子树遍历。

## 五、面试问题及答案要点

|  |  |  |
| --- | --- | --- |
| 问题 | Vue 2 答案 | Vue 3 答案 |
| **diff 核心算法是什么？** | 双端比较 | 双端比较 + LIS 优化 |
| **如何减少不必要的 diff？** | key 优化 | 静态提升 + PatchFlag + Block Tree |
| **移动节点如何优化？** | 暴力移动 | LIS 减少移动操作 |
| **为什么引入 Block Tree？** | 无 | 分组动态节点，减少 diff 范围 |
| **复杂度是多少？** | O(n) ~ O(n^2) | O(n log n) |

## 六、关键源码位置

- **Vue 2**：`src/core/vdom/patch.js`
- **Vue 3**：`runtime-core/src/renderer.ts` → `patchKeyedChildren`