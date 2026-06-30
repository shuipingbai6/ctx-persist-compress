---
name: "上下文加载"
description: "加载之前凝练的上下文文件（摘要+执行树）恢复工作状态，避免幻觉。触发关键词：加载上下文、恢复上下文、读取上下文、加载进度、恢复进度、恢复会话、继续之前的工作、接着上次。Invoke when user asks to load/restore previous conversation context in a new session."
---

# 上下文加载

本 skill 用于在新会话中加载之前凝练保存的上下文文件，快速恢复工作状态。仅执行加载，不执行凝练（凝练由"上下文凝练"skill 负责）。

## 输入文件

- **a文件**（极短提示词摘要）：`<工作目录>/context_m_jx/context_summary.md`
- **b文件**（执行树）：`<工作目录>/context_m_jx/execution_tree.md`

## 工作流

### 步骤1：确认输入路径

- **默认路径**：工作目录下 `context_m_jx/` 文件夹（提示词内置此默认值）
  - a文件：`<工作目录>/context_m_jx/context_summary.md`
  - b文件：`<工作目录>/context_m_jx/execution_tree.md`
- 优先用 Glob 尝试默认路径下两个文件
- 若 a/b 两文件都存在：直接使用默认路径（无需询问）
- 若仅一个文件存在：提示用户另一个文件缺失，按现有文件加载，并询问是否补充缺失文件路径
- 若两文件都不存在：用 AskUserQuestion 询问用户实际路径
- 若用户指定了其他路径，使用用户指定路径
- Trae 工具：Glob（查找默认文件）、AskUserQuestion（路径缺失时）、Read

### 步骤2：读取 a文件（全局概览）

- 用 Read 读取 a文件全部内容（a文件极短，可全量读取）
- 提取：用户需求、当前进度、主题索引、关键决策、下一步
- Trae 工具：Read

### 步骤3：读取 b文件末尾（工作记忆）

- 用 Grep（pattern=`^`，output_mode=count）获取 b文件总行数 M
- 用 Read（offset=M-19, limit=20）读取末尾 20 行（若 M<20 则 offset=1）
- 目的：获取"最近在做什么"的工作记忆，类似栈顶
- Trae 工具：Grep（获取行数）、Read（读取末尾）

### 步骤4：读取 plan/spec（可选增强）

- **说明**：用户原始需求仅需 a/b 两文件即可恢复上下文；本步骤为可选增强，若用户未要求或无 plan/spec 文件则跳过
- 用 Glob 检查工作目录下 `.trae/documents/**/*.md` 是否存在 plan/spec 文件
- 优先级：plan > spec
- 若存在，用 Read 读取，补充整体目标和阶段信息
- Trae 工具：Glob、Read

### 步骤5：按需搜索 b文件历史条目

- **核心规则：禁止通读 b文件**（可能极长）
- 根据 a文件的【当前进度 + 主题索引】+ b文件末尾条目 + plan/spec，提取需要深入了解的关键词（文件名、模块名、函数名、错误类型等）
- 用 Grep 搜索 b文件中相关条目，按需 Read 上下文（前后编号）
- 示例：a文件主题索引提到"悬浮窗模块（src/flotwindows.cs）"，则 Grep 搜索 b文件中 `flotwindows` 相关条目
- Trae 工具：Grep、Read

### 步骤6：综合理解并向用户确认

- 汇总：用户需求 + 当前进度 + 最近工作 + 相关历史 + 下一步
- 向用户输出理解摘要，确认是否准确
- 确认后继续工作
- Trae 工具：AskUserQuestion（确认理解）

## 核心原则

1. **禁止通读 b文件**：b文件可能极长，所有历史查询只用 Grep 搜索 + 按需 Read 上下文
2. **多源搜索词**：搜索词来源 = a文件的【当前进度 + 主题索引】+ b文件末尾条目 + plan/spec（多源）
3. **工作记忆优先**：b文件末尾 20 行作为"栈顶"工作记忆，是恢复状态的关键
4. **a文件可全量读取**：a文件极短，可全量读取获取全局概览
5. **文件编码**：UTF-8
