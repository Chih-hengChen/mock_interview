---
type: source
title: Babel 转译器与编译流程解析
date: 2026-05-02
tags: [interview, Babel, AST, compiler, transpiler]
source_count: 1
---

# Babel 转译器与编译流程解析

## 来源

[[raw/archive/interview/了解 Babel：转译器与编译流程解析]]

## 核心内容

Babel 作为 JavaScript 转译器的工作原理，编译器与转译器的区别，Parse→Transform→Generate 三阶段流程。

## 关键要点

### 编译器 vs 转译器

- **编译器（Compiler）**：高级语言 → 低级语言（如 C++ → 机器码）
- **转译器（Transpiler）**：高级语言 → 高级语言（如 ES6+ → ES5）
- Babel 是典型的 JavaScript 转译器（Source-to-Source Compiler）

### Babel 三阶段

**1. Parse（解析）**
- 源码字符串 → AST（抽象语法树）
- 词法分析（Lexical Analysis）：切分成 Token（let/name/=/guang/;）
- 语法分析（Syntactic Analysis）：Token 组合成 AST 节点

**2. Transform（转换）**
- 遍历 AST，调用 Visitor 函数
- 增删改节点，实现代码结构变换
- 所有语法转换插件在此阶段工作（如 @babel/plugin-transform-arrow-functions）

**3. Generate（生成）**
- AST → 目标代码字符串 + Source Map
- 递归遍历 AST，节点类型映射为代码结构
- Source Map 记录源码与目标码对应关系

### 三步拆分的好处

- 解耦：解析、转换、生成互不干扰
- 可扩展：转换阶段可插入各种插件
- 高可维护：AST 作为中间表示，灵活分析与优化

## 关联

- [[wiki/sources/frontend-engineering-build-tools]] — 前端工程化与构建工具
- [[wiki/topics/interview-prep]] — 面试准备
