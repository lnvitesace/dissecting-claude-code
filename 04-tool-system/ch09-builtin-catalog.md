# 第 9 章：内置工具全览

> 43+ 个工具构成了 Claude Code 的能力边界。每一个工具都是一个精心设计的"动词"，让模型能够感知和改变世界。

---

## 9.1 工具分类总表

Claude Code 的内置工具按功能分为 12 大类。下表列出了所有主要工具及其核心属性：

### 文件操作

| 工具名 | 用途 | 只读 | 并发安全 | 延迟加载 |
|--------|------|------|----------|----------|
| `Read` | 读取文件内容（支持文本、图片、PDF、Jupyter） | 是 | 是 | 否 |
| `Edit` | 精确字符串替换编辑 | 否 | 否 | 否 |
| `Write` | 创建或完整覆写文件 | 否 | 否 | 否 |
| `Glob` | 文件名模式匹配搜索 | 是 | 是 | 否 |
| `Grep` | 基于 ripgrep 的内容搜索 | 是 | 是 | 否 |
| `NotebookEdit` | Jupyter Notebook 单元格编辑 | 否 | 否 | 是 |

### Shell 执行

| 工具名 | 用途 | 只读 | 并发安全 | 延迟加载 |
|--------|------|------|----------|----------|
| `Bash` | 执行 bash 命令 | 视命令而定 | 否 | 否 |
| `PowerShell` | 执行 PowerShell 命令（Windows） | 视命令而定 | 否 | 是 |

### 网络访问

| 工具名 | 用途 | 只读 | 并发安全 | 延迟加载 |
|--------|------|------|----------|----------|
| `WebFetch` | 抓取 URL 内容 | 是 | 是 | 否 |
| `WebSearch` | 搜索引擎查询 | 是 | 是 | 否 |

### 代理与技能

| 工具名 | 用途 | 只读 | 并发安全 | 延迟加载 |
|--------|------|------|----------|----------|
| `Agent` | 创建子代理执行复杂子任务 | 否 | 否 | 否 |
| `Skill` | 调用预定义技能（自定义工作流） | 否 | 否 | 否 |
| `REPL` | 虚拟机中执行工具（ant-only） | 否 | 否 | 否 |

### 任务管理

| 工具名 | 用途 | 只读 | 并发安全 | 延迟加载 |
|--------|------|------|----------|----------|
| `TaskCreate` | 创建后台任务 | 否 | 否 | 是 |
| `TaskGet` | 查询任务状态 | 是 | 是 | 是 |
| `TaskUpdate` | 更新任务状态 | 否 | 否 | 是 |
| `TaskList` | 列出所有任务 | 是 | 是 | 是 |
| `TaskStop` | 停止运行中的任务 | 否 | 否 | 否 |
| `TaskOutput` | 读取任务输出 | 是 | 是 | 否 |
| `TodoWrite` | 写入待办清单 | 否 | 否 | 否 |

### 多代理协作

| 工具名 | 用途 | 只读 | 并发安全 | 延迟加载 |
|--------|------|------|----------|----------|
| `TeamCreate` | 创建代理团队 | 否 | 否 | 是 |
| `TeamDelete` | 删除代理团队 | 否 | 否 | 是 |
| `SendMessage` | 向其他代理发送消息 | 否 | 否 | 否 |

### 计划模式

| 工具名 | 用途 | 只读 | 并发安全 | 延迟加载 |
|--------|------|------|----------|----------|
| `EnterPlanMode` | 进入计划模式（只分析不执行） | 是 | 否 | 否 |
| `ExitPlanMode` | 退出计划模式 | 是 | 否 | 否 |

### Git 隔离

| 工具名 | 用途 | 只读 | 并发安全 | 延迟加载 |
|--------|------|------|----------|----------|
| `EnterWorktree` | 进入 Git worktree 隔离环境 | 否 | 否 | 是 |
| `ExitWorktree` | 退出 Git worktree | 否 | 否 | 是 |

### 定时与触发

| 工具名 | 用途 | 只读 | 并发安全 | 延迟加载 |
|--------|------|------|----------|----------|
| `CronCreate` | 创建定时任务 | 否 | 否 | 否 |
| `CronDelete` | 删除定时任务 | 否 | 否 | 否 |
| `CronList` | 列出定时任务 | 是 | 是 | 否 |

### MCP 集成

| 工具名 | 用途 | 只读 | 并发安全 | 延迟加载 |
|--------|------|------|----------|----------|
| `MCPTool` | 执行 MCP 服务器提供的工具 | 视工具而定 | 否 | 否 |
| `ListMcpResources` | 列出 MCP 服务器的可用资源 | 是 | 是 | 否 |
| `ReadMcpResource` | 读取 MCP 资源内容 | 是 | 是 | 否 |

