---
type: source
title: 基于 Babel 实现 TypeScript 类型检查的探索
date: 2026-05-02
tags: [interview, TypeScript, Babel, AST, compiler]
source_count: 1
---

# 基于 Babel 实现 TypeScript 类型检查的探索

## 来源

[[raw/archive/interview/基于 Babel 实现 TypeScript 类型检查的探索]]

## 核心内容

从原理层面理解类型检查，展示如何用 Babel API 逐步实现一个简单的 TypeScript 类型检查器。

## 关键要点

### 类型检查原理
- 类型 = 变量存储内容 + 操作约束
- 静态类型在编译期发现错误，动态类型在运行时确定
- 核心：解析代码为 AST → 比较声明类型与实际使用类型

### 实现步骤
1. **解析 AST**：@babel/parser + TypeScript 插件
2. **获取类型信息**：path.scope.getBinding() + getTypeAnnotation()
3. **类型字符串化**：TSStringKeyword → "string"，TSNumberKeyword → "number"
4. **错误收集**：pre/post 钩子 + file.set('errors', [])
5. **美化错误**：@babel/code-frame 带代码高亮

### 进阶功能
- **函数参数检查**：获取函数声明参数类型 → 逐个对比调用参数类型
- **泛型支持**：从调用获取类型参数 → 替换泛型参数 → 再做类型检查
- **高级类型计算**：条件类型求值（T extends 1 ? number : string）

### 核心结论
- 完整 TypeScript 类型检查器非常复杂，但核心思路不难理解
- Babel 只解析语法不做类型检查，但可以利用其 API 实现简单版本

## 关联

- [[wiki/sources/ts-interview-high-frequency]] — TypeScript 面试题
- [[wiki/topics/interview-prep]] — 面试准备
