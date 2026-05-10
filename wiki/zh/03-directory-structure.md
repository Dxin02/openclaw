# 目录结构

## 仓库根目录

```
openclaw/
├── src/                    # 核心源代码（TypeScript）
├── extensions/             # 内置插件（频道、Provider、功能扩展）
├── ui/                     # Control UI Web 界面（React + Vite）
├── packages/               # 独立包（SDK、内存主机 SDK 等）
├── apps/                   # 客户端应用（macOS、iOS、Android）
├── docs/                   # 英文文档（Mintlify 托管）
├── config/                 # 配置模板（lint、格式化、类型检查）
├── deploy/                 # 部署脚本
├── changelog/              # 变更日志片段
├── scripts/                # 构建/发布/维护脚本（在 package.json 中引用）
├── test/                   # 测试辅助和集成测试
├── skills/                 # 内置技能定义
├── patches/                # pnpm patch 补丁
├── wiki/                   # 中文 Wiki 文档
├── package.json            # 根包配置
├── pnpm-workspace.yaml     # pnpm 工作区配置
├── tsconfig.json           # 根 TypeScript 配置
├── docker-compose.yml      # Docker 编排文件
├── Dockerfile              # Docker 镜像构建
├── openclaw.mjs            # CLI 入口文件
├── AGENTS.md               # AI Agent 协作指南
├── CONTRIBUTING.md         # 贡献指南
├── VISION.md               # 项目愿景
├── SECURITY.md             # 安全策略
├── .pre-commit-config.yaml # pre-commit 钩子配置
├── .oxlintrc.json          # OxLint 配置
├── .oxfmtrc.jsonc          # OxFmt 格式化配置
└── .crabbox.yaml           # Crabbox 场景运行器配置
```

## `src/` — 核心源代码

核心业务逻辑，按功能域划分为多个子目录。

### Gateway（网关）

```
src/gateway/
├── protocol/               # Gateway RPC 协议定义
├── server/                 # HTTP/WebSocket 服务器实现
├── server-methods/         # RPC 方法处理器
├── test/                   # Gateway 测试辅助
├── boot.ts                 # Gateway 启动引导
├── client.ts               # Gateway 客户端
├── auth.ts                 # 认证逻辑
├── credentials.ts          # 凭证管理
├── control-ui.ts           # Control UI 集成
├── mcp-http.ts             # MCP 协议 HTTP 处理
├── openai-http.ts          # OpenAI 兼容 HTTP 端点
├── hooks.ts                # 钩子系统
└── net.ts                  # 网络工具
```

### Agent（智能体）

```
src/agents/
├── auth-profiles/          # 认证配置文件
├── cli-runner/             # CLI Agent 运行器
├── command/                # Agent 命令处理
├── harness/                # Agent 执行框架
├── pi-embedded-helpers/    # 嵌入式 pi 辅助
├── pi-embedded-runner/     # 嵌入式 pi 运行器
├── pi-hooks/               # pi 钩子
├── runtime-plan/           # 运行时计划
├── sandbox/                # 沙盒执行环境
├── schema/                 # Agent 模式定义
├── skills/                 # 技能管理
├── test-helpers/           # 测试辅助
└── tools/                  # Agent 工具集成
```

### Channels（频道）

```
src/channels/
├── allowlists/             # 频道访问控制/白名单
├── message/                # 消息抽象
├── message-access/         # 消息访问策略
├── plugins/                # 频道插件加载
├── transport/              # 消息传输层
└── turn/                   # 对话轮次管理
```

### 其他核心目录

