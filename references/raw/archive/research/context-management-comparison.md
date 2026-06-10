# 上下文窗口管理方案对比

> 对比三种方案：Claude Code 官方机制、自建配置（Hook + CLAUDE.md）、context-mode 插件

---

## 1. 架构定位

| 维度 | Claude Code 官方 | 自建配置 | context-mode |
|------|-----------------|---------|-------------|
| 定位 | 底层运行时机制 | 行为约束层 | 知识管理层 |
| 触发时机 | 上下文即将溢出时 | 每次工具调用时 | 全生命周期（PreTool/PostTool/PreCompact/SessionStart） |
| 核心思路 | 压缩已有上下文 | 阻止垃圾进入 | 中转 + 索引 + 按需检索 |
| 用户感知 | 被动、自动 | 主动警告 | 透明中转 |

三层关系：**context-mode 过滤输入 → 自建配置提醒违规 → Claude Code 压缩残留**

---

## 2. 大内容拦截机制

### Claude Code 官方

无主动拦截。Read/WebFetch 的结果直接进入上下文，直到触发 compaction 阈值才压缩。官方依赖 Prompt 中的隐式指导（"prefer Glob over find"）而非硬拦截。

### 自建配置

**Hook: `context-guard.js`**

- PreToolUse：检测 Read 目标文件 > 50KB → 警告
- PostToolUse：检测结果长度 > 5000 字符 → 警告
- 匹配范围：`Read|WebFetch|mcp__web_reader__webReader`

局限：只警告不拦截，靠 Prompt 规则约束行为。Bash/Grep 大输出无拦截。

### context-mode

**强制中转 + 索引**

- `ctx_execute`：代码执行结果留在 sandbox，只返回摘要
- `ctx_execute_file`：文件内容留在 FILE_CONTENT 变量，只返回分析结果
- `ctx_fetch_and_index`：网页抓取后存入 FTS5，只返回 ~3KB 预览
- `ctx_batch_execute`：批量命令 + 自动索引 + BM25 搜索，一次替代多轮调用
- `ctx_search`：从索引中按需检索，替代重新读取

SessionStart Hook 注入 `<context_window_protection>` 块到系统提示，强制工具选择层级：

```
0. MEMORY: ctx_search(sort: "timeline") — 优先查索引
1. GATHER: ctx_batch_execute — 批量采集 + 索引
2. FOLLOW-UP: ctx_search — 按需检索
3. PROCESSING: ctx_execute / ctx_execute_file — 分析计算
```

---

## 3. 上下文压缩策略

### Claude Code 官方（5 级压缩阶梯）

| 级别 | 触发条件 | 行为 |
|------|---------|------|
| Microcompact | 对话轮次累积 | 裁剪早期工具结果的尾部 |
| Session Memory | 每轮结束 | 将关键决策写入 memory 文件 |
| Auto-Compact | 上下文 ~78% | 32K 输出 + 13K 余量，生成结构化摘要 |
| Reactive Compact | 上下文 > 90% | 立即强制压缩 |
| Snip | 极端情况 | 直接截断最早的消息 |

Auto-Compact 摘要保留：最近读过的 5 个文件、Todo/Plan 状态、关键决策链。

### 自建配置

无压缩能力。依赖 CLAUDE.md 中的 Prompt 规则：

- 超过 2000 字的工具返回 → 写入文件，上下文只留路径 + 150 字摘要
- 每完成 5 步 → 检查上下文垃圾
- 已写入文件的原始数据 → 禁止在上下文中保留

本质是"靠 AI 自觉执行规则"，无强制机制。

### context-mode

**PreCompact Hook**：在 Claude Code 压缩前，将 session 事件写入 FTS5 数据库，压缩后可通过 `ctx_search(sort: "timeline")` 恢复。

**持久化层级**：
- 内存级（session-only）：默认，进程退出即丢
- FTS5 文件级：`~/.context-mode/knowledge/` 下的 SQLite 数据库
- 跨 session 检索：`sort: "timeline"` 可查到历史 session 数据

---

## 4. 规划感知与任务连续性

### Claude Code 官方

