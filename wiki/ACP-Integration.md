# ACP（Agent Client Protocol）集成

ACP 是 Alma 接入外部编程 Agent 的**第二条路径**，与 [herdr 集成](Herdr-Integration.md) 并存且定位不同：

| 维度 | herdr 路径 | ACP 路径 |
| --- | --- | --- |
| 本质 | herdr 守护进程管理 PTY 终端里的 CLI Agent，Alma 是 GUI 客户端 | 把 coding-agent CLI 当作 **AI Provider**（`provider.type === 'acp'`）接入 Alma 自己的聊天线程 |
| 进程归属 | herdr 拥有 PTY，关掉 Alma 也继续跑 | Alma 通过 stdio JSON-RPC 启动并管理 ACP server 子进程 |
| 对话呈现 | 读 transcript 文件 + 屏幕解析，也可切到实时终端 | 作为标准 AI SDK `LanguageModel` 流式进入 Alma 消息流，工具调用、思考过程、子代理都是 Alma 消息 part |
| 生命周期 | herdr 会话，可休眠/唤醒/恢复 | 每个 Alma thread 对应一个持久 ACP session，空闲会被回收 |

## 1. 依赖与加载

- 包依赖：`@mcpc-tech/acp-ai-provider` 与 `acpx`（见根目录 `package.json`）。
- `electron/acp-sdk.ts`：`loadAcpSdk()` 懒加载 ACP SDK，避免启动时占用约 7MB 堆内存。
- 主要业务文件集中在 `electron/acp-*.ts`，核心管理器为 `electron/acp-session-manager.ts`（约 1800 行的 `AcpSessionManager`），在 `electron/server.ts` 的 provider 测试、slash commands 获取、模型发现、请求构建与 `'acp'` 分支中调用。

## 2. 内置支持的 ACP Agent

`electron/acp-launch.ts` 的 `BUILTIN_ACP_AGENTS` 定义了内置预设（key 为持久化的 `acpCommand`）：

| Key / 名称 | npm 包或命令 | 启动参数 / 说明 | 鉴权环境变量 |
| --- | --- | --- | --- |
| `claude-code-acp` | `acp-extension-claude` | Zed claude-code-acp 的 fork，转发 `parent_tool_use_id` 以支持子代理工具嵌套；底层用 Claude Agent SDK | Claude 订阅登录或 API Key |
| `codex-acp` | `@agentclientprotocol/codex-acp`（`npxVersion: 'latest'`） | 替代已弃用的 `@zed-industries/codex-acp`（常量 `LEGACY_CODEX_ACP_PACKAGE`）；Windows 上优先原生 `.exe` 避免 `.cmd` 超时 | Codex 登录或 API Key |
| `gemini` | `@google/gemini-cli` | `['--experimental-acp']` | Gemini 登录或 Key |
| `commandcode` | `command-code` | `['acp']`（Langbase Command Code） | `COMMAND_CODE_API_KEY` |
| `dsh` | `@deepseek-ai/dsh` | `['--profile', 'acp']`（DeepSeek Harness） | `DEEPSEEK_API_KEY` |
| `agy-acp` / agy | 优先 `agy acp`（agy 1.5.1+ 自带 ACP server） | 否则回退社区 `agy-acp` 适配器（每 session 一个交互式 agy PTY） | agy 自身登录 |
| 其他自定义命令 | 任意 ACP 兼容可执行文件或 `cursor-agent` | Cursor 使用 `acpAuthMethodFor` 返回 `cursor_login` | `CURSOR_API_KEY` 等 |

