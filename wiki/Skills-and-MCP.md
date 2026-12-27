# Skills（技能）与 MCP 集成

「Skill-first」是 Alma 的第一架构原则。本页讲清 Skill 的加载目录与优先级、Frontmatter 规范、自动选择与手动模式、全部内置技能清单，以及 MCP（Model Context Protocol）服务器的连接、OAuth 与工具命名。

## 1. 为什么 Alma 强调 Skill-first 而不是内置工具？

`CLAUDE.md` 置顶规定：
> **Alma must be skill-first architecture! Never depend on or add any built-in tools — this is how it evolves itself. Skills are self-contained and use CLI commands (e.g. `alma browser`) via `Bash`.**

背后的工程原因：
1. **上下文成本**：如果把每个能力的完整参数 schema 都注册成内置工具塞给模型，几十上百个工具会消耗大量 system prompt token，还会让模型选错工具。Skill 只把 `name + description` 元数据常驻，正文指令按需加载（**渐进式披露 Progressive Disclosure**）。
2. **自我进化**：工具代码改动需要改后端、重新编译打包；而一个 Skill 就是磁盘上的一个目录（`SKILL.md` + Markdown 参考文档 + 脚本），Agent 自己都能写一个新的 Skill 放到 `~/.config/alma/skills/` 来扩展能力，下次对话即可使用。
3. **统一入口**：Skill 通过 `Bash` 调用统一的 `bin/alma` CLI（如 `alma browser`、`alma board`、`alma legion`、`alma personal`），与 herdr 外部 Agent（Claude Code 等）共享同一套 CLI 能力——外部 Agent 也能用同一套技能。

内置工具本身只保留一小撮核心件（`Read`/`Write`/`Edit`/`Glob`/`Grep`/`Bash`/`BashOutput`/`KillShell`/`WebSearch`/`WebFetch`/`Task`/`TaskOutput`/`Skill`/`SlashCommand`/`ToolSearch`/`AskUserQuestion`/`AttemptCompletion`、图表组件工具、以及浏览器系列工具——注意部分内置工具在开启对应能力时才挂载）。

## 2. Skill 的结构与 Frontmatter

每个技能是一个目录，包含一个 `SKILL.md`（必需）以及可选的参考文档、脚本和资源：

```text
my-skill/
├── SKILL.md           # 主说明（YAML frontmatter + Markdown 正文）
├── REFERENCE.md       # 详细参考（AI 需要时再读）
├── scripts/           # 辅助脚本（python/bash 等，代码不进上下文，只把执行输出给 AI）
└── templates/         # 模板、示例数据等资源
```

### Frontmatter 字段
```markdown
---
name: code-reviewer
description: Expert code review assistant. Use when reviewing code, checking for bugs, or assessing code quality.
disable-model-invocation: true   # 可选：等价于 manualOnly，只允许用户手动触发，不进入自动挑选
allowed-tools: [Bash, Read]       # 可选：激活该技能时需要一并提供/放行的工具列表
always-inject: true               # 可选：开启后该技能的指令始终注入上下文，无需模型调用 Skill 工具
---

<!-- 内置技能还可带本地化描述：description-zh、description-ja -->

# Code Review

1. ...
```

- **`name`**（必填）：小写字母/数字/连字符，最长 64 字符。加载时按小写归一化做去重 key。
- **`description`**（必填，≤1024 字符）：**模型判断要不要加载这个技能的唯一依据**，要写清「做什么（what）」+「什么时候用（when）」。
- **`disable-model-invocation: true`**（Claude Code 规范字段）：`skillsManager.ts` 的 `isManualOnly()` 会把它解析为 `manualOnly = true`。
- 兼容性与修复：目录里还有 `frontmatter-repair.ts`（含单测）自动修复不规范的 YAML frontmatter；技能正文中可以引用本目录的相对路径文件（`$SKILL_DIR` 或直接说明所在目录绝对路径）。

## 3. 加载位置与同名覆盖优先级（源码核实）

官方中文文档里的优先级表是早期简化版；以下以 `electron/skills/skillsManager.ts` 的实际扫描与合并代码为准。

