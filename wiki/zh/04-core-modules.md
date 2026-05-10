# 核心模块

## Gateway（网关）

**位置**：`src/gateway/`

Gateway 是 OpenClaw 的心脏，提供 HTTP/WebSocket 服务器和 RPC 控制平面。

### 主要组件

| 文件/目录 | 职责 |
|-----------|------|
| `boot.ts` | 启动引导：初始化服务器、加载插件、绑定频道 |
| `server/` | HTTP 和 WebSocket 服务器实现 |
| `server-methods/` | RPC 方法处理器（消息发送、会话管理等） |
| `protocol/` | Gateway 协议定义（JSON-RPC 消息格式） |
| `client.ts` | Gateway 客户端（CLI 和应用连接用） |
| `auth.ts` | 认证管理（token、速率限制、设备认证） |
| `credentials.ts` | 凭证解析和优先级 |
| `hooks.ts` | 生命周期钩子（消息前/后处理） |
| `control-ui.ts` | 内嵌 Web UI 服务 |
| `mcp-http.ts` | MCP 协议 HTTP 端点 |
| `openai-http.ts` | OpenAI 兼容 API 端点 |
| `net.ts` | 网络绑定和端口管理 |

### 关键概念

- **RPC 协议**：基于 JSON-RPC 的双向通信，客户端（CLI/App）通过 WebSocket 连接
- **认证**：支持 token、设备配对、速率限制
- **热路径优化**：避免在请求路径上加载完整插件运行时，使用轻量描述符
- **配置热重载**：支持运行时配置变更而无需重启

## Agent（智能体）

**位置**：`src/agents/`

Agent 是 AI 助手的核心运行时，管理对话、工具调用和任务执行。

### 主要组件

| 文件/目录 | 职责 |
|-----------|------|
| `harness/` | Agent 执行框架——将消息、工具、模型组合成完整的执行循环 |
| `runtime-plan/` | 运行时计划——预先解析 Provider、模型、工具等 |
| `command/` | Agent 命令处理（用户指令解析） |
| `tools/` | Agent 工具集成和调度 |
| `skills/` | 技能加载和管理 |
| `sandbox/` | 沙盒执行（Docker/SSH/OpenShell 后端） |
| `auth-profiles/` | 认证配置文件管理 |
| `schema/` | Agent 配置 Schema 定义 |
| `cli-runner/` | CLI 模式下的 Agent 运行器 |
| `pi-embedded-*` | 嵌入式 prompt injection 辅助和运行器 |
| `pi-hooks/` | prompt injection 防护钩子 |

### Agent 工作区

```
~/.openclaw/workspace/
├── AGENTS.md               # Agent 指令文件
├── SOUL.md                 # Agent 人格/性格定义
├── TOOLS.md                # 工具说明
└── skills/                 # 技能目录
    └── <skill>/SKILL.md    # 各技能定义
```

## Session（会话）

**位置**：`src/sessions/`

会话管理 Agent 与用户/频道的交互上下文。

### 核心概念

- **main 会话**：默认的主会话，拥有完整工具权限
- **非 main 会话**：可运行在沙盒中，工具权限受限
- **多 Agent 路由**：不同频道/用户可路由到不同的 Agent（工作区隔离）
- **会话历史**：持久化对话历史

## Auto-Reply（自动回复）

**位置**：`src/auto-reply/`

自动回复引擎负责将入站消息转化为 AI 响应。

```
入站消息
  → reply/         # 回复策略和流式处理
  → Context Engine # 上下文管理（压缩/摘要）
  → Model 调用     # 通过 Provider 插件调用模型
  → Tool 执行      # 如模型请求工具调用
  → 出站消息       # 发送回复到频道
```

## Config（配置）

**位置**：`src/config/`

解析和管理 `~/.openclaw/openclaw.json` 配置文件。

### 配置层级