### 命令解析与环境构造
- `resolveAcpCommand` / `resolveAcpLaunch` 优先级：绝对路径 → PATH 已装二进制（Unix 优先 npm/node 管理的路径）→ 内置 agent 用 `npx -y <package>` 拉取（隔离缓存目录 `~/.alma/npm-cache`）→ 原样透传。
- `augmentedAcpPath()` 补充常见 PATH 目录（`~/.local/bin`、`~/.claude/local`、`/opt/homebrew/bin`、`~/.bun/bin`、`~/.cargo/bin` 等），避免 GUI 启动缺 PATH。
- `buildAcpEnv` 清洗干扰性的鉴权环境变量并注入 `AGY_BIN`（防止误用 Antigravity IDE 的 `agy` shim）；`withAcpUserEnv` 叠加用户自定义环境变量。
- Claude 可执行文件选择：`electron/acp-claude-executable.ts` 决定 `CLAUDE_CODE_EXECUTABLE`（仅当用户 CLI 版本不低于内置版本时覆盖；Windows 选 `claude.exe`/`cli.js` 而非 `.cmd`）。

## 3. Session 生命周期

`AcpSessionManager`（`electron/acp-session-manager.ts`）为每个 `(threadId, providerId)` 维护一个持久 ACP session：

- **创建**：`getOrCreateSession(threadId, providerId, config)`，同时把 Alma 配置的 MCP 服务器通过 `convertMcpServersToACPFormat()` / `resolveMcpCommand` 传给 ACP Agent。
- **空闲回收**：`reapIdleSessions()` 默认在 session 空闲 **10 分钟**（`ACP_IDLE_TTL_MS`）后回收；空闲 session 数量上限 **4 个**（`ACP_MAX_IDLE_SESSIONS`），不足最短空闲时间（2 分钟）的不计入上限。
- **清理与杀进程**：`cleanupSession(threadId)`、`cleanupOtherProvidersForThread`；`electron/acp-dispose.ts`（`disposeAcpProvider`）确保杀掉 `codex-acp` 等整个子进程树，避免残留孤儿进程。
- **启动失败**：`electron/acp-startup-error.ts` 的 `watchAcpAgentExit` 监听子进程提前退出并给出可读错误。

## 4. 权限请求与交互问答桥接

- **权限**：ACP 的 `session/request_permission` 被桥接到 Alma 的工具审批系统（`requestToolApproval`），支持 `ALLOW_ONCE` / `ALLOW_ALWAYS` / `DENY` 及持久化决策（`PersistedApprovalDecision`）。
- **AskUserQuestion / 表单征询**：`electron/acp-ask-user-question.ts` 处理 ACP 的 `elicitation/create` 或带 `_meta` 的权限请求（如 Codex 的 `requestUserInput`），解析为统一的 `AskUserQuestionParsed` 弹窗结构，用户回答后再折叠回 ACP wire 格式；线程取消时 `cancelPendingQuestionsForThread` 清理挂起问题。

## 5. 中断保护与轮次守卫

- `electron/acp-turn-guard.ts`：包装底层连接的 `prompt` 方法。用户点停止时发送 `session/cancel`；经过 grace 时间仍未结束时触发 `onCancelIgnored` 直接杀掉 Agent 进程。同时提供 `onPromptStart/Settled` 供空闲回收器判断活跃状态，支持 `endAtReply` 与 `compactFirst`。
- `electron/acp-turn-processes.ts`：取消轮次时清理该轮启动的命令与子进程树（`backgroundProcesses`）。

## 6. 模型切换、上下文窗口与压缩

### 6.1 两种模型切换协议
`electron/acp-session-model.ts` 同时兼容两种 ACP 规范：
1. 旧式 `session/set_model`（对应 `models.availableModels`）；
2. 新式 `session/set_config_option`（`configOptions` 中 `category === 'model'` 的下拉项）。Claude Code 适配器只支持这一种。

每次新建底层 session 时会重新应用用户固定的 model 与 `thought_level`（思考深度）。
`electron/acp-proxy-model.ts` 处理本地 Anthropic 代理（`/anthropic-proxy/:providerId`）对 Claude Code ACP 模型名的映射路由。

### 6.2 上下文重放预算（新 session 恢复历史）
底层 ACP 子进程重启或新开会话时，需要把 Alma 线程历史重放给 Agent。`electron/acp-replay-budget.ts` 制定预算规则：
- 总重放预算约为模型上下文窗口的 **25%**；
- 单个内容 part 截断到 **8000 字符**；
- 超出预算时优先丢弃最老的轮次；
- 对 agy 额外有字节上限（约 160KB / 192KB 量级）约束。

