# 第 15 章：任务系统——把大象装进冰箱

> 把复杂任务拆成小步骤，是所有工程方法的起点。

---

## 15.1 七种任务类型

Claude Code 支持 7 种任务类型，覆盖从简单的 Shell 命令到复杂的多代理协作：

| 类型 | ID 前缀 | 用途 |
|------|---------|------|
| `local_bash` | `b` | 本地 Shell 命令（后台运行） |
| `local_agent` | `a` | 后台异步代理（独立 QueryEngine） |
| `remote_agent` | `r` | 远程 CCR 环境中的代理 |
| `in_process_teammate` | `t` | 同进程团队成员（共享 AppState） |
| `local_workflow` | `w` | 工作流脚本执行 |
| `monitor_mcp` | `m` | MCP 监控 |
| `dream` | `d` | 后台自动记忆整合 |

任务 ID 格式：**前缀 + 8 个 base36 随机字符**（如 `a7kx9m2p`），提供约 2.8 万亿种组合。

---

## 15.2 任务状态机

```
pending → running → completed
                  → failed
                  → killed
```

`isTerminalTaskStatus()` 判断任务是否已结束（completed / failed / killed）。

**TaskStateBase 共享字段**：

```typescript
{
  id: string              // 唯一标识
  type: TaskType           // 任务类型
  status: TaskStatus       // 当前状态
  description: string      // 描述
  startTime: number        // 开始时间
  endTime?: number         // 结束时间
  outputFile: string       // 磁盘输出路径
  notified: boolean        // 是否已通知用户
}
```

---

## 15.3 后台化和驱逐

**两种后台化模式**：
- **立即后台**：`registerAsyncAgent()` 创建即后台
- **前台→后台**：`registerAgentForeground()` 先前台显示，超时后自动转后台

**驱逐策略**：任务进入终端态后，30 秒宽限期（除非 UI 正在查看），然后从 AppState 中清除。

---

## 15.4 小结

任务系统提供统一的生命周期管理，7 种类型覆盖所有场景，状态机简洁明确，驱逐策略防止内存泄漏。

---

*下一章：[多代理架构](./ch16-agent-swarm.md)*
