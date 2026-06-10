# Agentic CLI 长任务上下文窗口管理：从原理到落地

## 一、问题本质

### 1.1 你遇到的是什么问题

在使用 Agentic CLI（如 Claude Code）执行长任务时，上下文窗口被撑爆，导致：

- 自动 compact 丢失关键上下文，Agent 需要重新理解任务
- 子 Agent 与 MCP 连接不稳定，fallback 回主 session 后上下文二次爆炸
- 效率断崖式下降，Agent 开始重复已完成的工作

**根本原因不是"内容太多"，而是"信息放错了位置"。**

Agent 的上下文窗口是一个**临时计算区**，适合放决策和指令，不适合放原始数据。把原始网页内容、长篇代码、批量文件全部塞进上下文，相当于把硬盘数据全部加载到 CPU 缓存——必然溢出。

### 1.2 为什么自动 Compact 不够用

Compact 是被动补救，发生在"已经快爆了"的时候：

- 触发时大量无意义的回显和原始内容已经浪费了窗口
- 摘要会丢失任务细节和中间决策
- 紧凑后的 Agent 需要"重新理解场景"，产生额外开销

**结论：不能依赖事后压缩，必须从行为设计上让大内容根本不进入上下文。**

---

## 二、核心心智模型

### 2.1 Context 是 Cache，不是数据库

上下文窗口应该像 CPU 缓存一样使用——只放当前步骤必须用到的信息，用完即丢弃。

```
┌─────────────────────────────────────────────────┐
│                  上下文窗口 (Cache)                │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐    │
│  │ 当前任务   │  │ 当前文档  │  │ 当前步骤  │     │
│  │ 目标       │  │ (1篇)     │  │ 中间结果  │     │
│  └───────────┘  └───────────┘  └───────────┘    │
└─────────────────────────────────────────────────┘
        ↕ 读写                   ↕ 读写
┌─────────────────────┐  ┌─────────────────────────┐
│   文件系统 (磁盘)     │  │  向量库/数据库 (可选)    │
│  已完成的 markdown    │  │  历史总结和检索          │
│  状态文件 state.json  │  │  长期知识               │
└─────────────────────┘  └─────────────────────────┘
```

### 2.2 三层存储模型

| 层级 | 类比 | 内容 | 大小 |
|------|------|------|------|
| **Working Memory** | CPU Cache | 当前步骤的任务目标、正在处理的单个文档、当前中间结果 | 极小（几 KB） |
| **Episodic Memory** | 磁盘 | 已完成的阶段性结果，存于文件系统，需要时读取 | 不限 |
| **Semantic Memory** | 长期存储 | 抽象总结和知识，存于向量库或摘要文件 | 不限 |

**判断标准：这条信息"必须在上下文里吗？"**
- 不需要 → 写入外部文件，上下文只保留路径和摘要
- 需要 → 才允许进入上下文

---

## 三、三大防线体系

### 防线一：规划层 — 任务开始前就感知上下文成本

目标：让 Agent 在生成执行计划时，就内置上下文预算意识，选择低成本执行路径。

#### 3.1 在 System Prompt 中注入"上下文经济学"铁律

Agent 无法精确感知 token 数，但对数量级和结构有很强的遵从能力。通过抽象的元规则让它在规划阶段就做出正确选择：

```markdown
# 上下文管理元规则

## 1. 外部写入优先原则
任何产生大量文字（超过 2000 字）的步骤，输出必须立刻写入外部文件。
上下文中只保留：文件路径 + 150 字摘要 + 状态标记。
原始长篇内容禁止进入聊天历史。

## 2. 任务分治与卸载原则
以下类别任务默认编排为本地脚本或短命子 Worker：
- 批量数据处理（超过 3 条）
- 大文本抓取/解析
- 代码库全量扫描
- 反复的文件读写循环
脚本的输出不得超过 500 字，详细结果写入文件。

## 3. 单条消息入口控制
调用可能返回大量内容的工具前，必须评估：
- 返回内容的预估长度？
- 是否可用 limit/head 等参数限制？
- 能否用"保存到文件"替代直接返回？

## 4. 周期性自查
每完成约 5 个操作步骤，检查：
"我是否重复携带了大量无用中间文本？"
如果是，立即将进度写入外部记忆文件，触发上下文压缩。

## 5. 记忆外部化
任务超过 10 步时，主动维护磁盘上的状态记忆文件。
不在对话中携带历史细节，需要时读取文件。
```