| 目录 | 说明 |
|------|------|
| `src/auto-reply/` | 自动回复引擎，处理模型调用和回复流 |
| `src/plugin-sdk/` | **插件公共 SDK**，定义插件与 Core 的契约边界 |
| `src/plugins/` | 插件加载器、发现、运行时管理、能力契约 |
| `src/config/` | 配置解析（`openclaw.json`）、会话级配置 |
| `src/cli/` | CLI 入口，子命令（gateway、daemon、cron、send 等） |
| `src/commands/` | 高级命令（setup、doctor、onboard、models 等） |
| `src/tools/` | 工具描述符、规划器、可用性检查、执行 |
| `src/sessions/` | 会话生命周期、持久化、隔离 |
| `src/context-engine/` | 上下文压缩/摘要引擎 |
| `src/model-catalog/` | 模型目录，Provider 索引 |
| `src/cron/` | Cron 定时任务服务 |
| `src/mcp/` | MCP（Model Context Protocol）集成 |
| `src/memory/` | 记忆系统核心 |
| `src/memory-host-sdk/` | 记忆主机 SDK |
| `src/routing/` | Agent 路由逻辑 |
| `src/security/` | 安全策略和沙盒 |
| `src/process/` | 进程管理和 supervisor |
| `src/hooks/` | 生命周期钩子系统 |
| `src/i18n/` | 核心国际化 |
| `src/logging/` | 日志系统 |
| `src/infra/` | 基础设施（网络、TLS、命令分析） |
| `src/shared/` | 共享工具（网络、文本处理） |
| `src/types/` | TypeScript 类型定义 |
| `src/utils/` | 通用工具函数 |
| `src/web/` | Web 界面后端 |
| `src/web-fetch/` | Web 内容获取 |
| `src/web-search/` | Web 搜索能力 |
| `src/media/` | 媒体处理 |
| `src/media-generation/` | 媒体生成 |
| `src/media-understanding/` | 媒体理解（图像/视频识别） |
| `src/image-generation/` | 图像生成 |
| `src/video-generation/` | 视频生成 |
| `src/music-generation/` | 音乐生成 |
| `src/tts/` | 文本转语音 |
| `src/talk/` | 语音对话模式 |
| `src/realtime-transcription/` | 实时语音转文字 |
| `src/link-understanding/` | 链接内容理解 |
| `src/markdown/` | Markdown 处理 |
| `src/chat/` | 聊天逻辑 |
| `src/flows/` | 对话流程管理 |
| `src/pairing/` | 设备配对 |
| `src/daemon/` | 后台守护进程 |
| `src/bootstrap/` | 启动引导 |
| `src/bindings/` | 语言绑定 |
| `src/acp/` | Agent Communication Protocol |
| `src/commitments/` | 承诺/任务跟踪 |
| `src/compat/` | 兼容性层 |
| `src/crestodian/` | 凭证托管 |
| `src/proxy-capture/` | 代理捕获 |
| `src/trajectory/` | 轨迹记录 |
| `src/tui/` | 终端 UI 组件 |
| `src/terminal/` | 终端处理 |
| `src/interactive/` | 交互式提示 |
| `src/wizard/` | 安装向导 |
| `src/secrets/` | 密钥管理 |
| `src/status/` | 状态报告 |
| `src/tasks/` | 任务管理 |
| `src/polls/` | 轮询管理 |
| `src/plugin-state/` | 插件状态存储 |
| `src/node-host/` | 节点主机 |

## `extensions/` — 内置插件

所有内置插件均位于此目录，每个子目录是一个独立的 pnpm 包。按类型可分为：

### Provider 插件（模型供应商）

提供 AI 模型接入能力：

| 插件 | 说明 |
|------|------|
| `openai` | OpenAI (GPT/o-系列) |
| `anthropic` | Anthropic (Claude) |
| `google` | Google (Gemini) |
| `deepseek` | DeepSeek |
| `alibaba` | 阿里云通义 |
| `amazon-bedrock` | AWS Bedrock |
| `azure-speech` | Azure 语音 |
| `cerebras` | Cerebras |
| `deepinfra` | DeepInfra |
| `fireworks` | Fireworks AI |
| `groq` | Groq |
| `huggingface` | Hugging Face |
| `mistral` | Mistral AI |
| `nvidia` | NVIDIA |
| `ollama` | Ollama (本地) |
| `openrouter` | OpenRouter |
| `perplexity` | Perplexity |
| `together` | Together AI |
| `xai` | xAI (Grok) |
| `lmstudio` | LM Studio (本地) |
| `qwen` | 通义千问 |
| `qianfan` | 百度千帆 |
| `tencent` | 腾讯混元 |
| `moonshot` | 月之暗面 (Kimi) |
| `minimax` | MiniMax |
| `stepfun` | 阶跃星辰 |
| `volcengine` | 火山引擎 |
| `byteplus` | BytePlus |
| `venice` | Venice AI |
| ... | 更多 |