### 代码智能与交互

| 工具名 | 用途 | 只读 | 并发安全 | 延迟加载 |
|--------|------|------|----------|----------|
| `LSP` | 调用 LSP 进行代码智能操作 | 是 | 是 | 是 |
| `AskUserQuestion` | 向用户提问并等待回答 | 是 | 否 | 否 |
| `ToolSearch` | 发现并加载延迟工具的 schema | 是 | 是 | 否 |

---

## 9.2 重点工具详解

### 9.2.1 Bash — 最强大也最危险的工具

Bash 工具是 Claude Code 中功能最丰富、权限控制最复杂的工具。

**核心架构：**

```
用户/模型请求
    |
    v
输入验证（command, timeout, description 等）
    |
    v
权限检查 → bashToolHasPermission()
    |         - 命令拆分（splitCommandWithOperators）
    |         - 逐子命令检查 allow/deny 规则
    |         - 前缀匹配（如 "git *"）
    |
    v
沙箱决策 → shouldUseSandbox()
    |
    v
exec() 执行
    |
    v
结果处理
    - 进度报告（超过 2 秒后开始）
    - 图片输出检测
    - Git 操作追踪
    - 大结果持久化
```

**安全特性：**

| 特性 | 说明 |
|------|------|
| 命令拆分检查 | 复合命令（`&&`, `\|\|`, `;`, `\|`）的每个子命令独立检查权限 |
| 沙箱执行 | 可在沙箱中执行，限制文件系统访问 |
| 后台执行 | `run_in_background: true` 将命令放入后台任务 |
| 超时控制 | 默认 120 秒超时，最大 600 秒 |
| 只读检测 | 根据命令首词判断是否为搜索/读取/列表操作 |
| 分类器集成 | auto 模式下由 AI 分类器判断命令安全性 |

**搜索/读取命令识别：**

```typescript
// 搜索命令——折叠显示
const BASH_SEARCH_COMMANDS = new Set([
  'find', 'grep', 'rg', 'ag', 'ack', 'locate', 'which', 'whereis'
])

// 读取命令——折叠显示
const BASH_READ_COMMANDS = new Set([
  'cat', 'head', 'tail', 'less', 'more',
  'wc', 'stat', 'file', 'strings',
  'jq', 'awk', 'cut', 'sort', 'uniq', 'tr'
])

// 列表命令——折叠显示
const BASH_LIST_COMMANDS = new Set(['ls', 'tree', 'du'])
```

管道命令（如 `cat file | jq '.data'`）中所有部分都必须是搜索/读取命令才会被标记为可折叠。

### 9.2.2 Edit — 精确替换而非全文覆写

Edit 工具实现了基于精确字符串匹配的文件编辑，这是一个关键的设计选择——相比 diff/patch，精确替换更不容易出错：

```typescript
// 输入参数
{
  file_path: string      // 目标文件路径
  old_string: string     // 要替换的精确文本
  new_string: string     // 替换后的文本
  replace_all?: boolean  // 是否替换所有匹配
}
```

**设计约束：**

| 约束 | 原因 |
|------|------|
| `old_string` 必须唯一 | 避免替换到错误位置 |
| 必须先 Read 再 Edit | 确保模型看到了最新的文件内容 |
| `old_string !== new_string` | 防止空操作 |
| 保留原始缩进 | 匹配时考虑精确的空白字符 |

Edit 工具在权限被拒绝时会显示自定义的 diff 视图（`renderToolUseRejectedMessage`），让用户可以看到被拒绝的变更内容。

### 9.2.3 Read — 多格式智能读取

Read 工具远不止读取文本文件那么简单。它支持多种格式的智能处理：

| 格式 | 处理方式 |
|------|----------|
| 文本文件 | 带行号输出，支持 offset/limit 分页 |
| 图片（PNG, JPG 等） | 以视觉方式呈现给多模态模型 |
| PDF | 支持按页范围读取（如 `pages: "1-5"`），大文件必须指定页码 |
| Jupyter Notebook | 返回所有单元格及其输出 |

**Token 管理：**

```typescript
// Read 工具的 maxResultSizeChars 设为 Infinity
// 原因：持久化会导致 Read -> 文件 -> Read 的死循环
maxResultSizeChars: Infinity
```

Read 通过自身的 `fileReadingLimits`（`maxTokens`, `maxSizeBytes`）控制输出大小，而不是依赖通用的持久化机制。

