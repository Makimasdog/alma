# Agent 循环、内置工具、权限审批与记忆自动化

本页讲 Alma 自家 Agent 在收到用户消息后如何执行工具、决定哪些工具可用、如何管控 Shell 权限，以及记忆系统、定时任务、Goal/Loop、Hooks 与 PTC（编程式工具调用）的底层实现。

## 1. Agent 回合生成主流程（Turn Lifecycle）

Alma 的一条 AI 回复（Turn）并不只是一个裸的 `streamText` 调用，而是一条带**准备、工具编排、审批、流式广播、落库与收尾钩子**的流水线。入口集中在 `electron/server.ts` 的 `generateChatResponse`（当前在文件约 17800 行起；Go 服务端接管后大量预处理和收尾在 `server-go/internal/turnprep`、`turns` 等包中，并与 Node 通过 `/__alma_go/turn/*` 桥协作）。

### 回合阶段概览

```
generateChatResponse(threadId, model, userTurn, opts)
  │
  ├─ 1. 并发护栏与路由（generation-routing.ts / genreg）
  │     • 同一线程已有回合在跑 → 普通新消息 fold 成 steering（插队指令）而非另起并发回合
  │     • 登记 activeGenerations（AbortController），同步给 Go genreg（generation-registry.ts）
  │
  ├─ 2. 上下文准备（prepare）
  │     • 组装 activePath 活跃分支消息、系统提示、工作区信息、技能列表、双链引用
  │     • 记忆检索注入（改写查询 ≤1.5s，记忆开关 / Incognito 判断）
  │     • 自动工具/技能挑选（Tool Model，最多等 2s；超时常用工具 + ToolSearch 兜底）
  │     • MCP 工具、插件工具、ACP 子进程准备（MCP convertMcpServersToACPFormat）
  │     • 上下文超限检查 → 自动压缩（auto-compact）或摘要模型总结旧历史
  │
  ├─ 3. 模型流式循环（streamText / Tool loop）
  │     • Vercel AI SDK streamText（Go 侧 server-go/ai 的 stream_text.go）多步调用：
  │       - 每个模型 step 前跑 prepareStep：动态激活新加载的工具、更新 step 预算
  │       - 工具执行前包 wrapToolsWithHooks（触发 tool.willExecute 插件钩子 + 审批）
  │       - 子代理调用走 agentExecutor.ts（Task 工具）
  │
  ├─ 4. 实时广播与持久化
  │     • /ws/threads 广播 message_added（乐观初始化累加器）→ message_delta / message_streaming（带 seq 序号）
  │       → 写 SQLite chat_messages（parentId 链式消息树，维护 thread.metadata.activePath）
  │       → 广播 generation_completed（或 generation_error / stopped）
  │
  └─ 5. 回合后收尾（after-turn）
        • 自动记忆提取（memoryExtracted 标记，工具模型）与自我反思、技能提取（skill-extraction）
        • 自动起标题（首轮工具模型生成 slug/title）、用量计费记录（usage_records）
        • chat.message.didReceive 插件钩子、Bot/外部渠道回复投递、Goal / Loop 检查是否需要自动续跑
```

### 流式传输细节
- **增量累加器（Accumulator）**：客户端不会每收到一个 token 就重读整条消息——`internal/api/delta.go`（Go）、`Chat/DeltaAccumulator.swift`（iOS）、`chat/DeltaAccumulator.kt`（Android）各自按 `seq`（严格递增序号）累加 delta。如果某客户端发现 `seq` 跳号（说明断线漏了 delta 帧），会触发重新拉取快照（走 `reconcileSnapshot` 合并，不覆盖 live 内容）。跨端行为由共享夹具 `shared/lib/__fixtures__/deltaAccumulator.cases.json` 对拍。
- **AI SDK 防深拷贝补丁**：`scripts/patch-ai-clone.mjs` 去掉了 `ai` 包 `readUIMessageStream` 每 chunk 对整条 `state.message` 做 `structuredClone` 的行为（长工具链回合下会造成 V8 内存爆炸），直接传递可变对象引用。测试 `electron/tools/aiSdkDeClone.test.ts` 验证补丁存在。
- **大工具输出溢出（Overflow Spill）**：单次工具返回结果过长时，Alma 把完整输出写入磁盘溢出目录（`electron/tools/overflowStore.ts` 的 `spillOverflow`），只在上下文里放摘要 + 文件路径；`activeToolSet.ts` 的 `mentionsOverflowArchive` 检测对话里是否提到过溢出文件，若是则自动把读文件工具补进下一轮的激活工具集。
- **密钥脱敏**：`electron/tools/secretRedaction.ts` 会在工具结果回传给模型前把配置过的 Secrets 和常见密钥格式打码，防止命令打印出 token 后被原样塞进对话历史甚至外发给模型提供商。