### 扫描的来源
| 类别（source） | 磁盘路径 | 默认扫描规则 |
| --- | --- | --- |
| **Personal（个人）** | `~/.config/alma/skills/` | Alma 原生个人技能目录，总是扫描 |
| **Claude Code** | `~/.claude/skills/` | 可在设置里按来源文件夹开关 |
| **Codex** | `~/.codex/skills/` | 可在设置里开关（开关 key `codex`） |
| **Agents（skills.sh 生态）** | `~/.agents/skills/` + `~/.agents/plugins/...`（`agentPluginSkillDirs`） | 跨 Agent 通用技能生态（`skills.sh`），可开关（key `agents`） |
| **Claude Plugins（市场插件）** | `~/.claude/plugins/` | 扫描 Claude 插件附带的技能（key `claudePlugins`） |
| **Bundled（内置技能）** | 安装包 `resources/skills/bundled/`（开发态 `electron/skills/bundled/`） | 随 Alma 发布；旧版本残留在 `~/.config/alma` 下的旧内置技能副本会被 `cleanupLegacyBundledSkills` 清理 |
| **Project（项目技能）** | `<workspace>/.claude/skills`、`<workspace>/.agents/skills`、`<workspace>/.alma/skills` | 仅当前对话绑定了工作区时扫描。**远程 SSH 工作区**通过远程守护进程在远端扫描同名目录（`scanRemoteProjectSkills`） |

性能与缓存：扫描结果有 **30 秒 TTL**（`CACHE_TTL_MS`）的缓存（按 workspace 路径和禁用目录集合区分），避免每条消息都重新扫盘；在设置里改技能开关或点刷新会立即更新。

### 同名技能的精确优先级（读代码结论）
同名（忽略大小写）冲突时，规则是两层嵌套（`skillsManager.ts` 第 598–663 行）：

1. **项目内部三个目录之间**：后扫描的覆盖先扫描的，即 **`.alma/skills` > `.agents/skills` > `.claude/skills`**。
2. **全局非内置来源之间**（覆盖顺序）：**Personal > Claude Code (`~/.claude`) > Codex (`~/.codex`) > Agents (`~/.agents`) > Marketplace（Claude 插件） > Project**。
   - 也就是说 **`~/.config/alma/skills` 的个人技能确实高于项目技能**；文档里「项目最低」仅指非内置那一层的排序。
3. **与 Bundled（内置技能）的关系（最容易被误解的一点）**：
   - **内置技能压过大多数用户来源**：Personal、`~/.claude`、Agents (`~/.agents`)、Marketplace 这四类来源如果与某个内置技能同名，**一律跳过**（`if (bundledNames.has(key)) continue`）——内置技能对它们是权威的。
   - **只有两个来源能覆盖非 pin 的内置技能**：**Codex (`~/.codex/skills`) 和 Project（项目目录）**。它们写进 map 后，bundled 循环只在 `!skillsByName.has(key)` 时补齐空位。
   - **Pin 保护名单（`PINNED_BUNDLED_SKILLS`）**：连 Codex 和 Project 都不能覆盖的被 pin 内置技能（典型例子就是 `herdr` 技能）。注释解释了原因：herdr 自己会把它的 `herdr` 技能装进 `~/.codex` 和项目目录，那是写给「herdr pane 内部的终端 Agent」看的（内容是「要求 `HERDR_ENV=1`，否则立刻停止」）；如果它盖过 Alma 版 `herdr` 技能，Alma 的 Agent 就会拒绝帮你操控 herdr！

## 4. 技能如何被模型调用（自动选择 vs 手动 vs ToolSearch）

Alma 给模型一个内置工具 **`Skill`**（加载指定技能正文到当前上下文）。模型什么时候知道该调它？

