# ClawX 开发手册

> ClawX 桌面应用的完整开发指南

---

## 📋 目录

1. [项目概述](#项目概述)
2. [技术栈](#技术栈)
3. [环境搭建](#环境搭建)
4. [项目结构](#项目结构)
5. [开发流程](#开发流程)
6. [核心模块](#核心模块)
7. [常用命令](#常用命令)
8. [调试指南](#调试指南)
9. [构建发布](#构建发布)
10. [常见问题](#常见问题)

---

## 项目概述

**ClawX** 是一个跨平台的 Electron 桌面应用，为 OpenClaw AI 运行时提供图形化界面。

### 核心功能

- 🤖 AI 对话界面 - 与 OpenClaw Agent 交互
- 🔌 Provider 管理 - 支持多种 AI 提供商
- 📁 频道管理 - 多会话支持
- ⚙️ 系统设置 - 个性化配置

---

## 技术栈

| 类别 | 技术 |
|------|------|
| 框架 | Electron 40 |
| 前端 | React 19 + TypeScript 5.9 |
| 构建 | Vite 7 + electron-builder |
| 状态 | Zustand 5 |
| 样式 | Tailwind CSS 3 |
| 包管理 | pnpm 10 |
| 测试 | Vitest + Playwright |

---

## 环境搭建

### 前置要求

- Node.js 18+
- pnpm 10.29.2
- Git

### 安装步骤

```bash
# 1. 克隆项目
git clone https://github.com/ymero/ClawX.git
cd ClawX

# 2. 启用 pnpm
corepack enable
corepack prepare pnpm@10.29.2 --activate

# 3. 安装依赖
pnpm install

# 4. 下载 uv 工具
pnpm run uv:download

# 5. 启动开发模式
pnpm dev
```

---

## 项目结构

```
ClawX/
├── electron/                 # Electron 主进程
│   ├── main/               # 主进程入口
│   │   ├── index.ts        # 应用入口
│   │   ├── ipc-handlers.ts # IPC 处理器
│   │   ├── window.ts       # 窗口管理
│   │   ├── menu.ts         # 菜单
│   │   ├── tray.ts         # 系统托盘
│   │   └── updater.ts      # 自动更新
│   ├── preload/            # 预加载脚本
│   ├── gateway/            # Gateway 管理
│   └── utils/              # 工具函数
├── src/                    # React 前端
│   ├── components/         # UI 组件
│   ├── pages/              # 页面路由
│   ├── stores/             # Zustand 状态
│   ├── lib/                # 工具库
│   ├── types/              # 类型定义
│   └── i18n/               # 国际化
├── resources/              # 静态资源
│   ├── icons/              # 应用图标
│   └── bin/                # uv 工具
├── tests/                  # 测试文件
└── scripts/                # 构建脚本
```

---

## 开发流程

### 日常开发

```bash
# 启动开发服务器 (带热重载)
pnpm dev

# 类型检查
pnpm run typecheck

# 代码检查与修复
pnpm run lint

# 运行单元测试
pnpm test

# 运行 E2E 测试
pnpm run test:e2e
```

### 分支管理 (Git Workflow)

```
origin/main  → 本地 main (同步镜像，只读)
local/dev    → 开发集成分支
local/feat-xxx → 临时功能分支
```

**日常操作:**
```bash
# 每天同步远程
git checkout main && git pull origin main
git checkout local/dev && git rebase main

# 开发新功能
git checkout -b local/feat-xxx

# 完成后合并
git checkout local/dev
git merge local/feat-xxx
git branch -d local/feat-xxx
```

---

## 核心模块

### 1. 主进程 (electron/main)

负责:
- 窗口创建与管理
- 系统菜单和托盘
- IPC 通信
- 自动更新

**关键文件:**
- `index.ts` - 应用入口
- `ipc-handlers.ts` - IPC 处理器注册
- `window.ts` - BrowserWindow 创建

### 2. 网关管理 (electron/gateway)

负责:
- OpenClaw Gateway 生命周期
- WebSocket 通信
- ClawHub 服务

**关键文件:**
- `manager.ts` - Gateway 启动/停止
- `client.ts` - RPC 客户端
- `protocol.ts` - 协议定义

### 3. 状态管理 (src/stores)

使用 Zustand 管理前端状态:

| Store | 职责 |
|-------|------|
| `chat.ts` | 聊天消息、会话、流式响应 |
| `gateway.ts` | Gateway 连接状态 |
| `settings.ts` | 应用设置 |
| `providers.ts` | AI Provider 管理 |
| `channels.ts` | 频道管理 |

### 4. 页面路由 (src/pages)

| 页面 | 路由 | 描述 |
|------|------|------|
| Chat | `/` | 主聊天界面 |
| Settings | `/settings` | 设置页面 |
| Channels | `/channels` | 频道管理 |
| Setup | `/setup` | 初始设置向导 |

---

## 常用命令

### 开发

```bash
pnpm dev              # 启动开发服务器
pnpm build:vite      # 构建前端
pnpm build           # 构建完整应用
```

### 代码质量

```bash
pnpm run lint        # ESLint 检查
pnpm run typecheck   # TypeScript 检查
pnpm test            # 单元测试
pnpm run test:e2e    # E2E 测试
```

### 构建

```bash
pnpm run build:vite              # 构建 Vite
pnpm run package                 # 打包应用
pnpm run package:mac             # macOS
pnpm run package:win             # Windows
pnpm run package:linux           # Linux
pnpm run release                 # 发布
```

### 版本管理

```bash
pnpm run version:patch   # 补丁版本 (0.1.19 → 0.1.20)
pnpm run version:minor   # 次版本 (0.1.19 → 0.2.0)
pnpm run version:major   # 主版本 (0.1.19 → 1.0.0)
```

---

## 调试指南

### 开发模式调试

1. **前端调试**
   ```bash
   pnpm dev
   # 打开 http://localhost:5173
   # 使用浏览器 DevTools
   ```

2. **Electron 调试**
   - 开发模式下自动打开 DevTools
   - 快捷键: `Ctrl+Shift+I` (Linux/Windows) / `Cmd+Option+I` (macOS)

### 日志查看

```bash
# Linux
~/.config/ClawX/logs/

# macOS
~/Library/Logs/ClawX/

# Windows
%APPDATA%/ClawX/logs/
```

### 常见问题

| 问题 | 解决方案 |
|------|----------|
| Gateway 连接失败 | 检查端口 18789 是否被占用 |
| 依赖安装失败 | 删除 node_modules 重新安装 |
| 构建失败 | 确保 pnpm version 正确 |

---

## 构建发布

### 环境要求

- macOS: Xcode Command Line Tools
- Windows: Windows SDK + Visual Studio Build Tools
- Linux: GCC + GTK

### 构建命令

```bash
# 安装依赖
pnpm install
pnpm run uv:download

# 构建各平台
pnpm run package:mac
pnpm run package:win
pnpm run package:linux

# 发布
pnpm run release
```

### 输出目录

```
dist-electron/
├── mac/          # macOS DMG
├── win/          # Windows exe
└── linux/        # Linux AppImage
```

---

## 常见问题

### Q: 如何配置 AI Provider?

1. 打开应用设置 (Settings)
2. 进入 "AI Providers" 页面
3. 添加 API Key (支持 OpenAI, Anthropic, 本地模型等)

### Q: Gateway 是什么?

Gateway 是 OpenClaw 的核心运行时，负责:
- AI Agent 生命周期管理
- 工具执行
- 会话管理

ClawX 通过 WebSocket (:18789) 与 Gateway 通信。

### Q: 如何调试 Gateway?

Gateway 运行在独立进程，日志位置:
```
~/.claux/logs/
```

### Q: 支持哪些平台?

- macOS 11+ (Intel & Apple Silicon)
- Windows 10+ (x64)
- Linux (Ubuntu 20.04+, x64)

---

## 相关链接

- [OpenClaw 文档](https://github.com/All-Hands-AI/OpenClaw)
- [Electron 文档](https://www.electronjs.org/)
- [Vite 文档](https://vitejs.dev/)
- [Zustand 文档](https://docs.pmnd.rs/zustand/)

---

*最后更新: 2026-02-28 | 版本: 1.0.0*
