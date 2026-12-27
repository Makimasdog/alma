# herdr 集成

Alma 的第一个身份是 **[herdr](https://herdr.dev) 的图形客户端（GUI Client）**，覆盖 macOS、Windows、Linux、iPhone 和 Android。本页讲清 Alma 如何连接 herdr、如何发现并控制外部编程智能体、如何把终端会话变成可读的聊天，以及如何跨电脑管理 Agent。

## 1. 核心概念：herdr 与 Herdr Core

herdr 是编程智能体运行的终端多路复用/守护层：Claude Code、Codex、pi 等智能体跑在它的 pane（面板）里，按 workspace（工作区）和 tab（标签页）组织，**关掉 Alma 窗口也不会中断运行**。

仓库代码同时支持两代 herdr 后端：

| 后端 | 通信方式 | 特点与代码位置 |
| --- | --- | --- |
| 旧版 **herdr**（herdr TUI） | JSON-lines over Unix socket / Windows 命名管道，每行 `{id, method, params}` | `electron/herdr/client.ts`（`HerdrClient`）。每次 RPC 新建连接发一行读一行；`subscribe()` 订阅 `TOPOLOGY_EVENTS` |
| **Herdr Core**（`herdr-core`，Herdr.app 使用的守护进程） | JSON-RPC 2.0，握手 hello 后支持二进制帧 | `electron/herdr/core-client.ts`（`HerdrCoreClient`）、`core-source.ts`（`HerdrCoreSource`）。Core 的 ID 统一加 `hc:` 前缀（`core-ids.ts`） |

- `electron/herdr/hub.ts` 的 **`HerdrHub`** 同时持有两个来源的快照，任一在线即整体 `online`，把 Core 的 spaces/tabs/splits 文档（`core-snapshot.ts`）转换成统一的快照形态合并展示。
- 事件去抖刷新（80ms）+ 空闲轮询（默认 2s，空闲时放宽到 10s），仅标题 spinner 变化时延迟 1s（`SPINNER_TITLE_MS`）以减少无效刷新。
- 对外暴露：REST `/api/herdr/*`、拓扑 WebSocket `/ws/herdr`、聊天分页与实时流 `/api/herdr/chat` + `/ws/herdr/chat`、终端屏幕推送 `/ws/herdr/screen`。
- **迁移**：`electron/herdr/migrate.ts` 支持把 herdr TUI 中的聊天一键迁到 Herdr Core（“全部移到 Herdr Core”），也可迁回（“全部移到 herdr TUI…”）。正在工作、等待用户回答或有后台任务的会话会留到最后再迁。

## 2. 支持的外部编程智能体

`electron/herdr/installed-agents.ts` 的 `HERDR_AGENT_KINDS`（与 `launch.ts` 的 `LAUNCH_AGENTS`、`task.ts` 的 `TaskAgent` 一致）共 **10 种**：

`claude`（Claude Code）、`codex`（OpenAI Codex）、`pi`、`omp`（oh-my-pi）、`amp`（Amp）、`opencode`（OpenCode）、`devin`（Devin）、`hermes`（Hermes）、`agy`（Antigravity）、`grok`（Grok Build）。

- **一键安装配方**：`electron/herdr/agent-setup.ts` 的 `AGENT_RECIPES` 支持自动安装 `claude`、`codex`、`opencode`、`amp`、`agy`（使用官方独立安装脚本，不要求先装 Node/npm），默认 `DEFAULT_AGENT = 'claude'`。
- **模型与推理强度切换**：`electron/herdr/agent-models.ts` 支持 claude（`/model`）、codex（读 `$CODEX_HOME/models_cache.json`）、pi（`pi --list-models`）、omp（`omp models --json`）、agy（`agy models`）、grok（`~/.grok/models_cache.json`）。
- **多账号并存**（Claude Code / Codex）：在 设置 → 通用 → 智能体账号 添加账号，每个账号有独立配置目录（也识别用户已有的 `~/.claude-*`、`~/.codex-*`），会话始终绑定创建时的账号，重启/归档恢复不串号。
- **权限模式**：`electron/herdr/permission-mode.ts` 负责全局/会话级权限参数映射（如 Claude 的跳过权限参数、Codex 的 `-c` 配置等），支持 claude/codex/agy/pi/omp/opencode/grok 等。

## 3. Socket 发现

Alma 按 herdr 自身规则定位 socket（`client.ts` 的 `herdrSocketPath` / `herdrSocketCandidates`）：

1. 环境变量 `HERDR_SOCKET_PATH` 或 `HERDR_SOCKET`；
2. 指定会话时：`<config>/herdr/sessions/<名称>/herdr.sock`（`HERDR_SESSION`）；
3. 默认会话：`<config>/herdr/herdr.sock`。

其中 `<config>` 依次为 `XDG_CONFIG_HOME`、Windows 的 `%APPDATA%`、其他平台的 `~/.config`。Windows 上映射为命名管道 `\\.\pipe\<socket>`。Alma 同时读取**登录 Shell 的环境变量**，保证从 Dock / 开始菜单启动也能找到终端里启动的 herdr。

Herdr Core 的 socket 查找见 `herdrCoreSocketCandidates()`（`HC_SOCKET`、`config.toml` 的 socket、`$XDG_RUNTIME_DIR/herdr-core`、Windows `\\.\pipe\herdr-core-<user>-<session>.sock` 等）。

## 4. 启动与发送任务（不经 Alma 的 PTY）

**Alma 自己不为 herdr 创建 `node-pty`**——终端和 PTY 归 herdr 管。`electron/herdr/launch.ts`（`HerdrLaunches`）通过 socket RPC 启动 Agent：

1. `tab.create` 创建工作区标签页（可带 `worktree: { progress: id }` 自动建 Git worktree）；
2. `agent.start { name, kind, pane_id, args?, permission_mode? }` 启动 Agent（shell 未就绪时重试最多 60 次 × 500ms；herdr 不支持 `agent.start` 时退化为 `pane.send_text` + 回车）；
3. 对 `agy` 会先 `pane.read` 检查是否弹出 trust 对话框（`shared/lib/herdr/prompt.ts`），遇到信任确认则暂停发送并返回 `AGENT_ASKS_FIRST`，防止把 prompt 打进信任确认框；
4. `agent.prompt { target, text }` 发送任务；不支持时用 bracketed paste（`\x1b[200~…\x1b[201~`）+ `pane.send_keys enter` 兜底。

`electron/herdr/task.ts` 的 `sendTask()` 是 `alma herdr new/send` 的底层：目标 chat 空闲则续聊，否则新开 tab/agent。手机端发起的启动同样走这套逻辑（Go 侧 `server-go/internal/herdr/launch.go`）。

## 5. 状态与对话的三层信息源

侧边栏把 Agent 分为 **需要输入（blocked）**、**工作中（working）**、**已完成/空闲（done/idle）**，其中 blocked 优先级最高（`hub.ts` 的 `rollUp()`）。判断依据来自三层：

### 5.1 herdr 自身状态
快照中的 `agent_status`、`agent_session`、`terminal_title`（依赖 agent 的 hooks 或终端标题变化）。

### 5.2 Transcript（会话记录）读取
`electron/herdr/transcript.ts`（约 4600 行）`HerdrTranscript` 把各 Agent 落盘的会话文件解析成统一的 `HerdrChatItem[]`（user / assistant / thinking / tool / notice / recap / teammate）：

| Agent | 会话来源 | 代码 |
| --- | --- | --- |
| Claude Code | `<config>/projects/<folder>/<sessionId>.jsonl`（识别 `CLAUDE_CONFIG_DIR`、多账号目录） | `transcript.ts`、`claude-session.ts` |
| Codex | rollout JSONL | `codex-session.ts`、`transcript.ts` |
| pi / omp | `~/.pi/agent/sessions`、`~/.omp/agent/sessions` | `pi-session.ts` |
| Antigravity (agy) | 会话文件与索引；加密会话用 presence lock + 可读记录兜底 | `agy-session.ts`、`agy-history.ts`、`agy-index.ts` |
| OpenCode | 读取 `~/.local/share/opencode/opencode.db`（SQLite）并转写 | `opencode-history.ts` |
| Grok Build | `~/.grok/sessions/<encoded-cwd>/<session>/chat_history.jsonl` | `grok-history.ts` |

其他未适配 transcript 的 Agent 直接显示为**实时终端**视图。

`electron/herdr/core-status.ts` 的 `claudeTurn` / `codexTurn` / `piTurn` / `agyTurn`（`TURN_READERS`）还会在 Herdr Core 不报告状态（如 Windows 上某些场景）或 Agent 未装 hooks 时兜底推断 turn 是否结束。

### 5.3 终端屏幕抓取与 TUI 提示解析（Screen Parsing）
“等待人回答”（权限确认、选择题、信任目录）通常**不会写进 transcript**，必须读屏幕：

- **抓屏流**：`electron/herdr/screen.ts` 的 `HerdrScreenStream` 每 280ms 调用 `pane.read {source:'visible', format:'ansi', cursor:true}`，定期读 `pane.layout` 获取行列数，仅在内容变化时通过 `/ws/herdr/screen` 推给客户端。手机端可发送尺寸调整请求并释放回自动尺寸。
- **提示识别**：
  - `electron/herdr/prompt.ts`：`permissionPrompt(screen)`（识别 Claude “Do you want to proceed?”、omp approval 等，供 APNs 推送的 Allow/Deny 快捷按钮使用）、`trustPrompt()`、`shellQuestion()`、`commandNotFound()` 等。
  - `electron/herdr/core-status.ts`：`waitsOnPerson(screen)` 先用 `blankHcNotes` 抹掉 `<hc>…</hc>` 引用块，避免把屏幕里回显的其他 Agent 选项误判为当前弹窗。
  - `shared/lib/herdr/prompt.ts`：`parsePrompt(screen)` 解析编号选项、多选 `[✔]`、Submit/Next、光标位置与上下文；`answerSteps` 把用户点选转换成按键序列。
  - 终端宽度、宽字符（CJK）、ANSI SGR 解析：`shared/lib/herdr/terminal.ts`。
- **回答接口**：`POST /api/herdr/answer` 读当前 pane → `parsePrompt` → 生成按键/文本步骤 → `pane.send_keys` / `pane.send_text`（每步间隔约 150ms）。RPC 方法有白名单 `ALLOWED_METHODS` 限制。

### 桌面原生端的镜像实现
`desktop-native/internal/herdr/` 是上述解析逻辑的 Go 版/客户端实现：`prompt.go`（以及 `prompt_agyapproval.go`、`prompt_ompapproval.go`、`prompt_grok.go` 等）、`terminal.go`、`chat.go`、`screen_live.go`。
黄金测试样本位于 `desktop-native/internal/herdr/testdata/`（`agy-screens/`、`permission-screens/`、`omp-approval-screens/`、`ask-screens/` 等，覆盖 CJK 窄屏、heredoc 全屏、配额上限弹窗等真实抓屏文本）。

## 6. 工作区、Worktree 与资源管理

- **Worktree 隔离**：工作区开启“新对话使用独立的 Worktree”后，新会话在独立分支与目录工作。若项目文件夹是多个仓库的父目录（如 `api` + `web`），会同时给每个子仓库创建同名分支的 worktree，并复制 `AGENTS.md` 等文件。
- **智能休眠**：`electron/herdr/sleep.ts` 让长期空闲的 Agent 释放终端/进程内存，用户再发消息时自动唤醒并 resume 原会话；归档逻辑见 `archive.ts`。
- **防休眠**：Agent 工作时阻止系统因闲置睡眠（macOS/Windows/Linux），但不阻止合盖睡眠或关屏。开关在 设置 → 通用 → 智能体工作时保持电脑唤醒。
- **Rewind / 回退分叉**：`electron/herdr/rewind.ts`（Claude 切 session、Codex rollout 截断、pi/omp fork）；代码检查点见 `checkpoints.ts`。
- **自动推进与监视**：`keep-going.ts` 识别 `/goal`、`/loop`、cron 等自主循环任务；`watch.ts`（`HerdrTaskWatches`）供 Personal Agent 监视委派给 herdr 的任务，并在网络中断时自动发送“继续”重试（`HerdrTransportRetries`）；`subagents-active.ts` 检测各 Agent 的子代理活跃状态。
- **托管技能注入**：`electron/herdr/send-skill.ts`（`installManagedSkill`）把 `alma-lead`、`alma-legion`、`alma-swarm`、`alma-send-file` 等技能写入外部 Agent 的 skills 目录，并避开与 Antigravity 自带 `/swarm` 的冲突。

## 7. 多电脑与远程 herdr

### 7.1 另一台安装了 Alma 的电脑（Herdr Remote）
在“添加电脑…”里粘贴对方 **设置 → 远程访问** 的配对链接即可。

- 服务端：`electron/herdr-remote/index.ts`（`HostTunnel`）在本桌面 API server 上暴露 `/api/herdr-remote/<token>/<host>/...`（以及 `/api/alma-remote/<token>/<host>/...` 用于远程聊天驱动对方完整 Alma API）。token 每次启动随机生成，只给本机窗口，防止配对的手机借道跳转。
- 隧道：`electron/herdr-remote/tunnel.ts` 优先**局域网直连**（`/__alma_lan__` 探测候选，亦尝试 Tailscale `100.64/10` 等虚拟网段），失败回退到 **E2E 加密的 Alma Relay**；两条路径都使用配对码做 E2E 握手。
- 原生桌面镜像：`desktop-native/internal/herdr/remote_*.go`（`RemotePrefix = "/api/herdr-remote/"`、`ChatPrefix = "/api/alma-remote/"`）。
- 手机端同样能看远程电脑上的 herdr Agent、远程屏幕（JPEG 帧 + WebRTC）与 iOS/Android 模拟器画面。

### 7.2 没装 Alma、只能 SSH 的电脑
只需免密 `ssh user@host`（或 `~/.ssh/config` 别名）：

- 详见 [Mobile-and-Remote](Mobile-and-Remote.md#ssh-远程主机)：`electron/remote/` 通过系统 `ssh`（BatchMode + ControlMaster 复用）运行无依赖文件守护脚本 `alma-remote-daemon.mjs`。
- Herdr Core 未安装时 Alma 可代装（安装脚本来自 `https://releases.herdr.dev/core/install.sh` / `.ps1`，校验 sha256/签名，见 `electron/herdr/core-setup.ts`）。
- `electron/herdr/core-machine.ts` 可通过 Herdr Core 的 `machine.exec` 在远端采集 Agent 进程与 transcript。限制：远端需 macOS/Linux，且暂不支持在远端新建 worktree 或选择模型。

## 8. 额度与用量展示

侧边栏底部的“剩余额度”汇总：

- Claude Code、Codex、Antigravity 直接读本机用量记录（`electron/` 与 `server-go/internal/quotas/` 等；当 Agent 一段时间未运行时标注数据截止时间）。
- 同一厂商有多个账号时显示剩余最多的窗口，点开后可看每个窗口的重置时间并固定关注账号。
- 配置 Magpie 网关作为 Provider 时也会列出其管理的账户余额。

## 关键文件速查

| 用途 | 路径 |
| --- | --- |
| herdr 服务主入口与路由 | `electron/herdr/index.ts` |
| 旧版 socket 客户端 / Core 客户端 | `electron/herdr/client.ts`、`core-client.ts` |
| 快照聚合 Hub | `electron/herdr/hub.ts` |
| 启动 / 任务发送 / 模型 | `electron/herdr/launch.ts`、`task.ts`、`agent-models.ts` |
| 会话记录解析 | `electron/herdr/transcript.ts`（及 `*-session.ts` / `*-history.ts`） |
| 屏幕抓取与提示解析 | `electron/herdr/screen.ts`、`core-status.ts`、`shared/lib/herdr/prompt.ts` |
| 原生端 herdr 模块 | `desktop-native/internal/herdr/` |
| Go 服务端 herdr 包 | `server-go/internal/herdr/`、`herdrsock/`、`herdrtranscript/`、`herdrremote/` |
| 用户文档（中文） | `website/docs-src/zh/features/herdr.md` |
