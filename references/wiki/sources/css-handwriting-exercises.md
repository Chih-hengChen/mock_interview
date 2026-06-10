---
type: source
title: CSS 手写题专辑
date: 2026-05-02
tags: [interview, CSS, hand-writing, layout, animation]
source_count: 1
---

# CSS 手写题专辑

## 来源

[[raw/archive/interview/CSS 手写题专辑]]

## 核心内容

面试高频 CSS 手写题模板，涵盖经典布局、居中方案、三角形、Loading 动画、弹窗等。

## 关键要点

### 经典布局
1. **两栏布局（左定宽右自适应）**：float+margin / flex（推荐）/ absolute+padding
2. **三栏布局（中间自适应）**：float+margin / flex / grid（grid-template-columns: 200px 1fr 200px）
3. **圣杯布局**：flex+order / grid+grid-template-columns / float+负margin（传统）

### 居中方案
- **flex**：justify-content + align-items（推荐）
- **absolute + transform**：left:50% + translate(-50%,-50%)
- **grid**：place-items: center
- **table-cell**：vertical-align + text-align

### 手写组件
- **CSS 三角形**：width:0 + border transparent + 单边 color
- **Loading 动画**：旋转圆环（border + spin）/ 三点跳动（scale + bounce）/ 条形加载（stretch）
- **弹窗**：fixed inset:0 遮罩 + flex/absolute 居中

### 其他练习题
- 单行/多行文本省略
- 清除浮动（clearfix）
- 自适应正方形（padding-bottom / aspect-ratio）
- sticky 吸顶
- BFC 触发方式
- 纯 CSS tooltip

## 关联

- [[wiki/sources/css-interview-guide]] — CSS 面试指南
- [[wiki/sources/frontend-eight-topics-guide]] — 八股文合集
- [[wiki/topics/interview-prep]] — 面试准备
