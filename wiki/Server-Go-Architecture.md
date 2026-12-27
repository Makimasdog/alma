# Go 服务端（server-go）与 Strangler 架构

> 这是理解当前 Alma 后端最重要的一页。**很多人看到 `electron/` 目录就以为后端是纯 Node 服务——这只对了一半。** 目前桌面安装包和官方 `alma-server` 默认运行的是 **Go 版 `alma-server` 在前 + Node 子进程在后** 的混合架构。

## 1. 为什么是两个后端？历史与现状

| 时间/阶段 | 架构 |
| --- | --- |
| 早期 | Electron 主进程 + React 渲染层；后端代码放在 `electron/` 里跑在 Electron main 中 |
| Electron UI 退役后（0.4.491，2026-11-07 起） | React UI 删除，桌面端换成 `desktop-native/`（Go + MyGo）；后端仍以 `ALMA_HEADLESS=1` 打包成 `bin/server.mjs`（Node 进程），作为 sidecar 运行 |
| Go 后端重写（`server-go/`，2026-11-08 启动） | 先把最常用的库（Vercel AI SDK）移植到 Go，再逐步把路由组搬进 `server-go/internal/`。如今 Go 服务器默认占住对外端口，自己服务已移植的 200+ 组路由，未移植或主动 defer 的请求才转发给背后的 Node 子进程 |

目录关系速记：

- **`electron/`**：Node/TypeScript 后端源码（路由、插件宿主、ACP 子进程管理、部分工具与遗留桥接），`pnpm build:server` 产出 `bin/server.mjs`。
- **`server-go/`**：独立 Go module `github.com/yetone/alma/server-go`（`go 1.26`，`CGO_ENABLED=0`），SQLite 通过纯 Go/WASM 驱动 `github.com/ncruces/go-sqlite3` 访问，不依赖 CGO。
- **`desktop-native/internal/sidecar/`**：桌面 App 用来拉起后端的模块。包内目录布局（`BundleDir`）为：
  ```
  Contents/Resources/alma-server/   (macOS；Windows/Linux 在可执行文件旁的 alma-server/)
  ├── runtime/node[.exe]            Node 运行时（原生模块按它编译）
  ├── lib/server.mjs                esbuild 打包的 Node 后端
  ├── lib/node_modules              外部化原生模块（better-sqlite3、node-pty 等）
  ├── go/alma-server[.exe]          Go 版前端服务器（默认入口！）
  └── resources/                    Web UI、内置技能、alma CLI、bun/uv/rtk/lark-cli 等
  ```
  若杀软误删了 `go/alma-server` 或更新中断导致它缺失（`Launch.GoMissing`），桌面端会回退直接用 Node 启动后端。

## 2. Strangler（绞杀者）模式如何工作

![Go 前置服务器与 Node 子进程协作架构](assets/architecture-go-node-strangler.png)

> 图：Strangler 模式下客户端请求的主路径（① 进入 Go router → ② Go 已移植路由组直接处理 / ③ 未命中转反向代理 → ④ 反代或 Lazy Node 拉起 Node 子进程处理；虚线表示 Node 内部桥回调与广播合并）。（可编辑矢量原图：[Go 前置服务器与 Node 子进程协作架构 SVG](assets/architecture-go-node-strangler.svg)。由 nature-figure 矢量示意图规范绘制，白底活字、组件独立分组。）

`server-go/cmd/alma-server` 是入口二进制：

1. **命令行分发**：它拥有与 `electron/headless/server-entry.ts` 相同的命令行接口。
   - `serve`（默认，不带子命令）：启动 Go 服务器占公网端口，Node 子进程监听私有 loopback 端口（`ALMA_LISTEN_PORT`）。
   - 其他命令（`pair`、`unpair`、`status`、`chat`、`update`、`help`、`version` 以及参数解析错误）：原样 `execNode` 交给 Node CLI 处理。
