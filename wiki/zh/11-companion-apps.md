# 客户端应用

## 概述

Gateway 本身已提供完整体验，所有客户端应用都是可选的，用于添加额外功能。

**位置**：`apps/`

## macOS 应用 (OpenClaw.app)

**位置**：`apps/macos/`（Swift）

### 功能

- **菜单栏控制**：快速启停 Gateway、查看健康状态
- **Voice Wake**：唤醒词检测 + 按键说话叠加层
- **WebChat**：内置 Web 聊天界面
- **调试工具**：内置调试和诊断工具
- **远程控制**：通过 SSH 控制远程 Gateway

### 注意事项

- 需要签名构建，macOS 权限才能跨重建保持
- 参见 [macOS Permissions](https://docs.openclaw.ai/platforms/mac/permissions)

### macOS MLX TTS

**位置**：`apps/macos-mlx-tts/`

本地 MLX 框架驱动的文本转语音，利用 Apple Silicon 加速。

## iOS 节点应用

**位置**：`apps/ios/`（Swift）

### 功能

- 通过 Gateway WebSocket 配对为节点（设备配对）
- 语音触发转发
- Canvas 画布渲染
- 通过 `openclaw nodes ...` 控制

### 连接方式

1. 在 Gateway 上运行 `openclaw devices pair`
2. iOS 应用扫描配对码
3. 通过 WebSocket 保持连接

参见 [iOS Connect](https://docs.openclaw.ai/platforms/ios)

## Android 节点应用

**位置**：`apps/android/`（Kotlin）

### 功能

- 通过 WebSocket 配对为节点（`openclaw devices ...`）
- **Connect / Chat / Voice** 标签页
- Canvas 画布
- 相机、屏幕捕获
- Android 设备命令系列

参见 [Android Connect](https://docs.openclaw.ai/platforms/android)

## Swabble

**位置**：`apps/swabble/`

通用 UI 组件库，跨平台共享。

## 共享代码

**位置**：`apps/shared/`

iOS 和 macOS 应用之间共享的 Swift 代码。

## 应用与 Gateway 的关系

```
┌─────────────┐     WebSocket      ┌──────────────┐
│  macOS App  │ ◄────────────────► │              │
└─────────────┘                    │              │
                                   │   Gateway    │
┌─────────────┐     WebSocket      │   (Node.js)  │
│  iOS Node   │ ◄────────────────► │              │
└─────────────┘                    │              │
                                   │              │
┌─────────────┐     WebSocket      │              │
│ Android Node│ ◄────────────────► │              │
└─────────────┘                    └──────────────┘
```

- 所有应用通过 **WebSocket** 连接到 Gateway
- 使用 **Gateway 协议**（JSON-RPC）通信
- 应用是"节点"——可被 Agent 调用来执行设备特有操作
- Gateway 是唯一的控制平面

## Control UI (Web 界面)

**位置**：`ui/`

基于 React + Vite 构建的 Web 管理界面，嵌入在 Gateway 中提供服务。

### 功能

- 会话管理和聊天界面
- Gateway 状态和配置
- 插件管理
- 日志查看

### 开发

```bash
# 构建 Control UI
pnpm ui:build

# 开发模式（热重载）
pnpm ui:dev
```

### 国际化

- 源语言：`ui/src/i18n/locales/en.ts`（英文）
- 其他语言由 `pnpm ui:i18n:sync` 自动生成
- 不要手动编辑非英文语言文件

## Live Canvas

Canvas 是 Agent 驱动的可视化工作区：

- 支持 A2UI（Agent-to-UI）——Agent 直接控制 UI 元素
- macOS 和 iOS 上原生渲染
- Web 版通过 Control UI 访问
- 插件位于 `extensions/canvas/`

## Voice 语音功能

### Voice Wake（唤醒词）

- macOS/iOS 上的本地唤醒词检测
- 使用后立即进入 Talk Mode

### Talk Mode（对话模式）

- Android 上的持续语音模式
- ElevenLabs TTS + 系统 TTS 回退
- 相关插件：`extensions/elevenlabs/`、`extensions/talk-voice/`、`extensions/speech-core/`

### 本地 TTS

- `extensions/tts-local-cli/` — 本地 CLI TTS
- `apps/macos-mlx-tts/` — macOS MLX 本地 TTS