## 2. 并发回合安全：Steer / Queue 与 Steering Fold

文件 `electron/generation-routing.ts` 头注释描述了一个重要不变量：

> **同一时刻，一个线程绝不能有两个并发生成在写同一棵消息树。**

- **问题背景**：如果用户趁回复还在流式输出时又发了一条消息（UI 上的 `localIsLoading` 可能比服务端真实状态慢半拍），直接开第二个 `streamText` 会让旧回合继续往**旧 assistant 气泡**里写，新回合另起气泡——用户就会看到「对我的回复接着写到了上面那条消息里」的诡异现象。
- **服务端权威路由（`shouldAttemptSteerFold`）**：只要请求是普通用户新消息（`hasUserMessage` 且不是 `retryOfMessageId` / `replaceMessageId` 这种合法分叉树的重试/编辑），而当前线程有回合在跑，服务端就把它**折叠（fold）进正在运行的回合里作为 steering（引导指令）**，在下一个 step 边界注入给模型，而不是并发另起回合。
- **Steering follow-up**：回合自然结束后如果队列里还有刚 fold 进来的用户消息没处理，服务端自动用 `source: 'steering-followup'` 续起下一轮（`server.ts` 中多处 `generateChatResponse(..., { source: 'steering-followup' })`）。
- **重试与编辑（`replaceAtSlot`）**：只有针对已定型的历史消息才会允许 retry/edit，它们通过 SQLite 单事务原子替换 `activePath` 分支（规则 9）。

### 生成注册表镜像（`generation-registry.ts`）
Node 内存里的 `activeGenerations` Map 存着所有正在运行回合的 `AbortController`（Bash、工具、子代理都监听它的 `abortSignal`）。当回合由 Go 服务端跑流式时，Go 的 `genreg` 才是注册表权威——`generation-registry.ts` 通过 `gid`（generation id）同步两端镜像：
- Node 本地自增 `gid` 从 1 往上数；
- **Go 铸造的 `gid` 从 `2^40`（`GO_GID_BASE`）起步**——用一个远离 JS Number 安全整数低位的大区间，让 Node 一眼就能通过 `isGoGid(gid)` 区分这条回合归 Go 管还是归 Node 管，防止撞号。

## 3. 内置工具清单与「动态工具激活」机制

### 3.1 核心内置工具（`electron/tools/`）
| 类别 | 工具与源码 |
| --- | --- |
| 文件读写搜索 | `read.ts`（Read）、`write.ts`（Write）、`edit.ts`（Edit，带 diff 预览与 `fileLock.ts` 同文件锁防并发覆盖）、`glob.ts`（Glob）、`grep.ts`（Grep，包装 ripgrep）、`notebookEdit.ts`（NotebookEdit）、`hashline.ts`（按行哈希定位编辑防错位） |
| Shell | `bash.ts`（Bash）、`bashOutput.ts`（BashOutput 读后台输出）、`killShell.ts`（KillShell 杀后台 shell） |
| 网络 | `webSearch.ts` / `deepseekWeb.ts` / `mcpWeb.ts`（WebSearch，多引擎）、`webFetch`（WebFetch）、`iabFetch.ts`（内置浏览器渲染抓取） |
| 子代理 | `Task` / `TaskOutput` → 实现于 `agentExecutor.ts`；`agentSpawnEnv.ts` 注入子代理环境变量；`fileSubagents.ts` 文件级子代理；`foregroundTaskPromotion.ts` 后台任务提升前台 |
| 编排与控制 | `Skill`（技能加载）、`SlashCommand`（斜杠命令）、`ToolSearch`（工具搜索激活）、`askUserQuestion.ts`（AskUserQuestion 结构化提问）、`attemptCompletion.ts`（完成汇报）、`enterPlanMode.ts` / `exitPlanMode.ts`（计划模式进出） |
| 浏览器（内置 IAB） | `BrowserOpen` / `BrowserClick` / `BrowserType` / `BrowserScreenshot` / `BrowserRead` / `BrowserReadDom` / `BrowserEval` / `BrowserBack` / `BrowserForward` / `BrowserReload` / `BrowserClose`（`browser.ts` + `browserManager.ts`） |
| 浏览器（用户 Chrome） | `ChromeRelayListTabs` / `Navigate` / `Click` / `Type` / `Screenshot` / `Read` / `ReadDom` / `Eval` / `Scroll` / `Back` / `Forward` / `Upload`（`chromeRelay.ts`） |
| 演示文稿与生成式 UI | `PresentationCreate` / `UpsertSlide` / `Render` / `Review`（`presentation.ts`）、`generativeUI.ts`（widgetRenderer、pieChart、barChart、widgetReadme） |
| 编程式工具 | `ptcExecutorTool.ts`（`run_script`，在 Bun 沙箱里写代码调用工具，见第 6 节） |
| 其他 | `screenshot.ts`（截屏）、`sendVoice.ts`（发语音）、`computerUse*`（桌面操控桥）、`pluginTools.ts`（插件注册的工具）、MCP 工具（`server__tool`） |