2. **关键环境变量**：
   | 变量 | 作用 |
   | --- | --- |
   | `ALMA_PORT` | 对外公开端口（默认 23001；普通模式被占时自动上移最多 100 个端口，`--daemon` 模式严格绑定并 3s 重试） |
   | `ALMA_DATA_DIR` | 数据目录（SQLite、配置、日志等） |
   | `ALMA_NODE_SERVER` | Node `server.mjs` 的路径（默认找二进制旁的 `lib/server.mjs` 或当前目录 `bin/server.mjs`） |
   | `ALMA_NODE_BIN` | node 可执行文件（默认 PATH 上的 `node`，打包环境指向内置 `runtime/node`） |
   | `ALMA_NODE_PORT` | 固定 Node 私有端口（默认随机） |
   | `ALMA_GO_ROUTES` | **路由组开关**：`all`（默认，所有 Go 已实现组）、`off`（纯反向代理，全给 Node）、白名单如 `settings,health`、排除列表如 `-settings` |
   | `ALMA_GO_LAZY_NODE` | 懒启动 Node（G19，默认开启；`0` 关闭） |
3. **版本注入**：打包时通过 `-ldflags -X main.buildVersion=<version>` 注入（`desktop-native/cmd/almapack/gs1_goserver.go`、`scripts/build-server-package.ts`）。Go 服务器在 Node 还没启动时也能凭 `server.mjs` banner 里的 `// alma-version: x.y.z` 回答 `/api/update/status`。

## 3. 路由注册、匹配与「随时退回 Node」

核心包：`server-go/internal/router`、`server-go/internal/httpx`、`server-go/internal/jsonx`。

- **注册中心**：`router.Registry` 模仿 Express 路由语义——大小写不敏感、允许可选尾斜杠、`GET` 自动兼 `HEAD`、支持 `:param` 与 `{*wildcard}`。
  - `Handle(method, path, group, wantBody, h)` 注册 HTTP；`HandleWS` 注册 WebSocket。
  - 组名（`group`）用于 `ALMA_GO_ROUTES` 按组启停。
- **Defer 机制（最重要的安全阀）**：Go handler 在**还没向客户端写任何字节**之前，可以返回 `httpx.ErrDefer`，请求就会原样转给 Node 处理。
  - 若 `wantBody = true`，请求体已被缓存，可以重放给 Node，不会因 body 读完而丢失。
  - `PLAN.md` 的原话：**"Deferring is always safe. Guessing is not."（退回 Node 永远安全，瞎猜实现才危险。）**
- **Express 兼容细节**：`httpx.Send` 复刻 Express 响应头（`X-Powered-By`、弱 ETag、304、`ACAO` 头等历史行为，安全 Origin 检查另见 `originguard`）；`jsonx` 复刻 JS 的 JSON 属性顺序、数字格式化、字符串转义、`Number()`/`String()` 强制转换规则，确保契约测试逐字节对得上。
- **代理转发**（`internal/proxy`）：基于 `httputil.ReverseProxy`，`FlushInterval: -1` 保证 SSE/分块流即时下发；WebSocket Upgrade 直接拼接隧道；保留 `Host` 和 `X-Forwarded-*`；剥离内部头 `X-Alma-Go-Secret`；对未在 Go 注册的路由自动 `proxy.Proxy.Demand`（记录理由 `proxy METHOD /route`）并唤醒 Node。

## 4. Node 子进程生命周期与「懒启动（Lazy Node）」

### 子进程看护（`server-go/internal/nodechild`）
Go 服务器作为父进程负责拉起并看护 Node：
- **stdin 管道看门狗**：Go 持有管道写端，Go 一死管道关闭，Node（`ALMA_STDIN_WATCHDOG=1`）检测到 stdin EOF 自行退出；Linux 上再加 `Pdeathsig`（避免杀软误报 Node `--import` 参数而改用管道方案）。
- **退出与重启**：独立进程组，SIGTERM 后宽限期再 SIGKILL；崩溃按 **0.5s → 30s** 指数退避重启（稳定运行 60s 后重置退避）。
- **就绪探针**：轮询 Node 的 `/api/health` 返回 200 才算就绪；调用方最多等 30 秒，超时返回 503。
- **自更新重启**：通过约定退出码 `nodechild.ErrRelaunch` / `RelaunchExitCode` 让 Node 通知 Go 重新拉起。

