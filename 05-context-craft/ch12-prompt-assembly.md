# 第 12 章：系统提示的构建——给 AI 的操作手册

> "系统提示就是你交给新员工的操作手册——它定义了'你是谁'、'你能做什么'、'你该怎么做'。"

---

## 12.1 系统提示是什么

每次 Claude Code 向 API 发送请求时，都会附带一段 **系统提示 (System Prompt)**。它是模型收到的第一段文本，定义了模型的身份、能力、行为规范和注意事项。

你可以把它想象成一份精心编写的岗位说明书。普通用户看到的只是一个聊天界面，但在后台，Claude Code 已经用几千个 token 的系统提示，把模型"调教"成了一个专业的编程助手。

系统提示由 `getSystemPrompt()` 函数构建，位于 `src/constants/prompts.ts`。

---

## 12.2 整体结构：静态 + 动态

系统提示分为两大部分，中间由一个边界标记分隔：

```
+=====================================================+
|                  系统提示完整结构                      |
+=====================================================+
|                                                     |
|  +----- 静态前缀 (可全局缓存) -----+                 |
|  |                                 |                 |
|  |  getSimpleIntroSection()        |  角色介绍        |
|  |  getSimpleSystemSection()       |  系统指令        |
|  |  getSimpleDoingTasksSection()   |  任务指导        |
|  |  getActionsSection()            |  行动指导        |
|  |  getUsingYourToolsSection()     |  工具使用说明    |
|  |  getSimpleToneAndStyleSection() |  语气和风格      |
|  |  getOutputEfficiencySection()   |  输出效率        |
|  |                                 |                 |
|  +---------------------------------+                 |
|                                                     |
|  === SYSTEM_PROMPT_DYNAMIC_BOUNDARY ===              |
|                                                     |
|  +----- 动态内容 (每会话/每轮变化) -----+             |
|  |                                      |             |
|  |  session_guidance    会话指导         |             |
|  |  memory              Memory 系统     |             |
|  |  env_info_simple     环境信息         |             |
|  |  language            语言偏好         |             |
|  |  output_style        输出风格         |             |
|  |  mcp_instructions    MCP 指令         |             |
|  |  scratchpad          草稿本指令       |             |
|  |  frc                 函数结果清理     |             |
|  |  token_budget        Token 预算       |             |
|  |  ...                                 |             |
|  |                                      |             |
|  +--------------------------------------+             |
|                                                     |
+=====================================================+
```

### 为什么要分两部分？

一个字：**缓存**。

Claude 的 API 支持**提示缓存 (Prompt Caching)**——如果多次请求的系统提示前缀相同，API 可以复用之前的计算结果，大幅降低延迟和成本。

静态部分的内容对所有用户、所有会话都一样（角色介绍、工具使用规则等），所以可以用 `scope: 'global'` 做全局缓存。动态部分包含用户特定的信息（环境、语言、MCP 连接等），无法全局缓存。

`SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 就是告诉缓存系统："这条线以上的内容可以全局共享，以下的不行。"

---

## 12.3 静态前缀：每个 section 详解

### getSimpleIntroSection() — 角色介绍

这是系统提示的第一段话，告诉模型"你是谁"：

```
You are an interactive agent that helps users with
software engineering tasks. Use the instructions below
and the tools available to you to assist the user.
```

还包含一条关键的安全指令——不得生成或猜测 URL（防止钓鱼攻击和幻觉）。

### getSimpleSystemSection() — 系统指令

定义模型与系统交互的基本规则：

| 规则 | 目的 |
|------|------|
| 输出即展示 | 所有非工具调用的文本直接展示给用户 |
| 权限模式 | 危险操作需要用户确认 |
| system-reminder 标签 | 系统注入的标签是元信息，不是用户写的 |
| 提示注入防护 | 如果工具结果可能含注入攻击，标记给用户 |
| hooks 处理 | hooks 反馈等同于用户反馈 |
| 自动压缩 | 对话可以无限延续（通过自动摘要） |

### getSimpleDoingTasksSection() — 任务指导

这是最长的一个 section，定义了模型执行编程任务时的行为规范。核心原则：

- **先读后改**：不要对没读过的代码提建议
- **最小改动**：不做额外的"改进"，不加多余的注释
- **不要过度设计**：不为假设的未来需求写代码（YAGNI）
- **安全第一**：注意 XSS、SQL 注入等常见漏洞
- **诚实汇报**：测试失败就说失败，不要粉饰

### getActionsSection() — 行动指导

这段指令定义了模型在执行"有副作用的操作"时的行为准则：

```
核心原则：三思而后行

