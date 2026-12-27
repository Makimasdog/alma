# Bot 与外部渠道（Telegram / Discord / 飞书 / 微信 / Email / 个人 Bots）

Alma 可以把 Agent 接到外部聊天平台：你不在电脑前时，通过 Telegram、Discord、飞书、微信给 Alma 发消息，Alma 在你电脑上执行工具、跑 Agent，再把回复推回聊天软件。

相关代码集中在 `electron/channels/`，Go 服务端对应 `server-go/internal/{channels,telegram,discord,feishu,weixin,...}`。早期设计文档见 `docs/telegram-discord-design.md`（注意：现状已远超该早期文档）。

## 1. 支持的平台总览

`electron/channels/channel-mapping.ts` 中 platform 类型为 `'telegram' | 'discord' | 'feishu' | 'lark' | 'weixin' | 'raft'`；此外还有 Email 和内置的个人 Bots / Rooms。

| 平台 | 连接方式 | 鉴权与安全 | 关键文件 |
| --- | --- | --- | --- |
| **Telegram** | 原生 `fetch` long polling `getUpdates`（不需要公网 IP） | Bot Token；`allowedUserIds` 白名单（空则全允许）；`ownerId` 标识主人 | `telegram-bot.ts`、`message-bridge.ts`、`telegram-group-gate.ts` |
| **Discord** | 懒加载 `discord.js` Gateway | Bot Token；`allowedGuildIds` / `allowedChannelIds` / `dmAllowed` | `discord-bot.ts`、`discord-bridge.ts`、`discord-chunks.ts` |
| **Feishu / Lark** | 官方 `lark-cli` 事件流（`lark-cli event consume im.message.receive_v1` NDJSON） | 扫二维码设备流注册（不存 app_id/app_secret）；`allowlistOnly` + `allowedUserIds` / `allowedChatIds` | `feishu-bot.ts`、`feishu-bridge.ts`、`lark-cli-manager.ts` |
| **WeChat（微信）** | iLink Bot API（`weixin-agent-sdk`）轮询 `getupdates` | 扫码登录获取 `bot_token`；`context_token` 按用户持久化到 `context-tokens.json` | `weixin-bot.ts`、`weixin-bridge.ts` |
| **Raft**（raft.build） | `@botiverse/raft-sdk/agent` External Agent | `sk_agent_*` credential，`settings.raft` | `raft-bridge.ts`、`raft-status.ts` |
| **Email** | IMAP 收件 / SMTP 发件（`imapflow` + `nodemailer`） | 单操作员邮箱账号配置 | `email-manager.ts`、`email-api.ts` |

注意：**Slack、WhatsApp、iMessage 目前不在支持列表中**（仓库无对应 bot/bridge 实现）。

## 2. 各平台细节

### Telegram
- `telegram-bot.ts`（约 3900 行）负责底层收发与 inline keyboard 按钮回调（审批、选项选择用按钮回传）。
- 支持语音、图片、文件、Forum 话题（topic）以及富文本（`telegram-rich-message.ts`、`telegram-rich-text.ts`）。
- 群组闸门 `telegram-group-gate.ts` 控制群里何时响应（@、回复等）。
- `ownerId` 用于区分「主人」与「外部人」：陌生人的私聊（`stranger_dm`）、主人在群里的发言（`owner_reply`）、外部人 @ 主人（`owner_mention`）可转交 **Personal Agent 分诊**（`TelegramExternalMessage`）。

### Discord
- 支持 slash commands：`/alma new`、`/alma threads`、`/alma stop`、`/alma model` 等，可为 Discord 子区（thread）创建并绑定 Alma thread。
- 消息长度受 2000 字符限制，由 `discord-chunks.ts` 自动拆分长回复。

### Feishu / Lark（飞书）
- **最大特点是用 `lark-cli` 做传输层**：通过 `lark-cli event consume` 的 NDJSON 事件流收消息（走 WebSocket 长连，不用公网 webhook）；API 调用走 `lark-cli api` / `lark-cli im`。
- **连接方式**：在设置里点连接会出现一个二维码，手机飞书扫码即完成应用注册/授权（`lark-cli-manager.ts` 调 `lark-cli config init --new`，状态机 `pending_scan` → `finalizing`）。Alma 本地**不保存 app secret**。
- **Feishu 与 Lark 是两个独立实例**：各自绑定 `brand`（国内飞书 / 国际 Lark）和独立的 `lark-cli` profile，可同时登录不同平台。
- 被拒收的白名单外消息会在设置里列出，方便一键把用户/群加进白名单；支持话题线程（`feishuMappingUserId`）和音频转文字。

### WeChat（微信）
- 扫码登录拿 `bot_token`（`get_qrcode_status` 长轮询）。
- `context_token`（会话上下文令牌）持久化到 `context-tokens.json`，重启 Alma 后不丢上下文。
- 支持图片、音频、视频、文件附件及引用上下文（`weixin-ref.ts`）。
- Go 侧也可以直接运行微信 bot 侧逻辑（`ALMA_GO_WEIXIN_BOT=1`，`server-go/internal/weixinbot`）。

