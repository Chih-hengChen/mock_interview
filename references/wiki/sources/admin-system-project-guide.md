---
type: source
title: 后台管理系统项目包装指南：CMS 示例/Monorepo/简历包装
date: 2026-05-02
tags: [interview, project, CMS, Monorepo, axios, resume]
source_count: 1
---

# 后台管理系统项目包装指南：CMS 示例/Monorepo/简历包装

## 来源

[[raw/archive/interview/后台管理系统]]

## 核心内容

后台管理系统面试项目包装指南，包含 CMS 内容管理平台示例、Monorepo 概念与优缺点、axios 二次封装、简历项目描述模板。

## 关键要点

### CMS 项目包装示例

**技术栈**：Vue3 + Vite + TypeScript + Pinia + Vue Router

**项目工作要点**：
- 平台功能建设：内容过程管理、路由权限拦截、路由懒加载
- Monorepo 管理（pnpm/nx）：代码管理、主题化（黑暗模式）切换及持久化
- Pinia 替代 Vuex：必须知道为什么替换、替换后提升、迁移难点
- keep-alive 页面缓存：支持多级嵌套
- ECharts 数据可视化：流量数据、内容分析

**建议**：包装为多人协作项目（git 协作），仓库问就说脱敏

### Monorepo

**定义**：单个仓库管理多个项目

**优点**：复用性、依赖版本一致、工程配置统一、相同依赖顶层只装一次

**缺点**：
- 幽灵依赖 → 方案：依赖提升到根目录 + pnpm 按需安装
- 安装时间长 → 方案：依赖缓存
- 构建时间长 → 方案：增量构建 / 并行构建
- 设计不统一导致组件无法复用
- 依赖升级困难
- 分支管理复杂

### axios 二次封装

- 创建实例：baseURL + timeout
- 请求拦截器：添加 token
- 响应拦截器：统一处理 response.data
- 封装 get/post 方法

### 简历项目描述模板

```
基于 LSTM 和自回归模型的汇率预测系统
- 技术栈：Vue2 + Vuex + Vue Router + Element-UI
- 使用 TensorFlow 实现 LSTM 层
- axios 二次封装 + 请求拦截器
- 组件化开发 + 图片懒加载
```

## 关联

- [[wiki/sources/frontend-engineering-build-tools]] — Vite/Webpack 详解
- [[wiki/sources/vue-principles-interview]] — Vue 原理
- [[wiki/sources/resume-review-conversation]] — 简历策略
- [[wiki/topics/interview-prep]] — 面试准备
