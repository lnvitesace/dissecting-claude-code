# 第 24 章：网络层——代理、远程与 Bridge

> 本地的 Claude Code 只是冰山一角——它背后有一整套云端基础设施。

---

## 24.1 上游代理（Upstream Proxy）

### 为什么需要代理

当 Claude Code 在 CCR（Codespace-as-a-Service）容器中运行时，直接的网络通信需要经过企业代理。上游代理层解决三个问题：

1. **凭证注入**：服务器端注入组织凭证
2. **访问控制**：关键域名（Anthropic API、GitHub）绕过代理
3. **安全通信**：防止会话令牌泄露

### 实现机制

```
本地 CONNECT 请求
      ↓
TCP 监听 127.0.0.1（随机端口）
      ↓
CONNECT→WebSocket 转换
      ↓
通过 protobuf 编码的字节块双向转发
      ↓
CCR 服务器
```

关键安全措施：
- `prctl(PR_SET_DUMPABLE, 0)` 阻止 ptrace（防止 token 被堆扫描）
- 读取会话令牌后立即删除令牌文件
- NO_PROXY 列表包含所有敏感域名

---

## 24.2 远程会话管理

`src/remote/` 提供了与远程 Claude Code 实例的通信能力：

```
本地 CLI
   ↓
RemoteSessionManager（协调层）
   ├→ WebSocket: 实时消息（订阅模式）
   └→ HTTP POST: 发送事件
   ↓
CCR 后端
```

**消息类型处理**：
| SDK 消息 | 转换结果 |
|----------|---------|
| `assistant` | AssistantMessage（显示在 UI） |
| `user` (tool_result) | UserMessage |
| `stream_event` | StreamEvent |
| `result` (error) | 系统警告 |

**权限流程**：远程权限请求通过 WebSocket 发送到本地 CLI，用户在本地确认后，结果通过 WebSocket 返回。

---

## 24.3 Bridge 系统

Bridge 连接本地 CLI 和远程服务器，支持从 claude.ai 网页端控制本地 Claude Code。

### 环境 vs 会话

```
环境（Environment）
├─ 长期存活（~24h）
├─ 注册后获得 environment_id
├─ 轮询获取工作任务
│
└── 会话（Session）
    ├─ 单个用户请求（~分钟级）
    ├─ POST /v1/code/sessions → session_id
    ├─ WebSocket 实时通信
    └─ JWT 认证 + 自动刷新
```

### EnvLessBridgeCore

简化版本，无环境 API 轮询，直接创建会话：

```
1. POST /v1/code/sessions (OAuth) → session_id
2. POST /v1/code/sessions/{id}/bridge → worker_jwt
3. createV2ReplTransport(jwt) → SSE + CCRClient
4. createTokenRefreshScheduler → 主动刷新 JWT
```

---

## 24.4 小结

Claude Code 的网络层实现了三种通信模式：上游代理（容器安全通信）、远程会话（云端实例管理）、Bridge（本地-远程桥接）。每种模式都有精细的认证、重连和安全机制。

---

*下一章：[设计哲学——从源码中提炼的工程原则](./ch25-engineering-philosophy.md)*