#### 3.2 计划中强制包含上下文检查点

要求 Agent 生成的计划必须包含：

```markdown
当你生成执行计划时，计划中必须包含：
- 每一步工具调用返回内容的预估，超过 500 字的注明替代方案
- 标明在第几步之后需要评估上下文使用率
- 如果子任务超过 3 个，说明是逐个处理还是脚本批量处理，并解释理由
```

#### 3.3 基于阈值的策略分支

在规划阶段自动选择执行策略：

| 数据量估算 | 策略 |
|-----------|------|
| < 上下文窗口的 30% | 直接在上下文内处理 |
| 30% ~ 70% | Pipeline 串行处理，逐个处理写文件 |
| > 70% | 生成脚本卸载，Agent 只当调度员 |
| 多个独立子任务 | 多 Agent 并行，各带独立上下文 |

---

### 防线二：执行层 — 运行时主动管理上下文

目标：在任务执行过程中，主动控制上下文膨胀，而不是被动等待压缩。

#### 3.4 工具设计：不要让原始数据进入上下文

**"写后即忘"模式**：工具完成工作后，只返回元数据而非原始内容。

```
❌ 错误流程：
  web_reader(url) → 返回完整 HTML → Agent 看到全文 → 写入文件

✅ 正确流程：
  fetch_and_save(url, path) → 直接写入磁盘 → 返回 {status, path, title, word_count}
```

改造 MCP 工具时，提供两个分离的工具：
- `fetch_and_save(url, filepath)` — 抓取后直接落盘，只返回元数据
- `summarize_file(filepath)` — 需要分析时才读取摘要版

#### 3.5 流式 Pipeline：处理一个丢弃一个

```
for url in urls:
    fetch(url) → clean → write_file → 丢弃原文 → 更新任务列表
```

关键约束：
- 每次循环只处理一条数据
- 处理完立即写入文件
- 上下文只保留当前这一条 + 任务进度清单
- 100 篇文章在上下文里也只是一张 100 行的清单

#### 3.6 周期性上下文清理

每完成 N 个步骤（建议 3-5 步）：
1. 将已完成的工作摘要写入 `progress.md`
2. 执行 `/compact` 或让系统自动压缩
3. 压缩后通过读取 `progress.md` 重建状态

---

### 防线三：架构层 — 根本性地避免上下文膨胀

目标：通过架构设计，让 Agent 天然不会撑爆上下文。

#### 3.7 母舰 + 纸飞机模式

Agent 不直接处理大内容，只负责生成和调度脚本。

```
主 Agent（母舰）：
  1. 理解意图
  2. 生成自包含脚本（Python/Bash/Node）
  3. 执行脚本
  4. 接收仅含 exit code 和简短报告的返回值

脚本（纸飞机）：
  - 独立完成所有数据搬运
  - 内置重试机制和进度日志
  - 不依赖 Agent 上下文
  - 只返回执行报告
```

**适用场景：** 批量数据处理、多 URL 爬取、代码库全量扫描、文件格式转换。

#### 3.8 文件式状态机

超过 20 步的任务，强制使用磁盘上的状态文件驱动：

```json
// task_state.json
{
  "current_step": "summarize_2",
  "completed": ["fetch_1", "summarize_1"],
  "failed": [],
  "outputs": {
    "fetch_1": "/data/raw/url1.html",
    "summarize_1": "/data/md/url1.md"
  }
}
```

- 每完成一步，更新 `task_state.json`
- 如果上下文压缩导致遗忘，Agent 读取状态文件重建上下文
- 支持断点续跑：`读取 task_state.json，从 current_step 继续`

#### 3.9 多 Agent 上下文隔离

核心原则：每个 Agent 拥有独立上下文，只通过文件系统通信。

```
❌ 错误（共享上下文）：
  Agent A → 结果塞回主上下文 → 主上下文爆炸

✅ 正确（文件通信）：
  Agent A → 写入 /data/a.md → 销毁
  Agent B → 读取 /data/a.md → 处理 → 写入 /data/b.md → 销毁
```

---

## 四、五大可复用模式

### 模式一：外部写入优先

**适用：** 任何会产生大量输出的操作（文件生成、数据分析、API 调用）

**数据流：**
```
工具执行 → 结果直接写入文件 → 上下文只保留 {path, summary, status}
```

