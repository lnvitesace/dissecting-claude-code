# 第 22 章：Vim 模式与键绑定——极客的终端体验

> 好的键绑定系统让高级用户如鱼得水，同时不吓跑新手。

---

## 22.1 Vim 模式的纯函数架构

`src/vim/` 目录实现了完整的 Vim 编辑体验，设计为**纯函数**——不持有状态，不产生副作用，方便测试。

### 四个核心模块

| 文件 | 职责 | 示例 |
|------|------|------|
| `motions.ts` | 光标移动 | `h/l`(左右)、`w/b`(词)、`0/$`(行首尾)、`G`(文件尾) |
| `operators.ts` | 编辑操作 | `d`(删除)、`c`(修改)、`y`(复制) |
| `textObjects.ts` | 文本对象 | `w`(词)、`"`(引号内)、`(`(括号内) |
| `transitions.ts` | 模式切换 | INSERT↔NORMAL、计数前缀、g-前缀 |

### 状态机

```
INSERT 模式（正常输入）
    ↓ Esc
NORMAL 模式
    ├─ 数字 → count 状态（如 3）
    ├─ 操作符 → operator 状态（如 d）
    ├─ 操作符 + 运动 → 执行（如 d3w = 删除3个词）
    ├─ 操作符 + 文本对象 → 执行（如 di" = 删除引号内容）
    └─ i/a/o → 回到 INSERT 模式
```

**持久化状态**：最后一次修改（用于 `.` 重复）、最后一次查找（用于 `;` 和 `,`）、寄存器内容。

---

## 22.2 键绑定系统

`src/keybindings/` 实现了灵活的键绑定解析和匹配：

**17 个激活上下文**：Global、Chat、Confirmation、Autocomplete、Help、Transcript、Settings、Task 等。

**动作标识符**格式：`namespace:action`，如 `app:interrupt`（Ctrl+C）、`chat:submit`（Enter）、`history:search`（Ctrl+R）。

**键和弦**：支持单键（`ctrl+k`）和序列（`ctrl+k ctrl+s`）。

**平台适配**：Windows Terminal 不支持某些 VT 模式时，自动回退到 Meta 键。

---

## 22.3 小结

Vim 模式和键绑定系统通过纯函数设计实现了可测试、可扩展的终端编辑体验，同时保持对新手的友好（默认 INSERT 模式，Vim 需主动启用）。

---

*下一章：[权限模型的五层设计](../09-infrastructure/ch23-layered-permissions.md)*
