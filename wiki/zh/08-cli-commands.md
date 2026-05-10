# CLI 命令

## 概述

OpenClaw 提供丰富的 CLI 工具，入口文件为 `openclaw.mjs`。

**位置**：`src/cli/` + `src/commands/`

## 安装和运行

```bash
# 全局安装
npm install -g openclaw@latest

# 或使用 pnpm
pnpm add -g openclaw@latest

# 开发模式（从源码）
pnpm openclaw ...
```

## 核心命令

### `openclaw onboard`

引导式安装向导，推荐的首次设置方式。

```bash
openclaw onboard --install-daemon
```

- 引导配置 Gateway
- 设置工作区
- 连接频道
- 配置技能
- 安装守护进程（launchd/systemd）

### `openclaw gateway`

启动 Gateway 服务器。

```bash
openclaw gateway --port 18789 --verbose
```

开发模式（自动重载）：

```bash
pnpm gateway:watch
```

### `openclaw setup`

初始化本地配置和工作区。

```bash
pnpm openclaw setup
```

写入 `~/.openclaw/` 下的配置和工作区文件，通常只需首次运行。

### `openclaw agent`

直接与 Agent 对话（CLI 模式）。

```bash
openclaw agent --message "Ship checklist" --thinking high
```

### `openclaw message`

发送消息。

```bash
openclaw message send --target +1234567890 --message "Hello from OpenClaw"
```

### `openclaw doctor`

诊断和修复常见问题。

```bash
openclaw doctor         # 检查问题
openclaw doctor --fix   # 自动修复
```

检查项包括：
- 配置文件格式
- 插件依赖完整性
- 频道连接状态
- DM 安全策略
- 遗留配置迁移

### `openclaw update`

更新 OpenClaw 版本。

```bash
openclaw update                    # 更新到最新稳定版
openclaw update --channel beta     # 切换到 beta 渠道
openclaw update --channel dev      # 切换到 dev 渠道
```

### `openclaw pairing`

管理设备配对。

```bash
openclaw pairing approve <channel> <code>   # 批准配对请求
```

### `openclaw nodes`

管理已配对的设备节点（iOS/Android/macOS）。

### `openclaw models`

查看和管理可用模型。

## CLI 架构

```
src/cli/
├── program/            # CLI 主程序入口（命令注册）
├── gateway-cli/        # gateway 子命令
├── daemon-cli/         # daemon 子命令
├── cron-cli/           # cron 子命令
├── node-cli/           # node 子命令
├── nodes-cli/          # nodes 子命令
├── send-runtime/       # send 运行时
├── update-cli/         # update 子命令
└── shared/             # CLI 共享工具

src/commands/
├── agent/              # agent 命令实现
├── channel-setup/      # 频道设置命令
├── channels/           # 频道管理命令
├── doctor/             # doctor 诊断命令
├── gateway-status/     # 网关状态命令
├── migrate/            # 迁移命令
├── models/             # 模型管理命令
├── onboard-non-interactive/ # 非交互式引导
├── setup/              # setup 命令
└── status-all/         # 全局状态命令
```

## 开发者 CLI 命令

以下命令用于源码开发（通过 `pnpm` 运行）：

| 命令 | 说明 |
|------|------|
| `pnpm install` | 安装依赖 |
| `pnpm build` | 构建 `dist/` 输出 |
| `pnpm dev` | 开发模式运行 |
| `pnpm gateway:watch` | Gateway 自动重载开发 |
| `pnpm ui:build` | 构建 Control UI |
| `pnpm ui:dev` | Control UI 开发模式 |
| `pnpm test` | 运行全部测试 |
| `pnpm test <path>` | 运行特定测试 |
| `pnpm test:changed` | 只测试变更部分 |
| `pnpm test:serial` | 串行测试 |
| `pnpm test:extensions` | 测试所有插件 |
| `pnpm test:coverage` | 测试覆盖率 |
| `pnpm check` | 完整检查（lint + type + test） |
| `pnpm check:changed` | 只检查变更部分 |
| `pnpm lint:*` | Lint 检查 |
| `pnpm format` | 代码格式化（使用 oxfmt） |
| `pnpm format:check` | 检查格式化 |
| `pnpm tsgo*` | TypeScript 类型检查 |
| `pnpm docs:list` | 列出文档 |

## 环境变量

| 变量 | 说明 |
|------|------|
| `OPENCLAW_LOCAL_CHECK=1` | 启用本地检查模式 |
| `OPENCLAW_LOCAL_CHECK_MODE` | 检查模式（`throttled` \| `full`） |
| `OPENCLAW_VITEST_MAX_WORKERS=1` | 单工作进程测试 |
| `OPENCLAW_TEST_PROJECTS_PARALLEL=6` | 并行测试项目数 |
