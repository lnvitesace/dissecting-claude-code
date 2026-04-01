# 第 10 章：工具权限——安全与便利的平衡术

> 好的权限系统让安全成为默认，让便利成为可选。

---

## 10.1 权限行为三元组

每次工具调用的权限决策只有三种结果：

| 行为 | 含义 | 用户体验 |
|------|------|---------|
| **allow** | 自动批准 | 用户无感知，工具直接执行 |
| **deny** | 自动拒绝 | 工具被阻止，Claude 收到拒绝消息 |
| **ask** | 需要确认 | 弹出对话框，用户选择允许或拒绝 |

---

## 10.2 六种权限模式

| 模式 | 描述 | 适用场景 |
|------|------|---------|
| `default` | 标准模式，危险操作需确认 | 日常交互使用 |
| `acceptEdits` | 自动允许安全的文件编辑 | 信任 Claude 的编辑能力 |
| `bypassPermissions` | 跳过所有权限检查 | 完全自动化（CI/CD） |
| `dontAsk` | 将 `ask` 转为 `deny` | 不想被打断 |
| `plan` | 只允许只读操作 | 规划阶段，不执行修改 |
| `auto` | AI 分类器自动决策 | 智能自动化 |

---

## 10.3 权限检查的十步流程

```
工具调用请求
    ↓
步骤 1a: 工具在完整拒绝列表中？ → deny
步骤 1b: 工具在 always-ask 列表中？ → ask
步骤 1c: 调用工具的 checkPermissions() → 工具特定逻辑
步骤 1d: 工具自行拒绝了？ → deny
步骤 1e: 工具需要用户交互？ → ask
步骤 1f: 内容匹配 ask 规则？（如 Bash(npm publish:*)）→ ask
步骤 1g: 安全检查（.git/、.claude/ 目录）→ ask（即使 bypass 也不跳过）
    ↓
步骤 2a: bypassPermissions 模式？ → allow（安全检查除外）
步骤 2b: 工具在完整允许列表中？ → allow
    ↓
步骤 3: passthrough → ask
```

**关键设计**：安全检查（步骤 1g）对 `bypassPermissions` 模式免疫，这是最后一道防线。

---

## 10.4 权限规则的八种来源

```
优先级从高到低：
1. policySettings    — 企业管理策略（只读）
2. flagSettings      — CLI 标志（--allow-*）
3. cliArg            — 直接参数
4. projectSettings   — .claude/settings.json
5. localSettings     — .claude/local-settings.json
6. userSettings      — ~/.claude/settings.json
7. command           — 命令会话特定
8. session           — 运行时动态添加
```

规则格式支持精确匹配和模式匹配：
- `"Read"` — 允许整个 Read 工具
- `"Bash(git *)"` — 仅允许 git 开头的 Bash 命令
- `"mcp__github__*"` — 允许 GitHub MCP 的所有工具

---

## 10.5 小结

权限系统通过三元组（allow/deny/ask）、六种模式、十步检查和八种来源，实现了从"完全手动确认"到"完全自动化"的连续谱。安全检查始终作为最后防线，不可绕过。

---

*下一章：[Context Engineering 入门](../05-context-craft/ch11-context-primer.md)*