### 3.2 动态激活（`activeToolSet.ts`）—— 解决工具太多的核心机制

如果把上面上百个工具的完整 Zod schema 每轮都发给模型，上下文成本极高且模型容易挑花眼。Alma 的 `activeToolSet.ts` 设计了一套**「常驻最小集 + 按需激活」**策略：

- **恒定激活工具（`ALWAYS_ACTIVE_TOOL_KEYS`）**：
  `['ToolSearch', 'AskUserQuestion', 'widgetReadme', 'widgetRenderer', 'pieChart', 'barChart']`——即不管用户怎么选工具，**ToolSearch 和 AskUserQuestion 永远在**（图表组件工具也是）。
  - 在 headless（纯 API 无交互窗口）场景下，`HEADLESS_ALWAYS_ACTIVE_TOOL_KEYS` 只剩 `ToolSearch`（没人在屏幕前，AskUserQuestion 不能乱弹）。
- **PTC 模式激活集（`PTC_ACTIVE_TOOL_KEYS`）**：开启编程式工具调用时主循环常驻 `run_script`、`Task`、`TaskOutput`，其他工具由 `run_script` 内部调用。
- **自动模式保底工具（`buildInitialActiveTools`）**：自动挑选超时（2s）或失败时立即下发常用核心工具（Read/Edit/Write/Bash/Task/Skill 及其伴随工具），保证第一轮 step 绝不会因为工具列表为空而卡死。
- **伴随工具自动扩展（`expandActiveToolCompanions`）**：激活一个工具时会连带激活它必需的伙伴工具（例如激活 Bash 就连带激活 BashOutput / KillShell，激活 Task 连带 TaskOutput），不用用户单独勾选。
- **ToolSearch 回合中动态加载**：模型调用 `ToolSearch` 搜索到需要的工具后，通过 AI SDK 的 `prepareStep`（每次模型推理步之前回调）把找到的工具加进下一 step 的 `activeTools` 列表里。
- **「未激活但存在」的宽容兜底（`deferredToolsCalled` / `withoutLoadedToolErrors`）**——非常人性化的容错设计：
  如果模型没经过 ToolSearch，直接调用了一个目录里**确实存在只是本轮没激活**的工具，Alma 不会冷冰冰地报 `Tool not found` 让模型放弃，而是**把这个工具视为模型主动发起的加载，在下一步自动为它激活**，并把那次「未加载报错」从消息历史里抹掉（`hideLoadedToolErrors`），让模型顺畅继续！
- **跨轮记忆已加载工具（`earlierLoadedTools` / `turnLoadedTools`）**：一个工具一旦在某轮被激活过，其信息会记在消息 metadata 里，后续轮次会自动把对话已经用过的工具保留在可用集里，避免「第二轮模型忘了一个第一轮刚用过的工具」。

## 4. Shell 风险分析与工具审批（Bash Approval & Tool Approval）

Alma 的权限边界非常清晰（官方文档 `zh/features/tools.md` 与源码一致）：**读文件、搜索、编辑文件默认直接执行；只有 Shell 命令（以及 PTC 脚本、ACP 请求）会先评估风险并询问**。

### 4.1 Bash 命令三道检查（`electron/tools/bash-analyzer.ts` + `bash.ts`）
`bashApprovalGate(command, cwd, toolCallId, abortSignal)` 在 Bash 真正 `spawn` 前运行：