### Lazy Node（G19/G23/G24）：能不开 Node 就不开 Node
`server-go/internal/server/lazy.go` 与 `lazyidle.go` 实现了**按需唤醒 Node**：
- 后端启动时**默认不拉起 Node 子进程**，直到出现真实需求（`nodechild.Demand`）：
  - 有未恢复的生成、需要启动时恢复的 channel bot / relay / team / cron / personal 状态；
  - 收到 Node 内存态相关的 bridge 调用，或代理未命中/Go `ErrDefer`；
  - 客户端连上必须由 Node 处理的 WebSocket（如特定场景下的 `/ws/settings`、`/ws/iab-host`）。
  - 首次唤醒会在日志打 `[GoLazy] wake <reason>`（`ALMA_GO_LAZY_TRACE=1` 可看每次唤醒理由）。
- **Go 独立回合（G24，`idleTurnEnabled` 默认开）**：当 Node 空闲时，Go 的 `wshub` 独自承接 `/ws/threads`，普通 `generate_response` 直接在 Go 里跑完整流式回合（`turns` 包），全程不唤醒 Node（`nodebridge.TurnBeginInGo`）。
  - 关闭开关：`ALMA_GO_TURN_BEGIN=0`、`ALMA_GO_IDLE_TURN=0`。
- **仍然离不开 Node 的能力**（保留在 Node 的原因）：
  - **插件系统**：插件 JS 代码运行在 Node 的插件宿主里（工具、钩子、provider）；
  - **ACP 外部 Agent 子进程**：ACP session 进程管理仍在 Node；
  - **本地 ML 推理**：transformers.js 嵌入、本地 TTS/STT（whisper/sherpa）；
  - **文档转换与桌面专属**：DOCX/PDF 转换、部分屏幕捕获/computer-use、可见浏览器面板、系统桌面通知。

## 5. Go 与 Node 双向桥接（Go Bridge）

两边需要协作时，走带密钥的内部回环接口 **`/__alma_go/*`**：

- **鉴权**：每次启动 Go 生成随机 `ALMA_GO_BRIDGE_SECRET`，请求头带 `X-Alma-Go-Secret`；Node 启动读到后立刻从自己的 `process.env` 里删掉（防泄漏给子进程/工具命令）。外部请求访问 `/__alma_go/*` 一律 404（Node 端 `electron/headless/go-gates.ts` 还会在无 secret 时丢弃继承来的 `ALMA_GO_*` 环境变量，防止独立启动的 Node 误判自己有 Go 前置）。

### 5.1 Go → Node：Node 保留的内脏（`/__alma_go/<feature>`）
- Go 侧客户端：`server-go/internal/nodebridge`。
- Node 侧注册：`electron/server.ts` 的 `setupGoBridgeRoutes()` 及约 30 个 `electron/go-*-bridge.ts`（如 `go-turn-bridge.ts`、`go-b33-bridge.ts` … `go-b98-bridge.ts`、`go-completions-bridge.ts`、`go-tool-analysis.ts`、`go-skill-analysis.ts` 等）。
- 典型例子：
  - `/__alma_go/turn/prepare|tool|finish|...`（`go-turn-bridge.ts`）：Go 跑流式循环时，让 Node 做工具执行前后的准备、钩子、审批与持久化收尾；`prepare` 也可回答 `node`，把整回合退回 Node 执行。
  - `go-b33-bridge.ts`：Node 内存里的 `hooksManager` 配置（Go 负责写 `hooks.json` 文件，内存生效回调 Node）、bun 路径解析、herdr hub 状态查询。
- **凭证安全**：provider 配置传给 Go 时只发白名单非密钥字段；Go 需要 API key 时自己从共享 SQLite 读取，Node 不通过桥接明文转发全部密钥（`ALMA_SAFE_STORAGE_KEY` 由 Go 从 OS 凭据库读出后仅注入 Node 子进程环境变量）。

