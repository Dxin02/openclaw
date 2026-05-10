# 配置参考

## 概述

OpenClaw 的配置文件位于 `~/.openclaw/openclaw.json`，使用 JSON5 格式（支持注释和尾逗号）。

**位置**：`src/config/`

## 最小配置

```json5
{
  agent: {
    model: "<provider>/<model-id>",
  },
}
```

例如：

```json5
{
  agent: {
    model: "openai/gpt-4o",
  },
}
```

## 配置层级

配置按以下优先级合并（后者覆盖前者）：

1. **默认值**（代码内置）
2. **`openclaw.json`**（全局配置文件）
3. **会话级覆盖**（per-session config）
4. **环境变量**
5. **CLI 参数**

## 主要配置项

### agent — Agent 配置

```json5
{
  agent: {
    model: "openai/gpt-4o",        // 默认模型
    // 其他 agent 配置...
  },
}
```

### agents — 多 Agent 配置

```json5
{
  agents: {
    main: {
      model: "openai/gpt-4o",
    },
    work: {
      model: "anthropic/claude-sonnet",
      channels: ["slack"],
    },
    defaults: {
      sandbox: {
        mode: "non-main",           // 非 main 会话使用沙盒
      },
      workspace: "~/.openclaw/workspace",
    },
  },
}
```

### channels — 频道配置

```json5
{
  channels: {
    telegram: {
      enabled: true,
      dmPolicy: "pairing",           // "pairing" | "open"
      allowFrom: [],                  // 白名单用户 ID
    },
    discord: {
      enabled: true,
      dmPolicy: "pairing",
      allowFrom: [],
    },
    slack: {
      enabled: true,
      dmPolicy: "pairing",
      allowFrom: [],
    },
    // ... 其他频道
  },
}
```

### DM 安全策略

| 选项 | 说明 |
|------|------|
| `dmPolicy: "pairing"` | 默认。未知发送者需配对验证 |
| `dmPolicy: "open"` | 开放模式（需配合 `allowFrom: ["*"]`） |
| `allowFrom: [...]` | 白名单用户 ID 列表 |

### 模型配置

```json5
{
  agent: {
    model: "openai/gpt-4o",          // 格式：<provider>/<model-id>
  },
}
```

支持的 Provider 格式：`openai/...`, `anthropic/...`, `google/...`, `deepseek/...`, `alibaba/...`, `groq/...` 等。

详细模型配置参见：[Models 文档](https://docs.openclaw.ai/concepts/models)

### 认证配置

模型 Provider 的 API 密钥通常通过环境变量或配置文件设置：

```json5
{
  // 在配置文件中设置（不推荐，建议使用环境变量）
  providers: {
    openai: {
      apiKey: "sk-...",
    },
  },
}
```

推荐使用环境变量：

```bash
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
```

认证配置支持：
- API 密钥
- OAuth
- 配置文件轮换
- 故障转移

详细参见：[Model Failover 文档](https://docs.openclaw.ai/concepts/model-failover)

### 沙盒配置

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",             // 非 main 会话启用沙盒
        backend: "docker",            // "docker" | "ssh" | "openshell"
        allow: [
          "bash", "process", "read", "write", "edit",
          "sessions_list", "sessions_history",
          "sessions_send", "sessions_spawn"
        ],
        deny: ["browser", "canvas", "nodes", "cron", "discord", "gateway"],
      },
    },
  },
}
```

### 钩子配置

钩子允许在消息处理管道中注入自定义逻辑：

```json5
{
  hooks: {
    // 钩子配置...
  },
}
```

## 环境变量参考

常用环境变量（`.env` 文件或系统环境变量）：

| 变量 | 说明 |
|------|------|
| `OPENAI_API_KEY` | OpenAI API 密钥 |
| `ANTHROPIC_API_KEY` | Anthropic API 密钥 |
| `GOOGLE_AI_API_KEY` | Google AI API 密钥 |
| `DEEPSEEK_API_KEY` | DeepSeek API 密钥 |
| `GROQ_API_KEY` | Groq API 密钥 |

完整环境变量列表参见 `.env.example` 文件。

## 工作区结构

```
~/.openclaw/
├── openclaw.json           # 主配置文件
├── workspace/              # Agent 工作区
│   ├── AGENTS.md           # Agent 指令
│   ├── SOUL.md             # Agent 人格
│   ├── TOOLS.md            # 工具说明
│   └── skills/             # 技能目录
│       └── <skill>/SKILL.md
├── store/                  # 持久化存储（白名单、会话历史等）
└── logs/                   # 日志文件
```

## 配置热重载

Gateway 支持运行时配置变更，无需完全重启。`src/gateway/config-reload.ts` 管理热重载逻辑。

## Doctor 诊断

运行 `openclaw doctor` 可以检查并修复配置问题：

```bash
openclaw doctor         # 检查问题
openclaw doctor --fix   # 自动修复
```

修复内容包括：
- 遗留配置迁移
- 插件依赖修复
- 配置格式验证
- 安全策略检查

详细配置参考：[Configuration 文档](https://docs.openclaw.ai/gateway/configuration)