1. **本地只读安全白名单（零延迟，直接放行不弹窗）**：
   `SAFE_COMMAND_PATTERNS` 正则匹配常见只读命令开头：`ls`、`pwd`、`cat`、`head`、`tail`、`wc`、`du`、`df`、`file`、`stat`、`date`、`whoami`、`uname`、`which`、`echo`、`printf`、`grep`、`sort`、`uniq`、`diff`、`git status/log/diff/branch/show`、`git remote -v`、`npm list/ls`、`node -v` 等。
   - 注意细节：`env` **只在不带参数时**（`/^env$/`）算安全只读——因为 `env rm -rf ...` 是可以通过 `env` 起子命令绕过检查的！链式命令、管道与重定向由 `bashAnalyzerChained` / `bashAnalyzerRedirects` 专门测试覆盖。
2. **本地危险规则（命中即判高危）**：
   删除/覆盖文件（`rm`、`>` 重定向覆盖）、改动 git 仓库（`git reset --hard`、`git push`）、安装软件包（`npm install` 等）等命中规则后直接标记 `needsPermission = true`、高风险等级。
3. **工具模型风险评估（其余命令）**：
   未命中白名单和危险规则的灰色命令，交给 **Tool Model（`getEffectiveToolModel`）** 调 `generateText` 评估，返回 JSON：`{ needsPermission, description, riskLevel: 'safe'|'low'|'medium'|'high', mightModifyFiles }`。
   - 提示词里的输出语言按用户设置（en/zh/ja）生成可读解释（所以审批弹窗能用中文告诉用户这条命令要干嘛）；
   - **超时与失败一律安全兜底**：工具模型超时（默认约 10s，`toolModelTimeoutMs`）或没配工具模型、返回无法解析 → **一律弹窗询问**，绝不默认放行。
- **「只在高危命令时询问」（`askOnlyForHighRisk`）**：设置 → 通用 开启 `security.askOnlyForHighRiskCommands` 后，`skipsCardForRisk` 只对**由模型评估（`byModel === true`）为 low/medium 风险**的命令免弹窗——本地危险规则命中的和模型评 high 的照样询问，fallback 也照样询问。

### 4.2 审批卡交互与持久化「始终允许」（`electron/tool-approval.ts`）
- **四个选择**：`allow_once`（允许一次）、`allow_always`（始终允许）、`deny`（拒绝）、`deny_with_reason`（拒绝并填写原因——原因会作为工具结果文本返回给模型，让模型明白为什么不许干）。
- **授权粒度与持久化**：
  - 点 `allow_always` 按 `allowPolicyKeys`（特定命令或规则前缀，而不是「本线程以后所有命令」——源码注释指出旧版 `allow in this chat` 容易误放大成全聊天放行，对应修复报告 `postmortem/411-allow-in-this-chat-saved-for-every-chat.md`）授权；
  - **绑定线程的 `allow_always` 会持久化到 SQLite 表 `tool_approval_grants`**——重启 `alma-server` 后，长任务再次执行同类型授权命令不会重复问用户；无 threadId 的全局授权只保存在内存里。
- **超时与「绝不无限挂起」原则**：`MAX_APPROVAL_TIMEOUT_MS = 120_000`（部分请求上限 2 分钟），默认兜底 `DEFAULT_APPROVAL_TIMEOUT_MS = 24 小时`。
  - 为什么不能短超时？代码注释解释得很清楚：审批卡等的是人类——人可能走开几小时，**等待期间 Agent 的回合时钟是暂停计时的（`user-wait.ts` 的 `beginUserWait`）**，不该因为人没回来就把任务判失败。而历史上曾因窗口刷新导致审批 Promise 无限挂起、进而把后面所有工具审批全堵死几小时；现在所有请求并发派发，超时自动 `deny`，断线后通过 handoff pull-sync 恢复卡片，用户点 **Stop** 会通过 `abortSignal` 立即终止所有挂起的审批。

### 4.3 Headless 服务器的审批策略（`ALMA_TOOL_APPROVAL`）
在 Linux 服务器或 Docker 里跑 `alma-server`（无本地 GUI 窗口）时，`ALMA_TOOL_APPROVAL` 环境变量决定行为：
- `auto`：需要审批的工具直接自动放行运行（**官方 Docker / 服务器安装默认即 `auto`**，方便快捷但要自己保证机器可信）；
- `ask`：通过 E2E 隧道询问**打开着的网页界面或已配对的手机**（手机上弹出审批卡片远程批准/拒绝）；如果两者都不在线，自动拒绝（`reason: 'no-window'`）；
- `deny`：一律拒绝需要审批的工具。
桌面 GUI 拉起的 sidecar 默认注入 `ALMA_TOOL_APPROVAL=ask`。