**Claude Code 实现：**
```bash
# 让 Agent 用 Bash 工具执行，结果直接落盘
python crawl.py --url "https://example.com" --output "./output/doc1.md"
# Agent 只看到 stdout 的简短报告，不会看到完整内容
```

**MCP 工具设计模板：**
```json
{
  "name": "fetch_and_save",
  "description": "抓取URL内容并保存为markdown文件",
  "inputSchema": {
    "properties": {
      "url": { "type": "string" },
      "outputPath": { "type": "string" },
      "format": { "type": "string", "enum": ["markdown", "text"] }
    }
  }
}
// 返回值：{ "status": "saved", "path": "...", "title": "...", "wordCount": 1200 }
```

---

### 模式二：Pipeline 串行处理

**适用：** 批量处理同类型任务（多 URL、多文件、多数据行）

**数据流：**
```
item1 → 处理 → 写文件 → 丢弃 → 更新进度
item2 → 处理 → 写文件 → 丢弃 → 更新进度
...
```

**Claude Code 实现：**
```python
# batch_process.py — 由 Agent 生成并执行
import json, requests
from pathlib import Path

urls = json.load(open("urls.json"))
state = {"completed": [], "failed": []}

for i, url in enumerate(urls):
    try:
        content = requests.get(url, timeout=30).text
        # ... 解析和转换逻辑 ...
        Path(f"output/{i}.md").write_text(content)
        state["completed"].append(url)
        print(f"[OK] {url} -> output/{i}.md")
    except Exception as e:
        state["failed"].append({"url": url, "error": str(e)})
        print(f"[FAIL] {url}: {e}")

json.dump(state, open("state.json", "w"), indent=2)
print(f"完成: {len(state['completed'])} 成功, {len(state['failed'])} 失败")
```

---

### 模式三：脚本卸载（母舰 + 纸飞机）

**适用：** 数据量超过上下文窗口 50%、涉及网络 IO 或重试逻辑的任务

**数据流：**
```
主 Agent → 生成脚本 → Bash 执行 → 脚本独立完成所有工作 → 返回简短报告
```

**关键设计：**
- 脚本内部必须包含：重试机制、进度日志、错误处理
- 脚本输出限制：stdout 不超过 500 字，详细结果写入文件
- Agent 不再 cat 查看输出文件内容，只通过 stdout 日志确认

**Claude Code Prompt 模板：**
```markdown
请编写一个 Python 脚本来完成以下任务：
1. 脚本将所有结果直接写入文件，不在 stdout 打印正文内容
2. stdout 只输出进度日志：[OK] url -> path 或 [FAIL] url: error
3. 完成后打印简短汇总
4. 包含重试逻辑（最多 3 次）
编写完后用 Bash 执行，我只需要看日志输出。
```

---

### 模式四：文件式状态机

**适用：** 超过 20 步的长任务、可能需要断点续跑的任务

**文件结构：**
```
.task-state/
├── state.json          # 当前状态
├── outputs/
│   ├── step1_result.md
│   └── step2_result.md
└── progress.md         # 人类可读的进度摘要
```

**state.json 格式：**
```json
{
  "task": "爬取10篇文档并转为markdown",
  "current_step": "process_5",
  "total_steps": 10,
  "completed": ["process_1", "process_2", "process_3", "process_4"],
  "failed": [],
  "context_note": "已完成前4篇，每篇约3000字，输出在 outputs/ 目录"
}
```

**工作流：**
1. 任务开始 → 创建 `state.json`
2. 每完成一步 → 更新 state + 写入输出文件
3. 上下文压缩/compact 后 → Agent 读 `state.json` 恢复状态
4. 任务中断 → 新会话读取 state，从 current_step 继续

---

### 模式五：多 Agent 上下文隔离

**适用：** 多个独立子任务可并行、子任务本身不复杂但数据量大

**架构：**
```
主 Agent（调度员）
  ├── 子 Agent A（独立上下文）→ 处理 item1~3 → 写入文件 → 销毁
  ├── 子 Agent B（独立上下文）→ 处理 item4~6 → 写入文件 → 销毁
  └── 子 Agent C（独立上下文）→ 处理 item7~9 → 写入文件 → 销毁
主 Agent → 汇总报告
```

