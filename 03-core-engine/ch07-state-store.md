# 第 7 章：状态管理——谁记住了什么

> 状态管理的艺术在于：让该记住的记住，该忘记的忘记。

---

## 7.1 两套状态系统

Claude Code 有两套独立的状态管理系统，各司其职：

| | **AppState**（React 状态） | **Bootstrap STATE**（全局单例） |
|---|---|---|
| **位置** | `src/state/store.ts` | `src/bootstrap/state.ts` |
| **技术** | 自定义 Store + React | 模块级单例对象 |
| **生命周期** | React 组件树存活期间 | 进程整个生命周期 |
| **用途** | UI 状态、工具、任务、MCP | 会话 ID、成本、遥测、模型 |
| **访问方式** | `useAppState()` 钩子 | 直接函数调用 |

---

## 7.2 自定义 Store：零依赖的 Zustand

Claude Code 没有用 Zustand 或 Redux，而是自己实现了一个极简的 Store：

```typescript
function createStore<T>(initialState: T, onChange?: OnChange<T>): Store<T> {
  let state = initialState
  const listeners = new Set<Listener>()

  return {
    getState: () => state,
    setState: (updater) => {
      const prev = state
      const next = updater(prev)
      if (Object.is(next, prev)) return  // 浅比较，无变化跳过
      state = next
      onChange?.({ newState: next, oldState: prev })
      for (const listener of listeners) listener()
    },
    subscribe: (listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)
    },
  }
}
```

**设计特点**：
- 零依赖（不依赖任何外部库）
- 浅相等性比较优化（`Object.is`）
- React 编译器兼容
- 嵌套 Provider 检测（防止意外嵌套）

---

## 7.3 四个消费钩子

```
useAppState(selector)
├─ 推荐用法
├─ 只在选中的值变化时重新渲染
└─ 例：const model = useAppState(s => s.mainLoopModel)

useSetAppState()
├─ 获取 setState 但不订阅
├─ 组件不会因状态变化重新渲染
└─ 例：const set = useSetAppState(); set(prev => ({...prev, verbose: true}))

useAppStateStore()
├─ 获取原始 store
└─ 用于传递到非 React 代码

useAppStateMaybeOutsideOfProvider()
├─ 在 Provider 外部返回 undefined
└─ 安全降级
```

---

## 7.4 AppState 的结构

AppState 是一个巨大的不可变状态树，主要分区：

```
AppState
├── settings               — 用户和项目配置
├── mainLoopModel          — 当前模型
├── toolPermissionContext   — 权限模式和规则
├── mcp
│   ├── clients            — MCP 服务器连接
│   ├── tools              — MCP 导出的工具
│   └── resources          — MCP 资源
├── plugins
│   ├── enabled/disabled   — 已加载的插件
│   └── errors             — 加载错误
├── tasks                  — 后台任务映射
├── agentNameRegistry      — 代理名称→ID 路由
├── fileHistory            — 文件变更快照
├── todos                  — 每个代理的待办事项
├── notifications          — 通知队列
├── speculation            — 推理状态
└── ...50+ 其他字段
```

---

## 7.5 Bootstrap STATE

全局状态是一个模块级单例，不依赖 React，在进程启动时创建：

```typescript
const STATE = getInitialState()

function getInitialState(): State {
  const resolvedCwd = realpathSync(process.cwd()).normalize('NFC')
  return {
    sessionId: randomUUID(),
    originalCwd: resolvedCwd,
    projectRoot: resolvedCwd,
    cwd: resolvedCwd,
    totalCostUSD: 0,
    modelUsage: {},
    // ...
  }
}
```

**关键字段**：
- 会话标识（sessionId, parentSessionId）
- 成本追踪（totalCostUSD, modelUsage）
- 遥测（OpenTelemetry counters）
- 模型配置（initialMainLoopModel, override）

---

## 7.6 成本追踪

成本追踪跨两套状态系统工作：

```
API 响应返回 usage
      ↓
addToTotalSessionCost(cost, usage, model)
      ├─ 更新 Bootstrap STATE（totalCostUSD）
      ├─ 按模型累积（modelUsage[model]）
      ├─ OpenTelemetry 指标上报
      └─ 递归处理 advisor usage（嵌套 LLM 调用）
      ↓
saveCurrentSessionCosts()  // 持久化到项目配置
      ↓
restoreCostStateForSession()  // 恢复会话时读取
```

---

## 7.7 小结

- **双轨状态**：React AppState（UI 和交互）+ Bootstrap STATE（全局和成本）
- **零依赖 Store**：自定义实现，浅比较优化，React 编译器兼容
- **成本追踪**：按模型细分，会话级持久化，支持恢复

---

*下一章：[工具的设计哲学](../04-tool-system/ch08-tool-anatomy.md)*