可逆的本地操作（编辑文件、跑测试）  --> 自由执行
不可逆的/影响他人的操作            --> 先确认再执行

例如：
  - 删除文件/分支          --> 确认
  - force push             --> 确认
  - 发消息/评论 PR/Issues  --> 确认
  - 修改 CI/CD 配置        --> 确认
```

### getUsingYourToolsSection() — 工具使用说明

告诉模型如何正确使用工具：

- 优先用专用工具而不是 Bash（`FileReadTool` 而不是 `cat`）
- 独立的工具调用可以并行
- 有依赖关系的工具调用必须串行

### getSimpleToneAndStyleSection() — 语气和风格

定义了输出的基调：简洁、直接、不啰嗦。不要在每次回复结尾总结"我做了什么"。

---

## 12.4 动态边界标记

```typescript
// src/constants/prompts.ts
export const SYSTEM_PROMPT_DYNAMIC_BOUNDARY =
  '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
```

这个字符串本身不会展示给模型。它是一个内部标记，被 `splitSysPromptPrefix()` 函数（在 `src/utils/api.ts` 中）用来切分系统提示：

```
splitSysPromptPrefix(systemPrompt) 的输出：

全局缓存模式开启时:
  Block 1: Attribution Header     cacheScope = null
  Block 2: 静态前缀               cacheScope = 'global'
  Block 3: 动态内容               cacheScope = null

全局缓存模式关闭时:
  Block 1: Attribution Header     cacheScope = null
  Block 2: 系统提示前缀           cacheScope = 'org'
  Block 3: 剩余内容               cacheScope = 'org'
```

---

## 12.5 动态内容：systemPromptSection 机制

动态部分不是简单的字符串拼接。每个 section 是一个独立的可缓存单元，由 `systemPromptSection()` 或 `DANGEROUS_uncachedSystemPromptSection()` 创建。

### 两种 section 类型

```typescript
// src/constants/systemPromptSections.ts

// 类型 1：缓存型（默认）
// 计算一次，缓存到 /clear 或 /compact 时清除
systemPromptSection('memory', () => loadMemoryPrompt())

// 类型 2：每轮重算型（危险！会破坏提示缓存）
DANGEROUS_uncachedSystemPromptSection(
  'mcp_instructions',
  () => getMcpInstructionsSection(mcpClients),
  'MCP servers connect/disconnect between turns'  // 必须给出理由
)
```

| 属性 | `systemPromptSection` | `DANGEROUS_uncachedSystemPromptSection` |
|------|-----------------------|----------------------------------------|
| 缓存 | 计算一次，缓存复用 | 每轮重新计算 |
| 缓存破坏 | 不会 | 值变化时会破坏提示缓存 |
| 使用场景 | 会话内不变的内容 | 可能随时变化的内容 |
| 注意事项 | 无 | 必须提供 `_reason` 说明为什么需要 |

### 缓存的生命周期

```
会话开始
    |
    v
第一轮请求 ---> 所有 section 的 compute() 被调用
    |             结果存入 cache Map
    v
后续请求 -----> 缓存型 section: 直接读缓存
    |           非缓存型 section: 重新调用 compute()
    v
/compact 或 /clear
    |
    v
clearSystemPromptSections() ---> cache.clear()
    |                            重置 beta header latches
    v