**关键约束：**
- 每个 Agent 的上下文完全独立，不共享
- 只通过文件系统通信（写文件 / 读文件）
- 子 Agent 完成后立即销毁，释放上下文
- 主 Agent 只看文件路径和状态，不看内容

---

## 五、决策框架

### 快速判断表

当你收到一个任务时，按以下顺序判断：

```
任务涉及数据量 > 3 条且单条 > 2000 字？
  ├─ 是 → 数据量超过上下文 50%？
  │       ├─ 是 → 模式三：脚本卸载
  │       └─ 否 → 子任务之间独立？
  │               ├─ 是 → 模式五：多 Agent 隔离
  │               └─ 否 → 模式二：Pipeline 串行
  └─ 否 → 任务步骤 > 20 步？
          ├─ 是 → 模式四：文件式状态机
          └─ 否 → 模式一：外部写入优先
```

### 模式速查表

| 模式 | 触发条件 | 上下文占用 | 实现复杂度 |
|------|---------|-----------|-----------|
| 外部写入优先 | 任何有输出的操作 | 极低 | 低 |
| Pipeline 串行 | 批量同类型任务（3~10条） | 稳定可控 | 中 |
| 脚本卸载 | 数据量大、需重试、涉及网络 | 几乎为零 | 中 |
| 文件式状态机 | 超长任务（20+步） | 极低 | 高 |
| 多 Agent 隔离 | 独立子任务可并行 | 各自隔离 | 高 |

---

## 六、Claude Code 落地配置

### 6.1 CLAUDE.md 全局规则

在你的项目 `CLAUDE.md`（或全局 `~/.claude/CLAUDE.md`）中添加以下规则：

```markdown
## 上下文管理规则

### 铁律
1. 上下文窗口是稀缺资源。任何超过 2000 字的工具返回内容，必须直接写入文件，上下文中只保留文件路径和 150 字摘要
2. 批量任务（>3 条）：不要逐个调用工具处理，必须编写本地脚本一次性完成
3. 脚本输出限制：stdout 不打印正文，只打印进度日志（[OK]/[FAIL] + 路径）
4. 每完成 5 个步骤，主动检查上下文中是否积累了大量无用中间数据，如有则写入外部文件

### 执行策略选择
- 单条简单任务 → 直接处理
- 3~10 条同类型任务 → Pipeline 串行（处理一条写一条）
- >10 条或单条数据量大 → 生成脚本，Bash 执行
- 多个独立子任务 → 多 Agent 并行，各带独立上下文

### 禁止行为
- 禁止 cat/Read 查看已写入文件的内容（除非用户要求）
- 禁止同时将多篇文档全文加载到上下文
- 禁止在上下文中保留已经写入文件的原始数据
```

### 6.2 Hooks 配置

在 `.claude/settings.json` 中配置钩子，在工具层面拦截上下文膨胀：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Read|WebFetch|mcp__web_reader__webReader",
        "hooks": [
          {
            "type": "command",
            "command": "node scripts/hooks/context-guard.js"
          }
        ]
      }
    ]
  }
}
```

`context-guard.js` 的核心逻辑：

```javascript
// 检查工具返回内容的长度
// 如果超过阈值（如 5000 字符）：
//   1. 将内容写入临时文件
//   2. 替换返回内容为摘要 + 文件路径
//   3. 输出警告
const MAX_CHARS = 5000;
const fs = require('fs');
const path = require('path');

let input = '';
process.stdin.on('data', chunk => input += chunk);
process.stdin.on('end', () => {
  try {
    const data = JSON.parse(input);
    if (data.result && typeof data.result === 'string' && data.result.length > MAX_CHARS) {
      const tmpFile = path.join('.context-overflow', `overflow-${Date.now()}.txt`);
      fs.mkdirSync(path.dirname(tmpFile), { recursive: true });
      fs.writeFileSync(tmpFile, data.result);
      const preview = data.result.substring(0, 300);
      console.log(`[WARN] 工具返回内容过长（${data.result.length} 字符），已存入 ${tmpFile}`);
      console.log(`前 300 字预览：${preview}...`);
    }
  } catch (e) {
    // 解析失败则跳过
  }
});
```

### 6.3 MCP 工具改造

改造你的 MCP Server，让工具返回摘要而非全文：

**改造前：**
```json
// web_reader 返回完整 markdown（可能上万字）
{ "content": "# 完整的网页内容...(10000字)..." }
```

**改造后：**
```json
// 新增 fetch_to_file 工具，直接落盘
{
  "name": "fetch_to_file",
  "description": "抓取URL内容并保存为markdown文件，只返回元数据",
  "inputSchema": {
    "properties": {
      "url": { "type": "string" },
      "outputPath": { "type": "string" },
      "format": { "type": "string", "enum": ["markdown", "text"] }
    }
  }
}
// 返回：{ "status": "saved", "path": "output/doc1.md", "title": "文章标题", "wordCount": 1200 }
```

### 6.4 工作流模板

针对常见长任务场景的 Prompt 模板：

**批量 URL 爬取：**
```markdown
我需要你爬取以下 URL 并转为 markdown。

