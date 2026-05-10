# 项目概览

## 什么是 OpenClaw

OpenClaw 是一个**个人 AI 助手**，你可以在自己的设备上运行。它通过你已经在使用的通讯频道来回复你，支持 macOS/iOS/Android 上的语音交互，并提供可控的实时 Canvas 画布。

Gateway（网关）是控制面板，而真正的产品是这个助手本身。

## 核心理念

- **本地优先**：运行在用户自己的设备上，尊重隐私和安全
- **多频道**：支持 WhatsApp、Telegram、Slack、Discord、Google Chat、Signal、iMessage、IRC、Microsoft Teams、Matrix、飞书、LINE、Mattermost、Nextcloud Talk、Nostr、Synology Chat、Tlon、Twitch、Zalo、微信、QQ、WebChat 等
- **可扩展**：通过插件系统支持自定义功能
- **易部署**：单用户助手设计，开箱即用

## 功能亮点

| 功能 | 说明 |
|------|------|
| **Gateway 网关** | 单一控制平面，管理会话、频道、工具和事件 |
| **多频道收件箱** | 统一接收来自 20+ 平台的消息 |
| **多 Agent 路由** | 将不同的入站频道/账户路由到隔离的 Agent 工作区 |
| **Voice Wake + Talk Mode** | macOS/iOS 唤醒词 + Android 持续语音模式 |
| **Live Canvas** | Agent 驱动的可视化工作区，支持 A2UI |
| **内置工具** | 浏览器、Canvas、Nodes、Cron、Sessions、Discord/Slack 操作 |
| **客户端应用** | macOS 菜单栏应用 + iOS/Android 节点 |
| **技能系统** | 引导式设置 + 内置/托管/工作区技能 |

## 技术栈

- **语言**：TypeScript（主要）+ Swift（macOS/iOS）+ Kotlin（Android）
- **运行时**：Node.js 24（推荐）或 Node.js 22.16+
- **包管理**：pnpm（源码开发）/ npm（安装使用）
- **构建工具**：Rolldown（打包）、tsgo（类型检查）、oxfmt（格式化）、oxlint（检查）
- **测试框架**：Vitest
- **前端 UI**：Vite + React（Control UI）

## 项目历史

OpenClaw 始于个人学习 AI 的实验项目，目标是构建一个能在真实计算机上运行真实任务的助手。

项目经历了多次更名：Warelay → Clawdbot → Moltbot → OpenClaw。

吉祥物 **Molty** 是一只太空龙虾 🦞，由 Peter Steinberger 和社区共同构建。

## 开发渠道

| 渠道 | 说明 |
|------|------|
| `stable` | 正式发布版（`vYYYY.M.D`），npm dist-tag `latest` |
| `beta` | 预发布版（`vYYYY.M.D-beta.N`），npm dist-tag `beta` |
| `dev` | `main` 分支最新代码，npm dist-tag `dev` |

切换渠道：`openclaw update --channel stable|beta|dev`

## 相关链接

- 官网：[openclaw.ai](https://openclaw.ai)
- 文档：[docs.openclaw.ai](https://docs.openclaw.ai)
- Discord：[discord.gg/clawd](https://discord.gg/clawd)
- GitHub：[github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)
- 技能市场：[ClawHub](https://clawhub.ai)
- 深度 Wiki：[DeepWiki](https://deepwiki.com/openclaw/openclaw)