## 5. 子代理（Task 工具，`electron/tools/agentExecutor.ts`）

`Task` 工具让主 Agent 派生子代理去完成独立子任务（探索代码、查资料、并行写代码）。

- **子代理类型与工具集裁剪**：`SUBAGENT_TOOL_SETS`（第 404 行）按 `SubagentType` 规定每种专业子代理能拿哪些内置工具（例如只读探索型子代理不会给 Write/Edit），`getToolsForSubagent` 组装工具表，`getSystemPromptForSubagent` 给专属系统提示词，并在末尾附上 `buildSubagentEnvironmentNote(task)`（工作目录、平台、当前环境信息）。
- **执行策略（`CoderExecutionStrategy` / `resolveCoderExecutionStrategy`）**：编码类子代理可以选「内置模型循环」或委派给配置的外部编程 Agent（ACP 模型，如 Claude Code/Codex，`resolveExplicitACPModel`）。
- **步数预算（maxSteps）**：`executeAgent` 默认步数上限由 `resolveSubagentMaxSteps(task)` 计算（可用 `options.maxSteps` 覆盖），通过 AI SDK 的 `stopWhen: stepCountIs(remainingSteps)` 控制；`prepareStep` 里通过 `budgetStep` 做**预算倒数提示**——剩余步数不多时在 system/steer 消息里提醒子代理「还剩 N 步，请抓紧收尾」，避免子代理陷入死循环撞墙而没产出总结。
- **并发与隔离**：子代理可后台运行（`executeAgentInBackground`）或前台同步等待；支持 `SubagentDeltaTracker` 追踪子代理的流式 delta 并挂到父工具的嵌套消息里（`parentToolCallId` 标识，UI 折叠显示，避免嵌套流污染主消息气泡）。
- **完成回调**：子代理结束时触发 `fireSubagentDidCompleteHook` → `chat.subagent.didComplete` 插件钩子；空结果处理在 `emptySubagentResult.ts`。
- **Go 镜像**：Go 服务端跑子代理时通过 `electron/go-subagent-bridge.ts` 与 Node 的 `agentExecutor` 协作（保持工具执行与凭证在一个进程里）。

## 6. PTC（Programmatic Tool Calling，`run_script` 工具）

`electron/tools/ptcExecutorTool.ts` 是一个跨所有模型（OpenAI、Gemini、Anthropic、插件模型）通用的**编程式工具调用**原语：

- **思路**：模型不再一个接一个地单独发 tool_call（每次往返都要把中间大结果读一遍重发给模型，又慢又贵），而是**写一段简短的 JS/TS 程序**，在内置 **Bun 沙箱（`electron/bunSandbox.ts` 的 `bunSandbox`）** 中运行：
  - 程序里把 Alma 的其他工具当普通 JS 函数调用（通过本机回环 invoke 接口回调进工具执行器——与 `alma tool call` CLI 走的是同一条路，完全符合 skill-first 原则）；
  - 中间产生的大量工具结果（例如读取 20 个网页再过滤）留在沙箱内存里循环处理，**只有程序 `console.log` 打印到 stdout 的最终摘要返回给模型**——节省大量 token 与延迟（相关统计在 `ptcStats.ts` / `server-go/internal/ptcstats`）。
- **安全控制**：
  - `run_script` 本身在运行前**弹审批卡展示完整代码**（与 Bash 一致；开启 `security.autoApproveToolRequests` 自动批准则跳过）；
  - 沙箱内嵌套调用的每个工具**仍然各自走自己的 `execute` 与审批门**——例如模型在脚本里调一个高危 Bash 命令，依然会弹出 Bash 审批卡（不是进了沙箱就绕过权限）；
  - 沙箱默认超时 30s（`timeout` 可配），`allowNetwork` 可控制是否允许联网解析 npm 包；返回结果经过 `ptcResultShaping` 与 `spillOverflow` 整形防超大输出。
- 测试目录里看到的 `bunSandbox` 与沙箱审批挂起历史 bug（`run_script` hang family）在 `tool-approval.ts` 头部注释也有复盘记录。

