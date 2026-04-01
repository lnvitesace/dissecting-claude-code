# 第 8 章：工具的设计哲学——接口、发现与执行

> 工具是 Claude Code 的手和脚。好的工具接口让模型知道何时出手、如何出手，并在出手后安全着陆。

---

## 8.1 Tool 类型：一个泛型接口

Claude Code 中的每个工具都实现 `Tool<Input, Output, P>` 泛型接口（定义在 `src/Tool.ts`）。三个类型参数分别控制输入、输出和进度事件的形状。

```typescript
export type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  readonly name: string
  readonly inputSchema: Input          // Zod schema
  outputSchema?: z.ZodType<unknown>
  call(...): Promise<ToolResult<Output>>
  checkPermissions(...): Promise<PermissionResult>
  // ...更多字段
}
```

### 8.1.1 关键字段一览

下表按功能分组列出 `Tool` 接口的全部核心字段：

| 分组 | 字段 | 类型 | 用途 |
|------|------|------|------|
| **标识** | `name` | `string` | 唯一名称，API 调用时使用 |
| | `aliases` | `string[]` | 向后兼容的别名 |
| **发现** | `description()` | `async => string` | 告诉模型何时使用此工具 |
| | `prompt()` | `async => string` | 完整使用说明 |
| | `searchHint` | `string` | 3-10 字的能力短语，供 ToolSearch 匹配 |
| **输入/输出** | `inputSchema` | `Zod schema` | 输入验证与类型推导 |
| | `inputJSONSchema` | `ToolInputJSONSchema` | MCP 工具的 JSON Schema 直接定义 |
| | `outputSchema` | `z.ZodType` | 输出类型定义 |
| | `validateInput()` | `async => ValidationResult` | 运行时输入校验 |
| **执行** | `call()` | `async => ToolResult<Output>` | 核心执行函数 |
| | `isConcurrencySafe()` | `boolean` | 能否与其他工具并行执行 |
| | `interruptBehavior()` | `'cancel' \| 'block'` | 用户中断时的行为 |
| **安全** | `checkPermissions()` | `async => PermissionResult` | 工具级权限检查 |
| | `isReadOnly()` | `boolean` | 是否只读操作 |
| | `isDestructive()` | `boolean` | 是否不可逆操作 |
| **UI 渲染** | `renderToolUseMessage()` | `ReactNode` | 渲染工具调用展示 |
| | `renderToolResultMessage()` | `ReactNode` | 渲染工具结果展示 |
| | `renderToolUseProgressMessage()` | `ReactNode` | 渲染执行中进度 |
| **加载控制** | `shouldDefer` | `boolean` | 延迟加载，需 ToolSearch 发现 |
| | `alwaysLoad` | `boolean` | 始终加载，不受延迟加载影响 |

### 8.1.2 buildTool：统一的工具构造器

实际定义工具时不需要实现每个字段。`buildTool()` 函数接受一个 `ToolDef`（部分字段可省略），填充安全的默认值后返回完整的 `Tool`：

```typescript
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: () => false,   // 默认不安全——保守策略
  isReadOnly: () => false,          // 默认假设有写操作
  isDestructive: () => false,
  checkPermissions: (input) =>
    Promise.resolve({ behavior: 'allow', updatedInput: input }),
  toAutoClassifierInput: () => '',  // 默认跳过分类器
  userFacingName: () => '',
}

export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,
    ...def,
  }
}
```

设计原则是 **fail-closed**：未显式声明安全的字段一律假定为不安全。例如 `isConcurrencySafe` 默认 `false`，防止新工具在没有充分考虑的情况下参与并发执行。

---

## 8.2 工具发现的三个层次

模型需要在正确的时机找到正确的工具。Claude Code 通过三层机制实现工具发现：

### 层次 1：description() — "为什么"

`description()` 是模型看到的第一行信息，决定了工具是否被考虑使用。它描述的是 **何时应该使用此工具**（"为什么"），而不是操作细节（"做什么"）。

```typescript
// 好的 description：告诉模型在什么场景下选择这个工具
description: () => "Reads files from the local filesystem..."

// 差的 description：只描述操作本身
description: () => "Takes a file_path and returns content"
```

`description()` 是异步的，且可以根据上下文（非交互会话、当前权限模式、可用工具列表）动态调整内容：