### 5.2 Node → Go：反向同步与广播
Node 处理请求时如果产生了 Go 才知道的状态或需要广播给 Go 管的客户端，会主动回调 Go 的内部路径，例如 `nodebridge.SyncBroadcastPath`、`PluginSetPath`、`systemProxyPath`、`herdrStatePath`、`mcpclient.BridgePath` 等。

## 6. SQLite 共享、Schema 与 WebSocket 广播一致性

Go 和 Node **共用同一个 SQLite 数据库文件（`chat_threads.db`）**，靠 WAL 模式与事务纪律保证安全。

### 6.1 连接与事务纪律（`server-go/internal/store/store.go`）
- DSN 关键参数：`_pragma=busy_timeout(5000)&_pragma=journal_mode(WAL)&_pragma=synchronous(NORMAL)&_txlock=immediate`。
  - `_txlock=immediate` 让 Go 的 `BeginTx` 变成 **`BEGIN IMMEDIATE`**，防止「读-改-写」升级写锁死锁；
  - `busy_timeout` 5 秒与 Node 保持一致。
- **铁律**：
  1. Node 运行期间，Go **不做 schema 迁移**（避免两边同时改表结构）；
  2. 每个路由组/资源的写操作归属单一进程（要么全 Go 写，要么全 Node 写）；
  3. 所有读-改-写放在单个 immediate 事务里；
  4. 路径替换（retry/edit）必须单事务原子完成（CLAUDE.md 规则 9）。

### 6.2 Schema 镜像（`internal/schema` 与 `internal/startup`）
- `internal/schema` 逐行复刻 Node `DatabaseService.createTables()` / 迁移 DDL（表定义 `tables.go`、迁移 `migrations.go`）。
- 无法精确复刻的 JS 数据迁移记入 `Result.Pending` 留给 Node 执行。
- 一致性通过 golden 工具保证：`server-go/cmd/alma-schema` + `scripts/schema-golden.sh` / `startup-golden.sh` 比对 Node 建库结果与 Go 建库结果。

### 6.3 WebSocket 聚合（`internal/wshub` 与 `internal/smallws`）
客户端连在 Go 服务器上，但广播可能来自 Go，也可能来自 Node：
- `wshub.Channel` 维护一条到 Node 同路径 WS 的 upstream 连接，把 Node 的广播 fan-out 给所有连在 Go 上的客户端，再与 Go 自己的 `Channel.Broadcast` 合并。
- **per-client 状态场景**：如果 Node 会给不同客户端发不同内容（如 `/ws/threads` 的增量帧），则使用 per-client upstream，或者像 `/ws/threads` 那样 **Go 直接终结客户端 socket**，再通过一条桥接 socket 与 Node 通信，Node 用 `{"type":"__alma_go", ...}` 信封给 Go 传递针对单个客户端的 open/message/close 指令。
- 慢客户端队列满（1024 条）直接丢弃防阻塞；upstream 重连后触发 `OnUpstreamReconnect` 补发状态；Node 空闲时可被「停车」（park，`g239_park_idle.go` / `g240`）。

## 7. Go 版 AI SDK（`server-go/ai`）

`server-go/ai` 是对 Vercel AI SDK 核心子集的独立 Go 实现，覆盖：
- `LanguageModel` 接口、`streamText` / `generateText`、多步工具调用循环（`tool.go`）、UIMessage 与 parts 转换（`convert_to_model_messages.go`、`to_response_messages.go`）、SSE UI message stream（`sse.go`、`to_ui_message_stream.go`、`process_ui_message_stream.go`）、重试（`retry.go`）与中间件（`middleware.go`）。
- Provider 子包：`ai/anthropic`、`ai/openai`、`ai/azure`、`ai/google`、`ai/deepseek`、`ai/openaicompat`、`ai/openrouter`、`ai/copilot`、`ai/acp` 等。
- **对拍测试**：测试样本在 `ai/testdata/{cases,gen,golden}`——用真实 TS AI SDK 跑出来的结果录成 golden JSON，再用 `mockllm`（确定性假 LLM HTTP 服务，支持 OpenAI/Anthropic/Google 三种 API 协议与流式/工具/reasoning）喂给 Go 实现逐字段对拍。能力清单与未覆盖项记录在 `server-go/ai/USAGE.md`。
- **无函数调用模型（Hermes 格式）**：`server-go/internal/hermes` 移植了 `@ai-sdk-tool/parser` 的 XML 工具调用流解析、系统提示拼接、参数强制转换；少数特殊 schema 仍退回 Node（开关 `ALMA_NODE_HERMES=1`）。

