# 第 13 章：Memory 与 CLAUDE.md——持久化的智慧

> "对话结束后，什么也不留下——除非你有一套持久化系统。"

---

## 13.1 问题：会话间的失忆

AI 模型有一个根本性限制：**每次对话都从零开始**。

你昨天告诉它"我们项目用 vitest 不用 jest"，今天它又用 jest 写测试。你上周纠正它"不要在 PR 描述里写 emoji"，这周它又加上了。

这不是模型"不听话"，而是它真的不记得。

Claude Code 用两套互补的机制解决这个问题：

| 机制 | 类比 | 特点 |
|------|------|------|
| **CLAUDE.md** | 公司规章制度 | 手动编写、版本控制、分层加载 |
| **Memory 系统** | 个人笔记本 | 自动/半自动记录、按相关性检索 |

---

## 13.2 CLAUDE.md 的分层加载

CLAUDE.md 文件是 Claude Code 最基础的"记忆"方式。它是普通的 Markdown 文件，但通过分层加载机制，实现了从全局策略到项目细节的完整覆盖。

### 加载顺序

文件按以下顺序加载，**后加载的优先级更高**（模型更关注后面的内容）：

```
  加载顺序（从低到高优先级）
  =====================================

  1. Managed CLAUDE.md
     /etc/claude-code/CLAUDE.md
     企业管理员设置的全局策略

  2. User CLAUDE.md
     ~/.claude/CLAUDE.md
     用户的个人全局指令

  3. Project CLAUDE.md + Local
     从 CWD 向上遍历到根目录，每个目录检查：
     - CLAUDE.md
     - .claude/CLAUDE.md
     - .claude/rules/*.md
     - CLAUDE.local.md (不进版本控制)

  4. 额外目录 (--add-dir)
     通过命令行参数指定的额外目录

  5. Auto Memory (MEMORY.md 入口)
     ~/.claude/projects/<slug>/memory/MEMORY.md
     自动记忆系统的索引文件

  6. Team Memory
     ~/.claude/projects/<slug>/memory/team/
     团队共享记忆（需要同步机制）
```

### 文件发现过程

以当前工作目录 `/home/user/projects/myapp/src` 为例：

```
检查的路径（从远到近）：

/
  CLAUDE.md               \
  .claude/CLAUDE.md        |  距离远，优先级低
  .claude/rules/*.md      /

/home/
  CLAUDE.md
  .claude/CLAUDE.md
  .claude/rules/*.md

/home/user/
  CLAUDE.md
  .claude/CLAUDE.md
  .claude/rules/*.md

/home/user/projects/
  CLAUDE.md
  .claude/CLAUDE.md
  .claude/rules/*.md

/home/user/projects/myapp/      <-- 假设这里是 Git root
  CLAUDE.md                 \
  .claude/CLAUDE.md          |  距离近，优先级高
  .claude/rules/*.md         |
  CLAUDE.local.md           /

/home/user/projects/myapp/src/  <-- CWD
  CLAUDE.md
  .claude/CLAUDE.md
  .claude/rules/*.md
  CLAUDE.local.md
```

### 不同层次的用途

| 层次 | 文件 | 版本控制 | 典型内容 |
|------|------|----------|---------|
| Managed | `/etc/claude-code/CLAUDE.md` | 系统管理 | 企业安全策略 |
| User | `~/.claude/CLAUDE.md` | 不入版本控制 | 个人偏好（语言、风格） |
| Project | `CLAUDE.md`, `.claude/rules/*.md` | 入版本控制 | 项目规范、架构约定 |
| Local | `CLAUDE.local.md` | `.gitignore` | 本地开发环境特殊配置 |
| Auto Memory | `MEMORY.md` | 不入版本控制 | 自动记忆的索引 |

### @include 指令

CLAUDE.md 文件支持 `@` 指令引用其他文件：

```markdown
# 项目规范

@./docs/coding-standards.md
@./docs/api-conventions.md
@~/shared-rules/typescript.md
```

被引用的文件内容会被展开并插入到引用位置之前。支持相对路径、home 路径和绝对路径，自动防止循环引用。

---

## 13.3 Memory 系统：四种记忆类型

Memory 系统是 Claude Code 的自动化记忆能力。它基于文件系统，存储在 `~/.claude/projects/<slug>/memory/` 目录下。

### 四种类型

Memory 被约束为四种类型，形成一个封闭的分类体系：

