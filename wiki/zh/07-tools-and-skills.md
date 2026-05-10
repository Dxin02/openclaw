# 工具与技能

## 工具系统

**位置**：`src/tools/`

工具系统让 Agent 能执行实际操作，而不仅仅是生成文本。

### 工具生命周期

```
用户消息 → Agent 分析 → Tool Planner 选择工具
  → 模型返回 tool_call → Tool Execution 执行
  → 结果返回给模型 → 继续对话或再次调用工具
```

### 核心文件

| 文件 | 职责 |
|------|------|
| `descriptors.ts` | 定义所有工具的名称、参数和描述 |
| `planner.ts` | 决定当前请求可用哪些工具 |
| `execution.ts` | 执行工具调用并返回结果 |
| `availability.ts` | 检查工具是否可用（依赖、权限等） |
| `protocol.ts` | 工具调用的协议定义 |
| `types.ts` | 工具相关类型定义 |

### 内置工具

#### 基础工具

| 工具 | 说明 |
|------|------|
| `bash` | 执行 shell 命令 |
| `process` | 进程管理 |
| `read` | 读取文件 |
| `write` | 写入文件 |
| `edit` | 编辑文件 |

#### 会话工具

| 工具 | 说明 |
|------|------|
| `sessions_list` | 列出活跃会话 |
| `sessions_history` | 查看会话历史 |
| `sessions_send` | 向其他会话发送消息 |
| `sessions_spawn` | 创建子会话（子 Agent） |

#### 扩展工具

| 工具 | 提供者 | 说明 |
|------|--------|------|
| `browser` | browser 插件 | 网页浏览、截图 |
| `canvas` | canvas 插件 | 可视化画布操作 |
| `nodes` | core | 设备节点控制 |
| `cron` | core | 定时任务管理 |
| `discord` | discord 插件 | Discord 操作 |
| `gateway` | core | 网关管理操作 |

### 工具安全

- **main 会话**：默认拥有完整工具权限
- **非 main 会话**：可通过沙盒限制工具访问
- **默认沙盒允许**：`bash`, `process`, `read`, `write`, `edit`, `sessions_list`, `sessions_history`, `sessions_send`, `sessions_spawn`
- **默认沙盒拒绝**：`browser`, `canvas`, `nodes`, `cron`, `discord`, `gateway`

## 技能系统

**位置**：`src/agents/skills/`

技能是预定义的 Agent 行为模板，通过 Markdown 文件描述。

### 技能目录结构

```
~/.openclaw/workspace/skills/
├── <skill-name>/
│   └── SKILL.md            # 技能定义文件
├── another-skill/
│   └── SKILL.md
└── ...
```

### 技能类型

| 类型 | 说明 |
|------|------|
| 内置技能 | 随 OpenClaw 发布的基础技能 |
| 托管技能 | 从 ClawHub 安装的技能 |
| 工作区技能 | 用户自定义的本地技能 |

### ClawHub

[ClawHub](https://clawhub.ai) 是 OpenClaw 的技能/插件市场：

- 浏览和安装社区技能
- 发布自己的技能
- 安全审查和版本管理

### 技能文件格式 (SKILL.md)

```markdown
# 技能名称

## 描述
简短描述这个技能做什么。

## 指令
Agent 在执行此技能时应遵循的指令。

## 工具
此技能可能需要使用的工具列表。
```

## Cron 定时任务

**位置**：`src/cron/`

Cron 系统允许 Agent 定期执行任务。

### 架构

```
src/cron/
├── service/            # Cron 服务管理
├── isolated-agent/     # 隔离执行环境
└── ...
```

### 使用方式

通过 Agent 对话或配置文件创建定时任务：

```
"每天早上 8 点给我发送天气摘要"
"每周五下午 5 点总结本周的 GitHub 通知"
```

定时任务在隔离的 Agent 环境中执行，结果通过指定频道发送。

## Hooks 钩子系统

**位置**：`src/hooks/`

钩子系统允许在消息处理的各个阶段插入自定义逻辑。

```
src/hooks/
├── bundled/            # 内置钩子
├── hooks.ts            # 钩子引擎
└── hooks.types.ts      # 钩子类型定义
```

Gateway 中的钩子集成：`src/gateway/hooks.ts`

钩子可以在消息处理的前后阶段执行操作，如日志记录、消息过滤、内容修改等。

## MCP 集成

**位置**：`src/mcp/`

OpenClaw 支持 MCP（Model Context Protocol）作为：

- **MCP Server**：暴露 OpenClaw 能力给外部工具
- **MCP Client**：连接外部 MCP 服务器扩展能力

Gateway 中的 MCP HTTP 端点：`src/gateway/mcp-http.ts`

## Webhooks

**位置**：`extensions/webhooks/`

接收外部 HTTP webhook 事件，触发 Agent 处理。支持：

- GitHub webhook
- 自定义 webhook
- Gmail Pub/Sub
