# 第 3 章：从命令行到交互界面——启动流程全解

> 一个好的启动流程，就像一个经验丰富的管家——在你走进门之前，一切已经准备就绪。

---

## 3.1 启动的总体流程

当你在终端输入 `claude` 并按下回车，发生了一系列精心编排的初始化步骤。整个过程可以用一句话概括：**先走快路径，再做完整初始化，最后启动交互界面**。

```
命令行输入 "claude"
        ↓
┌─ cli.tsx ─────────────────────────┐
│  快路径检查                        │
│  --version? → 零导入，直接输出     │
│  daemon/bridge? → 动态导入特化模块  │
│  无特殊标志? → 加载 main.tsx       │
└───────────────────────────────────┘
        ↓
┌─ main.tsx ────────────────────────┐
│  阶段1: 快速验证（Options, 迁移）  │
│  阶段2: 关键初始化（配置, API预连接）│
│  阶段3: CLI参数验证              │
│  阶段4: MCP/插件初始化            │
│  阶段5: 信任和权限对话            │
│  阶段6: 后台预取                  │
└───────────────────────────────────┘
        ↓
┌─ replLauncher.tsx ────────────────┐
│  <App>                            │
│    <REPL />                       │
│  </App>                           │
│  → 终端交互循环                    │
└───────────────────────────────────┘
```

---

## 3.2 快路径：cli.tsx

`src/entrypoints/cli.tsx` 是整个程序的第一个入口。它的核心设计思想是：**尽可能少加载模块，尽可能快返回**。

### 零导入的版本检查

```typescript
// 最快的路径：--version / -v / -V
// 不导入任何模块，直接输出版本号并退出
if (args.includes('--version') || args.includes('-v')) {
  console.log(VERSION)
  process.exit(0)
}
```

这是整个 Claude Code 中最快的代码路径——不加载任何额外模块，不做任何初始化。

### 特殊命令的动态导入

对于 `daemon`、`bridge`、`remote-control` 等特殊命令，cli.tsx 使用**动态导入**（`await import()`）来加载对应的处理模块，避免为不需要的功能付出加载成本。

### 标志规范化

一些标志会被重写为标准命令：
- `--update` / `--upgrade` → 重定向到 `update` 子命令
- `--bare` → 设置 `CLAUDE_CODE_SIMPLE` 环境变量

---

## 3.3 完整初始化：main.tsx 的六个阶段

当没有匹配到快路径时，cli.tsx 动态导入 `main.tsx` 并调用其 `main()` 函数。这是一个精心编排的六阶段初始化流程。

### 启动前的小把戏

在 main.tsx 的**最开头**（模块级别的副作用），有两个精妙的并行预读：

```typescript
profileCheckpoint('main_tsx_entry')
startMdmRawRead()       // 并行启动 MDM 子进程 (~135ms)
startKeychainPrefetch()  // 并行读取 macOS 钥匙串 (~65ms)
```

**策略**：利用 JavaScript 模块加载的时间窗口，启动需要长时间 I/O 的操作。等模块加载完成时，这些操作可能已经完成了。

### 阶段 1：快速验证

```
├─ Options 解析（Commander.js）
├─ 运行配置迁移（runMigrations）
├─ Bare 模式检测
├─ Worktree/Tmux 选项验证
└─ 权限模式解析
```

### 阶段 2：关键初始化（init()）

这是最重要的初始化阶段：

```
├─ enableConfigs() — 加载多层级 settings.json
├─ setupGracefulShutdown() — 信号处理
├─ populateOAuthAccountInfoIfNeeded() — OAuth 账户
├─ configureGlobalAgents() — mTLS 和代理
├─ preconnectAnthropicApi() — TCP+TLS 预握手 (~100-200ms)
├─ initUpstreamProxy() — 上游代理（CCR 环境）
└─ ensureScratchpadDir() — 暂存板目录
```

**API 预连接**是一个重要的优化：在用户还没输入任何内容之前，就已经建立好了到 Anthropic 服务器的 TCP+TLS 连接，节省了 100-200ms 的延迟。

### 阶段 3-4：CLI 参数和插件

```
阶段3:
├─ Node.js >= 18 版本检查
├─ UDS 消息服务启动
├─ Worktree 处理
├─ 文件变更监听器
└─ 命令和代理加载（并行化）

阶段4:
├─ MCP 服务器配置加载和连接
├─ 插件版本管理初始化
└─ 孤立插件清理（后台）
```

### 阶段 5：信任和权限对话（仅交互模式）

```
showSetupScreens()
├─ 信任对话（首次运行时）
├─ OAuth 登录（如需要）
├─ 入门向导（新用户）
└─ 设备恢复
```

### 阶段 6：后台预取

```
startDeferredPrefetches()
├─ 用户上下文（git status 等）
├─ 相关提示
├─ AWS/GCP 凭据
├─ 模型能力刷新
└─ 设置/技能变化检测器
```

这些预取操作在**后台异步运行**，不阻塞用户交互。

---

## 3.4 REPL 启动

当所有初始化完成后，`replLauncher.tsx` 将 React 组件树渲染到终端：

```typescript
const element = (
  <App {...appProps}>
    <REPL {...replProps} />
  </App>
)
await renderAndRun(root, element)
```

`<App>` 是全局事件总线（键盘、鼠标、焦点）。`<REPL>` 是主交互循环，包含提示输入、消息显示、工具执行等。

---

## 3.5 性能优化的四大策略

Claude Code 的启动流程体现了四种性能优化思路：

| 策略 | 做法 | 收益 |
|------|------|------|
| **并行化** | MDM/Keychain 预读与模块加载并行；API 预连接与 init() 并行 | 隐藏 200ms+ I/O 延迟 |
| **延迟加载** | 遥测、LSP、插件清理都在后台 fire-and-forget | 不阻塞首次渲染 |
| **缓存** | 特性标志、模型元数据、Git 状态都缓存 | 避免重复计算 |
| **快路径** | --version 零导入；--bare 跳过大量初始化 | 最快路径 <10ms |

---

## 3.6 小结

Claude Code 的启动流程是一个典型的**渐进式初始化**架构：先做最少的事（快路径），再做必须的事（关键初始化），最后做锦上添花的事（后台预取）。每一步都经过精心的性能优化，让用户尽快看到可交互的界面。

---

*下一章：[入口点的多样性](./ch04-entrypoint-modes.md)*