### 4.1 自动选择（Auto）
在工具选择「自动」模式下（`electron/tools/activeToolSet.ts` 与 `skillsManager` 挑选逻辑）：
1. 回复开始前，**工具模型（Tool Model）** 读取用户消息，从已启用且非 `manualOnly` 的技能中挑选可能相关的技能（并与挑选工具、检索记忆并行）；
2. 有硬时限（工具+技能挑选总计最多等约 2 秒，见 [服务商与设置](Providers-and-Settings.md#2-工具模型tool-model性能与体验的关键)）；如果技能挑选慢（见 PM-480 `a-slow-tool-model-was-cut-off.md`、PM-576 `auto-skills-never-picked-any.md`），不能拖累首 token 太久；
3. 未在本次挑中的技能**并不是永久丢失**：以精简清单形式（名称 + 单行 ≤90 字符说明）放进工具描述里，模型中途需要时用 **`ToolSearch`** 或 `Skill` 工具按需加载。

### 4.2 手动触发（Manual-only / 用户点名）
- 用户可以在输入框里通过 **`/skills:名称`** 选择技能，或直接像 Claude Code 那样打 **`/技能名`**。
- 代码判定在 `electron/skills/manualSkills.ts`：
  - `messageNamesSkill`：识别消息里的 `<name>` 标签（composer 选中技能后插入的 token）、`slashSelectedSkills` 元数据，或正则 `(^|\s)/(skills:)?<name>(?=\s|$)`；
  - `manualOnly` 技能**只有当当前线程最新一条 user 消息点名了它时才加载**（`userNamedSkill` 查询数据库 activePath 里最后一条非子代理的 user 消息）。Go 服务端的 `Skill` 工具通过 `goNativeSkillsConfig` 的 `manualOnly` 镜像同一规则。

### 4.3 其他管理特性
- **按平台过滤**：`skillsManager.platform.test.ts` 保证 macOS 专属技能（如 `computer-use`、`screenshot`、`caltool` 相关）不会推给 Windows/Linux 环境的模型。
- **可用性门控（Offer gates）**：某些技能只在满足条件时提供（例如 `herdr` 技能只在 herdr socket 在本机有响应时提供），由 `offerGates` 动态判断。
- **禁用状态持久化**：启用/禁用状态存 SQLite（通过 `setDBCallbacks` 持久化），重开应用保留。
- **技能来源目录开关**：设置里可以单独关掉 `~/.claude/skills`、`~/.agents/skills`、`~/.codex/skills` 或 Claude plugins 技能目录（`disabledFolders`）。

补充规则（源码核实）：
- **ID 计算**：技能的 `id` 是 `sha256(技能路径)` 的前 16 位；内置技能启用状态按目录名兜底记录（防止 AppImage 每次挂载路径变化导致状态丢失）；
- **子代理技能隔离**：常量 `HANDOFF_SKILLS = {'herdr', 'lead', 'legion', 'board'}` 标记的技能**不会发给 `Task` 子代理**（`skillsManager.subagentSplit()`），避免子代理越权再派活给外部 Agent；
- **平台门控精确规则**：`screenshot`、`computer-use`、`voice` 等受 `platformSkillOffered()` 限制（如 `screenshot` / `computer-use` 仅 macOS，`voice` 仅 macOS arm64）；
- **常驻注入（`always-inject: true`）**：内置技能中目前有 3 个标记了 `always-inject`——**`image-gen`、`programmatic-tools`、`references`**，它们的指令会常驻系统提示，无需模型显式调 `Skill` 工具。其余未选中的启用技能在自动模式下放进 `<other_skills>` 标签（每项 90 字符简介），供模型自行判断后用 `Skill` 加载（设置 `chat.listUnpickedSkills=false` 可隐藏该列表）。

## 5. 内置技能完整分类清单（`electron/skills/bundled/`，共 52 个目录）

| 类别 | 技能名 | 一句话作用（底层调用的工具/CLI） |
| --- | --- | --- |
| **编码与多智能体** | `herdr` | 把编码工作委派给 herdr 里的 Claude Code/Codex/pi（`alma herdr`） |
| | `lead` | 指挥多个线程/编码 Agent 干活并汇总汇报（`alma lead`） |
| | `legion` | 军团小队组建与出征管理（`alma legion`） |
| | `board` | 看板卡片增删、拖拽列、管理自动运行（`alma board`） |
| | `team` | 读取与草拟团队频道内容（`alma team`） |
| | `bots` | 多个持久化个人 Bot 协作、咨询专家 Bot（`alma bot` / `alma room`） |
| | `personal-agent` | 主对话后台派活、分诊外部消息（`alma personal`） |
| **规划与任务** | `plan-mode` | 进入/退出结构化规划模式，先出方案再动手 |
| | `plan-weave` | 基于文件的任务图规划器，把大目标拆成持久化任务 DAG |
| | `todo` | 用工作区 Markdown 文件管理结构化待办清单 |
| | `tasks` | 跨线程的全局长周期多步任务追踪 |
| | `programmatic-tools` | 让模型写代码批量编排多次工具调用，替代低效的一次一调 |
| **自我管理与记忆** | `self-management` | 用 `alma` CLI 读取/修改 Alma 自身设置（改声音、模型、快捷键等必用） |
| | `self-reflection` | 每日自省与个人成长（由 heartbeat 在日终触发） |
| | `memory-management` | 搜索和管理记忆与历史对话 |
| | `thread-management` | 新建/重命名/切换/归档/批量删除/搜索对话线程 |
| | `reactions` | 给消息加 emoji 表情回应（Alma、Telegram、Discord、飞书通用） |
| | `references` | 理解和使用 Alma 双链引用（`@` 文件、项目、线程、工具等对象引用） |
| | `alchemy` | 炼丹炉——融合用户 `@` 引用的多个对象（文件、片段、线程、工具等）生成新产物 |
| **外部技能获取与插件** | `skill-hub` | 从 `skills.sh` 生态搜索、安装、管理技能 |
| | `skill-search` | 遇到现有能力外的任务时搜索并安装新技能 |
| | `plugin-creator` | 一步步引导用户设计、脚手架生成、安装、热重载、测试与调试 Alma 插件 |
| | `relay-setup` | 引导部署、加固、验证并连接自托管 Alma Relay 服务器 |
| | `theme-creator` | 设计、创建、实时预览调整自定义 Alma 配色主题（Base30 色板） |
| | `alma-guide` | Alma 自身的使用说明书——解释侧边栏、输入框、工作区面板、每个设置页怎么用 |
| **网络与浏览器** | `web-search` | 网页搜索（调用内置 WebSearch 工具） |
| | `web-fetch` | 抓取网页、API 与在线内容（调用内置 WebFetch 或 IAB） |
| | `browser` | 浏览器自动化（通过 `alma browser` 驱动 Chrome 扩展或 IAB） |
| **文件与办公** | `file-manager` | 按名称/类型/大小/日期搜索整理文件、移动/重命名/复制 |
| | `notebook` | 编辑 Jupyter notebook（`.ipynb`）单元格：插入、替换、删除 |
| | `presentations` | 创建、修改、渲染校验可编辑的 PowerPoint（PPT/PPTX）演示文稿 |
| | `send-file` | 把文件、照片、音频、视频发到当前对话（外部渠道聊天或 GUI 线程，生成文件给用户必用） |
| | `artifact-sidebar` | 操控右侧 Artifact 侧边栏（展示当前线程工作区面板） |
| **日程与系统** | `scheduler` | 创建/管理/删除定时任务（cron）与配置心跳（heartbeat） |
| | `daily-report` | 生成指定日期的丰富工作日报（按项目/主题分组，带 PR 链接、@、版本记录） |
| | `system-info` | 获取 OS 版本、磁盘、内存、进程、网络等系统状态 |
| **桌面与设备操控** | `computer-use` | macOS 桌面操控：点击、双击、键盘、滚动、拖拽、截屏其他应用（配合原生 Computer Use） |
| | `screenshot` | macOS `screencapture` 截屏（调试 UI、查看屏幕状态） |
| | `google-drive` | 浏览、搜索、读取用户 Google Drive / 共享云盘文件 |
| **外部平台与社交** | `telegram` | 调用 Telegram Bot API 发消息/图/文件/视频/音频/贴纸/投票到任意群或频道 |
| | `discord` | 在 Discord 发消息/照片/文件到任意频道，管理 Discord Bot |
| | `twitter-cli` | 需要登录态的 X/Twitter 任务：搜索推文（关键词/高级过滤）等 |
| | `twitter-media` | 解析 X/Twitter 链接内容（正文、图片、视频、缩略图） |
| | `xiaohongshu-cli` | 小红书（Rednote）任务：登录、状态、搜笔记/用户等 |
| **多媒体生成与理解** | `image-gen` | AI 生图与修图（绘制、换背景、改风格、海报等） |
| | `selfie` | 生成保持角色脸部/外貌一致性的「自拍」形象照片 |
| | `music-gen` | 生成原创歌曲（含歌词与人声演唱） |
| | `music-listener` | 「听歌」分析音频曲风、情绪、节奏与歌词 |
| | `video-reader` | 看视频/听音频（本地管线：语音转文字 transcript + ffmpeg 抽帧） |
| | `voice` | 本地离线 Qwen3-TTS 生成语音消息（Apple Silicon） |
| **趣味与虚拟养成** | `poppy` | 与支持 Personal Agent Protocol（Poppy）协议的公司交互（发现与签名请求） |
| | `travel` | 虚拟旅行系统：探索真实地点、体验文化、写日记与成长 |

此外还有一个不在 `bundled/` 目录、由 `electron/swarm/skill.ts` 动态生成的 **`alma-swarm`** 技能（注入给外部 herdr coding agent 使用），见 [多智能体编排](Multi-Agent-Orchestration.md#4-swarmherdr-聊天里的共享黑板)。

---

## 6. MCP（Model Context Protocol）集成

MCP 让 Alma 接入第三方开源/自建的 MCP 服务器（文件系统、数据库、GitHub、Figma 等）。配置文件存放在 **`~/.config/alma/mcp.json`**（也会合并读取 Agent Plugins 1.0 规范 `~/.agents/plugins/*/mcp.json` 里声明的 MCP 服务器，支持 `${PLUGIN_ROOT}` 展开）。相关实现：
- 客户端核心：`electron/mcp-client.ts`（`MCPClientManager` 单例，连接管理、工具拉取、命名清洗）；
- SDK 封装：`electron/mcp-sdk.ts`（懒加载 `@modelcontextprotocol/sdk`，并 patch 协议版本检查以兼容自定义日期版本号 `acceptDatedProtocolVersions`）；
- OAuth：`electron/mcp-oauth-service.ts`（`mcpOAuthManager`，实现 OAuth 2.1 + PKCE 与动态客户端注册）；
- 内置 MCP 服务器：`electron/mcp-servers/computer-use.ts`（9 个 Codex 兼容动词 `click/press_key/type_text` 等，构建为 `bin/alma-computer-use-mcp.mjs`）；
- Go 服务端对应包：`server-go/internal/mcpclient`、`mcpservers`、`mcpoauth`、`mcpmarketplace`（Go 接管 MCP 连接时，Node 通过 `goCall('callTool', ...)` 调用并保留状态副本）。

### 6.1 支持的传输方式与超时（Transport）
在 设置 → MCP 添加服务器（配置写入 `mcp.json`），支持：

- **stdio（本地子进程，`command` / `args` / `env` / `cwd`）**：
  ```json
  {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"],
    "env": { "KEY": "value" }
  }
  ```
  - 子进程的 stderr 会缓存最后 10 行用于连接失败诊断；
  - 支持把 **设置 → 网络 里配置的代理**（`network.proxy`）转换成环境变量传给 stdio 子进程。
- **远程 HTTP**：填 `url`（如 `https://example.com/mcp`）。**默认使用 `StreamableHTTPClientTransport`，连接失败自动回退到 `SSEClientTransport`**；显式指定 `transport: "sse"` 时则只使用 SSE。HTTP 请求带 `user-agent: alma`、`x-session-id` 等头。
- **超时参数**：远程连接超时 **30s**、stdio 启动连接超时 **60s**、工具/资源列表拉取超时 **120s**、单次工具调用超时 **10 分钟**（防长任务被提前掐断；可用 `startupTimeoutSec` / `startup_timeout_sec` 覆盖启动超时）。

### 6.2 工具命名与输出安全模式
- **命名格式**：`{toDnsFormat(server)}__{sanitizeMCPToolName(tool)}`——服务器名转小写连字符 DNS 格式，工具名非 `[a-zA-Z0-9_-]` 字符替换为 `_`，中间双下划线连接（例如 `filesystem__read_file`）。历史事故参考 `postmortem/100-mcp-tool-name-sanitization.md`。
- **输出安全模式**：支持通过 MCP 工具 `_meta['alma/outputSafetyMode']` 或描述中的 `[alma-output-safety: exact|compact|passthrough]` 标记声明结果裁剪策略（`exact` 精确保留 / `compact` 压缩清洗 / `passthrough` 原样透传）。

### 6.3 MCP 市场与「MCP 作为记忆源」
- **MCP 市场**：`GET /api/mcp-marketplace` 实际上是从公共开源注册表 **`https://ravitemer.github.io/mcp-registry/registry.json`** 拉取返回（本地不做持久化市场仓库镜像）。
- **MCP 记忆源（`electron/mcpMemory.ts`）**：用户可以把记忆后端换成某个外部记忆 MCP 服务器（`settings.memory.source = 'mcp'` + `memory.mcpServer` 指定服务器）——检索记忆时会匹配并调用该 MCP 上的 `memory_search` / `search_memories` / `recall` 类工具；启用外部 MCP 记忆源后，内置的自动提取/向量存储流程会自动跳过，避免双写冲突。

### 6.4 MCP OAuth 授权流程
对于需要登录的远程 MCP 服务器（遇到 HTTP 401 也会自动触发授权流程）：
1. 点连接触发 OAuth：后端通过 `mcpOAuthManager`（实现 SDK 的 `OAuthClientProvider`）走 OAuth 2.1 流程，包含 **PKCE（`codeVerifier` 保存与校验）** 和动态客户端注册（DCR，客户端名 `Alma Desktop`），构造授权 URL 在浏览器打开（或交给原生端驱动 `authorizationUrlSinks`）；授权超时上限 **15 分钟**（`AUTH_TIMEOUT_MS`）。
2. 本地回调端点：**`GET http://127.0.0.1:<port>/mcp/oauth/callback`** 接收授权码换取 access/refresh token。
3. token 用 `safeStorage`（AES-256-GCM）加密后存入 SQLite `mcp_oauth_tokens` 表，`refreshTokenIfNeeded` 自动刷新；可在设置里查看 OAuth 状态或撤销授权（`invalidateCredentials`）。历史事故参考 `postmortem/008` 与 `010`。

### 6.5 Tools 注入策略与 ACP 联动
- **按量裁剪**：MCP 工具不一定一次性全部塞进上下文——小服务器（工具数 ≤ 12 个，`WHOLE_SERVER_MAX_TOOLS = 12`）可整包注入，大服务器只取本次被选中的具体工具；未选中的留在 `ToolSearch` 检索池里（`turn-tool-keys.ts`），避免连了 10 个 MCP 服务器就把上下文塞满。
- **ACP 联动**：当使用 ACP 外部编程 Agent 作为模型时（`provider.type = 'acp'`），Alma 会把 MCP 服务器转换格式通过 `convertMcpServersToACPFormat` 传给 ACP Agent 共享使用。
- **REST API 管理端点**：`/api/mcp-servers`（CRUD 与 `oauth/*`）、`/api/mcp-marketplace`、`/api/mcp-client/status|tools|resources|resources/read|resources/subscribe|refresh|reconnect/:name`。
当使用 ACP 外部编程 Agent 作为模型时（`provider.type = 'acp'`），Alma 会把用户配置的 MCP 服务器转换格式后通过 `convertMcpServersToACPFormat` 传给 ACP Agent，让 Claude Code / Codex 等 Agent 也能用上你在 Alma 里配好的 MCP 服务器（见 [ACP 集成](ACP-Integration.md#3-session-生命周期)）。
