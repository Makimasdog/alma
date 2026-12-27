# 多智能体编排（Lead / Legion / Swarm / Board / Team）

Alma 不只会聊天，还提供了一整套让多个 Agent 协同干活的机制。新手最容易混淆的是「这几个名字到底有什么区别」。先记住一句话：

> **Board 管「一堆互不相关的小任务」，Lead 管「一个需要拆解跟进的目标」，Legion 管「一支有编制的常备军打一场大仗」，Swarm 管「几个 coding Agent 在共享黑板上平等讨论协作」，Team 管「多个人各自用自己的 Alma 共享指定频道」。**

## 0. 一张表看懂定位

| 机制 | 核心隐喻 | 谁在指挥 | Agent 跑在哪 | 典型场景 | 设计文档 |
| --- | --- | --- | --- | --- | --- |
| **Lead** | 项目经理 / 指挥型对话 | 一个 Lead 对话 | 子线程：Alma chat 或 herdr chat（本机/远程） | 你给一个目标，它拆任务、派出去、盯进度、向你汇报 | `docs/lead.md` |
| **Board（看板）** | 四列任务卡看板 | 你（人）或卡片自己 | 每张卡对应一个 herdr chat | 一串互不相干的小任务，做完等你验收 | `docs/board.md` |
| **Legion（军团）** | 有军衔编制的军队 | 小队里的「指挥官」角色（也是 Lead 对话） | 小队成员的 herdr / Alma 会话，可分布在多台电脑 | 一个跨目录的大任务，需要计划、侦察、编码、审查分工 | `docs/legion.md` |
| **Swarm** | 共享黑板（Message Board） | 首个加入的成员成为 coordinator | 多个 herdr chat（claude/codex/pi） | 在 herdr 里输入 `/swarm <任务>`，让几个 Agent 互相对话协作 | `docs/swarm.md` |
| **Team（团队）** | 多人共享频道 | 组织者（Host） | 成员的 Alma 各自跑；频道内容提交到 Host | 团队同事通过邀请链接加入，只共享发到频道里的内容 | `docs/team-workspace-design.md` |
| **Personal Agent** | 你的私人总管（主对话） | 主对话（Main Conversation） | 后台 work thread 或 herdr chat | 邮件/消息分诊、后台派活、结果回传、预算与权限治理 | `electron/personal/` |

---

## 1. Lead：指挥型对话

**Lead**（`electron/lead/`）是一种特殊对话：它**只负责思考、拆解、派活和跟进，不亲自写代码或执行具体任务**。

- 它可以派生的子任务线程（`children`）既可以是 Alma 自己的 chat，也可以是 herdr chat（本机或远程电脑）。
- 派出的编码 Agent 类型不限于 10 种 herdr agent：`electron/lead/core.ts` 的 `AGENT_LABELS` 把 **Alma 自身**也算作可派遣的 Agent。
- 核心模块：
  - `electron/lead/core.ts`：纯状态映射、子任务生命周期、报告与 PR 阶段规则；
  - `electron/lead/skill.ts`：`LEAD_SKILL_BODY`，与 `electron/skills/bundled/lead/SKILL.md` 由测试保持一致；Alma 还会把 `alma-lead` 技能写入 herdr agent 的 skills 目录，让外部 Agent 也能当 Lead 或汇报子任务。
  - `electron/lead-status-cascade.ts`：状态级联。
  - Go 服务端镜像：`server-go/internal/lead/`（`ask.go`、`pull.go`、`route.go`、`service.go`、`hook.go`、`handoff.go`、`watch.go`）。
- 外部 Agent 汇报回来时，在对话里显示为一枚小标签（例如「小李：账单页导出 · 已完成」），点开看详情。

---

## 2. Board（看板）：卡片到四列

看板是一个四列看板：`todo`（待办）→ `doing`（进行中）→ `review`（待验收）→ `done`（完成）。

### 生命周期规则（`electron/board/board.ts` 的 `BoardService`）
1. **开跑**：把卡片（或看板默认）的 workspace/文件夹作为 cwd，用「卡片标题 + 正文」调用 `alma herdr new` 新开一个 herdr chat。
2. **自动流转**：
   - chat 工作中 → `doing`；
   - Agent 在等你回答（blocked）→ 留在 `doing` 并打上 **`needsYou`（需要你）** 标记；
   - Agent 停下 4 秒 → 自动移到 `review`，卡片上展示 `lastReply`（最后一条回复）；
   - chat 被关闭 → `chat.status = 'gone'`；
   - **`done` 和手动退回 `todo` 只能由人或 Personal Agent 触发**，Agent 自己永远不能把卡片移进 `done`。