## 8. 黑盒契约测试：保证 Go 与 Node 行为一致

这是整个 Go 移植能高速推进而不翻车的基础设施（`server-go/contract/`）：

- **黑盒原则**：测试文件 `ct_<group>_test.go`（build tag `contract`）**只通过 HTTP 和 WebSocket 访问 `ALMA_CT_URL`**，绝不 import 任何服务端内部包。因此同一套测试可以原封不动地判 Node，也可以判 Go。
- **覆盖规模**：约 450+ 个契约测试文件，覆盖 `ROUTES.md` 中 850+ 条路由的 **88% 左右**（具体实时数字以 `server-go/contract/ROUTES.md` 为准）。`ROUTES.md` 由 `server-go/scripts/routes.sh` 从 `electron/**/*.ts` 自动扫描生成（`--check` 可检查是否过期）。
- **测试内声明**：用注释 `// route: METHOD /path` 和 `// route: WS /ws/path` 标记本条用例覆盖哪条路由，供覆盖率统计。
- **三种对拍模式**：
  ```bash
  server-go/scripts/contract.sh node       # 只起 Node 服务跑契约（定义行为基线）
  server-go/scripts/contract.sh go         # 起 Go 服务（后挂 Node）跑契约
  server-go/scripts/contract.sh go-proxy   # ALMA_GO_ROUTES=off 纯反代模式跑契约
  ```
  脚本会在临时 HOME / `ALMA_DATA_DIR` 与独立端口（默认 23671）启动沙箱服务，增量缓存编译在 `~/.cache/alma-ct`（`E2E_REBUILD=1` 强制重编），`TZ=Asia/Shanghai` 保证时间相关 golden 稳定。
- **行为铁律**：契约测试必须先在 Node 上通过；如果测出 Node 本身的 bug，**不准改测试期望**，而是按当前实际行为断言并加注释 `// NODE-BUG: ...` 记录。
- `server-go/PLAN.md` 是接近 3 万行的完整设计/迭代日志（`B<n>`、`G<n>` 系列设计记录，最新编号已到 G470+），想深入某次架构决策可以在里面检索。

## 9. 如何给 server-go 加一个新功能/迁移一个路由组

按 `PLAN.md` 的 Porting recipe：
1. 先在 `contract/ct_<group>_test.go` 写契约测试，跑 `contract.sh node` 确认在 Node 上绿；
2. 在 `server-go/internal/<group>/` 实现 handler（逐行对照 TS 源码并注释出处），未实现的子分支 `return httpx.ErrDefer` 交回 Node；
3. 若涉及 Node 内存态或插件钩子，通过 `nodebridge` 调 Node 的 `/__alma_go/...`；
4. 在 `internal/server/server.go` 的 `New` 中注册该组；
5. 跑通 `go test ./internal/...`、单测、`contract.sh go` 和 `contract.sh go-proxy`，并确认 `go vet` 干净；
6. 确认 `ALMA_GO_ROUTES=-<group>` 回退开关有效。

Go 代码风格约定：**一律用 `any`，不用 `interface{}`**。

## 相关页面
- [Node 后端与服务端架构](Server-Architecture.md) — Express 服务、REST/WS 路由、数据库与生成流程
- [构建、测试与发布](Build-Test-Release.md) — 打包布局、CI 任务与测试体系