### 6.3 自动压缩守卫
`electron/acp-compact-guard.ts` 根据 `usage_update.used` 判断上下文占用，达到窗口 **90%** 时在下一 prompt 前先发送 `/compact` 或 `/compress`（或新建 session 重放），并参考环境变量 `CLAUDE_CODE_AUTO_COMPACT_WINDOW`。相关文件还有 `acp-context-window.ts`、`acp-compaction-status.ts`、`acp-usage.ts`（把 `PromptResponse` 的 usage 映射到 AI SDK finish part）。

### 6.4 系统提示词注入
`electron/acp-system-prompt.ts` 按不同 Agent 的能力选择注入通道：
- 标准 ACP `systemPrompt: { mode: 'append' }`；
- Antigravity 的 `_meta.antigravity.systemPrompt.append`；
- Claude 的 `_meta.systemPrompt.append`；
- 若都不支持则退回在对话内联 `"System:"` 文本。系统提示每约 15 分钟重新 resume 发送一次，防止长会话漂移。

### 6.5 摘要模型为 ACP 时
若用户把摘要/工具模型也设为 ACP，`electron/acp-summary-model.ts` 会为每次摘要单独开临时 session（后缀 `#alma-summary-`），用完立即 dispose，不污染主对话上下文。

## 7. 子代理 Transcript 补齐（踩坑修复的典型）

不同 Agent 的子代理事件在 ACP 里信息不完整，Alma 做了针对性补齐：

- **Claude Code**：`acp-extension-claude` 会转发子代理工具调用并带 `parent_tool_use_id`（映射为 `_meta.claudeCode.parentToolUseId`），但**丢弃了子代理的文本和思考内容**。`electron/acp-subagent-transcript.ts` 利用 ACP session id（即 Claude session id）定位 `<config>/projects/<project>/<sid>/subagents/agent-<id>.meta.json`（含 `toolUseId`），再旁读 `agent-<id>.jsonl` 把文本与思考补回对应工具块。
- **Antigravity (agy)**：子代理调用在主 session 中只有 `toolCallId` 前缀（`<conversation-uuid>:<n>`）可区分。`electron/acp-agy-subagents.ts` 将它们折叠为合成的 `Task` 工具（前缀 `AGY_SUBAGENT_TASK_PREFIX = 'agy-subagent:'`），直到 turn 结束才关闭，并用 `agyToolTitle` / `oneLineTitle` 生成可读标题。

## 8. 远程 SSH 上的 ACP Agent

`electron/acp-remote-launch.ts` 支持工作区在 SSH 远程服务器上时，让 ACP Agent 也在远端运行：

- 通过系统 `ssh` 启动远端 ACP 命令，JSON-RPC 直接走 ssh stdio；
- 用 fd3 隔离子进程的 profile/额外输出到 stderr，避免污染 JSON-RPC stdout；
- `pinAgentSpawnCwd` 固定远端工作目录；`remoteAcpExitHint` 提供断连提示。

## 关键文件速查

| 职责 | 文件 |
| --- | --- |
| Session 管理 | `electron/acp-session-manager.ts` |
| 命令与启动参数解析 | `electron/acp-launch.ts`、`acp-claude-executable.ts`、`acp-remote-launch.ts` |
| 模型与推理级别 | `electron/acp-session-model.ts`、`acp-proxy-model.ts`、`acp-summary-model.ts` |
| 权限与问答 | `electron/acp-ask-user-question.ts`（审批主体在 server 工具审批流） |
| 中断与压缩 | `electron/acp-turn-guard.ts`、`acp-turn-processes.ts`、`acp-compact-guard.ts` |
| 重放与系统提示 | `electron/acp-replay-budget.ts`、`acp-system-prompt.ts` |
| 子代理 | `electron/acp-subagent-transcript.ts`、`acp-agy-subagents.ts` |
| 进程清理与错误 | `electron/acp-dispose.ts`、`acp-startup-error.ts` |
| Go 服务端 ACP 模块 | `server-go/internal/acphost/`、`acproutes/`、`acpsession/` |