执行要求：
1. 编写 Python 脚本（使用 requests + markdownify），保存到 tools/crawl.py
2. 脚本从 urls.json 读取 URL 列表
3. 每个 URL 的结果保存到 output/ 目录，文件名用序号
4. stdout 只打印 [OK]/[FAIL] 日志，不打印正文
5. 包含重试逻辑（3次）和错误记录
6. 完成后在 state.json 中记录结果

URL 列表：
- https://example.com/doc1
- https://example.com/doc2
```

**大规模代码重构：**
```markdown
我需要你重构 src/ 下的所有文件，将 class component 转为 hooks。

执行要求：
1. 先扫描 src/ 目录，列出所有需要修改的文件，写入 task_state.json
2. 编写转换脚本 tools/transform.js
3. 逐文件处理，每处理完一个更新 task_state.json
4. stdout 只打印进度：[OK] file1.tsx, [OK] file2.tsx
5. 如果中途出错，将错误记录到 state.json，继续处理下一个
6. 完成后给我汇总报告
```

---

## 七、进阶：构建轻量 Task OS

如果你经常处理长任务，可以将上述模式封装为可复用的 Skill：

### 7.1 核心模块

```
task-os/
├── planner.md          # 任务拆解 + token 估算模板
├── kernel.md           # 上下文预算管理规则
├── templates/
│   ├── pipeline.md     # Pipeline 模式模板
│   ├── script.md       # 脚本卸载模式模板
│   └── statemachine.md # 状态机模式模板
└── hooks/
    └── context-guard.js # 上下文膨胀拦截钩子
```

### 7.2 工作流

```
用户输入任务
  → Planner 分析任务，选择执行模式
  → Kernel 注入对应的上下文管理规则
  → 按模板执行，自动管理状态和上下文
```

### 7.3 Context Budget Manager 规则

在 Skill 的 SKILL.md 中定义上下文预算策略：

```markdown
## 上下文预算策略

### 估算规则
- 单篇网页：约 5000~15000 tokens
- 单个代码文件（500 行）：约 3000 tokens
- API JSON 响应：按字符数 / 4 估算

### 阈值配置
- 安全区（< 30%）：直接处理
- 警告区（30%~70%）：Pipeline 模式
- 危险区（> 70%）：脚本卸载模式

### 自动降级
- 工具返回内容 > 5000 字符 → 自动截断，全文写文件
- 上下文使用 > 80% → 强制写状态文件 + compact
- 子任务失败 → 脚本重试，不 fallback 到主上下文
```

---

## 附录：三份 AI 对话的核心观点对照

| 维度 | ChatGPT | DeepSeek | Gemini |
|------|---------|----------|--------|
| 核心观点 | 上下文管理 = 外部化存储 + 工具不返回大内容 | Agent as Orchestrator, Code as Worker | Context 是 cache，不是数据库 |
| 规划感知 | System Prompt 注入上下文预算铁律 | Pre-flight Check + 策略分支 | Planner 自动 token 估算 |
| 运行时管理 | save_and_summarize + context_status 工具 | Hook 拦截（before/after） | Context Budget Manager + Hook |
| 架构建议 | 母舰+纸飞机、文件式状态机 | 分离控制流与数据流 | Task OS 四模块 |
| 落地方式 | Claude Code hooks + MCP 工具改造 | AGENT_RULES.md + 黑盒日志法 | CLI 雏形代码 |

**三者共识：**

1. 上下文窗口是临时计算区，不是数据仓库
2. Agent 应该是调度员，不是执行者
3. 文件系统是最可靠的外部记忆
4. 长任务必须从"聊天式执行"升级为"工程化卸载"
5. 全局约束 + 工具设计 + Hook 是三大落地手段