## 7. Goal（目标驱动）与 Loop（循环驱动）

Alma 有两套让对话「不用人推就自己继续干」的机制，源码注释写得非常清楚（`electron/goal.ts`、`electron/loop.ts`）：

### Goal（`/goal`，`electron/goal.ts`）
- **模型来源**：类似 Claude Code 的 `/goal`（Stop hook）：给线程设一个完成条件（例如「所有测试通过且覆盖率 >80%」），每当回合准备停下时，由一个评判模型检查当前进展是否满足条件，回答 `yes` 则清除 goal 完成收工；回答 `no` 则把差距作为指导信息喂给 Agent 自动开启下一轮继续干。
- **持久化与限额**：属于 `thread` 而非内存 session，存在线程 metadata 里——App 重启、几周后再打开依然有效；同时记录 `outputTokens`（归因于 goal 驱动的 token 消耗，让花费可见）。
- **防无限烧钱保护**（头注释专门强调）：
  - 从外部渠道（Telegram 等）几小时后触发的 goal 也可能自动跑，因此必须有硬性最大轮次/预算边界，不允许无限循环；
  - 防止「goal 早已完成却因状态没清干净而一直开新 turn」（注释提到这类 bug 的历史）；
  - 连续多次评判失败/异常达到上限后自动放弃 goal，不再启动新回合。

### Loop（`/loop`，`electron/loop.ts`）
- 每隔固定 `intervalMs` 在同一线程重新发送一遍 `prompt`（例如 `/loop 5m 看一下 CI 绿了没`）。与 Goal 搭配哲学是：**Loop 提供节奏，Goal 提供终点线**——用固定节奏去轮询外部状态，直到 Goal 判断目标达成。
- **为常驻 App 做的三点设计修正**（区别于 Claude Code 的 `/loop`）：
  1. **持久化**：Claude Code 的 loop 绑定终端会话；Alma 在后台常驻，loop 存下来重启后依然有效；
  2. **必须过期（7 天上限 + 最大迭代次数上限）**：终端关掉 loop 自然死了，但 Alma 常驻后台，一个被遗忘的 loop 到下周还在偷偷花钱——所以强制 7 天过期和迭代次数天花板；
  3. **固定间隔，不做模型自调速**：Claude Code 有让模型自己决定下次等几分钟的动态模式，但那需要一个专用内置工具；Alma 坚持 **skill-first（不为此新增内置工具）**，用固定间隔轮询就够了。

## 8. Shell 钩子（File-based Hooks，`electron/hooks/hooksManager.ts`）

除了插件代码里的 `context.events.on` 钩子，Alma 还支持用户在文件 **`~/.config/alma/hooks.json`** 里配置外部 Shell 命令钩子（协议高度对齐 Claude Code Hooks）：

- **协议约定**：
  - 事件触发时，Alma 用 `spawn` 执行配置的命令，把事件上下文以 **JSON 通过 stdin** 喂给脚本；
  - 环境变量带 `ALMA_HOOK=true`；
  - 退出码语义：**`0` = 放行/继续**；**`2` = 阻断/取消**（`stderr` 作为阻断原因反馈）；
  - stdout 可选输出 JSON：`{ "decision": "allow" | "block", "reason": "...", "updatedInput": { ... } }`（`updatedInput` 可修改工具入参等输入内容）；
  - 单命令默认超时 **10 秒**（`timeout` 毫秒可自定义；超时视为阻断/失败安全处理）。
- **配置结构**：
  ```json
  {
    "hooks": {
      "tool.willExecute": [
        {
          "matcher": "Bash",
          "hooks": [
            { "type": "command", "command": "node /path/to/guard.js", "timeout": 10000 }
          ]
        }
      ]
    }
  }
  ```
  `matcher` 是正则（默认 `.*`），用来只匹配特定工具名或特定模式。