3. **退回重做**：点「附说明退回」会把反馈发回**同一个 Agent 会话**继续改，而不是换人重来。
4. **自动运行（auto-run）**：新看板默认 `parallel = 5`（最多同时跑 5 张，`0` 为关闭，可调 1–20）。

### 上下文注入与存储
- 发给 Agent 的任务末尾会追加 `\n\n---\n[Board context]`（常量 `BOARD_CONTEXT_MARKER`），告诉 Agent 卡片 id、看板 id、所在列、其他打开卡片以及可用的 `alma board card/show/move/add` 命令。
- **附件**：存放在 `<userData>/boards/<boardId>/attachments/<cardId>/<name>`，先上传到 `.staging/` 再用 `attach: [id]` 认领（单个 ≤50MB、最多 30 个）；Agent 收到的是本机绝对路径。
- **项目内共享看板**：当 `project: true` 时，看板定义写入项目目录下的 `.alma/boards.json`（只含 id/name/agent/model/cards 等，不含 chat id、并发数、附件、历史；按 mtime/size 重读，项目文件优先），方便团队把卡片提交进 Git。
- **GitHub / Gitea 同步**：
  - Issues（`electron/board/issues.ts`）：用 `gh` / `gt`（或 `tea`）CLI，每 3 分钟同步、按标签过滤（最多 100 条），issue ↔ 卡片双向关联，移到 Done 时自动评论并关闭 issue；
  - Projects v2（`electron/board/projects.ts` / `project.ts`）：通过 `gh api graphql`（需 `project` scope）或 Gitea 28+ API 同步看板列 ↔ Status，冲突时 last-writer-wins。
- **Sync from agents（`POST /api/boards/:boardId/gather`）**：先把无主 herdr pane 收集为卡片（`tracked: true`），再让一个 chat 用 `alma herdr read` 自动补全标题和描述。
- 跨电脑：通过 `/api/alma-remote/<token>/<host>` 每 4 秒拉取远程电脑的 `/api/boards`；实时变更广播在 `/ws/threads` 上的 `board_changed` 事件。

路由在 `electron/board/routes.ts`（`/api/boards/*`），CLI 为 `alma board ...`，技能在 `electron/skills/bundled/board/SKILL.md`。

---

## 3. Legion（军团）：有编制的 Agent 小队

Legion 是用户的**常备 Agent 名册**。代码在 `electron/legion/`，数据落在 `<userData>/legion/legion.json`。

### 3.1 编制与军衔
- **Unit（队员）**：有呼号（Alpha/Bravo…）、角色（`cmd` 指挥官、`sco` 斥候、`eng` 工兵、`rev` 审查官）、所用 Agent（Alma、Claude Code、Codex、pi、omp、agy 等，见 `legion/core.ts` 的 `AGENTS`）、可选 model / computer（指定在哪台电脑跑）以及战绩（ops、wins、reworks、minutes、cost）。
- **Squad（小队）**：对应一个项目的一组固定队员。**一支小队同一时间只能有一个进行中的行动（operation）**。
- **军衔（Rank）**：从新兵（Recruit）到上校（Colonel）。`RANK_WINS = [0, 1, 3, 6, 10, 15, 22, 30]`（胜场门槛）；中尉（Lt）及以上还要求胜率 ≥ 80%。晋升时可挑一项能力（perk/ability）；被打回重做时记下的教训（lesson）会带进下一次简报。

### 3.2 四种角色与四种队形
| 角色 | 职责 |
| --- | --- |
| 指挥官（cmd） | 定计划、分任务、合并结果（本身是一个 Lead 对话） |
| 斥候（sco） | 动手前先读代码、摸清结构 |
| 工兵（eng） | 实际写代码 |
| 审查官（rev） | 审查改动，签字通过或打回 |

