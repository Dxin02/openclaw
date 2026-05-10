# 开发指南

## 环境要求

| 工具 | 版本 |
|------|------|
| Node.js | 24（推荐）或 22.16+ |
| pnpm | 最新版（源码开发必须） |
| Git | 最新版 |

注意：源码开发必须使用 `pnpm`，不支持 `npm install`。

## 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# 2. 安装依赖
pnpm install

# 3. 首次设置（写入本地配置/工作区）
pnpm openclaw setup

# 4. 可选：预构建 Control UI
pnpm ui:build

# 5. 启动开发模式（自动重载）
pnpm gateway:watch
```

## 项目结构

这是一个 **pnpm 工作区**（monorepo），包含以下工作区包：

```yaml
# pnpm-workspace.yaml
packages:
  - .              # 根包（Core）
  - ui             # Control UI
  - packages/*     # 独立 SDK 包
  - extensions/*   # 所有插件
```

## 构建

```bash
# 构建 dist/ 输出
pnpm build

# 构建 Control UI
pnpm ui:build
```

- `pnpm openclaw ...` 通过 `tsx` 直接运行 TypeScript
- `pnpm build` 生成 `dist/`，用于 Node 运行和打包发布
- `pnpm gateway:watch` 在开发循环中按需重建运行时

## 代码质量工具

### 格式化（oxfmt）

```bash
# 检查格式
pnpm format:check

# 自动格式化
pnpm format

# 格式化特定文件
pnpm exec oxfmt --write --threads=1 <files...>
```

**注意**：使用 `oxfmt`，不是 Prettier。

### Lint（oxlint）

```bash
# 使用仓库包装器
pnpm lint:*
```

通过 `scripts/run-oxlint.mjs` 和 `.oxlintrc.json` 配置。

### 类型检查（tsgo）

```bash
# 类型检查
pnpm tsgo*

# 测试类型检查
pnpm check:test-types
```

**注意**：使用 `tsgo`，不要添加 `tsc --noEmit`。

## 测试

### Vitest 测试框架

```bash
# 运行所有测试
pnpm test

# 运行特定测试
pnpm test <path-or-filter> [vitest args...]

# 只测试变更部分
pnpm test:changed

# 串行运行测试
pnpm test:serial

# 测试所有插件
pnpm test:extensions

# 测试特定插件
pnpm test extensions/<id>

# 测试覆盖率
pnpm test:coverage
```

**注意事项**：
- 使用 Vitest 参数，不要用 Jest 参数（如 `--runInBand`）
- 串行测试用 `pnpm test:serial` 或 `OPENCLAW_VITEST_MAX_WORKERS=1 pnpm test ...`
- 永远不要直接运行 `vitest`，使用 `pnpm test ...`

### Changed 检查

```bash
# 智能检查（只检查变更影响的内容）
pnpm check:changed

# 查看变更影响的 lane
pnpm changed:lanes --json

# 暂存区预览
pnpm check:changed --staged
```

Changed 检查会根据文件变更自动确定需要运行的检查 lane：

| 变更范围 | 触发的检查 |
|----------|-----------|
| Core 生产代码 | Core 类型检查 + Core 测试 |
| Core 测试代码 | Core 测试类型检查/测试 |
| Extension 生产代码 | Extension 类型检查 + Extension 测试 |
| Extension 测试代码 | Extension 测试类型检查/测试 |
| SDK/插件契约 | Extension 生产 + 测试 |
| 根/配置文件 | 所有 lane |

### 完整检查

```bash
# 完整生产检查（lint + typecheck + test）
pnpm check
```

## Pre-commit 钩子

仓库配置了 `.pre-commit-config.yaml`，在提交前自动运行格式化检查。

```bash
# 安装 pre-commit 钩子
pre-commit install
```

钩子只做暂存区格式化检查，验证需显式运行。

## CI/CD

### GitHub Actions

CI 工作流在 `.github/` 目录下。主要工作流：

| 工作流 | 说明 |
|--------|------|
| CI | 主 CI 检查（lint、类型检查、测试） |
| Docs | 文档构建和同步 |
| Docker Release | Docker 镜像发布 |
| OpenClaw NPM Release | npm 包发布 |
| macOS Release | macOS 应用发布 |
| Plugin NPM Release | 插件包发布 |

### Crabbox

Crabbox 是首选的实时场景运行器。配置在 `.crabbox.yaml`。

### Testbox (Blacksmith)

用于需要远程环境、广泛测试、跨平台验证的场景。

## PR 提交规范

1. **一个 PR = 一个议题**，不混合无关修改
2. PR 不超过约 5000 行变更
3. 不提交纯重构 PR（除非维护者明确要求）
4. 小的相关修复可以合并到一个 PR
5. PR 描述必须包含：Summary + Verification 部分
6. PR 必须提及相关 issue/PR、行为变更、本地/CI 验证证明

## 术语规范

- 产品/文档/UI/变更日志中使用 **plugin/plugins**
- `extensions/` 是内部术语
- 新频道/插件/应用/文档需更新 `.github/labeler.yml` 和 GitHub labels
- 新 `AGENTS.md` 需添加 `CLAUDE.md` 符号链接

## Docker 开发

```bash
# 使用 docker-compose 启动
docker-compose up

# 查看 Dockerfile
cat Dockerfile
```

Docker 配置在根目录 `docker-compose.yml` 和 `Dockerfile`。

## 调试

- **详细日志**：`openclaw gateway --verbose`
- **跟踪模式**：在聊天中使用 `/trace on`
- **用量显示**：`/usage full`
- **日志文档**：[Logging](https://docs.openclaw.ai/logging)
- **频道故障排除**：[Channel Troubleshooting](https://docs.openclaw.ai/channels/troubleshooting)
