---
type: source
title: 简历考察模拟面试对话
date: 2026-04
tags: [interview, resume, career]
source_count: 1
---

# 简历考察模拟面试对话

## 概述

与资深 Tech Lead 的模拟面试对话，覆盖简历弱点分析、面试话术打磨、技术深度测试。来源：[[raw/archive/interview/resume-review-conversation]]

## 关键洞察

### 简历四大弱点及应对

| 弱点 | 策略 |
|------|------|
| 履历时间线异常 | "已转正+架构调整"，客观陈述不抱怨 |
| 强行包装全栈 | 去虚向实，改为"大前端+Node.js BFF层" |
| 技术栈大杂烩 | 分三层：精通→熟练→了解 |
| 业务价值模糊 | STAR 法则量化，用工程数据替代主观词 |

### 技术深度验证

**React Fiber 调度底层：**
- Lane 机制（32位二进制位运算）实现优先级
- 只能中断 Reconciliation，Commit 阶段同步执行
- `shouldYield` 基于 `MessageChannel` + `performance.now()`，默认 5ms 时间切片
- 双缓存：`current` 树（屏幕显示）↔ `workInProgress` 树（内存构建）

**微前端 Wujie 架构：**
- iframe 负责 **JS 逻辑隔离**（天然沙箱）
- Web Components Shadow DOM 负责 **视图隔离**（CSS/DOM）
- 性能：preload + keep-alive + LRU 缓存淘汰
- 通信分层：低频(Props) → 中频(EventBus) → 高频(主应用 Store)

### 核心认知纠正

- `shouldYield` 不是"监听用户输入设 bool"，而是时间片到期后交出主线程
- Wujie 中 iframe 和 Web Components 的职责不要说反

## 关联

- [[wiki/topics/react-rendering]]
- [[wiki/topics/micro-frontend]]
- [[wiki/topics/career-planning]]
- [[wiki/entities/wujie]]