1. 默认值（代码内置）
2. `openclaw.json` 全局配置
3. 会话级配置覆盖
4. 环境变量覆盖
5. CLI 参数覆盖

## Context Engine（上下文引擎）

**位置**：`src/context-engine/`

管理 Agent 的上下文窗口，包括：

- 上下文压缩（compaction）——在上下文过长时自动摘要
- 上下文注入——将相关文件、技能说明注入提示
- Token 计数和预算管理

## Tools（工具系统）

**位置**：`src/tools/`

管理 Agent 可调用的工具。

| 文件 | 职责 |
|------|------|
| `descriptors.ts` | 工具描述符定义（名称、参数、返回值） |
| `planner.ts` | 工具规划器——决定哪些工具对当前请求可用 |
| `execution.ts` | 工具执行器——运行工具并返回结果 |
| `availability.ts` | 工具可用性检查 |
| `boundary.test.ts` | 工具边界测试 |
| `protocol.ts` | 工具协议定义 |

### 内置工具类别

- **bash** / **process**：命令行执行
- **read** / **write** / **edit**：文件操作
- **browser**：网页浏览
- **canvas**：可视化画布
- **sessions_list** / **sessions_history** / **sessions_send** / **sessions_spawn**：会话管理
- **cron**：定时任务
- **nodes**：设备节点控制
- **discord** / **gateway**：平台操作（受安全策略限制）

## Plugin SDK（插件 SDK）

**位置**：`src/plugin-sdk/`

定义插件与 Core 之间的公共契约。这是一个严格的**边界层**。

### 关键文件

| 文件 | 职责 |
|------|------|
| `plugin-entry.ts` | 插件入口定义 |
| `provider-entry.ts` | Provider 插件入口 |
| `channel-contract.ts` | 频道插件契约 |
| `core.ts` | 核心 SDK 类型 |
| `entrypoints.ts` | SDK 导出入口点注册 |

### SDK 子路径

插件通过 `openclaw/plugin-sdk/<subpath>` 导入所需功能：

- `openclaw/plugin-sdk` — 主入口
- `openclaw/plugin-sdk/core` — 核心类型
- `openclaw/plugin-sdk/runtime` — 运行时辅助
- `openclaw/plugin-sdk/routing` — 路由辅助
- `openclaw/plugin-sdk/sandbox` — 沙盒 API
- `openclaw/plugin-sdk/provider-setup` — Provider 设置辅助
- 等等

## Plugins Loader（插件加载器）

**位置**：`src/plugins/`

负责插件的发现、加载和运行时管理。

| 子目录 | 职责 |
|--------|------|
| `runtime/` | 插件运行时管理 |
| `contracts/` | 插件契约检查 |
| `compat/` | 兼容性处理 |
| `capability-runtime-vitest-shims/` | 能力运行时测试 shim |

## Model Catalog（模型目录）

**位置**：`src/model-catalog/`

管理所有可用的 AI 模型信息。

- `provider-index/` — Provider 索引（每个 Provider 支持的模型列表）
- 模型能力、定价、上下文窗口等元数据

## Cron（定时任务）

**位置**：`src/cron/`

管理 Agent 的定时任务执行。

- `service/` — Cron 服务守护进程
- `isolated-agent/` — 隔离的 Agent 执行环境

## MCP（Model Context Protocol）

**位置**：`src/mcp/`

实现 MCP 协议，OpenClaw 同时作为 MCP server 和 client。

## Routing（路由）

**位置**：`src/routing/`

管理入站消息到 Agent 的路由规则，支持基于频道、账户、peer 的路由。

## Security（安全）

**位置**：`src/security/`

安全策略引擎，管理沙盒模式和工具权限。

## Memory（记忆）

**位置**：`src/memory/` + `src/memory-host-sdk/`

记忆系统允许 Agent 在会话间持久化知识。同一时间只能激活一个记忆插件。

## Logging（日志）

**位置**：`src/logging/`

统一日志系统，支持不同级别和输出目标。
