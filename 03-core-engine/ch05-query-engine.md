# 第 5 章：QueryEngine——整个系统的心脏

> 如果说 Claude Code 是一台机器，QueryEngine 就是它的发动机。

---

## 5.1 QueryEngine 的职责

`QueryEngine`（`src/QueryEngine.ts`）是 Claude Code 中最核心的类。它管理一次完整对话的全生命周期：

- 维护消息历史
- 调用 Claude API
- 执行工具调用
- 管理 token 预算
- 处理错误和重试
- 触发上下文压缩

一句话：**用户的每一次输入，到最终输出，都经过 QueryEngine 的编排**。

---

## 5.2 QueryEngine 的内部状态

```typescript
class QueryEngine {
  private config: QueryEngineConfig          // 不可变配置
  private mutableMessages: Message[]         // 消息历史（跨 turn 持久化）
  private abortController: AbortController   // 中断控制器
  private permissionDenials: SDKPermissionDenial[]  // 权限拒绝记录
  private totalUsage: NonNullableUsage       // 累计 token 使用量
  private readFileState: FileStateCache      // 文件读取缓存
  private discoveredSkillNames = new Set()   // 已发现的 Skills（turn 级）
  private loadedNestedMemoryPaths = new Set() // 已加载的 Memory 路径
}
```

注意两种作用域：
- **跨 turn 持久化**：`mutableMessages`、`readFileState` 在整个对话中保持
- **turn 级清理**：`discoveredSkillNames` 每次 `submitMessage` 开始时清空

---

## 5.3 配置驱动的设计

```typescript
type QueryEngineConfig = {
  cwd: string                    // 工作目录
  tools: Tools                   // 可用工具集
  commands: Command[]            // 斜杠命令
  mcpClients: MCPServerConnection[]  // MCP 连接
  agents: AgentDefinition[]      // 代理定义
  canUseTool: CanUseToolFn       // 权限检查函数
  getAppState: () => AppState    // 读取全局状态
  setAppState: (f) => void       // 更新全局状态

  // 可选参数
  maxTurns?: number              // 最大轮次
  maxBudgetUsd?: number          // 费用限制（美元）
  taskBudget?: { total: number } // token 预算
  jsonSchema?: Record<string, unknown>  // 结构化输出
  fallbackModel?: string         // 备用模型
  thinkingConfig?: ThinkingConfig // 思考配置
  // ...20+ 个参数
}
```

设计思想：**QueryEngine 本身不持有业务逻辑，只负责编排**。所有行为都由配置决定。

---

## 5.4 submitMessage：核心方法

`submitMessage` 是一个 `AsyncGenerator`，分 7 个阶段执行：

```
┌────────────────────────────────────────────┐
│           submitMessage(prompt)             │
├────────────────────────────────────────────┤
│                                            │
│  阶段1: 初始化                              │
│  ├─ 清空 turn 级状态                        │
│  └─ 包装 canUseTool（跟踪权限拒绝）         │
│                    ↓                        │
│  阶段2: 系统提示和模型初始化                  │
│  ├─ 获取系统提示各部分                       │
│  ├─ 获取协调器上下文                         │
│  └─ 聚合为最终系统提示                       │
│                    ↓                        │
│  阶段3: 构建用户输入上下文                    │
│                    ↓                        │
│  阶段4: 处理用户输入                         │
│  ├─ 处理 /slash 命令                        │
│  └─ 返回 {shouldQuery, allowedTools}        │
│                    ↓                        │
│  阶段5: 消息记录                             │
│  ├─ 持久化到转录文件                         │
│  └─ 如果是本地命令 → 提前返回                │
│                    ↓                        │
│  阶段6: 再次构建上下文                        │
│  └─ 因为斜杠命令可能修改了消息                │
│                    ↓                        │
│  阶段7: 进入 Query Loop                      │
│  └─ for await (msg of query({...}))         │
│      ├─ 处理流事件、assistant/user 消息       │
│      ├─ 预算检查                             │
│      └─ 生成最终 result                      │
│                                            │
└────────────────────────────────────────────┘
```

**关键设计**：`submitMessage` 返回 `AsyncGenerator<SDKMessage>`，支持流式消费。调用方可以实时看到每一条消息、工具调用和结果。

---

## 5.5 小结

QueryEngine 是 Claude Code 的心脏：
- **配置驱动**：所有行为由配置决定，QueryEngine 只负责编排
- **状态分层**：跨 turn 的持久化状态和 turn 级的临时状态分离
- **流式输出**：AsyncGenerator 支持实时消费
- **完整生命周期**：从用户输入到最终结果的全流程管理

---

*下一章：[消息循环——Agent 如何思考和行动](./ch06-agent-loop.md)*
