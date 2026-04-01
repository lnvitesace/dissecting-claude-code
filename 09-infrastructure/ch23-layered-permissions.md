# 第 23 章：权限模型的五层设计

> 安全不是一道墙，而是五层滤网——每一层都在让正确的事情更容易发生。

---

## 23.1 五层权限架构

```
┌─────────────────────────────────────────────┐
│ 层次 1：会话模式                              │
│ default / acceptEdits / bypassPermissions    │
│ → 决定整体权限基调                            │
├─────────────────────────────────────────────┤
│ 层次 2：工具白名单/黑名单                      │
│ allowedTools / deniedTools                   │
│ → 决定哪些工具可用                            │
├─────────────────────────────────────────────┤
│ 层次 3：工具级权限                             │
│ Read → 自动允许                              │
│ Edit → 看模式                                │
│ Bash → 需确认                                │
│ → 决定工具的默认行为                          │
├─────────────────────────────────────────────┤
│ 层次 4：操作级权限                             │
│ Bash("ls") → 低风险 → 允许                   │
│ Bash("rm -rf") → 高风险 → 必须确认           │
│ → 决定具体操作是否需要确认                    │
├─────────────────────────────────────────────┤
│ 层次 5：路径/命令级权限                         │
│ allowedWritePaths: ["./src/"]               │
│ deniedWritePaths: ["./.env"]                │
│ → 最细粒度的控制                              │
└─────────────────────────────────────────────┘
```

---

## 23.2 钩子系统：28 种事件

钩子让用户在关键节点注入自定义逻辑：

**权限相关**：PreToolUse, PostToolUse, PostToolUseFailure, PermissionRequest, PermissionDenied

**会话生命周期**：Setup, SessionStart, SessionEnd, Stop, StopFailure, SubagentStart, SubagentStop

**数据事件**：UserPromptSubmit, TaskCreated, TaskCompleted, FileChanged, CwdChanged, ConfigChange, InstructionsLoaded, Notification

**压缩**：PreCompact, PostCompact

**其他**：TeammateIdle, Elicitation, ElicitationResult, WorktreeCreate, WorktreeRemove

**四种钩子类型**：
| 类型 | 做什么 |
|------|--------|
| `command` | 执行 Shell 命令 |
| `prompt` | 用 LLM 评估条件 |
| `agent` | 运行验证代理 |
| `http` | POST 到远程服务 |

---

## 23.3 安全检查的不可绕过性

对 `.git/`、`.claude/`、`.vscode/` 和 Shell 配置文件（`.bashrc` 等）的操作，**即使在 `bypassPermissions` 模式下也必须确认**。这是系统的最后一道防线。

函数名 `allowDangerouslySkipPermissions` 中的 "Dangerously" 是故意的命名设计——通过名字提醒开发者这是危险操作。

---

## 23.4 小结

五层权限架构从粗到细提供了完整的安全控制谱。28 种钩子事件让用户可以在任何关键节点注入自定义逻辑。安全检查作为不可绕过的最后防线，保护了系统最敏感的文件。

---

*下一章：[网络层——代理、远程与 Bridge](./ch24-network-topology.md)*
