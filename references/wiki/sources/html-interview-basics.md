---
type: source
title: HTML 面试基础题
date: 2026-05-02
tags: [interview, HTML, semantic, script, meta]
source_count: 1
---

# HTML 面试基础题

## 来源

[[raw/archive/interview/HTML]]

## 核心内容

HTML 基础面试题，涵盖语义化、script 加载机制、meta 标签、HTML5 新特性、行内/块级元素等。

## 关键要点

### 核心概念
- **语义化**：根据内容选标签（header/footer/main/aside/article/section）。提升可读性、SEO、无 CSS 可读
- **src vs href**：src 下载资源阻塞解析，href 建立引用不阻塞
- **link vs @import**：link 并行加载、JS 可控；@import 页面加载完才加载

### script 加载机制
- **普通 script**：立即加载并执行，阻塞 HTML 解析
- **defer**：异步加载，HTML 解析完后按顺序执行，在 DOMContentLoaded 前
- **async**：异步加载，加载完立即执行，不保证顺序

### meta 标签
- charset、keywords、description、refresh（重定向）、viewport（移动端适配）、robots（搜索引擎索引）

### HTML5 新特性
- querySelector/querySelectorAll、video/audio、localStorage/sessionStorage
- 语义化标签、Geolocation、Web Worker（后台线程不阻塞 UI）

### 其他基础
- **DOCTYPE**：告诉浏览器用什么标准解析，缺失则兼容模式
- **行内 vs 块级**：行内（a/span/img/input）、块级（div/ul/p/h1-h6）
- **空元素**：br/hr/img/input/link/meta
- **img 标签**：alt（加载失败+SEO）、title（鼠标悬停）、srcset（响应式图片）
- **iframe**：嵌入第三方，缺点是不利于 SEO、阻塞 onload
- **strong vs b**：strong 有语义强调，b 仅加粗
- **标准模式 vs 兼容模式**：标准以最高标准运行，兼容模拟老式浏览器

## 关联

- [[wiki/sources/frontend-eight-topics-guide]] — 八股文合集
- [[wiki/topics/interview-prep]] — 面试准备