| 队形 | 规则 | 适用场景 |
| --- | --- | --- |
| `relay`（接力） | 一次一名工兵，做完并审查通过后下一名才开始 | 前后有依赖的任务 |
| `pincer`（钳形） | 按目录拆开，所有工兵并行开工，最后统一审查 | 可切分的大任务 |
| `race`（竞速） | 所有工兵做同一个任务，审查官留下最好的一份 | 没把握的难点 |
| `cover`（掩护） | 做一步、查一步 | 不能出错的改动 |

### 3.3 常备命令（Standing Orders）
每个队员接任务时都会拿到，指挥官全程可见，行动中途修改会立即广播给队员。包括：
- **预算**（新建小队默认 20 美元）与**时限**；
- **每人一个独立 worktree**；
- **永不推 main**（`never push main`）。

### 3.4 战役目标与出征三阶段
「战役目标」（objective）是一条判定「做完没有」的 shell 命令，例如 `go test ./...`。

1. **Briefing（作战简报）**：斥候先读代码 → 指挥官输出分回合计划（rounds）、谁做什么、预计耗时/花费，以及文件级**冲突**（两人要改同一文件时列出，由人指定归谁）。**在你确认前，除了斥候没有人改代码。**
2. **Battle（战斗中）**：按轮次通过 `alma legion spawn <callsign>` 启动队员（复用 `alma lead spawn` 能力）。后台监控循环：
   - 每 **4s** 读取指挥官的 Lead children 更新成员状态与时间线；
   - 队员等待人回答时自动转成问题（ask）并推送手机通知，直接在军团页点选答案即可；
   - 每 **30s** 统计消耗，超出预算全队暂停并询问（加预算继续或结束）；
   - 无人在工作但行动未结束时，**3 分钟**后提醒指挥官继续，多次叫不动则通知你。
   - **Hex 地图**：`op.board.regions[]` 按目录在代码库中的 churn 排布，状态分 `idle` / `active` / `taken` / `conflict`。
   - **多电脑基地（Bases）**：每台电脑是一个基地，`slots` 按 CPU 核数一半计算并限制在 2–8；`orders.base = 'auto'` 按工具链与空闲程度选机（`legion/place.ts`、`sysinfo.ts`）。
3. **Debrief（复盘）**：运行所有 objective 命令。全部通过记为胜利，队员 `wins` 加一并评 MVP；未通过则行动继续并指出失败项。

代码组织：`electron/legion/core.ts`（纯规则）、`legion.ts`（`LegionService` 主服务）、`battle.ts`、`cost.ts`、`place.ts`、`routes.ts`（`/api/legion/*`）。CLI：`alma legion init / deploy / status ...`。桌面原生页：`desktop-native/internal/app/lg_page.go`（路由 `/agents/legion`）。Go 服务端：`server-go/internal/legion/`。

---

## 4. Swarm：herdr 聊天里的共享黑板

Swarm（`electron/swarm/`，设计见 `docs/swarm.md`）仿照 Antigravity CLI 的 `/swarm`：多个 coding Agent 各自在自己的 herdr chat 里干活，靠一块共享消息板协作。

- **入口**：在 Claude Code / pi / Codex 的 herdr chat 里输入 `/swarm <任务>`。Swarm 技能不在 `bundled/` 目录里，而是硬编码在 `electron/swarm/skill.ts`（`SWARM_SKILL`），由 `send-skill.ts` 以 `alma-swarm` 名字安装到各 Agent skills 目录（并有防冲突逻辑避开 agy 自带 `/swarm`）。
- **成员与角色**：第一个执行 `alma swarm add` 的 chat 成为 **coordinator**（协调者），之后加入的是 **workers**；worker 还可以有自己的 **helpers**（`parent` 指向该 worker）。此外还有虚拟成员 `you`（人类）和 `monitor`。
- **黑板消息格式**（`board.jsonl` 追加存储）：
  `{ seq, agent, text, time, channel?, to[], all?, kind?, refs[] }`
  - `@name` 唤醒指定成员；`@web` 通知一组；`@all` 全员；`@#channel` 指定频道；`@you` 叫人；
  - `#4` 引用第 4 条消息；`[done]` 标记完成；
  - 支持多频道（main + 自建/订阅/归档频道）。
