# 插件系统

## 概述

OpenClaw 的插件系统是其核心扩展机制。Core 保持精简，大部分功能通过插件实现。

插件有两种风格：

1. **代码插件**（Code plugins）：使用 Plugin SDK 编写，可以访问运行时钩子、Provider、频道、工具等深层扩展点
2. **Bundle 插件**（Bundle-style plugins）：打包稳定的外部资源（技能、MCP 服务器、配置），接口更小更安全

## 插件目录结构

每个插件是 `extensions/` 下的一个独立 pnpm 包：

```
extensions/<plugin-id>/
├── package.json            # 包配置（含 openclaw 元数据块）
├── openclaw.plugin.json    # 插件清单文件
├── src/                    # 插件源代码（私有）
│   └── index.ts            # 插件入口
├── api.ts                  # 公共 API 导出（Core 可导入）
├── runtime-api.ts          # 运行时 API 导出
├── onboard.ts              # 引导式设置（私有）
└── tsconfig.json           # TypeScript 配置
```

## 插件清单 (`openclaw.plugin.json`)

每个插件都有一个清单文件，描述插件的元数据：

```json
{
  "id": "plugin-id",
  "name": "Plugin Name",
  "description": "插件描述",
  "type": "provider|channel|capability",
  "capabilities": ["..."],
  "settings": { ... }
}
```

清单文件的设计目标是让控制面板（Gateway）无需执行插件代码就能了解插件的能力和配置需求。

## 插件类型

### Provider 插件

提供 AI 模型接入：

- 管理 API 认证（密钥、OAuth 等）
- 实现模型调用（聊天完成、嵌入等）
- 处理流式响应
- 定义模型目录（支持哪些模型）

入口文件：`src/plugin-sdk/provider-entry.ts`

### Channel 插件

提供消息平台接入：

- 管理平台连接（WebSocket、webhook 等）
- 处理消息收发
- 实现平台特有功能（反应、编辑、附件等）
- 管理用户白名单和配对

入口文件：`src/plugin-sdk/channel-contract.ts`

### Capability 插件

提供特定功能扩展：

- 浏览器操作
- 语音合成/识别
- 图像/视频/音乐生成
- 搜索引擎
- 文件处理
- 记忆存储

## Plugin SDK 导入规则

插件代码必须遵循严格的导入边界：

```typescript
// ✅ 正确：从 Plugin SDK 导入
import { definePlugin } from 'openclaw/plugin-sdk'
import { createProvider } from 'openclaw/plugin-sdk/core'

// ✅ 正确：从自己的包导入
import { helper } from './api.ts'

// ❌ 错误：不可导入 Core 内部
import { something } from '../../../src/gateway/auth.ts'

// ❌ 错误：不可导入其他插件内部
import { other } from '../telegram/src/index.ts'
```

### SDK 子路径

| 子路径 | 用途 |
|--------|------|
| `openclaw/plugin-sdk` | 主入口 |
| `openclaw/plugin-sdk/core` | 核心类型定义 |
| `openclaw/plugin-sdk/runtime` | 运行时辅助 |
| `openclaw/plugin-sdk/routing` | 路由辅助 |
| `openclaw/plugin-sdk/sandbox` | 沙盒 API |
| `openclaw/plugin-sdk/provider-setup` | Provider 设置流程 |
| `openclaw/plugin-sdk/lmstudio` | LM Studio 特定 |
| `openclaw/plugin-sdk/runtime-doctor` | 诊断修复 |
| `openclaw/plugin-sdk/runtime-env` | 运行环境检测 |
| `openclaw/plugin-sdk/runtime-logger` | 运行时日志 |
| `openclaw/plugin-sdk/proxy-capture` | 代理捕获 |

## 插件加载流程

```
启动
  → 扫描 extensions/ 和已安装的 npm 包
  → 读取 openclaw.plugin.json 清单
  → 解析插件依赖关系
  → 按需加载插件运行时（延迟加载）
  → 注册到 Gateway
```

关键点：
- 清单优先——能从清单获取的信息不执行插件代码
- 延迟加载——热路径上不加载完整插件运行时
- 运行时决不安装依赖——依赖由 install/update/doctor 修复

## 插件开发快速入门

1. 在 `extensions/` 下创建新目录
2. 初始化 `package.json`（需包含 `openclaw` 元数据块）
3. 创建 `openclaw.plugin.json` 清单
4. 实现插件入口（使用 SDK 类型）
5. 导出公共 API 到 `api.ts`
6. 添加测试

详细指南参见英文文档：
- [Building Plugins](https://docs.openclaw.ai/tools/plugin)
- [SDK Overview](https://docs.openclaw.ai/plugins/sdk-overview)
- [Plugin Architecture](https://docs.openclaw.ai/plugins/architecture)

## 插件发布

插件通过 npm 包分发，发布到 [ClawHub](https://clawhub.ai) 进行发现和审查。

第三方插件应在自己的仓库中维护，只有满足产品、安全或维护需求时才会被纳入 Core。
