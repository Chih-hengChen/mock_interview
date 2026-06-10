---
type: source
title: Vue 2 vs Vue 3 Diff 算法对比分析
date: 2026-05-02
tags: [interview, Vue, diff, algorithm, LIS, PatchFlag]
source_count: 1
---

# Vue 2 vs Vue 3 Diff 算法对比分析

## 来源

[[raw/archive/interview/Vue 2 vs Vue 3 Diff 算法对比分析]]

## 核心内容

Vue 2 和 Vue 3 虚拟 DOM Diff 算法的实现差异、优化策略和性能对比。

## 关键要点

### 核心对比

| 维度 | Vue 2 | Vue 3 |
|------|-------|-------|
| 算法模型 | 双端比较（head-tail 双指针） | 双端比较 + LIS 优化 |
| 静态节点 | 每次重新 diff | 静态提升（Static Hoisting），跳过 diff |
| Block Tree | 无 | 动态节点分组，减少 diff 范围 |
| 静态标记 | 无 | PatchFlag 标记动态节点 |
| 复杂度 | O(n) ~ O(n²) | O(n log n) |
| Fragment | 不支持 | 支持，减少 wrapper 节点 |

### Vue 2 Diff 细节

- 旧 children 设置 oldStartIdx/oldEndIdx，新 children 设置 newStartIdx/newEndIdx
- 逐步移动指针：首首匹配 → 尾尾匹配 → 交叉匹配 → key 索引查找
- key 不存在时按顺序对比，可能触发位置移动
- 无 LIS 优化，移动节点多时性能差

### Vue 3 Diff 优化

**Block Tree + PatchFlag**
- 编译时分析动态节点，运行时只 diff 动态节点组
- PatchFlag 标记节点变化类型（TEXT/CLASS/STYLE/PROPS 等）

**静态提升（Hoist Static）**
- 静态节点只创建一次，不参与后续 diff

**LIS 算法**
- 在新旧 children 对比时，找到新 children 中保持相对顺序的最长子序列
- 这些节点不需要移动，减少 DOM 操作次数
- 二分查找实现，O(n log n)

### 面试问题速查

| 问题 | Vue 2 | Vue 3 |
|------|-------|-------|
| diff 核心算法？ | 双端比较 | 双端比较 + LIS |
| 减少不必要 diff？ | key 优化 | 静态提升 + PatchFlag + Block Tree |
| 移动节点优化？ | 暴力移动 | LIS 减少移动 |
| 引入 Block Tree？ | 无 | 分组动态节点，减少 diff 范围 |
| 复杂度？ | O(n²) | O(n log n) |

## 关联

- [[wiki/sources/vue-principles-interview]] — Vue 原理与面试题
- [[wiki/topics/interview-prep]] — 面试准备