### Channel 插件（通讯频道）

提供消息平台接入能力：

| 插件 | 说明 |
|------|------|
| `telegram` | Telegram |
| `discord` | Discord |
| `slack` | Slack |
| `whatsapp` | WhatsApp |
| `imessage` | iMessage |
| `signal` | Signal |
| `msteams` | Microsoft Teams |
| `matrix` | Matrix |
| `googlechat` | Google Chat |
| `irc` | IRC |
| `feishu` | 飞书 |
| `line` | LINE |
| `mattermost` | Mattermost |
| `nostr` | Nostr |
| `qqbot` | QQ |
| `zalo` / `zalouser` | Zalo |
| `synology-chat` | Synology Chat |
| `tlon` | Tlon |
| `twitch` | Twitch |
| `nextcloud-talk` | Nextcloud Talk |

### 功能插件

| 插件 | 说明 |
|------|------|
| `browser` | 浏览器工具 |
| `canvas` | Canvas 可视化画布 |
| `codex` | OpenAI Codex 集成 |
| `elevenlabs` | ElevenLabs TTS |
| `deepgram` | Deepgram 语音 |
| `document-extract` | 文档提取 |
| `duckduckgo` | DuckDuckGo 搜索 |
| `exa` | Exa 搜索 |
| `brave` | Brave 搜索 |
| `firecrawl` | Firecrawl 网页爬取 |
| `fal` | fal.ai 媒体生成 |
| `image-generation-core` | 图像生成核心 |
| `video-generation-core` | 视频生成核心 |
| `memory-core` | 记忆核心 |
| `memory-lancedb` | LanceDB 记忆存储 |
| `active-memory` | 活跃记忆 |
| `device-pair` | 设备配对 |
| `file-transfer` | 文件传输 |
| `webhooks` | Webhook 处理 |
| `web-readability` | 网页可读性处理 |
| `talk-voice` | 语音对话 |
| `speech-core` | 语音核心 |
| `diffs` | 差异对比 |
| `diagnostics-otel` | OpenTelemetry 遥测 |
| `diagnostics-prometheus` | Prometheus 监控 |
| `skill-workshop` | 技能工坊 |
| `bonjour` | Bonjour 网络发现 |
| `openshell` | OpenShell 沙盒 |
| `acpx` | ACP 扩展协议 |

## `ui/` — Control UI

Web 管理界面，使用 React + Vite 构建。

```
ui/
├── src/                    # UI 源代码
│   ├── i18n/               # 国际化（en 为源，其他语言自动生成）
│   └── ...                 # React 组件
├── public/                 # 静态资源
├── package.json            # UI 包配置
├── vite.config.ts          # Vite 构建配置
└── vitest.config.ts        # Vitest 测试配置
```

## `packages/` — 独立包

| 包 | 说明 |
|----|------|
| `sdk` | OpenClaw SDK（外部使用） |
| `plugin-sdk` | Plugin SDK 包 |
| `memory-host-sdk` | 记忆主机 SDK |
| `plugin-package-contract` | 插件包契约 |

## `apps/` — 客户端应用

| 应用 | 说明 |
|------|------|
| `macos` | macOS 菜单栏应用（Swift） |
| `macos-mlx-tts` | macOS MLX 本地 TTS |
| `ios` | iOS 节点应用（Swift） |
| `android` | Android 节点应用（Kotlin） |
| `swabble` | Swabble 通用组件 |
| `shared` | 跨平台共享代码 |