```typescript
description(input, options: {
  isNonInteractiveSession: boolean
  toolPermissionContext: ToolPermissionContext
  tools: Tools
}): Promise<string>
```

### 层次 2：prompt() — 完整说明书

`prompt()` 返回工具的完整使用指南，包含参数说明、使用限制、最佳实践等。它只在模型决定可能使用该工具后才被加载。

```typescript
prompt(options: {
  getToolPermissionContext: () => Promise<ToolPermissionContext>
  tools: Tools
  agents: AgentDefinition[]
  allowedAgentTypes?: string[]
}): Promise<string>
```

### 层次 3：searchHint — 关键词锚点

当工具被延迟加载（`shouldDefer: true`）时，模型初始只知道工具的名称。`searchHint` 提供 3-10 个字的能力短语，帮助 `ToolSearch` 通过关键词匹配找到正确的工具：

```typescript
// NotebookEditTool
searchHint: 'jupyter notebook cell editing'

// WebFetchTool
searchHint: 'download URL webpage HTTP request'
```

### 三层发现的协作流程

```
模型收到任务
    |
    v
[description()] -- 快速筛选：哪些工具可能有用？
    |
    v
[prompt()] -- 深入了解：怎么正确使用？
    |
    v
[call()] -- 执行

当 shouldDefer=true 时：
模型收到任务
    |
    v
工具名称不够 -> 调用 ToolSearch("关键词")
    |                      |
    v                      v
               [searchHint] 匹配 -> 返回完整 schema
    |
    v
[prompt()] + [call()]
```

---

## 8.3 工具结果的设计

### 8.3.1 ToolResult 结构

每个工具的 `call()` 返回一个 `ToolResult<T>`：

```typescript
export type ToolResult<T> = {
  data: T                    // 主要输出数据
  newMessages?: Message[]    // 可选：附加到对话历史的消息
  contextModifier?: (ctx: ToolUseContext) => ToolUseContext  // 可选：修改后续上下文
  mcpMeta?: {               // 可选：MCP 协议透传元数据
    _meta?: Record<string, unknown>
    structuredContent?: Record<string, unknown>
  }
}
```

三个可选字段各有用途：

| 字段 | 用途 | 约束 |
|------|------|------|
| `newMessages` | 注入系统消息、附件等 | 仅在非并发工具中生效 |
| `contextModifier` | 修改后续工具的执行上下文 | 仅在非并发安全工具中生效 |
| `mcpMeta` | 透传 MCP 结构化内容给 SDK 消费者 | 仅 MCP 工具使用 |

`contextModifier` 只对非并发安全的工具生效，这是一个重要的设计约束——并发执行的工具不能修改共享上下文，否则会引发竞态条件。

### 8.3.2 大结果的自动持久化

当工具输出超过 `maxResultSizeChars` 阈值时，系统自动将完整结果写入磁盘，只保留预览（前 2000 字节）发送给模型：

```typescript
// src/utils/toolResultStorage.ts
export const PREVIEW_SIZE_BYTES = 2000

// 持久化流程：
// 1. 检查结果大小是否超过阈值
// 2. 将完整结果写入 .tool-results/ 目录
// 3. 生成预览 + 文件路径，替换原始结果
```

每个工具通过 `maxResultSizeChars` 控制阈值：

```typescript
// Read 工具：永远不持久化（避免 Read -> 文件 -> Read 的循环）
maxResultSizeChars: Infinity

// Bash 工具：使用默认阈值
maxResultSizeChars: 30000
```

这个设计巧妙地解决了"结果太大塞不进上下文"的问题，同时保证模型能通过预览判断是否需要读取完整内容。

---

## 8.4 工具注册与特性标志

### 8.4.1 getAllBaseTools()：唯一的注册入口

所有工具通过 `getAllBaseTools()`（定义在 `src/tools.ts`）集中注册。这个函数是工具池的唯一真相来源（single source of truth）：

```typescript
export function getAllBaseTools(): Tools {
  return [
    AgentTool,
    TaskOutputTool,
    BashTool,
    ...(hasEmbeddedSearchTools() ? [] : [GlobTool, GrepTool]),
    FileReadTool,
    FileEditTool,
    FileWriteTool,
    // ...更多工具
    ...(isToolSearchEnabledOptimistic() ? [ToolSearchTool] : []),
  ]
}
```

