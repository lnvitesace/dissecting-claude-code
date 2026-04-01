# 第 16 章：多代理架构——一个 Claude 好，多个 Claude 更好

> 一个 Claude 能做很多事，多个 Claude 能做更多事。

---

## 16.1 为什么需要多代理

单个 Agent 有三个固有限制：

- **上下文限制**：超大任务无法在一个上下文窗口中完成
- **并行限制**：单 Agent 串行执行，效率低
- **专业化限制**：不同任务需要不同工具集和专业知识

---

## 16.2 三种代理模式

```
模式一：子代理（同步）
  父代理 → Agent 工具 → 子代理执行 → 结果返回 → 父代理继续

模式二：后台代理（异步）
  父代理 → Agent 工具(background) → 立即继续
                                     ↓
                              子代理后台运行
                                     ↓
                              完成后通知父代理

模式三：Worktree 隔离代理
  父代理 → Agent 工具(worktree) → 独立 Git 分支
                                    ↓
                              子代理在隔离环境工作
                                    ↓
                              父代理决定是否合并
```

---

## 16.3 子代理创建流程

当 Claude 调用 `Agent` 工具时：

```
1. 解析参数（description, prompt, subagent_type, model）
2. 查找或创建 AgentDefinition
3. 过滤工具集：
   ├─ MCP 工具始终允许
   ├─ ALL_AGENT_DISALLOWED_TOOLS 排除（如 EnterPlanMode）
   └─ 异步代理额外受限于 ASYNC_AGENT_ALLOWED_TOOLS
4. 创建独立的 QueryEngine 实例
5. 注册到 AppState（UI 可见）
6. 启动执行循环
```

每个子代理有**独立的消息历史**（存储在自己的 QueryEngine 中），同时在 AppState 中维护 50 条消息的 UI 镜像。

---

## 16.4 代理间通信

| 机制 | 用途 |
|------|------|
| `SendMessageTool` | 向运行中的代理发送新指令 |
| 消息队列 | `queuePendingMessage()` / `drainPendingMessages()` |
| 任务通知 | XML 格式的完成通知，推入主循环消息队列 |
| 文件系统 | 代理通过读写文件间接共享信息 |

**任务通知格式**：
```xml
<task-notification>
  <task-id>a7kx9m2p</task-id>
  <status>completed</status>
  <result>Agent 的最终文本响应</result>
  <usage>
    <total_tokens>12345</total_tokens>
    <tool_uses>15</tool_uses>
  </usage>
</task-notification>
```

---

## 16.5 进度追踪与颜色系统

每个后台代理维护 `AgentProgress`：工具调用数、token 数、最近 5 次活动、可选的文本摘要。

代理颜色系统让用户一眼区分不同代理的输出：蓝色（主代理）、绿色（Explore）、黄色（Plan）等。

---

## 16.6 小结

多代理架构通过三种模式（同步/异步/隔离）、工具过滤、进度追踪和颜色系统，让多个 Claude 实例协作完成复杂任务。

---

*下一章：[协调器模式](./ch17-coordinator-pattern.md)*
