# 第 6 章：消息循环——Agent 如何思考和行动

> Agent 的本质就是一个循环：思考→行动→观察→再思考。

---

## 6.1 消息循环的核心结构

`src/query.ts` 中的 `queryLoop` 是 Claude Code 的 Agent 循环实现。它的基本结构出奇地简单：

```
while (true) {
  1. 调用 Claude API（流式）
  2. 收集响应中的 tool_use 块
  3. 并发执行工具
  4. 收集工具结果
  5. 有 tool_use → 构建新消息列表，回到 1
  6. 无 tool_use → 返回最终结果
}
```

但在这个简单结构之上，有 **7 个转折点** 处理各种边界情况。

---

## 6.2 一次完整的消息循环

```
用户："帮我修复这个 bug"
        ↓
┌── Turn 1 ──────────────────────────────────┐
│ 调用 Claude API（流式）                      │
│ Claude 回复：                                │
│   "我来看看代码"                              │
│   [tool_use: GrepTool("error", path="src/")] │
│                                              │
│ 执行 GrepTool → 找到 3 个匹配               │
│ 将结果追加到消息列表                          │
└──────────────────────────────────────────────┘
        ↓ (有 tool_use，继续)
┌── Turn 2 ──────────────────────────────────┐
│ 调用 Claude API（带完整历史）                │
│ Claude 回复：                                │
│   [tool_use: FileReadTool("src/auth.ts")]   │
│   [tool_use: FileReadTool("src/login.ts")]  │
│                                              │
│ 并行执行两个 ReadTool                        │
│ 将结果追加到消息列表                          │
└──────────────────────────────────────────────┘
        ↓ (有 tool_use，继续)
┌── Turn 3 ──────────────────────────────────┐
│ Claude 回复：                                │
│   [tool_use: FileEditTool("src/auth.ts")]   │
│                                              │
│ 执行 EditTool → 修改文件                    │
└──────────────────────────────────────────────┘
        ↓ (有 tool_use，继续)
┌── Turn 4 ──────────────────────────────────┐
│ Claude 回复：                                │
│   "Bug 已修复。问题是..."                     │
│   (stop_reason: 'end_turn')                  │
│                                              │
│ 无 tool_use → 返回最终结果                   │
└──────────────────────────────────────────────┘
```

---

## 6.3 七个转折点（Continue Sites）

在正常的 "执行工具→下一轮" 之外，消息循环有 7 个特殊的 `continue` 路径：

| # | 转折点 | 触发条件 | 做什么 |
|---|--------|---------|--------|
| 1 | **Collapse Drain** | 413 错误（上下文太长） | 排放已暂存的 context-collapses |
| 2 | **Reactive Compact** | collapse 不够 | 执行完整的上下文压缩 |
| 3 | **Output Escalation** | 输出 token 超限 | 从 8K 一次性升级到 64K |
| 4 | **Output Recovery** | 64K 也不够 | 注入恢复消息，最多重试 3 次 |
| 5 | **Stop Hook Block** | 停止钩子检测到错误 | 注入错误信息，重新循环 |
| 6 | **Token Budget** | 预算未用完（<90%） | 注入 nudge 消息继续 |
| 7 | **Next Turn** | 正常工具执行完成 | 下一轮对话 |

这些转折点的设计体现了一个原则：**尽最大努力自动恢复，而不是向用户抛出错误**。

---

## 6.4 StreamingToolExecutor：并发工具执行

Claude 可以在一次响应中请求多个工具调用。`StreamingToolExecutor` 管理这些工具的并发执行：

```
规则：
├─ 并发安全的工具（如 Glob、Grep、WebSearch）→ 并行执行
├─ 非并发安全的工具（如 Bash、Edit）→ 独占执行
└─ 进度消息 → 立即 yield
    结果消息 → 按入队顺序 emit（保证确定性）
```

**工具状态机**：`queued → executing → completed → yielded`

**关键优化**：工具在 API 响应**流式传输的同时**就开始执行。不需要等到 Claude 的完整响应结束。

---

## 6.5 重试和 Fallback

### 重试框架（withRetry）

```
错误类型          → 处理方式
───────────────────────────────────
429 (限流)        → 指数退避，最多 10 次
529 (过载)        → 最多 3 次，然后触发 Fallback
401 (认证失败)    → 不重试，刷新 OAuth
ECONNRESET        → 重试（网络瞬断）
413 (上下文太长)  → 触发压缩（不是重试）
```

### Fallback 模型

当主模型连续过载时，自动降级到备用模型：

```
主模型 (Opus) → 529 错误 × 3 次
        ↓
切换到备用模型 (Sonnet)
├─ 清空已有的 assistant 消息
├─ 丢弃进行中的工具执行
├─ 重建 StreamingToolExecutor
└─ 用备用模型重试
```

---

## 6.6 小结

消息循环是 Claude Code 的 Agent 核心：
- **简单的 while(true)**：基础结构是 API调用→工具执行→下一轮
- **7 个转折点**：处理各种边界情况（上下文溢出、输出超限、预算控制）
- **并发工具执行**：StreamingToolExecutor 在流式响应中就开始执行工具
- **自动恢复**：重试、Fallback、压缩，尽量避免向用户暴露错误

---

*下一章：[状态管理——谁记住了什么](./ch07-state-store.md)*