- **加载与优先级**：`hooksManager` 把外部 Shell 命令包装成 hook handler 注册进插件钩子注册表 `pluginHooks`（以虚拟插件 id `__file-hooks__`、**`priority: -10`** 注册——所以**插件代码注册的默认 priority 0 钩子先执行，文件 Shell 钩子后执行**），享受同样的分发与盲审隔离机制；通过 `fs.watch` 监视 `hooks.json` 外部编辑（300ms 防抖重载）。
- **Shell 执行细节**：通过 `sh -c <command>` 执行；超时先 SIGTERM、500ms 后仍未退出则 SIGKILL；stdout/stderr 各限 1MB 防撑爆内存。`matcher` 匹配对象：`tool.*` 钩子匹配工具名（`input.tool`），`chat.message.willSend` 匹配消息正文，其余匹配空字符串。
- **结果合并（`applyResult`）**：支持修改 `content`/`parts`（willSend）、`updatedInput.args`（tool.willExecute 入参）、**`result`（tool.didExecute 修改工具返回结果）**、`systemPrompt`（chat.system.transform）、`params`（chat.params.transform）以及 `cancel`（willSend / willExecute / app.willQuit）。
- **双重触发保护**：在 Go 服务器已经直接执行了 `hooks.json` 的 `app.ready` 规则时，Node 端调 `triggerExcept('__file-hooks__', ...)` 跳过文件规则，防止同一 shell 命令被执行两遍。
- **Go 服务端配合**：在 Go 服务器前置时，`GET/PUT /api/hooks` 的校验与持久化由 Go 负责（`hooks.json` 落盘），但**内存里的配置生效与 handler 注册在 Node 的 `hooksManager`**——所以 Go 会通过 `/__alma_go/hooks` 桥通知 Node 重新 apply/reload（见 `electron/go-b33-bridge.ts`）。

## 9. 记忆系统深度解析（`electron/memory-service.ts` 等）

Alma 的记忆是「**语义向量检索 + LLM 提取/去重 + 每日睡眠整理**」三层流水线，不是简单把聊天记录塞进 prompt。

### 9.1 存储与向量检索
- **向量扩展 `sqlite-vec`**：在 SQLite 里加载原生扩展 `sqlite-vec-<platform>-<arch>` 的 `vec0` 动态库（`vec0.dylib` / `.so` / `.dll`）建 `vec0` 虚拟表存向量，用余弦相似度做 KNN 检索。
  - 路径解析踩坑（PM-024）：npm 包的平台目录命名是 **`darwin` 而不是 `macos`、`arm64` 而不是 `aarch64`**；开发环境走 `require.resolve('sqlite-vec')`，打包环境要遍历 bundle 资源路径兜底，并回退到官方 `sqlite-vec` 默认 loader（`memory-service.ts` 开头 90 行全是这个解析逻辑）。
- **记忆元数据字段**：文本内容、`importance`（0–1 重要度，影响排序与保留优先级）、`durability`（`permanent` 永久 / `temporary` 临时）、`tags`（标签 JSON 数组）、`expiresAt` / TTL（临时记忆过期时间）、来源（`chat` / `manual` / `auto`）、命名空间 `userId`（**注意多平台多 Bot 隔离**：主对话、不同外部平台发送者、以及 Bot 的 `bot:<id>` 各有自己的命名空间；`linkedUserIds` 把同一用户跨 Telegram/Discord 等身份的命名空间关联起来共享记忆，而 Bot 间记忆互不污染——相关测试 `memory-owners.etest.ts`、`memory-platform.ts`）。

### 9.2 Embedding 模型来源（三种）
`EmbeddingProvider` 接口支持：
1. **OpenAI 兼容 API Embedding**：`text-embedding-3-small`（默认）、`text-embedding-3-large`、Google Embedding API、自定义 OpenAI 兼容 Base URL，或通过 **Magpie 网关**拉取的嵌入模型（`magpie-embedders.ts`）。
2. **本地离线 Embedding（`electron/local-embedding-service.ts`）**：基于 **`@huggingface/transformers`（transformers.js，ONNX 后端）** 下载并运行本地开源向量模型。源码里有精选模型列表 `LocalModelInfo`（`huggingfaceId`、向量维度 `dimensions`、体积标签），在 Worker 线程 `bin/embedding.worker.js` 中跑推理避免阻塞主进程——下载模型走 HuggingFace（或镜像源）。换不同维度的模型时需要「Rebuild Embeddings」重建向量表。

