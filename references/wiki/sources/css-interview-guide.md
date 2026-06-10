---
type: source
title: CSS 面试题全面指南
date: 2026-05-02
tags: [interview, CSS, layout, responsive, animation, BEM]
source_count: 1
---

# CSS 面试题全面指南

## 来源

[[raw/archive/interview/CSS 面试题全面指南]]

## 核心内容

系统覆盖 CSS 核心知识点、进阶概念及实际应用场景，从选择器优先级到工程化实践。

## 关键要点

### 基础概念
- **选择器优先级**：(行内, ID, 类/属性/伪类, 元素/伪元素)，从左到右逐位比较
- **伪类 vs 伪元素**：伪类选择状态（:hover），伪元素创建虚拟元素（::before）
- **盒模型**：content-box（标准）vs border-box（IE，推荐）。margin 重叠用 BFC 解决
- **BFC**：overflow/flex/absolute/float 触发。清除浮动、阻止 margin 重叠、自适应布局

### 布局技术
- **Flex**：一维布局。容器属性（direction/wrap/justify-content/align-items），项目属性（grow/shrink/basis/order）
- **Grid**：二维布局。grid-template-columns/rows、grid-area、gap
- **定位**：relative（占位）/absolute（脱离）/fixed（视口）/sticky（滚动固定）

### 响应式与适配
- **媒体查询**：移动端优先（min-width）vs 桌面端优先（max-width）
- **适配方案**：Viewport 缩放 / rem（需 JS）/ vw/vh（推荐）/ Flexible

### 性能优化
- **重排重绘**：transform 代替位置属性、批量修改 cssText、离线 DocumentFragment
- **资源优化**：关键 CSS 内联、非关键异步加载、font-display: swap
- **content-visibility**：延迟渲染屏幕外内容

### 高级特性
- **transition vs animation**：transition 需触发、只有首尾；animation 自动播放、支持关键帧
- **骨架屏动画**：linear-gradient + background-size + shimmer 动画
- **CSS 变量**：:root 定义、var() 使用、JS 动态修改实现主题切换
- **预处理器**：Sass 变量/嵌套/Mixin/继承/函数/循环

### 模块化方案
- BEM（命名规范）/ CSS Modules（构建时局部作用域）/ CSS-in-JS（运行时）/ Scoped CSS（Vue）
- PostCSS：autoprefixer、postcss-preset-env、tailwindcss、cssnano
- 现代 CSS：原生嵌套、容器查询 @container、层叠层 @layer、作用域样式 @scope

## 关联

- [[wiki/sources/css-handwriting-exercises]] — CSS 手写题
- [[wiki/sources/frontend-eight-topics-guide]] — 八股文合集
- [[wiki/topics/interview-prep]] — 面试准备