### 8.4.2 特性标志控制

大量工具的加载由特性标志（feature flags）控制，使用 `bun:bundle` 的 `feature()` 实现编译期死代码消除：

```typescript
// 条件加载示例
const SleepTool = feature('PROACTIVE') || feature('KAIROS')
  ? require('./tools/SleepTool/SleepTool.js').SleepTool
  : null

const cronTools = feature('AGENT_TRIGGERS')
  ? [CronCreateTool, CronDeleteTool, CronListTool]
  : []
```

| 特性标志 | 控制的工具 |
|----------|------------|
| `COORDINATOR_MODE` | 协调器模式工具集 |
| `AGENT_TRIGGERS` | CronCreate/Delete/List |
| `AGENT_TRIGGERS_REMOTE` | RemoteTriggerTool |
| `TRANSCRIPT_CLASSIFIER` | auto 权限模式 |
| `CONTEXT_COLLAPSE` | CtxInspectTool |
| `WEB_BROWSER_TOOL` | WebBrowserTool |
| `HISTORY_SNIP` | SnipTool |
| `UDS_INBOX` | ListPeersTool |
| `WORKFLOW_SCRIPTS` | WorkflowTool |

### 8.4.3 工具池的组装流程

从注册到最终可用，工具经过多层过滤：

```
getAllBaseTools()           // 所有注册工具（含特性标志过滤）
    |
    v
filterToolsByDenyRules()   // 移除被 deny 规则封禁的工具
    |
    v
isEnabled() 过滤           // 移除运行时禁用的工具
    |
    v
assembleToolPool()         // 合并 MCP 工具，去重排序
    |
    v
最终工具池 (Tools)
```

`assembleToolPool()` 合并内置工具和 MCP 工具时，将内置工具作为连续前缀排列，MCP 工具排在后面。这不是任意选择——API 端的缓存策略在最后一个内置工具处设置缓存断点，如果混合排列会使所有下游缓存键失效。

---

## 8.5 工具的生命周期

一次完整的工具调用经历以下阶段：

```
1. 模型生成 tool_use 请求
       |
2. validateInput() — 输入合法性检查
       |
3. checkPermissions() — 工具级权限检查
       |
4. hasPermissionsToUseTool() — 系统级权限检查（10 步优先级流程）
       |
5. canUseTool() — 竞争解决（分类器、Swarm、交互对话框）
       |
6. call() — 实际执行
       |
7. 结果处理 — 大结果持久化、进度更新
       |
8. mapToolResultToToolResultBlockParam() — 转换为 API 格式
       |
9. renderToolResultMessage() — UI 渲染
```

其中步骤 4-5 涉及复杂的权限系统，将在[第 10 章](./ch10-permission-gate.md)详述。

---

## 8.6 UI 渲染契约

Tool 接口定义了完整的 UI 渲染生命周期方法：

| 方法 | 调用时机 | 是否必须 |
|------|----------|----------|
| `renderToolUseMessage()` | 工具被调用时（参数可能不完整） | 是 |
| `renderToolUseProgressMessage()` | 执行过程中 | 否 |
| `renderToolUseQueuedMessage()` | 等待执行时 | 否 |
| `renderToolResultMessage()` | 执行完成后 | 否 |
| `renderToolUseRejectedMessage()` | 权限被拒绝时 | 否 |
| `renderToolUseErrorMessage()` | 执行出错时 | 否 |
| `renderGroupedToolUse()` | 多个同类工具并行时（非 verbose 模式） | 否 |

`renderToolUseMessage()` 的 `input` 参数是 `Partial<Input>` 类型，因为渲染可能在参数流式传输完成之前就开始了。所有渲染方法都是可选的（除了 `renderToolUseMessage`），省略时使用通用的 Fallback 组件。

---

## 小结

Claude Code 的工具系统围绕一个泛型接口构建，通过 `buildTool()` 提供 fail-closed 的安全默认值。工具发现采用三层机制（description/prompt/searchHint）在性能与信息完整性之间取得平衡。工具结果通过自动持久化处理大数据场景，工具注册通过特性标志实现灵活的编译期裁剪。

---

**下一章：**[第 9 章：内置工具全览](./ch09-builtin-catalog.md)