- Plan 文件：`/plan` 模式下写入 `.claude/plans/` 目录
- Todo 列表：`TaskCreate/TaskUpdate` 工具追踪进度
- 压缩后重读：自动恢复最近的 Plan 和 Todo 状态

### 自建配置

- CLAUDE.md 规则：要求"复杂改动先讨论方案"
- 无持久化机制，方案讨论全在对话中，压缩后丢失

### context-mode

- SessionStart Hook 注入决策上下文
- `ctx_index` 可将规划文档索引，后续 `ctx_search` 按需检索
- 跨 session 的 timeline 搜索保留历史规划痕迹

---

## 5. 数据流示例

### 场景 A：读取一个 3000 行的日志文件

| 步骤 | Claude Code 官方 | 自建配置 | context-mode |
|------|-----------------|---------|-------------|
| 1 | Read 直接加载 3000 行到上下文 | Hook 检测 > 50KB，输出警告 | — |
| 2 | 全文在上下文中，占用 ~15K tokens | AI 决定是否遵守规则（可能忽略警告） | 使用 `ctx_execute_file` 处理，只返回分析结果 |
| 3 | 后续对话继续膨胀 | 后续对话继续膨胀 | 原始日志不进入上下文 |

### 场景 B：批量执行 10 条 git 命令

| 步骤 | Claude Code 官方 | 自建配置 | context-mode |
|------|-----------------|---------|-------------|
| 1 | 逐个 Bash 调用，每次输出进入上下文 | 同左，但 CLAUDE.md 要求 >3 条写脚本 | `ctx_batch_execute` 一次执行，自动索引 |
| 2 | 10 次调用累积 ~5K tokens | 脚本输出可能仍很大 | `ctx_search` 按需查询结果 |
| 3 | 后续 compaction 压缩早期输出 | 同左 | 原始输出在 FTS5 中，上下文无痕迹 |

### 场景 C：压缩后恢复上下文

| 步骤 | Claude Code 官方 | 自建配置 | context-mode |
|------|-----------------|---------|-------------|
| 1 | Auto-Compact 生成摘要 | 无感知 | PreCompact Hook 保存 session 事件 |
| 2 | 摘要保留最近 5 文件 + Todo | 摘要中可能丢失自定义规则引用 | FTS5 保存完整索引 |
| 3 | 后续对话基于摘要继续 | 同左 | `ctx_search(sort: "timeline")` 可检索历史 |

---

## 6. 持久化与恢复能力

| 维度 | Claude Code 官方 | 自建配置 | context-mode |
|------|-----------------|---------|-------------|
| 压缩前保存 | 结构化摘要 | 无 | FTS5 索引 + session 事件 |
| 跨 session | Memory 文件（`~/.claude/projects/`） | CLAUDE.md + Hook 永久生效 | FTS5 数据库跨 session 存活 |
| 恢复粒度 | 文件级 + 任务级 | 无恢复机制 | 索引条目级（BM25 检索） |
| 主动召回 | 自动重读 Plan/Todo | 靠 AI 自觉 | `ctx_search` 显式检索 |

---

## 7. 性能开销

| 维度 | Claude Code 官方 | 自建配置 | context-mode |
|------|-----------------|---------|-------------|
| 运行时开销 | 压缩时短暂暂停 | 每次工具调用执行 Node.js Hook | MCP 通信 + SQLite 写入 |
| 内存占用 | 上下文本身 | Hook 进程 ~10MB | sandbox 进程 + FTS5 缓存 |
| 额外延迟 | 压缩时 ~2-5s | 工具调用 +50-100ms | 工具调用 +100-300ms（首次） |
| Token 成本 | 压缩消耗 token | 无 | 索引操作消耗少量 token |

---

## 8. 覆盖场景分析

### 文件读取

| 场景 | 自建 Hook | context-mode |
|------|----------|-------------|
| Read 小文件 (<50KB) | 放行 | 可用 `ctx_execute_file` 替代 |
| Read 大文件 (>50KB) | 警告，不拦截 | `ctx_execute_file` 只返回分析 |
| Read 图片/PDF | 无拦截 | 需用原生 Read（视觉内容） |