### 9.3 提取与去重流程
- **自动提取（`summarizeAndStoreMemories`）**：一轮对话结束后（非无痕模式 `isIncognito`），由记忆工具模型（`getMemoryToolModel`）读最近 4 条消息，输出一个 JSON 操作数组（`add` / `delete`），支持标记临时/永久、importance、tags；群聊场景只记主人（owner）相关信息并抽成 `PERSON:<name>: <fact>` 形式；外部渠道来源按 `platform:userId` 命名空间区分。成功后写入 `memoryExtracted` / `memoryExtractedAt` 等消息 metadata 防重复提取——但若因缺模型/缺向量被跳过，不应错误打上已完成标记（PM-474 修复内容）。
- **自动检索（`retrieveMemoriesForContext`）**：回复前用工具模型改写查询词（1.5s 预算 `MEMORY_REWRITE_BUDGET_MS`），做 `vec_distance_cosine` 余弦距离检索（`score = 1 - distance`），命中后批量更新 `lastAccessedAt` / `accessCount`（单事务）。注入位置在**对话消息中**（而非系统提示词）以保护 prompt cache（`turn-prompt.ts` 注释），并在注入文本末尾提醒模型「这只是部分相关记忆，完整记忆可用 `alma memory search/grep` 查找」。
- **⚠️ 源码默认值与官网文档不同**：代码 `getMemorySettings()` 的真实默认参数为 `enabled: true, autoSummarize: true, autoRetrieve: true, maxRetrievedMemories: 5, similarityThreshold: 0.1, queryRewriting: true`（官网文档写的默认 10 / 0.7 是早期值，且源码阈值默认 0.1 相当宽松、最大条数默认 5，希望精确控制请在设置 → 记忆里自己调大阈值或条数）。
- **本地离线嵌入模型**：内置精选 4 个 ONNX 小模型（`all-MiniLM-L6-v2` 384维 ~23MB、`bge-small-en-v1.5` 384维 ~33MB、`multilingual-e5-small` 384维 ~118MB、`paraphrase-multilingual-MiniLM-L12-v2` 384维 ~118MB），在 `embedding.worker.ts` Worker 中跑（q8 量化，最低可用内存要求约 1200MB 空闲）；云端嵌入默认向量表维度 1536，换模型时会自动调整向量表维度并支持「重建 Embeddings」（`rebuildEmbeddings`）。
- **时间线感知（`memory-chronology.ts`）**：处理新旧事实的时间先后与优先级（`MEMORY_TIME_RULES`、`requiresTemporalMediation`）。

### 9.4 「睡眠整理」系统（`electron/memory-sleep-service.ts`）
仿照生物睡眠巩固记忆，默认**每天凌晨 `03:00`（本地时间，`dailyTime` 可配）**触发；如果昨晚电脑关机错过了，下次启动过点后自动在后台补跑一次。

默认参数：`temporaryTtlDays: 30`（临时记忆 30 天过期）、`archiveRetentionDays: 30`（归档保留 30 天后再清）、`similarityMergeThreshold: 0.95`、`llmMergeLow: 0.75`、`llmBatchSize: 20`。

分三层从便宜到昂贵清理：
- **Layer 1 纯规则**：精确重复（同 `userId` 内）与过期 temporary 记忆归档；
- **Layer 2 向量自相似**：`cosine >= 0.95` 的近重复簇选出 survivor 合并；
- **Layer 3 LLM 合并**：`cosine ∈ [0.75, 0.95)` 的边界簇批量交工具模型判定 keep/merge/drop。
所有清理都是软删除进 **`memory_archive` 归档表**（带原因 `exact_dup` / `expired` / `similarity_merge` / `llm_merge` 和 `mergedInto` 指向 survivor），并记录 `memory_sleep_runs` 运行表，可在设置里恢复归档记忆。

注意：睡眠整理采用**归档（archive）**而非物理硬删除为主，降低误删不可恢复的风险；配合 `linkedUserIds` 注意不要跨身份合并错记忆（历史事故 `postmortem/603-the-nightly-tidy-mixed-whose-memory-it-was.md`「夜间整理混淆了不同人的记忆」正是修这个）。

## 10. Crystal（晶体）与记忆材料（进阶概念）

数据库表里有 `crystal_terms`、`crystals`、`crystal_bundles`、`crystal_materials`、`crystal_processed_anchors`——这是 Alma 个人知识沉淀的 **Crystal（晶体）** 系统（Go 包 `server-go/internal/crystal`），与日常事实记忆配合：把对话中提炼出的概念（term）、主题晶簇（crystal）与来源材料（materials）做结构化归档和关联，配合引用链接表（`reference_links`、`reference_snippets`）构成 Alma 的本地知识网络。普通对话用户无需直接管理 Crystal 表结构，主要由服务端自动整理流程和记忆管理界面维护。