- **门铃（Doorbell）机制**：`SwarmService`（`electron/swarm/swarm.ts`）每 5s tick 一次，当一条提及某成员的 post 到达且该成员所在 herdr chat **处于空闲**时，才把这条 post 打进它的 pane——不会打断正在生成的回复。
- **卡死（Stall）监控**：3 分钟没有任何成员在工作 → 给 coordinator 发 stall 提醒；之后至少间隔 10 分钟才再提醒，最多提醒 3 次。
- **存储**：`<userData>/swarms/<id>/` 下的 `swarm.json`、`board.jsonl`、`plan.json`。
- **路由与界面**：`/api/herdr/swarm/*`（`electron/swarm/routes.ts`，add/post/read/wait/status/plan/kill/channel/end）；支持切模型时自动向 pane 发 `/model`；成员可由 `BoardHerdrHost.start()` 新开 herdr chat。原生桌面页 `desktop-native/internal/app/hdc_swarm.go`，移动端 `ios-native/Alma/Agents/AgentSwarm*.swift`、`android-native/.../agents/AgentSwarm*.kt`；活跃 swarm 存在时 Go 服务器保持 Node 子进程在线（`server-go/internal/server/lazy.go`）。

---

## 5. Team（团队）：多台 Alma 之间的共享频道

Team（`electron/team/`）让一个人在自己电脑上「托管团队」，其他人用自己的 Alma 通过邀请链接加入。**核心边界：只有发到团队频道里的内容会被共享，你的私人对话永远不会离开你的电脑。**

### 5.1 设计原则
1. 草稿不出机（成员可以只写 `--draft` 不提交）；
2. 大脑在本地（AI 推理在各自机器上）；
3. 引用必须 Host 可解析；
4. 确认态归人；
5. **单向连接**：只有成员主动连 Host，Host 永不主动回连成员；
6. 能力边界是白名单（`project_config.restricted`）。

### 5.2 实现结构
- **Host 监听**：`electron/team/host.ts` 在 `0.0.0.0:<port>`（默认 **`23111`**，`DEFAULT_TEAM_PORT`）独立监听，只暴露 `/api/team/*` 和 `/ws/team`。成员用 Bearer token 鉴权（`timingSafeEqual` 比较）。
- **邀请**：在 设置 → 团队 → 邀请 生成邀请链接。**一次性**（只能邀请一人）、**7 天后过期**、可随时撤销。默认开启「随处可达」——Host 会额外起一条 `MobileRelayClient` 隧道经 Alma Relay 发布邀请，不需要端口转发（也可关掉只用局域网链接）。邀请页把 `alma://team/join?link=…` 深链交给桌面 App。
- **数据表**：`team_members`、`team_invites`、`team_channels`（白名单，唯一可见线程）、`team_membership`、`team_audit`、`team_policy`。
- **存储细节**：作者、回复关系、来源标记存在 `chat_messages.metadata` 的 `teamAuthor` / `replyToSlotId` / `source: 'team'` 中。
- **成员端**：`electron/team/client.ts`（`TeamClient`）负责本机 loopback 代转请求到 Host，token 不暴露给 UI 层。
- **频道里的 Alma（`team_policy`）**：模式有 `silent`（对成员完全沉默）/ `on_mention`（被 @ 才答）/ `topics`（按话题触发），支持按成员/按频道限频（`decideTeamAlma`），通过 `team_audit` 审计记录限频。
- 本机 API 入口：`electron/team/api.ts`（`/api/team/*`，Host 直读本地 ledger，成员端走 `TeamClient`）。Go 镜像包：`server-go/internal/team*`（`team`、`teamhost`、`teammember`、`teamws`）。
- 已知限制：通过 relay 的团队邀请隧道历史上使用明文模式（不叠加 E2E）；P2 阶段的共享文件/MCP、审计面板 UI 等部分设计未完全落地（见 `docs/team-workspace-design.md`）。

---

## 6. Personal Agent、Poppy、Magpie 与 Support（容易混淆的四个角色）

### 6.1 Personal Agent（个人代理，`electron/personal/`）
用户的「主对话」（main conversation）+ 后台自治运行体系，做四件事：

