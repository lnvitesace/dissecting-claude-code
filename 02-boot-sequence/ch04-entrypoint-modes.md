# 第 4 章：入口点的多样性——CLI、SDK、REPL、Server

> 同一个引擎，多种驾驶方式。

---

## 4.1 为什么需要多个入口点

Claude Code 不只是一个终端聊天工具。它需要在多种场景下运行：

- 开发者在终端交互使用
- 在 CI/CD 管道中自动化运行
- 被其他程序通过 SDK 调用
- 作为 MCP 服务器被其他 AI 工具连接
- 在远程服务器上通过 Bridge 运行

每种场景对初始化、UI、输入输出有不同要求。Claude Code 通过 `src/entrypoints/` 目录下的多个入口点来满足这些需求。

---

## 4.2 六种运行模式

```
┌─────────────────────────────────────────────────────┐
│                   六种运行模式                       │
├─────────────┬───────────┬──────────┬────────────────┤
│ CLI 交互    │ CLI 非交互 │ SDK      │ MCP Server    │
│ (默认)      │ (--print)  │ (库调用)  │ (服务提供)    │
├─────────────┼───────────┼──────────┼────────────────┤
│ Bridge      │ Daemon     │          │                │
│ (远程桥接)   │ (后台守护) │          │                │
└─────────────┴───────────┴──────────┴────────────────┘
```

### CLI 交互模式（默认）

最常见的用法。启动完整的 Ink TUI（终端用户界面），用户通过键盘交互。

```bash
claude                    # 进入交互模式
claude --model opus       # 指定模型
claude --worktree         # 在 Git worktree 中工作
```

**特点**：
- 完整的终端 UI（Ink 渲染框架）
- 权限对话框（交互式确认）
- 上下键历史、Vim 模式、自动补全
- 信任对话和入门向导

### CLI 非交互模式（--print）

用于脚本和管道。不启动 UI，纯 API 驱动。

```bash
claude -p "分析这个错误日志"           # 单次执行
cat error.log | claude -p "分析这个"    # 管道输入
claude -p "生成报告" --output-format json  # JSON 输出
```

**特点**：
- 无 Ink TUI
- 无信任对话（假定信任）
- 支持 JSON/流式输出
- 适合 CI/CD 集成

### SDK 模式

通过 `@anthropic-ai/claude-code` npm 包嵌入其他程序。

```typescript
import { query } from '@anthropic-ai/claude-code'

const result = await query({
  prompt: '帮我修复这个 bug',
  options: { model: 'claude-sonnet-4-6' }
})
```

**特点**：
- 程序化控制
- 自定义权限处理
- 结构化输出（JSON Schema）
- 可设置 token 预算和成本限制

### MCP 服务器模式

Claude Code 自己也可以作为 MCP 服务器，被其他 AI 工具调用。

**特点**：
- 通过 stdio/HTTP 提供工具
- 暴露文件操作、代码搜索等能力
- 支持多个客户端同时连接

### Bridge 模式

连接本地 CLI 和远程服务器（如 claude.ai）。

```bash
claude bridge --dir /path/to/project
```

**特点**：
- 环境注册和会话管理
- WebSocket 实时通信
- 远程权限处理
- 自动重连和 JWT 刷新

### Daemon 模式

长运行的后台监督进程。

```bash
claude daemon start
```

**特点**：
- 监督子进程
- 高性能路径（最小化启动时间）

---

## 4.3 入口点的共享与差异

| 特性 | CLI 交互 | CLI --print | SDK | Bridge |
|------|---------|-------------|-----|--------|
| **Ink TUI** | 有 | 无 | 无 | 无 |
| **权限对话** | 交互式 | 自动 | 程序化 | 远程 |
| **信任对话** | 有 | 无 | 无 | 有 |
| **MCP 加载** | 有 | 有 | 可选 | 有 |
| **历史记录** | 有 | 有 | 可选 | 有 |
| **成本追踪** | 有 | 有 | 有 | 有 |
| **QueryEngine** | 有 | 有 | 有 | 有 |

注意最后一行：**所有模式都使用同一个 QueryEngine**。入口点的差异只在于初始化和 I/O 层面，核心的 Agent 循环是完全共享的。

---

## 4.4 小结

Claude Code 的多入口点设计体现了一个重要原则：**核心引擎与交互层分离**。无论你是在终端交互、通过 SDK 调用、还是通过 Bridge 远程操作，底层的 QueryEngine 和工具系统都是同一套代码。

---

*下一章：[QueryEngine——整个系统的心脏](../03-core-engine/ch05-query-engine.md)*
