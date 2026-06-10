---
type: source
title: TypeScript 面试高频问题总结
date: 2026-05-02
tags: [interview, TypeScript, generics, type-guard, interface]
source_count: 1
---

# TypeScript 面试高频问题总结

## 来源

[[raw/archive/interview/TypeScript 面试高频问题总结]]

## 核心内容

TypeScript 核心概念面试题，涵盖 extends 多场景、类型系统、泛型、interface vs type、any vs unknown 等。

## 关键要点

### extends 四种用法
1. **类继承**：子类 extends 父类
2. **接口继承**：接口 extends 接口，合并属性
3. **泛型约束**：`<T extends { length: number }>` 限制泛型结构
4. **条件类型**：`T extends string ? "Yes" : "No"` 类型判断

### 类型系统核心
- **类型推断 vs 类型注解**：推断自动识别，注解显式指定
- **联合类型（|）**：多种类型之一
- **交叉类型（&）**：同时具备多个类型属性
- **never**：永不返回（抛错/死循环），确保代码路径不可达
- **void vs never**：void 无返回值，never 根本不返回

### 类型守卫
- typeof / instanceof / 自定义类型守卫函数（`value is string`）
- 运行时检查类型，缩小类型范围

### 泛型高级用法
- 限制泛型：`<T extends string | number>`
- 默认类型参数：`<T = string>`
- 泛型接口：`ApiResponse<T>` 实现通用响应结构
- **接口 vs 泛型**：接口定义数据结构形状，泛型实现类型参数化和抽象

### interface vs type
- interface 支持声明合并和 extends，type 不支持合并但更灵活
- type 适合联合类型、交叉类型、函数类型
- interface 适合定义对象结构和类实现

### any vs unknown
- any 关闭类型检查，unsafe
- unknown 强制类型检查后再使用，safe

### 项目应用
- React 组件 Props/State 类型
- Vue 3 Composition API + defineComponent
- Pinia 状态管理类型
- API 请求/响应类型定义

## 关联

- [[wiki/sources/frontend-eight-topics-guide]] — 八股文合集
- [[wiki/topics/interview-prep]] — 面试准备
