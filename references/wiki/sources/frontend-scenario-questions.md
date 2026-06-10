---
type: source
title: 前端面试场景题合集：组件实现/手写题/设计模式
date: 2026-05-02
tags: [interview, frontend, component, hand-writing, scenario, virtual-list]
source_count: 2
---

# 前端面试场景题合集：组件实现/手写题/设计模式

## 来源

- [[raw/archive/interview/前端面试场景题整理]]
- [[raw/archive/interview/相对低频场景题]]

## 核心内容

前端面试高频场景题整理，包含组件实现（倒计时、Tooltip、TodoList、Input、打字机、五星评分）、手写题（EventEmitter、Promise.all、简化版 Axios、图片上传）、CSS 场景（三角形变换）、长列表渲染（虚拟列表）。

## 关键要点

### 组件实现题

**倒计时组件**
- 核心：setInterval + 生命周期清理（useEffect return / onUnmounted）
- 注意：定时器未清除导致组件卸载后仍运行

**Tooltip 组件**
- mouseenter/mouseleave + position: absolute 定位
- 注意：提示层定位准确、事件解绑

**打字机组件**
- setInterval 逐字追加 + 光标闪烁动画（CSS @keyframes）
- 支持 speed 自定义、complete 事件

**五星评分组件（快手）**
- 5 个 span 容器 + CSS 控制实心/空心
- 半星实现：CSS 渐变/伪元素遮挡
- 事件委托减少监听、鼠标移入高亮、点击锁定评分
- 核心：事件委托 + CSS 层叠 + 简单数学计算

### 手写题

**EventEmitter**
- on/off/emit 三个方法
- events 对象存储事件→回调数组

**简化版 Axios**
- 基于 XMLHttpRequest，返回 Promise
- GET 参数拼接、POST JSON.stringify
- 支持 headers 配置

**图片上传函数**
- input.files[0] 获取文件 → FormData 封装 → fetch POST
- 不需要手动设 Content-Type（浏览器自动处理 multipart/form-data）
- 加分：限制文件类型 `file.type.startsWith('image/')`

**判断 Promise（isPromise）**
- 核心是判断 thenable（有 then 方法），不是 instanceof Promise
- 原因：跨 iframe / 不同环境 instanceof 会失效

**字符串转 Number**
- Number() 更严格，parseFloat() 更宽松
- `parseFloat("123abc")` → 123，`Number("123abc")` → NaN

### 长列表渲染（虚拟列表）

- 只渲染可视区域数据
- 计算 scrollTop + 容器高度 + 单项高度 → 确定可见范围
- 渲染 visible + buffer 区间数据
- 固定高度撑开滚动条容器
- 推荐库：vue-virtual-scroll-list / react-window

### 解题通用套路

1. 先明确需求：理解题目要求和功能细节
2. 基础实现：最简单方式确保基本功能
3. 扩展优化：性能优化、代码解耦
4. 工程化考量：可复用组件或模块

### 题目共性分析

| 能力维度 | 代表题目 | 核心考察 |
|---------|---------|---------|
| 基础能力 | 倒计时、CSS 三角形、表单校验 | DOM 操作、CSS 布局、JS 基础 |
| 组件抽象 | Input、TodoList、Tooltip | 高内聚低耦合、数据流清晰 |
| 性能优化 | 虚拟列表、防抖节流 | DOM 数量控制、函数频率限制 |
| 工程化思维 | 组件库、状态管理 | 解耦复用、模块化设计 |

## 关联

- [[wiki/sources/js-handwriting-exercises]] — JS 手写题专题
- [[wiki/sources/react-handwriting-scenarios]] — React 手写场景题
- [[wiki/sources/css-handwriting-exercises]] — CSS 手写题
- [[wiki/topics/interview-prep]] — 面试准备