1. **结果回传**：后台 routine、dispatch、转交消息完成后，把简短结论投回主对话并附原 thread 链接（`reportResults`）。
2. **Dispatch（派活）**：`alma personal dispatch` 把大任务交给独立 work thread，主对话只留结论；编码任务交给 herdr chat。`codingGate` 会阻止主对话/后台直接执行 build/git/release 等命令，除非用户明确授权（`ALMA_USER_SAID_DIRECT=1`）。支持 `--effort` / `--model` 覆盖。
3. **Routing / Triage（外部消息分诊）**：新邮件、Telegram 陌生人 DM / 群消息通过 `alma personal inbound` 交给主对话判断：**忽略 / 告知用户（可打断）/ 交给新或已有线程处理**。macOS 上还能读 Notification Center 的 SQLite 通知作为来源（`macNotifications.ts`，需完全磁盘访问权限）。
4. **Governance（治理）**：`policy.ts` 定义动作类别 `web` / `browser` / `files` / `send` / `spend` 各自的策略 `allow | ask | never`；每日预算 `dailyBudgetUsd` 默认 **5 美元**；`/api/personal/runs` 统一列出运行记录并提供审批卡。后台任务监视由 `herdr/watch.ts` 的 `HerdrTaskWatches` 承担。

状态目录：`~/.config/alma/personal`（或开发数据目录）；Go 服务端对应 `server-go/internal/personal/`。

### 6.2 Poppy（Personal Agent Protocol）
Poppy **不是** Alma 的个人代理，而是外部网站/公司对个人 Agent 开放的**访问协议**（技能 `electron/skills/bundled/poppy/SKILL.md`）：

- `alma poppy discover <domain>` 查询 `https://<domain>/.well-known/poppy.json`（缓存 10 分钟），看对方开放哪些能力；
- `alma poppy request` 用 **Alma 自己签名的 Poppy Session 头**（HTTP Message Signatures / Web Bot Auth）调用允许的目标——**密钥由 Alma 持有，Agent 本身接触不到私钥**；
- Go 实现：`server-go/internal/poppy/`（`identity.go`、`jwt.go`、`discover.go`、`dest.go`、`fetch.go`），CLI `alma poppy discover/request/tasks`。

### 6.3 Magpie（本地模型网关）
Magpie 不是编排器，而是一个**模型网关 / 账户聚合网关**：

- `electron/magpie-provider.ts`：`MAGPIE_PROVIDER_ID = 'magpie'`，Magpie 连接器通过 `POST /api/providers {type:'openai', baseURL}` 接入时归并到内置的 Magpie Provider 卡下；Go 对应 `server-go/internal/providers/`。
- `electron/magpie-embedders.ts`：从 Magpie 查询 `?kind=embedding` 的嵌入模型用于记忆向量。
- `electron/magpie-agent.ts`：请求携带 `sk-magpie-` 网关 key 时把 `User-Agent` 改为 `Alma/<version> ...`，让另一台机器上的 Alma Server 在 Magpie 侧被识别为 Alma 客户端。
- 侧边栏「剩余额度」也会列出 Magpie 管理的账号额度。

### 6.4 Support（零权限官方客服，`electron/support/`）
内置在 设置 → 关于 里的官方客服机器人（设计 `docs/support-bot-design.md`），刻意做成**沙箱与最小权限**：

- 独立生成通道，**工具集为空**（无 tools、无引用、无记忆、无技能），会话只在内存，关闭或闲置 30 分钟即销毁；
- `defense.ts` 确定性本地规则：入站 `screenInbound` 拦截索要凭据/危险命令等（`terminate` 或 `warn`）；出站 `screenOutbound` 匹配用户真实 API key 及 `sk-`/`ghp_`/`xox.`/`AKIA`/`AIza`/PEM 等密钥形状，一旦命中直接阻断输出；
- 四个固定出证器（版本信息、rearview 异常摘要、任务状态、rearview 片段）只能由用户手动放进输入框，客服不能自己去读文件；
- 知识包 `pack.md` 打进签名 bundle，远程知识包必须验证 **ed25519 签名**；`triage.ts` 提供不依赖 LLM 的离线关键词分诊；
- 路由 `/api/support/session` 等（`support-api.ts`，SSE 流式输出）。

## 相关页面
- [Herdr 集成](Herdr-Integration.md) — herdr pane 的发现、启动与屏幕解析
- [Bot 与外部渠道](Bots-and-Channels.md) — Telegram / Discord / 飞书 / 微信机器人与持久化个人 Bots
