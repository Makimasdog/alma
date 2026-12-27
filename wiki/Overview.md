# 项目概览与仓库地图

## 1. Alma 是什么？

**Alma 是一个本地优先（Local-First）、记忆优先（Memory-First）的 AI Agent 平台**，同时是 **[herdr](https://herdr.dev) 编程智能体管理器的跨平台图形客户端**。

它有双重身份，理解这两点就能看懂整个代码库为什么分成这几块：

1. **Alma 自己的 Agent**：内置自己的大模型对话与工具执行循环，支持几乎所有主流模型提供商（OpenAI、Anthropic、Google Gemini、DeepSeek、OpenRouter、Azure、自定义 OpenAI 兼容接口、订阅账号 OAuth、本地网关 Magpie 等），具有技能（Skills）、MCP、浏览器自动化、本地语义记忆、定时任务、多渠道机器人（Telegram/Discord/飞书/微信）和语音能力。
2. **herdr 图形客户端**：把运行在 herdr（Herdr Core 或 herdr TUI）面板里的 **Claude Code、Codex、pi、omp、Amp、OpenCode、Devin、Hermes、Antigravity、Grok Build** 等外部编程 Agent 显示为干净的聊天会话。你可以一眼看出哪个 Agent 在等你回答、哪个在干活，并在电脑上或手机上直接回复、批准权限，而不必盯着一个黑底终端。
   - 在此之上还提供 **Board（看板）**、**Legion（军团）**、**Swarm（蜂群）**、**Lead（指挥对话）**、**Team（团队频道）** 等多智能体协作模式。

支持平台：**macOS、Windows、Linux**（桌面原生应用）、**iPhone / iPad**（SwiftUI）、**Android**（Kotlin/Compose）、**浏览器 Web UI**（桌面同一套 Go 代码编译成 WASM）、以及纯命令行/服务器（Linux headless `alma-server` + 终端 TUI）。

官网与下载：**[alma.now](https://alma.now)**（预编译安装包、Android APK、iOS TestFlight 都在官网提供，普通用户无需从源码构建）。官方文档也在 `alma.now/docs`，对应本仓库 `website/docs-src/`。

## 2. 最重要的架构事实（先看这 4 条，避免踩坑）

如果你以前接触过 Alma 的老版本（0.4.491 之前），请先忘掉旧印象：

1. **UI 全部是 Go + MyGo 原生应用（`desktop-native/`），没有 React/Electron UI 了**
   - 自 2026-11-07（`0.4.491`）起，所有桌面用户运行的都是 `desktop-native/` 里的 Go 程序，界面由 GPU 直接绘制（使用 MyGo 框架，vendored 在 `desktop-native/third_party/mygo`）。
   - 浏览器里的 Web UI **不是另一套前端代码**，而是同一个 Go 桌面应用用 `GOOS=js GOARCH=wasm` 编译出来的 WASM（入口 `desktop-native/main_js.go`，`pnpm build:web` 构建），由后端作为静态资源提供。
   - 仓库里的 React 渲染器（旧的 `src/`、`web/`、`connected.html`）**已经被删除**；`electron/main.ts`、`electron/preload.ts` 以及窗口/IPC 代码是遗留死代码，不要修也不要扩展。
2. **服务端默认是「Go 在前，Node 在后」的混合体**
   - `electron/`（TypeScript，Express + better-sqlite3 + AI SDK）历史上是后端，现在打包成 `bin/server.mjs` 作为 Node 子进程运行；
   - 但对外占着端口（默认 `23001`）的前端服务器是 **`server-go/cmd/alma-server`（Go）**，它自己处理绝大多数已移植的 API（220+ 个内部包），未移植或主动 defer 的请求再通过反向代理交给它启动的 Node 子进程。
   - 数据库只有一份 SQLite（WAL 模式），Go 和 Node 共享；契约测试同时检验两者行为一致。详见 [Go 服务端架构](Server-Go-Architecture.md)。
3. **Skill-first（技能优先）架构**
   - 核心原则（`CLAUDE.md` 明令）：**新能力优先做成 Skill（`SKILL.md` + 脚本/CLI），通过 Bash 调用 `alma ...` CLI 命令，而不是不断增加 AI 内置工具（built-in tools）。**
   - 模型只常驻一小撮核心内置工具（Read/Write/Edit/Bash/Glob/Grep/Task/Skill/ToolSearch 等），需要生图、定时任务、记忆管理、浏览器等能力时按需加载对应 Skill。Skill 有自动模式（工具模型最多花 2 秒挑选）与 ToolSearch 工具检索机制，避免全量工具定义挤爆上下文。
4. **消息一致性靠「Thread State Ledger」规则书**
   - 历史上反复爆发「流式消息消失」「发新消息清空上一轮」「气泡动画浮入两次」等 P0/P2 事故（PM-011、PM-012、PM-364），根因是多个状态源互相覆盖、乐观消息 id 与服务器 id 切换导致列表重建。
   - 因此项目把规则写死在 `CLAUDE.md` 和 `shared/lib/threadStateLedger.ts`（参考规范 + 测试表），Go 桌面端、iOS、Android 各自移植同一套规则，并由 CI 的 **fences（护栏测试）** 强制保证不被破坏。详见 [Postmortems](Postmortems.md)。

## 3. 系统全景架构图

```
                         ┌───────────────────────────────────────────┐
                         │         外部编程 Agents (在 herdr 中)        │
                         │ Claude Code · Codex · pi · omp · agy · ... │
                         └─────────────────────┬─────────────────────┘
                                               │ Unix socket / Pipe / JSON-RPC 2.0
┌────────────────────────┐                     ▼              ┌─────────────────────┐
│  iPhone / iPad / Android│  LAN 直连 (:23019)  ┌──────────────────────────────┐      │ Alma Relay (Cloudflare│
│  SwiftUI / Compose      │◀─────────────────▶ │ Herdr / Herdr Core 守护进程   │      │ Workers + Durable Obj)│
└───────────┬────────────┘                    └──────────────▲───────────────┘      └──────────▲──────────┘
            │ E2E 加密 (配对码/密钥)                           │ socket RPC + 读 transcript      │ 密文转发 (无密钥)
            │ (直连优先，Relay 兜底)                            │ + 抓屏解析提示                  │
            ▼                                                 │                                 │
┌─────────────────────────────────────────────────────────────┴─────────────────────────────────┴─────────┐
│                         桌面原生应用  desktop-native/  (Go + MyGo, GPU 绘制)                                │
│   - 聊天/线程账本 (internal/ledger)、侧栏、模型选择器、设置窗口、快捷聊天、Gallery、Prompt Apps              │
│   - herdr 原生界面 (internal/herdr，屏幕文本黄金测试)、军团/看板/团队页面、系统托盘、原生更新 (internal/nupdate) │
│   - internal/sidecar：探测 23001 端口，attach 已有服务或拉起后端子进程                                        │
└───────────────────────┬───────────────────────────────────────────────────────────────────────────────────┘
                        │ HTTP REST (/api/*) + WebSocket (/ws/threads, /ws/settings, /ws/herdr, ...)
                        ▼  (localhost:23001+)
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                         Go 服务端  server-go/cmd/alma-server  (对外公开端口 23001)                         │
│   - 路由注册表 router.Registry：Go 实现的 220+ 包直接处理（threads、turns、providers、skills、memories、     │
│     herdr、cron、board、legion、lead、bot 脑、relay、iab 等）                                              │
│   - 未移植 / 主动 ErrDefer 的请求 → 反向代理 (internal/proxy，FlushInterval=-1，支持 WS Upgrade)             │
│   - Lazy Node：Node 不需要时甚至不启动；Go 独立回合直接在 Go 里跑 streamText                                │
└───────────────────────┬───────────────────────────────────────────────────────────────────────────────────┘
                        │ 反向代理 / /__alma_go/* 内部桥 (X-Alma-Go-Secret 鉴权)
                        ▼  (127.0.0.1:<私有端口>)
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                         Node 后端子进程  bin/server.mjs  (源码在 electron/)                                │
│   - 仍保留在 Node 的部分：插件宿主 (JS 插件加载/执行/hooks/provider)、ACP Agent 子进程会话管理、             │
│     部分工具执行与桥接回调 (/__alma_go/*)、DOCX/PDF 转换、本地 transformers.js 嵌入/Whisper 相关等            │
│   - 共享同一个 SQLite 数据库 (chat_threads.db, WAL 模式, BEGIN IMMEDIATE)                                  │
└───────────┬──────────────────────────────────────┬──────────────────────────────────────────────────────────┘
            │                                      │
            ▼                                      ▼
┌──────────────────────────┐         ┌────────────────────────────────────────────────┐
│  SQLite 本地数据库 + 文件  │         │  外部世界                                        │
│  ~/.local/share/alma     │         │  LLM API (OpenAI/Anthropic/Google/自定义…)       │
│  (mac: ~/Library/...)    │         │  MCP Servers (stdio/SSE/HTTP) · 外部 OAuth       │
└──────────────────────────┘         │  浏览器扩展 (WS 中继) · Telegram/Discord/飞书/微信 │
                                     └────────────────────────────────────────────────┘
```

## 4. 仓库目录地图

| 目录 | 语言/技术 | 职责与说明 |
| --- | --- | --- |
| **`desktop-native/`** | Go + MyGo | **桌面应用 + 浏览器 Web UI（WASM）**。`internal/app`（所有界面与交互）、`internal/sidecar`（后端拉起）、`internal/ledger`（消息账本）、`internal/herdr`（herdr 客户端与屏幕解析）、`internal/nupdate`（原生更新器，读 `latest*.yml` feed 上的 `product: alma-native` 标记）、`cmd/almapack`（打包工具）。`third_party/mygo` 是 vendored 的 UI 框架。`PARITY.md`、`PACKAGING.md` 是重要文档 |
| **`electron/`** | TypeScript (Node) | **后端逻辑大本营**（虽然目录名叫 electron）。`server.ts`（路由与生成主入口）、`database-sqlite.ts`（SQLite 建表与迁移）、`tools/`（内置工具）、`skills/`（技能管理器与 50+ 内置技能）、`plugins/`（插件系统）、`herdr/`（herdr 服务）、`lead/`、`legion/`、`board/`、`swarm/`、`team/`、`personal/`、`channels/`（各平台机器人）、`acp-*.ts`（ACP 协议集成）、`remote/`（SSH 远程）、`chrome-extension/`（浏览器扩展）。`main.ts`/`preload.ts` 为遗留死代码 |
| **`server-go/`** | Go (`CGO_ENABLED=0`) | **Go 版 `alma-server`**。`cmd/alma-server`（主入口）、`internal/`（220+ 业务包，是运行时实际干活的主力）、`ai/`（Go 版 Vercel AI SDK）、`contract/`（黑盒契约测试，同时测 Node 和 Go）、`PLAN.md`（数万行移植设计日志） |
| **`ios-native/`** | Swift 6 + SwiftUI | iOS / iPadOS 应用（XcodeGen `project.yml`），TestFlight 公测分发。消息规则参考实现 `Chat/ThreadLedger.swift` |
| **`android-native/`** | Kotlin + Jetpack Compose | Android 应用，独立版本线（如 `10.63`），直接发 APK |
| **`shared/`** | TypeScript / JSON | 多端共享契约：`lib/threadStateLedger.ts`（消息账本参考规范与测试）、`lib/relayE2E/`（E2E 加密客户端）、`lib/herdr/`（提示解析、终端解析）、`locales/`（`en`/`zh`/`ja`/`ru` 四语 JSON）、`themes/`（Base46 主题）、`types/`（API 类型） |
| **`relay-server/`** | Cloudflare Worker 配置 | `relay.alma.now` 的部署 pin 配置（引用 GitHub 开源包 `alma-relay` v1.9.0 tarball 并配置流窗口、区域路由、APNs/FCM/TURN 密钥与鉴权 secret） |
| **`website/`** | HTML + VitePress | 官网 `alma.now`（`index.html` + `build-website-zh.mjs` 生成中文页）与文档站 `alma.now/docs`（源码 `website/docs-src/`，含完整英文和中文文档）。`plugins/` 子目录是插件开发文档 |
| **`docs/`** | Markdown | 架构设计文档（不是用户文档）：`lead.md`、`legion.md`、`swarm.md`、`board.md`、`team-workspace-design.md`、`plugin-system-design.md`、`telegram-discord-design.md`、`support-bot-design.md`、`rearview-design.md` 等 |
| **`postmortem/`** | Markdown | **600+ 篇事故复盘报告**（编号 001–610+），改代码前必须先搜相关报告（见 [Postmortems](Postmortems.md)） |
| **`caltool/`、`haptictool/`、`simtool/`、`computer-use/`、`native/`** | Swift / ObjC / ObjC++ | macOS 原生辅助工具：日历、触控板震动、iOS 模拟器操控、桌面 Computer Use（见 [原生辅助工具](Native-Tools.md)） |
| **`scripts/`** | TypeScript / JS / MJS | 构建（`build-server.ts`、`build-tui.ts`）、vendor 下载、Chrome 商店打包、发布 feed 校验、postmortem 自动生成/检查、贡献者墙统计、E2E 测试 harness |
| **`bin/`** | Node CLI / TSX | `bin/alma`（Agent 用的核心 CLI 工具，直接入库跟踪）、`bin/tui/`（Ink 终端 UI 源码）；`server.mjs`、`tui.mjs`、`*.worker.js` 是构建产物不入库 |
| **`eval/`** | Node MJS / Python | 容器化编程基准评测工具（Terminal-Bench 2.1、DeepSWE、FrontierHarness），通过 ssh→docker exec 复用远程工作区架构 |
| **`status/`** | Cloudflare Worker | `status.alma.now` 服务状态监控页（每分钟探测 relay、更新 feed、文档站） |
| **`docker/`** | Dockerfile / Compose | `ghcr.io/yetone/alma-server` Linux 服务端容器镜像与 Compose 文件 |
| **`design-assets/`、`public/`** | 资源文件 | 加载动画素材、应用图标等 |

## 5. 核心技术栈与依赖

### 前端/客户端（`desktop-native/`）
- **MyGo**（`github.com/egoist/mygo v0.7.4`，vendored 在 `third_party/mygo`）：一个用 Go 编写、GPU 加速的自绘 UI 框架。Alma 对 vendored MyGo 打了不少补丁（如 Core Text 的 Unicode 换行规则、行内连字符换行等，见 `PARITY.md`）。
- WebSocket：`github.com/coder/websocket`。
- WebRTC（远程屏幕、浏览器 RTC）：`github.com/pion/webrtc/v4` 及 pion 全家桶。
- 内嵌 JS 引擎：`github.com/dop251/goja`（在 Go 侧跑部分脚本逻辑）。

### Node 后端（`electron/`）
- **HTTP / WS**：Express 5 + `ws`；
- **数据库**：`better-sqlite3` + Drizzle ORM（迁移在 `database-sqlite.ts` 的 `createTables()` 内通过幂等 `try { ALTER TABLE ... } catch {}` 加 `migrations` 表命名迁移完成，详见 [Node 后端核心](Server-Architecture.md#33--迁移机制的真实现状claudemd-过时表述纠正)）；
- **AI 接入**：Vercel AI SDK v5+（`ai` 包 + `@ai-sdk/openai`、`@ai-sdk/anthropic`、`@ai-sdk/google`、`@ai-sdk/deepseek`、`@ai-sdk/openai-compatible`、`@ai-sdk/azure` 等），外加 `@ai-sdk-tool/parser`（给不支持原生 function calling 的模型解析 XML 工具调用）；
- **Agent 外部协议**：`@modelcontextprotocol/sdk`（MCP）、`@mcpc-tech/acp-ai-provider` + `acpx`（ACP）；
- **沙箱与进程**：`node-pty`（PTY 终端）、`electron/bunSandbox.ts`（Bun 子进程 + 临时目录隔离执行 `run_script` 代码）；注：`package.json` 虽声明了 `@anthropic-ai/sandbox-runtime`，但当前 `electron/` 与 `server-go/` 源码中**未找到实际 import 调用**；
- **渠道 SDK**：`discord.js`、`@larksuiteoapi/node-sdk`、`lark-cli`（外部二进制）、`@botiverse/raft-sdk`、`imapflow` + `nodemailer`（邮件）；
- **语音/ML**：`@fugood/whisper.node`（本地 Whisper 听写）、`@huggingface/transformers`（本地 embeddings/模型）、`sqlite-vec`（向量检索扩展）。

### Go 服务端（`server-go/`）
- 纯 Go SQLite：`github.com/ncruces/go-sqlite3`（编译为 WASM 在 Go 内运行，免 CGO 交叉编译烦恼，共享 Node 的 WAL 文件）；
- WebSocket：`coder/websocket`；PTY（内置终端）：`creack/pty`；WebRTC：`pion`；邮件：`emersion/go-imap/v2` + `go-smtp`；中文分词：`jieba`（`internal/jieba`）。

## 6. 数据存放在哪里？（Local-First 落地位置）

| 平台 | 默认数据目录 |
| --- | --- |
| macOS | `~/Library/Application Support/alma/`（部分配置如 `personal`、`cloud-sync.json` 在 `~/.config/alma/`） |
| Windows | `%APPDATA%\alma\`（或打包时指定配置；插件目录文档亦记为 `%APPDATA%/Alma/plugins/`，实际解析见 `electron/tools/appDirs.ts` 与各平台规则） |
| Linux（桌面） | `~/.config/alma/`（配置）与 XDG data 目录 |
| Linux（独立 `alma-server`） | **`~/.local/share/alma`**（可用 `--data-dir` 或环境变量 `ALMA_DATA_DIR` 覆盖） |

关键数据内容：
- **SQLite 数据库**：`chat_threads.db`（存线程、消息、provider 配置、settings、映射、任务、插件设置等）；向量检索表配合 `sqlite-vec`；
- **API Key 与敏感凭证**：入库时用 AES-256-GCM 加密（`electron/headless/safe-storage.ts`，密文带 `"\0an1"` 前缀，并兼容读取旧 Electron safeStorage 密文）。安全存储密钥 `ALMA_SAFE_STORAGE_KEY` 放在操作系统钥匙串 Keychain / Credential Manager 中（详见 [Node 后端与服务端](Server-Architecture.md)）；
- **Skills / Plugins**：用户技能在个人 skills 目录（如 `~/.config/alma/skills` 及项目 `.agents/skills` 等），插件放在 `<data>/plugins/`；
- **内置工具链**：包内 `resources/` 下自带 `node` 运行时、bun、uv、rtk、lark-cli、skills、`alma` CLI，用户开箱无需自己装 Node 环境。

## 7. 功能使用入口速查（新手第一次用）

1. **配模型**：设置（`Cmd/Ctrl+,`）→ 服务商 → 添加服务商（OpenAI/Anthropic/Google 等填 API Key，或订阅登录 Codex/Claude/Cursor）。模型选择器里显示为 `providerId:modelId`（界面常显示 `ProviderName:ModelName`）。
2. **设工具模型（Tool Model，非常重要）**：设置 → 通用 → 工具模型。选一个**快且便宜不带思考**的小模型（推荐 `gpt-4o-mini`、`claude-haiku-4-5`、`gemini-2.5-flash`）。它负责自动挑工具/技能（最多等 2 秒）、记忆改写检索（1.5 秒上限）、Bash 风险评估（10 秒上限）、生成对话标题等；不配或配太慢会让每条回复都白等或退回询问。
3. **连接编程 Agent（herdr）**：安装 herdr 后，侧边栏顶部切到 **Agent（`Cmd+Shift+A`）**，直接新建工作区选文件夹启动 Claude Code 等；Alma 也能帮你一键安装 Herdr Core 和 Agent。
4. **配手机**：电脑 设置 → 远程访问 → 开开关扫码（详见 [移动端与远程访问](Mobile-and-Remote.md)）。
5. **用你自己的浏览器**：设置 → 浏览器扩展（详见 [浏览器自动化](Browser-Automation.md)）。

## 相关页面
- [本地运行与开发环境](Build-Test-Release.md#1-环境要求与首次构建)
- [规则与贡献指南](Contributing-and-Governance.md)