### Email（邮件）
- 设计成**半自动、人在回路**：收到的邮件先成为 **Inbox Item（收件箱条目）**，而不是直接生成聊天线程；由你 @ 或指定后才进入处理，**回复草稿必须经你确认后才真正发出**。

## 3. 入站消息如何路由到 Thread

核心服务是 `electron/channels/channel-mapping.ts` 的 **`ChannelMappingService`**：

- 使用 SQLite 表 `channelMappings`（字段：`platform`、`externalChatId`、`externalUserId`、`threadId`、`isActive`）保存「外部聊天 ↔ Alma 线程」映射。
- 首次收到某外部会话消息时 `getOrCreateMapping` 自动 `createThread(..., defaultModel, workspaceId)`。
- 工作区选择优先级：`channelWorkspaceMap[channelId]`（渠道专用工作区）→ `general.defaultWorkspaceId`（全局默认）→ 默认 workspace。
- 群聊/话题细分：通过 `feishuMappingUserId`、Telegram group gate / topic id 等把群里的不同人/话题映射到不同 thread 或做隔离。
- 各 Bridge 的 `handleMessage` 支持内置斜杠命令：`/new`、`/threads`、`/thread`、`/stop`、`/model`、`/workspace`、`/status` 等（以及「继续」命令处理 `channel-continue.ts`）。
- 通用辅助模块：`inbound-dedupe.ts`（`BoundedSeenSet` 入站去重）、`bridgeEvents.ts`（从流式事件中提取顶层文本 delta、跳过子代理嵌套 part）、`silent-reply.ts`、`channel-effort.ts`、`memory-platform.ts`（按平台区分发送者标签，防止多平台记忆混淆）等。

## 4. 出站流式回复与「Go 脑模式」

### 传统 Node 模式
Bridge 订阅 `/ws/threads` 的 `message_delta` / `message_streaming` / `generation_completed` / `generation_error`：
- 流式期间用平台「编辑消息」模拟打字机效果（如 Telegram `editMessageText` 限频约 30 次/分，Discord 编辑限频 + 2000 字分片）；
- 用 `DeliveredMessageTracker` 防止流式片段与最终完整消息重复发送；
- 工具执行时发状态提示（例如 `🔧 Running bash …`），权限确认映射到平台按钮或回复指令。

### Go 脑模式（当前 Go 服务端默认开启）
Go 服务端在前面接管端口后，bot 的「大脑」（thread mapping 决策、开 turn、命令解析、watchdog 看门狗、typing 指示器、回复组织）默认由 Go 进程持有，Node 子进程只保留与平台服务器通信的 **transport（传输层）**：

- 开关：环境变量 `ALMA_GO_<BOT>_BRAIN=1`（默认启用；设 `ALMA_NODE_<BOT>=1` 可退回 Node 脑）。接线在 `electron/channels/go-brain-wire.ts`。
- Go 脑与 Node transport 之间通过内部回调接口通信：`POST /__alma_go/<bot>-brain` 与 `/__alma_go/<bot>-rt`。
- Go 侧包：`server-go/internal/{telegrambridge,discordbridge,feishubridge,weixinbridge,raftbridge}`。

## 5. 持久化个人 Bots 与 Rooms（`alma bot` / `alma room`）

除了「把 Alma 接到一个外部 Bot Token 上」，Alma 还支持创建多个**有独立人设、独立记忆、独立模型的内部 Bot**（参考 `electron/skills/bundled/bots/SKILL.md`）：

- **每个 Bot 拥有**：
  - 自己的 `SOUL.md`（人格与行为准则）；
  - 隔离的记忆命名空间 `bot:<id>`；
  - 独立的模型、workspace、头像与说话风格。
- **CLI 管理**：`alma bot list / show / create / from-template / update / delete / soul / dm / ask / consult / propose / join-group / leave-group / groups / routines / memory`。
  - `alma bot consult` / `ask` 允许你（或别的 Agent）向某个专业 Bot 咨询问题。
- **Rooms（Bot 房间）**：把多个 Bot 放进一个房间（也可以是 Team 频道或 Telegram/Discord/飞书/微信的外部群），每个群/房间设置响应模式 `on_mention`（@ 才说）/ `active`（积极发言）/ `silent`（旁听）。Room 有共享 Goal 与任务 DAG（`alma room list/create/status/members/pause/resume/post/history/goal/task/decision`）。
- **历史教训**：Bot 房间曾因并发读 SQLite 连接池耗尽导致整个服务卡死（见 `postmortem/415-room-of-four-froze-the-server.md` 与 [Postmortems](Postmortems.md)）。
- 实现位置：`electron/bot-lane.ts`、`server-go/internal/bots`、`server-go/internal/botlane`；原生桌面界面 `desktop-native/internal/app/bots_*.go`。
