# Claude Code 源码设计指南

> 从一个终端命令行到 AI Agent 运行时 —— 一本写给所有人的 Claude Code 源码深度解读
>
> 基于 Claude Code v2.x TypeScript 源码分析

---

## 这本书是什么

Claude Code 不只是一个"能写代码的聊天助手"。它是一套完整的 **AI Agent 运行时系统**——拥有自己的工具引擎、上下文管理、多代理协作、权限控制和扩展生态。

这本书通过逐模块解析 Claude Code 的 TypeScript 源码，帮助你理解：

- 一个现代 AI Agent 系统从零到一是如何构建的
- 终端 CLI 工具可以做到什么程度的工程设计
- Context Engineering（上下文工程）是怎么回事
- 工具系统、权限模型、插件生态的设计模式

我们不追求覆盖每一行代码，但力求让你建立完整的心智模型。

---

## 目标读者

| 读者类型 | 你能从这本书得到什么 |
|---------|-------------------|
| **完全新手** | 搞懂 Claude Code 到底是什么、为什么它和普通聊天 AI 不同 |
| **有经验的开发者** | 学习 1884 个 TypeScript 源文件背后的工程方法和架构决策 |
| **AI Agent 系统设计者** | 深入理解 Agent Runtime、Tool System、Context Engineering 的工业级实现 |

---

## 目录

### 前言
- [前言：为什么值得读这本书](./foreword.md)

### 第一部分：认识 Claude Code
- [第 1 章：Claude Code 是什么——不只是聊天机器人](./01-getting-started/ch01-what-is-claude-code.md)
- [第 2 章：架构全景——1884 个文件的地图](./01-getting-started/ch02-architecture-map.md)

### 第二部分：启动与生命周期
- [第 3 章：从命令行到交互界面——启动流程全解](./02-boot-sequence/ch03-startup-pipeline.md)
- [第 4 章：入口点的多样性——CLI、SDK、REPL、Server](./02-boot-sequence/ch04-entrypoint-modes.md)

### 第三部分：核心引擎
- [第 5 章：QueryEngine——整个系统的心脏](./03-core-engine/ch05-query-engine.md)
- [第 6 章：消息循环——Agent 如何思考和行动](./03-core-engine/ch06-agent-loop.md)
- [第 7 章：状态管理——谁记住了什么](./03-core-engine/ch07-state-store.md)

### 第四部分：工具系统
- [第 8 章：工具的设计哲学——接口、发现与执行](./04-tool-system/ch08-tool-anatomy.md)
- [第 9 章：内置工具全览——从文件读写到网络搜索](./04-tool-system/ch09-builtin-catalog.md)
- [第 10 章：工具权限——安全与便利的平衡术](./04-tool-system/ch10-permission-gate.md)

### 第五部分：上下文工程
- [第 11 章：Context Engineering 入门——为什么上下文决定一切](./05-context-craft/ch11-context-primer.md)
- [第 12 章：系统提示的构建——给 AI 的操作手册](./05-context-craft/ch12-prompt-assembly.md)
- [第 13 章：Memory 与 CLAUDE.md——持久化的智慧](./05-context-craft/ch13-memory-persistence.md)
- [第 14 章：上下文压缩——在有限窗口里装下无限对话](./05-context-craft/ch14-compaction-strategy.md)

### 第六部分：多代理与任务系统
- [第 15 章：任务系统——把大象装进冰箱](./06-multi-agent/ch15-task-lifecycle.md)
- [第 16 章：多代理架构——一个 Claude 好，多个 Claude 更好](./06-multi-agent/ch16-agent-swarm.md)
- [第 17 章：协调器模式——指挥家和乐队](./06-multi-agent/ch17-coordinator-pattern.md)

### 第七部分：扩展生态
- [第 18 章：MCP 协议——工具的万维网](./07-extension-ecosystem/ch18-mcp-protocol.md)
- [第 19 章：Skills 系统——可组合的能力模块](./07-extension-ecosystem/ch19-skill-modules.md)
- [第 20 章：插件与命令——开放的扩展边界](./07-extension-ecosystem/ch20-plugin-architecture.md)

### 第八部分：终端界面
- [第 21 章：自定义 Ink 框架——为什么要重写终端渲染](./08-terminal-ui/ch21-custom-ink-renderer.md)
- [第 22 章：Vim 模式与键绑定——极客的终端体验](./08-terminal-ui/ch22-vim-and-keybinds.md)

### 第九部分：安全、网络与基础设施
- [第 23 章：权限模型的五层设计](./09-infrastructure/ch23-layered-permissions.md)
- [第 24 章：网络层——代理、远程与 Bridge](./09-infrastructure/ch24-network-topology.md)
- [第 25 章：设计哲学——从源码中提炼的工程原则](./09-infrastructure/ch25-engineering-philosophy.md)

---

## 如何阅读这本书

- **如果你是新手**：从第一部分开始，按顺序读。前两部分不需要编程基础。
- **如果你是开发者**：可以跳到第三部分直接看核心引擎。
- **如果你在设计 Agent 系统**：重点看第三、四、五、六部分，这里有最核心的架构思想。
- **如果你想扩展 Claude Code**：第七部分是你的重点。

---

## 关于源码

本书分析基于 Claude Code v2.x 的 TypeScript 源码（`src/` 目录，共 1884 个文件）。所有代码引用均来自真实源码，不做猜测。当源码结构复杂时，我们用简化的伪代码和流程图来辅助理解。

---

*本书开源，欢迎贡献和勘误。*
