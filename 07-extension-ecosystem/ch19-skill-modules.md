# 第 19 章：Skills 系统——可组合的能力模块

> 技能是给 AI 的"菜谱"——告诉它在特定场景下如何行动。

---

## 19.1 三种技能来源

| 来源 | 位置 | 特点 |
|------|------|------|
| **Bundled Skills** | 编译进二进制 | 最高优先级，代码定义 |
| **Directory Skills** | `~/.claude/skills/` 或 `.claude/skills/` | 用户自定义，Markdown 文件 |
| **Plugin Skills** | 插件的 `skills/` 目录 | 随插件安装 |

---

## 19.2 技能文件格式

每个技能是一个 Markdown 文件，可选的 YAML frontmatter 头部：

```markdown
---
description: 提交代码变更
when_to_use: 当用户想要创建 git commit 时
allowed_tools:
  - Bash(git *)
  - Read
argument_hint: "[commit message]"
model: haiku
user_invocable: true
---

# Commit 技能

按以下步骤执行 git commit：
1. 运行 git status 查看变更
2. 运行 git diff 查看详情
3. 生成 commit message
4. 执行 git commit
```

**关键字段**：
- `description`：Claude 用来决定何时使用
- `when_to_use`：更详细的使用场景说明
- `allowed_tools`：限制此技能可以使用的工具
- `model`：可以覆盖使用的模型（如用更便宜的 Haiku）
- `context`：`inline`（在当前对话中执行）或 `fork`（启动子代理）

---

## 19.3 Bundled Skills 注册

内置技能通过 `registerBundledSkill()` 注册：

```typescript
registerBundledSkill({
  name: 'commit',
  description: '提交代码变更',
  whenToUse: '当用户想要创建 git commit 时',
  userInvocable: true,
  isEnabled: () => true,
  async getPromptForCommand(args, context) {
    return [{ type: 'text', text: '...' }]
  }
})
```

---

## 19.4 技能的发现和调用

- **用户调用**：在终端输入 `/commit`
- **模型调用**：Claude 通过 `SkillTool` 自动选择合适的技能
- **发现条件**：技能必须有 `description` 或 `whenToUse` 才能被模型发现

技能发现结果被 memoize 缓存（按工作目录），`clearCommandsCache()` 清除。

---

## 19.5 小结

Skills 是 Claude Code 最易于用户扩展的机制——写一个 Markdown 文件，放到 `.claude/skills/` 目录，就能给 Claude 增加新能力。

---

*下一章：[插件与命令](./ch20-plugin-architecture.md)*