下一轮请求 ---> 所有 section 重新计算
```

### 动态 section 一览

| Section 名称 | 内容 | 缓存策略 |
|-------------|------|----------|
| `session_guidance` | Agent 工具、搜索工具等会话级指导 | 缓存 |
| `memory` | Memory 系统指令和 MEMORY.md 内容 | 缓存 |
| `env_info_simple` | OS、Shell、CWD、Git 状态、日期 | 缓存 |
| `language` | 用户语言偏好（如"用中文回复"） | 缓存 |
| `output_style` | 输出风格配置 | 缓存 |
| `mcp_instructions` | MCP 服务器指令 | **不缓存**（连接动态变化） |
| `scratchpad` | 草稿本目录指令 | 缓存 |
| `frc` | 函数结果清理策略 | 缓存 |
| `summarize_tool_results` | 工具结果摘要指令 | 缓存 |
| `token_budget` | Token 预算指令 | 缓存 |

---

## 12.6 缓存策略详解

Claude Code 的提示缓存设计分为三个层级：

```
+----------------------------------------------------------+
|                    缓存层级                                |
+----------------------------------------------------------+
|                                                          |
|  Level 1: 全局缓存 (cacheScope: 'global')                 |
|  +-----------------------------------------------------+ |
|  | 静态前缀部分                                         | |
|  | - 角色介绍、系统指令、任务指导...                      | |
|  | - 所有用户、所有组织共享                               | |
|  | - 1 小时 TTL                                         | |
|  +-----------------------------------------------------+ |
|                                                          |
|  Level 2: 组织级缓存 (cacheScope: 'org')                  |
|  +-----------------------------------------------------+ |
|  | 当全局缓存不可用时的降级方案                           | |
|  | - 同一组织内共享                                      | |
|  | - 1 小时 TTL                                         | |
|  +-----------------------------------------------------+ |
|                                                          |
|  Level 3: section 级缓存 (内存 Map)                       |
|  +-----------------------------------------------------+ |
|  | systemPromptSection 机制                              | |
|  | - 同一会话内共享                                      | |
|  | - /compact 或 /clear 时清除                           | |
|  +-----------------------------------------------------+ |
|                                                          |
+----------------------------------------------------------+
```

### 全局缓存的关键约束

全局缓存要求静态前缀在所有用户间完全一致。这意味着：

1. **不能包含用户特定信息**：用户名、项目路径、环境变量等不能出现在边界之前
2. **不能包含运行时条件**：任何 `if/else` 分支都会产生不同的缓存键，导致缓存命中率下降
3. **变体要最小化**：源码注释中提到"2^N 变体"问题——如果有 N 个布尔条件在静态前缀中，就会产生 2^N 种缓存键

这就是为什么很多会话相关的指令被移到了边界之后的 `getSessionSpecificGuidanceSection()` 中。

---

## 12.7 系统提示的优先级

除了默认系统提示，Claude Code 还支持多种覆盖方式。`buildEffectiveSystemPrompt()` 函数按以下优先级决定最终使用哪个提示：

```
优先级从高到低：

  0. overrideSystemPrompt   (loop 模式设置，完全替换)
        |
        v  未设置则
  1. Coordinator Prompt     (协调器模式，替换默认提示)
        |
        v  未激活则
  2. Agent Prompt           (自定义 Agent，替换默认提示)
        |
        v  未设置则
  3. Custom System Prompt   (--system-prompt 参数)
        |
        v  未设置则
  4. Default System Prompt  (标准 Claude Code 提示)

  + appendSystemPrompt      (始终追加在末尾)
```

---

## 12.8 一个完整请求中的系统提示

把所有内容拼起来，一次 API 请求中的系统提示大致如下：

```
[Attribution Header]

You are an interactive agent that helps users with software
engineering tasks...                                        <- 角色介绍

# System
 - All text you output is displayed to the user...         <- 系统指令
 - Tools are executed in a user-selected permission mode...
 - ...

# Doing tasks
 - The user will primarily request you to perform           <- 任务指导
   software engineering tasks...
 - Don't add features beyond what was asked...
 - ...

# Executing actions with care                              <- 行动指导
Carefully consider the reversibility and blast radius...

# Using your tools                                         <- 工具使用
 - Do NOT use Bash to run commands when a relevant
   dedicated tool is provided...
 - ...

# Tone and style                                           <- 语气风格
 - Be direct and technical. Your audience is a
   software engineer...
 - ...

__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__                         <- 缓存边界

# Session-specific guidance                                <- 会话指导
 - Use the Agent tool with specialized agents when...
 - ...

# auto memory                                             <- Memory 系统
You have a persistent, file-based memory system at
~/.claude/projects/<slug>/memory/...

# Environment
Platform: darwin (24.5.0)                                  <- 环境信息
Shell: /opt/homebrew/bin/fish
CWD: /Users/...
Is directory a git repo: Yes
...

# Language                                                 <- 语言偏好
Always respond in Chinese...

# MCP Server Instructions                                 <- MCP 指令
## my-mcp-server
Use these tools for...
```

---

## 小结

- 系统提示由 `getSystemPrompt()` 构建，分为**静态前缀**和**动态内容**两大部分
- 静态前缀对所有用户一致，可以做**全局缓存**（scope: global），大幅降低 API 成本
- `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 是缓存边界的标记
- 动态内容通过 `systemPromptSection` 机制管理，每个 section 可独立缓存
- 只有 `DANGEROUS_uncachedSystemPromptSection` 会破坏提示缓存，必须给出理由
- 系统提示支持多级覆盖：override > coordinator > agent > custom > default

---

*下一章：[Memory 与 CLAUDE.md——持久化的智慧](./ch13-memory-persistence.md)*
