# 频道系统

## 概述

频道系统是 OpenClaw 的"多频道收件箱"核心能力。它将来自不同消息平台的消息统一接收，路由到相应的 Agent 处理后，再将回复发回原始平台。

## 支持的频道

OpenClaw 支持 20+ 消息平台：

| 分类 | 频道 |
|------|------|
| 即时通讯 | WhatsApp, Telegram, Signal, iMessage, LINE, Matrix |
| 企业协作 | Slack, Discord, Microsoft Teams, Google Chat, 飞书 (Feishu), Mattermost |
| 社交/社区 | Nostr, Twitch, Tlon |
| 亚洲平台 | QQ, 微信 (WeChat), Zalo |
| 其他 | IRC, Nextcloud Talk, Synology Chat, WebChat |

## 核心架构

**位置**：`src/channels/`

```
src/channels/
├── allowlists/     # 消息来源白名单管理
├── message/        # 统一消息抽象层
├── message-access/ # 消息访问策略
├── plugins/        # 频道插件加载和管理
├── transport/      # 消息传输层
└── turn/           # 对话轮次管理
```

### 消息流程

```
平台消息 (WhatsApp/Telegram/...)
  → Channel Plugin（协议适配）
  → Transport（传输层标准化）
  → Allowlist 检查（白名单/配对）
  → Turn 管理（对话轮次）
  → Agent Runtime（处理消息）
  → Auto-Reply（生成回复）
  → Channel Plugin（回复发送）
  → 平台消息
```

## DM 安全策略

OpenClaw 连接到真实消息平台，入站 DM 默认视为**不可信输入**。

### 默认策略：配对模式 (`dmPolicy="pairing"`)

- 未知发送者收到一个简短的配对码
- 不处理未配对用户的消息
- 审批命令：`openclaw pairing approve <channel> <code>`

### 开放模式 (`dmPolicy="open"`)

需要显式选择，同时需将 `"*"` 加入白名单。

### 白名单管理

```
src/channels/allowlists/
```

- 基于发送者 ID 的白名单
- 支持按频道独立配置
- `openclaw doctor` 可检测高风险的 DM 策略

## Channel 插件结构

每个频道插件在 `extensions/` 下：

```
extensions/telegram/
├── package.json
├── openclaw.plugin.json    # 频道清单
├── src/
│   ├── index.ts            # 插件入口
│   ├── bot.ts              # Bot 连接管理
│   ├── message.ts          # 消息处理
│   └── ...
├── api.ts                  # 公共 API
└── runtime-api.ts          # 运行时 API
```

### 频道插件契约

频道插件需实现 `src/plugin-sdk/channel-contract.ts` 定义的契约接口：

- **连接管理**：启动/停止平台连接
- **消息接收**：将平台消息转换为 OpenClaw 统一格式
- **消息发送**：将 OpenClaw 回复转换为平台格式并发送
- **附件处理**：图片、文件、语音等媒体
- **平台特有功能**：反应、编辑、线程等

## 多 Agent 路由

OpenClaw 支持将不同频道或用户路由到不同的 Agent 实例：

```json5
{
  agents: {
    main: { ... },
    work: {
      model: "openai/gpt-4o",
      channels: ["slack"],
    },
    personal: {
      model: "anthropic/claude-sonnet",
      channels: ["telegram", "whatsapp"],
    }
  }
}
```

路由规则（`src/routing/`）支持基于：
- 频道类型
- 账户/用户 ID
- 消息来源 peer

## 频道配置

在 `openclaw.json` 中配置频道：

```json5
{
  channels: {
    telegram: {
      enabled: true,
      dmPolicy: "pairing",
      // ... 平台特定配置
    },
    discord: {
      enabled: true,
      dmPolicy: "pairing",
      allowFrom: ["user-id-1", "user-id-2"],
    }
  }
}
```

## 常用聊天命令

在任何已连接频道中可使用的内置命令：

| 命令 | 说明 |
|------|------|
| `/status` | 查看当前状态 |
| `/new` | 开始新会话 |
| `/reset` | 重置会话 |
| `/compact` | 压缩上下文 |
| `/think <level>` | 设置思考级别 |
| `/verbose on\|off` | 详细输出开关 |
| `/trace on\|off` | 跟踪模式开关 |
| `/usage off\|tokens\|full` | 用量显示 |
| `/restart` | 重启网关 |
| `/activation mention\|always` | 激活模式 |
