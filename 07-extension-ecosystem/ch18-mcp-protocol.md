# 第 18 章：MCP 协议——工具的万维网

> MCP 之于 AI 工具，就像 HTTP 之于网页——一个开放协议，让工具可以互联互通。

---

## 18.1 MCP 是什么

MCP（Model Context Protocol）是 Anthropic 提出的开放协议，定义了 AI 模型与外部工具/资源之间的标准通信方式。Claude Code 既是 MCP **客户端**（调用外部工具），也可以作为 MCP **服务器**（被其他 AI 调用）。

---

## 18.2 六种传输方式

| 传输 | 方式 | 适用场景 |
|------|------|---------|
| `stdio` | 标准输入输出 | 本地命令行工具 |
| `sse` | 服务器发送事件 | Web 服务 |
| `http` | HTTP 请求 | REST API |
| `ws` | WebSocket | 实时双向通信 |
| `sdk` | SDK 直连 | 进程内通信 |
| `claudeai-proxy` | Claude.ai 代理 | 通过 Claude.ai 中转 |

---

## 18.3 MCP 工具的注入流程

```
启动时：
  getAllMcpConfigs() → 从 4 种设置源加载配置
        ↓
  为每个服务器创建连接（异步，不阻塞）
        ↓
  连接成功后：listTools() → 获取工具列表
        ↓
  每个 MCP 工具通过 MCPTool 包装器暴露给模型
        ↓
  工具名格式：mcp__{serverName}__{toolName}
```

MCP 工具的特殊性：
- **开放世界**（`isOpenWorld() = true`）：可接受任意 JSON 输入
- 结果最多 100,000 字符，超大结果持久化到磁盘
- 支持二进制内容

---

## 18.4 MCP 技能发现

MCP 服务器还可以暴露 "prompts"（等同于技能），通过 `fetchMcpSkillsForClient()` 动态发现并转换为 Command 对象，用户可以通过 `/skillname` 调用。

---

## 18.5 小结

MCP 让 Claude Code 的能力从 43 个内置工具扩展到**无限**。任何实现了 MCP 协议的服务——数据库、GitHub、Slack、自定义内部工具——都可以被 Claude Code 调用。

---

*下一章：[Skills 系统——可组合的能力模块](./ch19-skill-modules.md)*
