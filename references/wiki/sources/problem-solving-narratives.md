---
type: source
title: 前端问题解决案例：antd-mobile Dialog 声明式 vs 指令式
date: 2026-05-02
tags: [interview, React, antd-mobile, Dialog, problem-solving]
source_count: 1
---

# 前端问题解决案例：antd-mobile Dialog 声明式 vs 指令式

## 来源

[[raw/archive/interview/解决问题的过程]]

## 核心内容

一个实际项目中遇到的问题及解决过程，可作为面试中"解决问题能力"的案例。核心是 antd-mobile 的 Dialog.confirm 指令式调用无法感知父组件状态的问题。

## 关键要点

### 问题场景

**需求**：在 Dialog 确认按钮前加倒计时功能，确保用户认真阅读弹窗描述。

**问题**：使用 `Dialog.confirm`（指令式 API）时，在 content 中写 ReactNode，里面的状态不会随外部 state 即时刷新。

### 根因分析

antd-mobile 的 `Dialog.confirm` 会创建一个**独立的 React app**。创建出来的 Dialog 组件不是原 App 组件的子组件，因此 App 的 state 更新触发 App 重渲染，但不会导致 Dialog 重渲染。

### 解决方案

官方建议：将指令式改为**声明式**写法。

```
// 指令式（有问题）
Dialog.confirm({
  content: <SomeComponent />  // 独立 app，无法感知外部 state
})

// 声明式（解决）
<Dialog visible={visible} onConfirm={onConfirm}>
  <SomeComponent />  // 同一棵 React 树，可以感知外部 state
</Dialog>
```

### 延伸：闭包+定时器场景

用 useRef 实现闭包中的定时器，避免闭包捕获旧值。

### 面试价值

- 展示问题排查能力：从现象→根因→方案
- 展示对 React 渲染机制的理解（组件树、独立 React app）
- 展示阅读源码/issue 的能力

## 关联

- [[wiki/sources/react-principles-interview]] — React 原理
- [[wiki/sources/react-interview-qa-complete]] — React 八股
- [[wiki/sources/react-handwriting-scenarios]] — React 手写场景题
- [[wiki/topics/interview-prep]] — 面试准备
