# 第 21 章：自定义 Ink 框架——为什么要重写终端渲染

> 当标准库的性能无法满足需求时，重写就不再是过度工程。

---

## 21.1 为什么要重写 Ink

Ink 是一个优秀的终端 React 渲染框架，但 Claude Code 需要的远超它的能力：

| 需求 | 标准 Ink | Claude Code 自定义 Ink |
|------|---------|----------------------|
| 滚动性能 | 逐行重绘 | 硬件加速滚动（DECSTBM） |
| 屏幕更新 | 完整重绘 | 增量差分（双缓冲） |
| 文本选择 | 不支持 | 完整的鼠标选择 |
| 键盘协议 | 基础 | Kitty 协议 + 修饰键 |
| 布局引擎 | 官方 Yoga | 纯 TS 重实现的 Yoga |
| 双向文本 | 不支持 | RTL/Bidi 支持 |

---

## 21.2 核心四文件

### dom.ts — DOM 节点管理

定义 `DOMElement`（容器）和 `TextNode`（文本叶节点），管理节点生命周期、样式、Yoga 布局绑定和脏标记传播。

### output.ts — 渲染命令收集

累积渲染操作（Write/Clip/Blit/Shift/Clear），管理屏幕缓冲区。关键优化：
- **ClusteredChar**：字素簇 + 宽度 + styleId，预计算一次
- **StylePool**：ANSI 样式驻留，整数 ID 替代字符串比较

### render-node-to-output.ts — DOM 到屏幕

递归遍历 DOM 树，读取 Yoga 计算的维度，应用文本换行、裁剪和滚动窗口。生成硬件滚动提示用于 DECSTBM 加速。

### root.ts — 实例工厂

创建 Ink 根实例，提供 `render()` / `unmount()` / `waitUntilExit()` API。分离创建和渲染（类似 React 18 的 `createRoot`）。

---

## 21.3 性能优化策略

| 优化 | 机制 | 收益 |
|------|------|------|
| 双缓冲 | frontFrame/backFrame 原子交换 | 无闪烁 |
| 增量差分 | 只更新变化的单元格 | 减少 IO |
| 硬件滚动 | DECSTBM 滚动提示 | 全屏滚动快 50 倍 |
| 样式池 | 整数 ID 替代字符串 | O(1) 比较 |
| 字符池 | ASCII 快速路径 + Map 驻留 | 内存减少 30% |
| 虚拟滚动 | 只渲染可见行 | 数千行无卡顿 |
| Yoga 缓存 | 脏标志 + 单槽缓存 | 减少 75% 布局时间 |

---

## 21.4 核心组件

**布局**：`<Box>`（Flex 容器）、`<Text>`（文本）、`<ScrollBox>`（滚动容器）、`<Spacer>`

**交互**：`<Button>`、`<Link>`（OSC 8 超链接）、`<AlternateScreen>`（全屏模式）

**上下文**：`<TerminalFocusContext>`、`<TerminalSizeContext>`、`<ClockContext>`（spinner 驱动）

---

## 21.5 小结

自定义 Ink 是 Claude Code 中工程量最大的子系统之一。它的存在证明了一个道理：当你需要在终端中实现接近原生应用的体验时，通用框架是不够的。

---

*下一章：[Vim 模式与键绑定](./ch22-vim-and-keybinds.md)*