```
+==========================================+
|          Memory 类型分类                   |
+==========================================+
|                                          |
|  user (用户)                              |
|  +---------+                             |
|  | 用户角色、偏好、技能水平                |
|  | 例：用户是数据科学家，Go 经验丰富       |
|  |     但刚接触 React                      |
|  +---------+                             |
|                                          |
|  feedback (反馈)                          |
|  +---------+                             |
|  | 用户对工作方式的指导                    |
|  | 例：不要在测试中 mock 数据库            |
|  |     PR 描述不要太啰嗦                   |
|  +---------+                             |
|                                          |
|  project (项目)                           |
|  +---------+                             |
|  | 项目的背景和上下文                      |
|  | 例：3月5日后代码冻结                    |
|  |     auth 重写是因为合规要求              |
|  +---------+                             |
|                                          |
|  reference (引用)                         |
|  +---------+                             |
|  | 外部系统的指针                          |
|  | 例：Bug 跟踪在 Linear "INGEST" 项目    |
|  |     Grafana 监控面板地址                |
|  +---------+                             |
|                                          |
+==========================================+

  注意：以下内容不应存储为 Memory：
  - 代码模式/架构（可从代码本身推导）
  - Git 历史（可用 git log 查看）
  - 调试方案（修复已在代码中）
  - CLAUDE.md 中已有的内容
  - 临时任务状态
```

### 每种类型的设计意图

这个分类不是随意的。它基于一个核心原则：**只记住无法从当前项目状态推导出的信息**。

| 类型 | 为什么需要记 | 为什么不能从代码推导 |
|------|-------------|-------------------|
| user | 模型需要知道和谁协作 | 代码里没有用户信息 |
| feedback | 避免重复犯错/忘记好做法 | 偏好不在代码里 |
| project | 理解工作的上下文和动机 | 决策原因不在代码里 |
| reference | 知道去哪里找外部信息 | 外部系统地址不在代码里 |

---

## 13.4 Memory 的文件格式

每条记忆存储为一个独立的 Markdown 文件，带有 frontmatter 元数据：

```markdown
---
name: database-testing-policy
description: Integration tests must use real database, not mocks
type: feedback
---

Integration tests must hit a real database, not mocks.

**Why:** Prior incident where mock/prod divergence masked a broken
migration. Mocked tests passed but production migration failed.

**How to apply:** When writing or reviewing tests that touch
database operations, always use the test database connection
rather than mock objects.
```

### 目录结构

```
~/.claude/projects/<project-slug>/memory/
  MEMORY.md                    <-- 索引文件（必须）
  user_role.md                 <-- 用户类型记忆
  feedback_testing.md          <-- 反馈类型记忆
  feedback_pr_style.md
  project_auth_rewrite.md
  reference_linear.md
  team/                        <-- 团队共享记忆（可选）
    feedback_build_policy.md
    project_release_freeze.md
```

### MEMORY.md 索引文件

`MEMORY.md` 是记忆系统的入口——一个简洁的索引，每条记忆一行：

```markdown
- [User Role](user_role.md) -- data scientist, Go expert, React beginner
- [Testing Policy](feedback_testing.md) -- always use real DB, not mocks
- [PR Style](feedback_pr_style.md) -- keep descriptions concise, no emoji
- [Auth Rewrite](project_auth_rewrite.md) -- driven by compliance, not tech debt
- [Linear Projects](reference_linear.md) -- bugs in INGEST project
```

索引有严格限制：

| 限制 | 值 | 原因 |
|------|-----|------|
| 最大行数 | 200 行 | 避免索引本身占用过多 token |
| 最大字节 | 25,000 字节 | 防止长行绕过行数限制 |
| 每行长度建议 | ~150 字符 | 保持索引简洁 |

超过限制时，内容会被截断并附加警告：

```
> WARNING: MEMORY.md is 247 lines (limit: 200). Only part of
> it was loaded. Keep index entries to one line under ~200
> chars; move detail into topic files.
```

---

## 13.5 Memory 的读写流程

### 写入流程

当模型决定保存一条记忆时：

```
用户说了值得记住的内容
         |
         v
模型判断类型（user/feedback/project/reference）
         |
         v
Step 1: 写入文件
  +------------------------------------------+
  | 创建 ~/.claude/projects/<slug>/memory/    |
  |   feedback_testing.md                     |
  | 内容包括 frontmatter + 记忆正文           |
  +------------------------------------------+
         |
         v
Step 2: 更新 MEMORY.md 索引
  +------------------------------------------+
  | 在 MEMORY.md 中添加一行：                  |
  | - [Testing Policy](feedback_testing.md)   |
  |   -- always use real DB                    |
  +------------------------------------------+
```

模型在写入前会检查是否已有同主题的记忆，避免重复。如果有，更新现有文件而不是创建新文件。

### 回忆流程

回忆是更精妙的过程。MEMORY.md 索引总是在上下文中（通过系统提示注入），但具体的记忆文件需要按需加载。

