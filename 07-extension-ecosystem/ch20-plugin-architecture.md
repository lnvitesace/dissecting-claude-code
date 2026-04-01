# 第 20 章：插件与命令——开放的扩展边界

> 插件是技能的超集——它不只带来能力，还带来完整的生态。

---

## 20.1 三类插件

| 类型 | 标识格式 | 来源 | 特点 |
|------|---------|------|------|
| **Marketplace** | `name@marketplace` | 插件市场 | 自动版本管理和更新 |
| **Built-in** | `name@builtin` | 编译进二进制 | 可在 `/plugin` UI 中启用/禁用 |
| **Session** | — | `--plugin-dir` 或 SDK | 仅当前会话有效 |

---

## 20.2 插件清单（plugin.json）

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "...",
  "commands": "./commands",
  "skills": "./skills",
  "agents": "./agents",
  "hooks": "./hooks/hooks.json",
  "mcpServers": {
    "server-name": {
      "type": "stdio",
      "command": "node",
      "args": ["server.js"]
    }
  },
  "userConfig": {
    "apiKey": { "type": "password", "secret": true }
  }
}
```

一个插件可以同时提供：命令、技能、代理定义、钩子、MCP 服务器、LSP 服务器、输出样式。

---

## 20.3 命令系统的四种类型

| 类型 | 描述 | 示例 |
|------|------|------|
| `prompt` | 模型可调用的提示命令 | 技能、MCP prompts |
| `local` | 本地执行，输出文本 | `/clear`、`/cost` |
| `local-jsx` | 渲染 React UI | `/plugin`、`/help` |
| MCP | 来自 MCP 服务器的工具 | 动态生成 |

---

## 20.4 命令的发现顺序

```
1. Bundled Skills（编译内置）
2. Built-in Plugin Skills
3. Directory Skills（~/.claude/skills/）
4. Workflow Commands
5. Plugin Commands 和 Skills
6. 硬编码内置命令（/clear, /help 等）
```

所有命令按工作目录 memoize 缓存。

---

## 20.5 小结

插件系统是 Claude Code 扩展能力的最完整形态，一个插件可以同时注入工具、技能、钩子和 MCP 服务器。命令系统将所有扩展统一抽象为 Command 对象。

---

*下一章：[自定义 Ink 框架](../08-terminal-ui/ch21-custom-ink-renderer.md)*