### 网页抓取

| 场景 | 自建 Hook | context-mode |
|------|----------|-------------|
| WebFetch 小页面 | 放行 | `ctx_fetch_and_index` 替代 |
| WebFetch 大页面 | 警告，不拦截 | 自动索引，只返回 3KB 预览 |
| API 返回 JSON | 无拦截 | `ctx_execute` 处理后只返回摘要 |

### 代码执行

| 场景 | 自建 Hook | context-mode |
|------|----------|-------------|
| Bash 短输出 (<20行) | 放行 | 直接用 Bash |
| Bash 长输出 (>20行) | 无拦截 | `ctx_execute` 替代，结果留在 sandbox |
| 分析/计算任务 | 无拦截 | `ctx_execute` 处理，只返回结论 |

---

## 9. 当前环境配置状态

```
三层防御已全部就位：

Layer 1 — Claude Code 官方
  ├── Auto-Compact（78% 触发）
  ├── 5 级压缩阶梯
  ├── Plan/Todo 持久化
  └── Memory 文件系统

Layer 2 — 自建配置
  ├── ~/.claude/CLAUDE.md — 上下文管理规则（铁律、策略、禁止行为）
  ├── ~/.claude/hooks/context-guard.js — 大文件/大结果警告
  └── ~/.claude/settings.json — Hook 注册（PreToolUse + PostToolUse）

Layer 3 — context-mode 插件
  ├── MCP Server — ctx_execute / ctx_search / ctx_batch_execute
  ├── SessionStart Hook — 注入工具选择层级
  ├── PreCompact Hook — 保存 session 事件到 FTS5
  └── BM25 + FTS5 全文检索引擎
```

---

## 10. 已知局限与建议

### 自建配置局限

| 问题 | 影响 | 缓解 |
|------|------|------|
| Hook 只警告不拦截 | AI 可能忽略警告 | CLAUDE.md 规则强化意识 |
| Bash 大输出无拦截 | `npm test` 等可能输出数千行 | context-mode 的 `ctx_execute` 补位 |
| 规则靠 Prompt 执行 | AI 自觉性不稳定 | Hook 级硬拦截是最终方向 |

### context-mode 局限

| 问题 | 影响 | 缓解 |
|------|------|------|
| sandbox 不支持文件修改 | 需回退原生工具 | 按场景选择工具 |
| FTS5 索引是临时的 | 默认 session-only，不跨 session | 需要 `ctx_search(sort: "timeline")` 利用自动持久化 |
| 首次索引有延迟 | 工具调用 +100-300ms | 批量操作摊销成本 |
| 视觉内容无法中转 | Read 图片/PDF 必须用原生工具 | 这类内容通常不大 |

### 建议组合策略

1. **日常对话**：context-mode 为主，自建 Hook 兜底
2. **代码编辑**：原生 Read/Edit（需看内容才能编辑），context-mode 辅助分析
3. **批量研究**：`ctx_batch_execute` 一次采集 + 索引，后续 `ctx_search` 检索
4. **压缩恢复**：`ctx_search(sort: "timeline")` 优先于重新执行命令
5. **大文件分析**：`ctx_execute_file` 必选，绝不用原生 Read

---

## 附录：工具选择决策树

```
收到任务
  ├── 需要修改文件？
  │     ├── 是 → 原生 Read + Edit（必须先读才能编辑）
  │     └── 否 → 继续
  ├── 需要分析文件内容？
  │     ├── 文件 > 50KB → ctx_execute_file
  │     └── 文件 < 50KB → 原生 Read（上下文允许的话）
  ├── 需要执行命令？
  │     ├── 输出 > 20 行 → ctx_execute
  │     └── 输出 < 20 行 → Bash
  ├── 需要抓取网页？
  │     └── ctx_fetch_and_index（替代 WebFetch）
  ├── 需要批量操作？
  │     └── ctx_batch_execute（一次执行 + 索引 + 搜索）
  ├── 压缩后恢复？
  │     └── ctx_search(sort: "timeline")
  └── 查历史决策？
        └── ctx_search(queries: [...])
```