### 9.2.4 Agent — 子代理委托

Agent 工具创建一个独立的子代理来处理复杂子任务。子代理拥有自己的对话上下文、工具访问权限和执行生命周期。

```
主代理                     子代理
  |                          |
  | --- Agent(prompt) --->   |
  |                          | 独立对话循环
  |                          | 使用受限工具集
  |                          | 受权限规则约束
  |                          |
  | <--- 结果汇总 ---------- |
  |
```

子代理的工具集受 `ALL_AGENT_DISALLOWED_TOOLS` 和 `CUSTOM_AGENT_DISALLOWED_TOOLS` 限制，防止无限嵌套或权限提升。

---

## 9.3 工具之间的协作关系

### 9.3.1 嵌入式搜索工具

在特定构建中（ant-native），搜索工具（`find`, `grep`）被嵌入到 Bun 二进制中。此时 Glob 和 Grep 工具被移除，搜索通过 Bash 工具中的别名实现：

```typescript
// 当嵌入式搜索工具可用时，不注册独立的 Glob/Grep
...(hasEmbeddedSearchTools() ? [] : [GlobTool, GrepTool]),
```

### 9.3.2 REPL 模式下的工具替换

REPL 工具启用时，它在 VM 上下文中包装了基础工具（Bash, Read, Edit 等），直接暴露给模型的基础工具被隐藏：

```typescript
// REPL 模式：隐藏被 REPL 包装的原始工具
if (isReplModeEnabled()) {
  allowedTools = allowedTools.filter(
    tool => !REPL_ONLY_TOOLS.has(tool.name)
  )
}
```

### 9.3.3 ToolSearch 与延迟加载

当工具数量超过阈值时，ToolSearch 机制启动。标记为 `shouldDefer: true` 的工具不会在初始 prompt 中发送完整 schema，模型需要先调用 ToolSearch 获取 schema 才能使用：

```
初始 prompt: [Bash, Read, Edit, Write, Agent, ...]  // 核心工具完整 schema
           + [NotebookEdit, PowerShell, ...]         // 仅名称，无 schema

模型需要 NotebookEdit:
  1. 调用 ToolSearch("select:NotebookEdit")
  2. 获得完整 JSONSchema 定义
  3. 现在可以正常调用 NotebookEdit
```

查询支持两种形式：
- **精确选择**：`"select:Read,Edit,Grep"` — 按名称获取
- **关键词搜索**：`"notebook jupyter"` — 匹配 searchHint

### 9.3.4 简单模式

`CLAUDE_CODE_SIMPLE` 环境变量启用简单模式，只保留三个核心工具：

```typescript
if (isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)) {
  const simpleTools = [BashTool, FileReadTool, FileEditTool]
  // 协调器模式下额外添加 AgentTool 和 TaskStopTool
  return filterToolsByDenyRules(simpleTools, permissionContext)
}
```

---

## 9.4 工具的条件启用矩阵

下表展示了影响工具可用性的主要条件：

| 条件 | 受影响的工具 | 行为 |
|------|-------------|------|
| `USER_TYPE === 'ant'` | ConfigTool, TungstenTool, REPL | 仅 Anthropic 内部可用 |
| `CLAUDE_CODE_SIMPLE` | 除 Bash/Read/Edit 外的所有 | 被移除 |
| `ENABLE_LSP_TOOL` | LSPTool | 需显式启用 |
| feature flag `COORDINATOR_MODE` | 协调器工具集 | 编译期决定 |
| feature flag `AGENT_TRIGGERS` | Cron 工具 | 编译期决定 |
| `hasEmbeddedSearchTools()` | Glob, Grep | 有嵌入式替代时移除 |
| `isWorktreeModeEnabled()` | EnterWorktree, ExitWorktree | 配置决定 |
| `isTodoV2Enabled()` | TaskCreate/Get/Update/List | 特性开关 |
| `isToolSearchEnabledOptimistic()` | ToolSearchTool | 工具数量阈值 |
| `isPowerShellToolEnabled()` | PowerShellTool | 平台检测 |

---

## 小结

Claude Code 内置了覆盖文件操作、Shell 执行、网络访问、代理协作、任务管理等 12 个类别的 43+ 个工具。每个工具都通过特性标志、权限规则和环境条件精确控制可用性。Bash 工具是最复杂的单一工具，包含命令拆分、沙箱、分类器等多层安全机制。工具之间通过 ToolSearch、REPL 包装、嵌入式替代等机制形成灵活的协作关系。

---

**下一章：**[第 10 章：工具权限——安全与便利的平衡术](./ch10-permission-gate.md)