```
用户发送新消息
     |
     v
scanMemoryFiles()
+--------------------------------------+
| 1. 读取 memory/ 目录下所有 .md 文件   |
|    (排除 MEMORY.md 本身)              |
| 2. 读取每个文件的 frontmatter         |
|    (前 30 行，提取 name/description)  |
| 3. 按修改时间排序，保留最新 200 个     |
+--------------------------------------+
     |
     v
findRelevantMemories()
+--------------------------------------+
| 1. 构建记忆清单（文件名+描述+时间戳）  |
| 2. 调用 Sonnet 模型评估相关性          |
|    - 输入：用户查询 + 记忆清单         |
|    - 输出：相关的文件名列表（最多5个）  |
| 3. 过滤已经展示过的记忆               |
+--------------------------------------+
     |
     v
最多 5 个相关记忆被注入到对话上下文中
```

### 相关性评估的 Prompt

用于评估的 Sonnet 模型收到的指令是：

```
你正在选择对 Claude Code 处理用户查询有用的记忆。
你会收到用户的查询和可用记忆文件列表（文件名+描述）。

返回明确有用的记忆文件名（最多5个）。
- 不确定是否有用的，不要包含
- 没有有用的记忆，可以返回空列表
- 如果提供了最近使用的工具列表，不要选择这些工具
  的使用文档（但仍然选择包含警告/陷阱的记忆）
```

这种设计把"是否相关"的判断委托给了一个轻量级模型调用（side query），避免把所有记忆都塞进主对话的上下文。

---

## 13.6 Memory 与 CLAUDE.md 的关系

两者互补但不重叠：

```
                持久化信息流
                ==========

  手动编写                          自动生成
  (人类主导)                       (AI 主导)
       |                                |
       v                                v
  +----------+                    +----------+
  | CLAUDE.md|                    | Memory   |
  |          |                    | 系统     |
  | 适合：    |                    | 适合：    |
  | - 规范    |                    | - 偏好   |
  | - 策略    |                    | - 上下文  |
  | - 约定    |                    | - 指针   |
  | - 规则    |                    | - 反馈   |
  +----------+                    +----------+
       |                                |
       v                                v
  加载方式：                        加载方式：
  直接注入到                        MEMORY.md 索引 +
  用户上下文消息                     按需检索相关文件
```

一个重要的规则：**CLAUDE.md 中已有的内容不应该被重复存储为 Memory**。Memory 系统明确排除了这类重复。

---

## 13.7 Team Memory

当团队功能启用时，Memory 系统扩展为两个目录：

```
~/.claude/projects/<slug>/memory/
  MEMORY.md           <-- 个人记忆索引
  user_role.md
  feedback_style.md
  team/               <-- 团队共享记忆
    MEMORY.md         <-- 团队记忆索引
    feedback_build.md
    project_freeze.md
```

团队记忆通过同步机制在团队成员间共享。记忆类型决定了默认的存储范围：

| 类型 | 默认范围 |
|------|---------|
| user | 始终个人 |
| feedback | 默认个人，明确的项目规范放团队 |
| project | 偏向团队 |
| reference | 通常团队 |

冲突规则：如果个人反馈记忆和团队反馈记忆矛盾，需要在个人记忆中明确注明覆盖关系。

---

## 13.8 Memory 的防护机制

Memory 系统有多层防护，防止记忆质量退化：

### 写入端

- **类型约束**：只允许四种类型，拒绝"什么都记"
- **排除规则**：代码模式、Git 历史、临时状态明确排除
- **重复检查**：写入前检查是否已有同主题记忆
- **索引限制**：MEMORY.md 有行数和字节限制

### 读取端

- **相关性过滤**：通过 Sonnet 评估，只加载相关的记忆
- **数量限制**：每次最多加载 5 个记忆文件
- **去重**：已展示过的记忆不会重复展示
- **验证提醒**：系统提示告诉模型"记忆中提到的文件/函数可能已经不存在了，用之前先验证"
- **过期感知**：记忆包含时间戳，模型被提示"记忆可能过时"

### 过期记忆的处理

```
模型回忆起一条记忆
    |
    v
记忆中提到了具体文件/函数？
    |           |
    是          否
    |           |
    v           v
验证是否存在    直接使用
(grep/read)    （但注意时间）
    |
    v
存在？
  是 --> 使用
  否 --> 告知用户 "记忆中提到的 X 可能已被移除/重命名"
         更新或删除过期记忆
```

---

## 小结

- **CLAUDE.md** 是分层加载的指令系统：managed > user > project > local，后加载的优先级更高
- **Memory 系统**基于文件系统，使用 frontmatter 元数据，约束为四种类型：user、feedback、project、reference
- **MEMORY.md** 是索引入口，有 200 行 / 25KB 的限制
- Memory 的**回忆流程**：scanMemoryFiles() 扫描文件头 -> findRelevantMemories() 用 Sonnet 评估相关性 -> 最多选 5 个注入上下文
- 两套机制互补：CLAUDE.md 适合规范和策略（人类编写），Memory 适合偏好和上下文（AI 自动记录）
- 多层防护机制确保记忆质量：写入端有类型约束和排除规则，读取端有相关性过滤和验证提醒

---

*下一章：[上下文压缩——在有限窗口里装下无限对话](./ch14-compaction-strategy.md)*
