# Node 后端与服务端核心架构（electron/）

本页聚焦 Alma 后端的 Node/TypeScript 部分（代码物理上位于 `electron/` 目录）：HTTP/WS 服务器入口、数据库与迁移、消息树与 `activePath`/`slot_id` 模型、流式生成精确流程、模型工厂与鉴权、WebSocket 频道和 REST API 分组。

> **阅读前提**：桌面安装包和官方服务端默认是 **Go `alma-server` 在前、Node 子进程在后**（见 [Go 服务端架构](Server-Go-Architecture.md)）。下面讲的 `electron/server.ts` 逻辑，路由层大部分已在 `server-go/internal/` 有同行为镜像；Go 没接管的以及插件宿主、ACP 子进程、本地模型等仍由这里的 Node 服务执行。单独执行 `pnpm serve`（`node bin/server.mjs`）时，则是**纯 Node 模式**承担全部流量。

## 1. 代码规模与文件组织（先有个直观认识）

`electron/server.ts` 是一个 **约 47,000+ 行的巨型文件**，顶部有 **500+ 条 `import`**。`electron/` 根目录有约 760 个 `.ts` 文件（含测试），`electron/services/` 另有 60+ 个服务文件。

**组织方式的反常识之处（源码核实）**：
- **没有 `electron/routes/` 目录，也没有使用 `express.Router()`**。绝大多数路由直接以 `this.app.get(...)` / `this.app.post(...)` 形式内联注册在 `APIServer` 类的 `setupRoutes()` 方法里（`server.ts` 约 6179 行开始，一直延伸到约 10860 行的 404 catch-all 与 Web UI 静态托管），按业务块用注释分段。
- 少数领域模块把自己的路由打包成 `registerXxxRoutes(app, deps)` 函数，由 `setupRoutes()` 调用挂载，例如：
  `registerHerdrRoutes` / `registerHerdrComputerRoutes`（herdr）、`registerHerdrRemoteRoutes`（herdr-remote）、`registerBoardRoutes`（board）、`registerSwarmRoutes`（swarm）、`registerLeadRoutes`（lead）、`registerLegionRoutes`（legion）、`registerLiveTranslateRoutes`（实时翻译）、`registerReferenceRoutes`（引用双链）、`registerCrystalRoutes`（Crystal）、`registerThreadBriefRoutes`（线程简报）、`registerSupportRoutes`（官方客服）、`registerEmailRoutes`（邮件）以及 `projectCard` / 项目文件夹相关路由。
- 出现频率最高的路由前缀体量排名（仅 `server.ts` 内 `this.app.*` 调用次数）：
  `/api/workspaces`（74 次）、`/api/threads`（43 次）、`/api/iab`（36 次）、`/api/computer-use`（30 次）、`/api/activity-recorder`（22 次）、`/api/chrome-relay`（21 次）、`/api/plugins`（20 次）、`/api/memories`（20 次）、`/api/tts`（16 次）。

## 2. 入口、启动顺序与中间件

### 2.1 入口链（`electron/headless/server-entry.ts`）
1. 第一行立即设 `process.env.ALMA_HEADLESS = '1'`——在加载任何业务模块之前声明 headless 模式，使所有 `import { app } from 'electron'` 经由 `electron/headless/electron-shim.ts` 提供 Node 实现。
2. **stdin 看门狗**：若 `ALMA_STDIN_WATCHDOG=1`（Go 父进程拉起时设置），删掉 env 标记并监听 `process.stdin` 的 `end`/`error` → `hardExit(0)`。父进程一死管道关闭，Node 立刻自杀，不留孤儿进程（替代容易被杀软当木马的 `--import=data:...` 参数方案）。
3. `dropStrayGoGates(process.env)`：如果环境里没有 `ALMA_GO_BRIDGE_SECRET`（说明本 Node 是用户单独启动的，不是 Go 的子进程），把继承来的所有 `ALMA_GO_*` 变量全部删掉，防止误判自己处在「Go 前置」模式。
4. 解析 CLI 参数（`electron/headless/cli.ts`）：`serve`（默认）/ `pair` / `unpair` / `status` / `chat` / `update` / `help` / `version`。
   - `chat` 子命令会启动 `tui.mjs --no-serve` 并把 `ALMA_API_URL` 指向本机后端——这就是 `alma-server chat` 的实现方式。
5. `locateResources()` 定位 `ALMA_RESOURCES_PATH`，若 `resources/web/index.html` 存在则设 `ALMA_WEB_DIR`。然后动态导入 `APIServer`，调 `initContextLimits(userData)`、`new APIServer(port)` 与 `await server.start()`。

### 2.2 `APIServer.start()` 的启动顺序
1. **数据库与密钥**：`await databaseService.initialize()`（建表 + 迁移 + PRAGMA + 记忆服务初始化）、`secretsService.encryptStoredSecrets()`（把早年遗留的明文 secret 启动时加密密封）。
2. **代理与自更新**：`installGlobalProxyDispatcher()`（安装全局 undici ProxyAgent，让**插件代码里直接写的裸 `fetch`** 也自动走用户在设置里配置的 `network.proxy` 代理，而不仅是 SDK 内部 fetch）、`startSelfUpdater(...)`。
3. **默认数据与邮件**：初始化默认工作区、回填 Lead parentId、启动邮箱轮询 runner。
4. **后台并行加载**（不阻塞端口监听太久）：模型能力缓存初始化、网关限额刷新（`startGatewayLimitsRefresh`）、AIHubMix 模型目录、`mcpClientManager.initialize()`、`skillsManager.loadSkills()`、`hooksManager.initialize()`、`pluginManager.loadPlugins()`（插件加载完后触发 `app.ready` 插件钩子）、监听 provider 变更广播 `provider_updated`。
5. **端口绑定**（`listenPort`）：
   - 若环境变量 `ALMA_LISTEN_PORT` 有值 → 监听该端口（**Go 服务端在前台时 Node 只听这个私有回环端口**）；
   - 若是 daemon 模式（`ALMA_DAEMON=1`）→ 必须绑定指定配置端口（3 秒超时失败）；
   - 普通模式 → 从配置端口（默认 23001）起调 `findAvailablePort()` 自动向上递增找空闲端口；
   - **监听地址永远是 `'127.0.0.1'`**（`createServer(this.app)` → `listen(boundPort, '127.0.0.1')`），绝不直接暴露到公网 `0.0.0.0`。
6. `setupWebSocket()`、恢复 Loops（`restoreLoops`）与定时发送（`restoreScheduledSends`）、启动手机中继（`syncMobileRelayFromSettings`）。
7. **启动后命名步骤 `runStartupSteps`**：生成 API spec、回填双链引用（references）、清理 30 天回收站（`threadTrashPurge`）、线程自动归档（`threadAutoArchive`）、worktree 自动清理等。
8. 优雅关闭：收到 `SIGINT`/`SIGTERM` 时停止 computer-use helper、停止聊天 bot（`stopChatBotsForExit`），然后 `hardExit`；自更新重启通过约定退出码 `RELAUNCH_EXIT_CODE` 通知父进程重拉。

### 2.3 Express 中间件流水线（`setupMiddleware()`，顺序严格有意义）
1. 诊断桥 trace（仅 `ALMA_GO_BRIDGE_TRACE=1`）；
2. **Go 广播顺序保证**：若前端有 Go 的 settings/providers WS，包装 `res.end`——等 `goSyncQueue`（写数据库后发给 Go 的同步通知队列）刷完才结束 HTTP 响应，**保证客户端收到 HTTP 200 时广播也已经发出**（防客户端收到响应后拉新数据却读到旧广播顺序）；
3. **`originGuard`**（替代通用的 `cors()`，详见 2.4 安全模型）；
4. 包装 `res.json` 使用 **`wellFormedJsonStringify`**——强制把非法孤立的 UTF-16 surrogate 字符转义（防止模型或工具输出半截损坏的 emoji/Unicode 代理项导致整个 JSON 响应解析失败，进而让一整条线程打不开）；
5. 手机在线状态打点（`mobilePresence.touch()`）与吊销设备拦截：带 `x-alma-device` 头且已被吊销的请求一律 **403 `{"error":"device_revoked"}`**；
6. **幂等请求中间件**（`createIdempotencyMiddleware`，`electron/idempotent-requests.ts`）：手机经网络隧道重试的 POST 发送只执行一次（配合请求头 `X-Alma-Idempotency-Key`）；
7. 诊断延迟埋点（只记录 API 家族名与字节数）；
8. **50MB `express.json()` / `urlencoded()`**：但 `/api/herdr/upload`、看板附件上传（`/api/boards/attachments`）和 `/api/herdr-remote/` 远程代理前缀**跳过 body 解析保留 raw stream**（否则大文件或流式隧道会被提前吃光 body）；
9. 空 body 兜底 `req.body = {}`；
10. 对 `/__alma_go/*` 回调包进 `runInLlmSession(...)`——把 Go 替某聊天发起的工具调用归回该线程的用量/日志会话；
11. 挂载 `/api/gallery/cache` 静态缓存目录与请求日志。

### 2.4 安全模型（没有统一登录密码，靠什么防攻击？）
Node 监听端口**没有统一的用户名密码 / Bearer Token 登录**（除了下述特定子系统的 token），安全边界由以下几层共同构成：

| 层 | 机制 |
| --- | --- |
| 网络边界 | 只绑 `127.0.0.1`（Go 子进程的私有端口 `ALMA_LISTEN_PORT` 也只绑 loopback）；需要外网/跨机访问必须经配对加密的 E2E 隧道或中继，不要直接把 23001 端口暴露公网 |
| **Origin/Host 守卫（防网页与 DNS 重绑定）** | `electron/origin-guard.ts` 的 `originGuard`（HTTP）与 `verifyClient` 里的 `checkRequest(req)`（WS 握手）：<br>• 校验 `Host` 必须是 IP、单标签主机名、`.localhost` / `.local` / `.internal` 结尾，或在 `ALMA_ALLOWED_ORIGINS` 白名单内（拦截 DNS rebinding 把恶意域名解析到 127.0.0.1）；<br>• 有 `Origin` 时必须与请求自身地址同源（或显式列在 `ALMA_ALLOWED_ORIGINS`）——**别的本机端口也不行**，因为 Artifact 预览网页就跑在别的本地端口；<br>• `chrome-extension://` 来源仅放行 `EXTENSION_PATHS = {'/api/browser-relay/config', '/ws/browser-relay'}` 两个路径；<br>• 无 `Origin` 时检查 `sec-fetch-site` 头：`cross-site`/`same-site` 来源只放行被动读取的 GET/HEAD（登录回调、图片加载），拒绝跨站 POST；<br>• 拒绝时返回 **403 `ORIGIN_REFUSED`**。curl/脚本没有浏览器 Origin 头因此正常工作 |
| 手机设备头 | 已配对手机每个请求带 `x-alma-device` 头，吊销后 HTTP 403 / WS `close(4403, 'device_revoked')` |
| Go 内部桥 | `X-Alma-Go-Secret`（`isGoBridgeRequest` 校验），`/api` 外部调用不能伪造（代理层也会剥掉外部带来的该头） |
| 特定通道 token | `/ws/browser-relay?token=` 校验 `chromeRelayManager.validateToken`；`/ws/iab-rtc-bridge` 用每次启动随机 per-run token；PTC 沙箱调用工具回环接口用 PTC session token（不匹配返回 401） |

> **环境变量补充**：在原生 Go 服务端接管 `/api/health` 等时，Node 的 `ALMA_PORT` 可能被设为公网端口用于生成 URL，而实际监听端口来自 `ALMA_LISTEN_PORT`。`ALMA_DAEMON=1` 表示这是被系统服务托管的后台守护进程。

## 3. SQLite 数据库与迁移机制（重要：以代码为准）

### 3.1 文件位置与驱动
- 驱动：`better-sqlite3`（用 `createRequire` 加载，防 esbuild 打包路径问题）+ `drizzle-orm/better-sqlite3`；代码里 Drizzle 查询和手写原生 SQL 混用（`database-schema.ts` 定义了 46 个 Drizzle `sqliteTable`，另外约 71 张表直接在 `createTables()` 里用原生 SQL `CREATE TABLE IF NOT EXISTS` 创建）。
- 数据库文件：**`<userData>/chat_threads.db`**。
- `userData` 解析优先级（`electron/headless/electron-shim.ts` 的 `getDefaultUserDataPath()`）：
  **`ALMA_DATA_DIR`**（环境变量或 `--data-dir`）> macOS `~/Library/Application Support/alma` > Windows `%APPDATA%\alma` > Linux `$XDG_DATA_HOME/alma` 或 `~/.local/share/alma`。

### 3.2 PRAGMA 设置（`initialize()`）
- `journal_mode = WAL`（读写并发不互斥，Go 与 Node 双进程共享同一个库文件的基础）；
- `busy_timeout = 5000`（遇锁等待最多 5 秒）；
- `foreign_keys = ON`；
- `synchronous = NORMAL`；
- `cache_size = -64000`（默认约 64MB 页缓存；`ALMA_GO_DB_READS=1` 时为 `-8000`）；
- `temp_store = MEMORY`；新库设 `auto_vacuum = INCREMENTAL`，启动 60 秒后开始周期性 `incremental_vacuum(256)` 分片回收空闲页；
- 初始化结束后台启动 `memoryService.initialize(sqlite)`、`memorySleepService.start()`（每日记忆睡眠整理）、`localEmbeddingService.initialize()`（若 `sqlite-vec` 扩展不可用，则记录诊断并禁用向量记忆）。

### 3.3 ⚠️ 迁移机制的真实现状（CLAUDE.md 过时表述纠正）
`CLAUDE.md` 里写「在 `runMigrations()` 方法里加迁移」——但**当前 `electron/database-sqlite.ts` 源码中并不存在 `runMigrations()` 函数**（全仓搜索无此函数名）。实际的迁移分三种形式，全部在 `initialize()` 调用的 **`createTables()`**（约 504 行起）及其末尾执行：

1. **幂等列添加（最常用，新加字段用它）**：在 `createTables()` 的建表语句之后，直接写 `try { this.sqlite.exec('ALTER TABLE <table> ADD COLUMN <col> <type>'); } catch {}`（SQLite 不支持 `ADD COLUMN IF NOT EXISTS`，重复执行抛错被 catch 吞掉即幂等）。新字段同时也要加到 `CREATE TABLE IF NOT EXISTS` 建表定义里，让新库一次到位。
2. **外部 SQL 常量迁移**：三个专门的引用/时间索引迁移常量直接 `sqlite.exec`：
   - `TEMPORAL_INDEX_MIGRATION`（`electron/references/temporalIndex.ts`）
   - `TIME_CLUES_MIGRATION`（`electron/references/timeClues.ts`）
   - `TEAM_TIME_CLUES_MIGRATION`（`electron/references/teamTimeClues.ts`）
   以及 `createFtsTable()`（FTS5 全文搜索表 `messages_fts` + jieba 中文分词，`FTS_VERSION = 6`）。
3. **一次性命名迁移（需要复杂数据搬迁时用）**：
   用 **`migrations` 表**（列 `name TEXT PRIMARY KEY, executed_at TEXT NOT NULL`）记录已执行过的迁移名：
   - 执行前 `hasMigrationRun(name)` 查表，执行成功后 `markMigrationComplete(name)` `INSERT OR REPLACE`；
   - 其他模块也可调通用的 `hasNamedMigrationRun` / `markNamedMigrationComplete`（约 6623 行）；
   - 例子：`migrateProvidersTableRemoveTypeConstraint`、`migrateAihubmixBackupDomain`、`migrateDuplicatePredefinedProviders`、`migrateProviderAvailableModels`、`migrateProviderModelsToIds`、`migrateMCPOAuthTokensRemoveForeignKey` 等（统一在 `createTables()` 末尾约 2240–2275 行调用）。
4. **Go 镜像约束**：`createTables()` 的 DDL 与 SQL 级迁移在 `server-go/internal/schema` 有逐行镜像，由 `server-go/scripts/schema-golden.sh` 做 golden 比对——**改了 Node 的建表/迁移结构，也要同步更新 Go `internal/schema`（和 Drizzle `database-schema.ts`）**，否则纯 Go 初始化或 schema 对拍会失败。

## 4. 消息树、版本分支（`slot_id`）与原子替换

Alma 的消息存储不是「一排扁平 id」，而是一棵支持多版本分支的树。读懂这几个列就全明白了：

`chat_messages` 的关键列：
- `id`：存储行主键，格式形如 **`${threadId}--${uiMessage.id}`**；
- `thread_id`、`parent_id`（父消息 id，指向树的上一层）、`depth`（树的深度）；
- **`slot_id`**：**同一个逻辑位置的多个版本共享同一个 `slot_id`**！例如第 3 条用户消息被你 Edit 修改了两次，数据库里会有 3 行不同的 `id`、相同的 `slot_id`、`parent_id` 相同——UI 底部那个 `< 1/3 >` 的版本切换箭头就靠 `slot_id` 查兄弟版本（`getMessageVersionInfoByThreadId` / `resolveMessageBySlot`）；
- `parent_tool_call_id`：子代理产生的消息挂到父代理的某个工具调用 id 下（嵌套消息，不属于主对话顶层列表）；
- `message`：JSON 序列化的完整 `UIMessage`（含 `parts` 数组：text / reasoning / tool-* 等）；`metadata`：JSON `ChatMessageMetadata`（`optimisticId`、用量、`stopped` 标记、`loadedTools`、`teamAuthor` 等）；`timestamp`、`created_at`/`updated_at`。

### `activePath` 与 `savedTails`（在 `chat_threads.metadata` JSON 里）
- **`activePath: string[]`**：当前激活路径上所有消息 `id` 的有序数组。
- **`savedTails: Record<messageId, string[]>`**：**当你切到同一位置的旧版本分支时，原来新版本下面的那条「尾巴」（后续对话链）先被截下来存进 `savedTails[切走时的消息id]`**；等你以后切回这个新版本时，能从 `savedTails` 把它的后续对话完整恢复出来，而不是丢光后面聊的内容！（`selectVersion(threadId, currentMessageId, newMessageId)` 就是干这个的：保存当前尾部、恢复目标版本尾部、写回 `activePath`，单事务完成。）
- `readThreadWithMessages()`（约 4285 行）读取线程时会做**树审计与修复**：懒初始化缺失的 `activePath`、确保每个 `slot_id` 在路径上最多只有一个成员、剔除已不存在的死 id（注意 `_activePathRebuilt` 标记：只允许做严格扩展式的补齐，避免每次启动都把用户主动切换的分支强行改回最新）。
- **分页读取**：`GET /api/threads/:id` 支持 `?tail=N` 或 `?before=<id>&limit=N`（`ThreadWindowRequest`）只取消息窗口，长线程不必每次全量加载几千行；`getThreadWithMessages` 用 deferred transaction 读，遇 `SQLITE_BUSY` 自动升级为 `immediate` 重试。

### 回合写入与替换的关键函数（`database-sqlite.ts`）
| 函数 | 作用与事务边界 |
| --- | --- |
| `addMessage(threadId, uiMessage, opts)` | 插入或更新消息。插入新行走 `this.sqlite.transaction(...)`：`opts.replaceAtMessageId` 时先调 `beginReplaceAtSlot` 截断路径，然后插入新行、必要时写时间线索（chronology）、更新线程 `updatedAt`、`appendToActivePath` 时把新 id push 进 `activePath`。**已存在行则直接 update**（流式中途更新默认带 `skipFtsIndex: true` 跳过 FTS 全文索引重建，等回合结束再统一建索引） |
| `beginReplaceAtSlot(threadId, targetMessageId)` | 把 `activePath` 在 `targetMessageId` 处截断，被砍掉的尾部存入 `savedTails[targetId]`，返回 `{ index, activePath }`。（注意函数名是 **`beginReplaceAtSlot`**，没有叫 `replaceAtSlot` 的函数；同名测试文件为 `database-sqlite.replaceAtSlot.etest.ts`） |
| `rollbackFailedReplacement(threadId, targetMessageId, replacementMessageId)` | **单事务回滚**：把 `activePath` 恢复成 `target + savedTails[target]` 并删掉插入失败的替换行，事务外再清理画廊图片、FTS 和引用链接 |
| `discardFailedAssistantMessage(threadId, messageId)` | 单事务内仅当该 assistant 行位于 `activePath` 最末尾时将其弹出并删除（用于丢弃流式失败留下的残句） |
| `findRecentMessageByOptimisticId` | 按乐观消息 `optimisticId` 查最近已落库消息——供**发送去重**使用（网络重发或客户端重发乐观请求不会写出两条用户消息） |
| 回收站 `thread_trash` | `deleteThread` 把线程、消息、`turn_contexts`、引用、`usage_records` 移进 `thread_trash`（软删除），保留 **30 天**（`THREAD_TRASH_RETENTION_DAYS`），启动任务 `threadTrashPurge` 定期物理清除 |

## 5. 流式生成的精确端到端流程（源码核实版）

### 5.1 第一步：客户端上行与去重/Steer 折叠（`handleThreadSyncClientMessage`，约 22627 行）
客户端通过 `/ws/threads` 发送 JSON `{ type, data }`：
- **上行类型只有三种核心指令**：
  - `generate_response`：开新一轮生成（`data` 含 `threadId`、`userMessage`、`model?`、`replaceMessageId?`（编辑某条）、`retryOfMessageId?`（重试）、`regenerate?`、`tools?`、`reasoningEffort?`、`fastMode?`、`enabledMCPServerIds?`、`source?`、`noTools?`、`botId?` 等）；
  - `steer_generation`：明确在生成中插入引导；
  - `stop_generation`：停止当前生成（可带 `expectedCronGeneration` 防止误停新起的 cron 轮次）。
- 服务端收到 `generate_response` 后依次判断：
  1. **归一化**：若 `retryOfMessageId` 指向的是最后一条 user 消息，转成 `regenerate`；
  2. **发送去重**：`sendDedupe`（`electron/send-dedupe.ts`）+ `optimisticId`——重复的 `generate_response` 直接回放原来的 `message_added` 或忽略（防用户双击发送/网络重发产生两条）；
  3. **Steer 折叠**：若线程正在生成且 `shouldAttemptSteerFold` 为 true（普通新消息且非 retry/edit）：
     - 若是个性化「主对话」（Personal Agent 的主会话），调用 `forkBusyMainTurn` 另起独立 run 不阻塞主对话；
     - 否则 `steerActiveGeneration()`：把这条 steer 用户消息以 `metadata.steeringState: 'queued'` 写入数据库并广播 `message_added`，放入 `pendingSteeringMessages` 队列，返回已折叠；若折叠失败则降级为普通新 turn。
  4. **模型解析**：`payload.data.model` → 线程保存的 `model` → `settings.chat.defaultModel`；若用户给的是不带 `providerId:` 前缀的裸模型名，`resolveUnprefixedModel()` 负责补前缀；无工具选择器的客户端（如手机）用 `resolveClientToolSelection()` 解析默认工具集；渠道来源（Telegram 等）用 `channelReasoningEffort` 补默认推理强度。
  5. **Go/Node 分发**：若 Go 桥连接且 Go 回合开启，先问 `goTurnBridge.begin(...)`（返回 `go` 则由 Go 跑流式，`node` 则交回下面 Node 流程）。
  6. 进入 `generateChatResponse` → `generateChatResponseInSession`（包在 `runInLlmSession(threadId, ...)` 上下文中，让内部所有 fetch 和工具调用都能关联到 `threadId`）。

### 5.2 第二步：`prepareTurn`（准备用户消息与占位状态）
- 如果是 edit/retry 且有正在跑的旧回合，先 `stopGeneration(threadId, { superseded: true })`（`superseded: true` 表示「被新指令取代」，不当作普通用户手动停止去发完成通知）。
- 计算插入参数 `computeInsertOptions()`：retry/edit 时复用目标行的 `parentId` / `slotId` / `depth` 并设 `replaceAtMessageId`（复用同一个 slot 版本号位置）；普通发送则为新消息。
- 把用户消息写入 DB（`addMessage` 事务内更新 `activePath`）并广播 `message_added`；创建新的 `AbortController` 放入 `activeGenerations`（`GenerationRegistry`，变更会镜像给 Go 的 `genreg`），更新线程 `isGenerating: true`，广播 `thread_generating { id, isGenerating: true, model }`。
- 顺带调用 `scheduleThreadTitleGeneration`（用工具模型在后台先起个临时标题刷新侧边栏，完成后再更新正式标题）。

### 5.3 第三步：`prepareTurnRequestInSession`（请求参数组装）
约 28946 行开始，负责把一次模型调用需要的东西全部备齐：
- `parseModelString(model)` 拆成 `providerId:modelId`（插件模型格式特殊：`plugin:<pluginId>:<providerLocalId>:<modelId>`，取前三段）；
- 校验项目模型白名单（`checkModelAgainstBoundary`）；优先查插件 Provider（`providerRegistry.isPluginProvider`），否则查数据库 provider；
- 并行跑**自动工具/技能挑选与记忆检索**（工具模型驱动，带超时预算）；
- 构建 system prompt 与有效历史（`buildEffectiveMessages` in `compaction-view.ts` 应用已有的压缩标记，把已压缩的旧段落替换为摘要文本）；
- `buildTurnProviderOptions`（`electron/turn-provider-options.ts`）计算推理档位 `effort`、各 provider 专属 `providerOptions`（Anthropic thinking budget、OpenAI reasoningEffort、Google thinkingConfig 等）以及是否使用 Provider 原生上下文管理（`usesNativeContextManagement`）；Go 在前时通过 `POST /__alma_go/turn/provider-options` 桥计算，有共享 golden 测试保证一致；
- 若接近上下文窗口上限且开启了自动压缩 → 执行**预发送压缩（pre-send compaction）**；
- 通过 `getAIModel` 构建模型实例；查模型能力（`resolveModelCapabilities`）得到 `contextWindow` 与 `maxOutputTokens`，加 prompt cache 标记（Anthropic cacheControl 断点）。

### 5.4 第四步：`streamTurn`（流式循环、增量广播与节流落库）
这是流式体验流畅与否的核心（`streamTurn` 约 32542 行）：
- **调用 AI SDK `streamText`**：传入 `abortSignal` 和停止条件 `stopWhen`（包括自主工具步数上限 **`MAX_AUTONOMOUS_TOOL_STEPS = 100`**、遇到 `AttemptCompletion` 工具调用停止、以及有待处理 steering 时提前进入下一步的 `stopOnPendingSteering`）。
- **消费 UIMessage 流**：用 `readUIMessageStream(result.toUIMessageStream(...))` 逐块读出完整的 `UIMessage` 快照（注意：这里跑的就是被 `patch-ai-clone.mjs` 改过的地方，不会每块都深拷贝整条消息）。
- **增量计算（`StreamingDeltaTracker`，约 3098 行）**：每次拿到新 `parts` 快照，通过 `computeDeltas` 与上一次已发快照对比，生成增量操作列表（类型定义在 `electron/streaming-delta-types.ts`：`text_append`、`text_done`、`part_add`、`part_update`、`tool_input_append`、`tool_output_set`、`tool_output_streaming`、`metadata_update`）。tracker 维护 `streamEpoch`（流纪元）和 `streamSeq`（流序号）水位——重试或续流时换 epoch，客户端据此判断要不要清空已收到的半截 delta 重来。
- **广播与落库分离（重要性能设计）**：
  - **广播零节流**：只要这条消息在当前 `activePath` 里，产生的 deltas 立刻 `broadcastThreadSync('message_delta', { messageId, threadId, deltas })` 发给客户端；
  - **首条消息插入**：第一次落库走 `databaseService.addMessage(threadId, truncateMessageForStorage(persistUIMessageImages(...)), insertOptions)`（把生成中的 base64 图片抽取存盘 `extractAndPersistImages` 成文件引用，不在 SQLite 里塞巨大 base64），随后广播带 `streamEpoch/streamSeq` 水位 metadata 的 `message_added`；
  - **后续数据库更新节流**：每 **`STREAMING_DB_WRITE_INTERVAL_MS = 1000`（1 秒）** 才批量写一次 SQLite（`reasoning` 思考块结束时会立即写一次，防止思考状态丢失）！写的时候 `skipFtsIndex: true`；同时用 `annotateToolCallDurations` / `annotateReasoningDurations` 给每个工具调用和思考块标上起止时间与耗时（UI 显示的「思考了 4s」「执行 1.2s」就来自这里）。
- **Steering 折叠回流**：流式一段落（step 结束）时若发现 `pendingSteeringMessages` 非空——把刚生成的 assistant 段落落库定型，把排队的 steer 用户消息标为 `delivered`（广播 `message_updated`），换一个新的 `uiMessageId` 更新 `inflightAssistantMessages`，然后 **`continue` 在同一个 turn 里接着调下一次模型流式**，不需要结束回合重开！
- **其他自动循环**：Gemini 未调用 `AttemptCompletion` 时的提示恢复、自动继续上限 `MAX_AUTO_CONTINUE`（环境变量 `ALMA_MAX_AUTO_CONTINUE` 默认 **10**）。
- **流结束收尾**：强制刷掉最后一次节流的落库 → 若被用户中止（abort）则用内存里最新收到的 `latestStreamedMessage` 调 `markPartsStopped` 落库，标记 `metadata.stopped = true` 并广播 `message_updated` → `reindexMessageSearchIndex(messageStorageId)` 补建 FTS5 全文搜索和引用链接索引 → 若流是空的且没报错则抛出 `LLM_EMPTY_STREAM`（触发空流重试）。

### 5.5 第五步：收尾、错误重试与停止

#### 成功收尾 `finalizeTurn`（约 31263 行）
1. 把残留的 `streaming` 状态 reasoning/text 标为 `done`，卡住的未完成 tool part 用 `settleUnfinishedToolPart` 结算（避免永远转圈的「执行中」工具卡片）；
2. 聚合 `postGenMetadata`（`usage` token 用量、`turnEndReason`、自动选中的工具/技能、动态加载的工具 `loadedTools`、用到的记忆 `usedMemories` 等）一次性写入 DB 并只发一次 `message_updated`；
3. 持久化流式期间产生的 live-only 压缩标记（`persistLiveCompactionAtTurnEnd`）；
4. `setImmediate` 异步保存计费记录 `usage_records`；
5. 广播 **`generation_completed`**（payload 含 `threadId`、`assistantMessageId`、`model`、`providerId`、`usage`、`toolCallsCount`、`durationMs`、`turnEndReason`、`notificationOverview` 等）；
6. 异步发通知（桌面/手机推送，若 `channelMapped` 或外部渠道则投递回对应 Bot 渠道）、生成正式标题等收尾。

#### 错误重试 `finalizeTurnError` / `executeWithRetry`
不是所有报错都立刻弹红框，Alma 有一套有预算的重试策略（`electron/services/generationRetryBudget.ts`、`electron/retry-classify.ts`）：
- **用户手动 Stop 时不重试**：`stopGeneration` 已经把该线程的 controller 从 `activeGenerations` 删除了，`genHolds` 检查为 false 直接退出。
- **空流 `LLM_EMPTY_STREAM`**：最多自动重试 **3 次**，每次广播 `generation_retry` 更新 UI 状态条。
- **可重试错误**（流中途断开、HTTP 5xx/429 限流、`STREAM_INACTIVITY_TIMEOUT` 静默超时）：用 `GenerationRetryBudget` 预算控制——**连续最多 6 次（`GENERATION_RETRY_MAX`）、整回合累计最多 24 次（`GENERATION_RETRY_TOTAL_MAX`）**，退避间隔 1s → 30s，并且尊重 provider 返回的 `Retry-After` 头（上限 60 秒 `RETRY_AFTER_CAP_MS`）。重试前用 `discardPartialAttemptOnRetry` 丢弃本次残缺产物并替换新的 `AbortController`。
- **彻底失败**：更新 `isGenerating: false`，广播 `thread_generating(false)` 和 `generation_error { threadId, model, error, details, source }`。

#### 用户点停止 `stopGeneration(threadId, { superseded? })`（约 25965 行）
- 若是从头停子代理：先 `stopThreadSubagents(threadId)`；
- `closeGenerationContext(threadId)`：从注册表移除 controller 触发 abort，杀掉该线程所有前台正在跑的 Bash 子进程（`killAllForegroundProcesses`）；
- 非 superseded 时：更新 `isGenerating: false`，广播 `thread_generating(false)` 与 `generation_stopped`（带 `unprocessedSteerCount` 告诉你还有几条排队 steer 没处理）；`settleStoppedRows` 把正在写的行及之后的行 `markPartsStopped` 并广播 `message_updated`；未投递的 steer 行标为 `dropped`；
- **空闲时也发 reset 广播**：如果没有活跃生成（比如 UI 按钮卡住了解不开），`stopGeneration` 也会广播 `thread_generating(false, { reason: 'reset' })` 帮 UI 复位——这正是 **PM-012** 规则 7「客户端只在 `reason !== 'reset'` 时执行回合完成副作用」的由来！

### 5.6 标题生成与上下文压缩（compaction）
- **标题生成**：`generateThreadTitle` 用工具模型（`getAIModelByProviderId(..., { minimalReasoning: true })` 尽量压低推理开销）取对话最初 4 条（开启 `titleFollowsConversation` 跟随话题变化时取首 2 条 + 末 6 条）文本生成标题，写入 `chat_threads.title` 与 `metadata.autoTitle`，广播 `title_generating` / `title_generated`；最多尝试 2 次，Go 侧镜像在 `electron/go-title.ts`。
- **手动/自动压缩**：`POST /api/threads/:id/compact` → `compactThread`（互斥锁 `acquireThreadCompaction` 防同线程并发压缩两次）。摘要模型优先用 `autoCompactSettings.summaryModel`，否则用线程当前模型；按 `context-compactor.ts` 的预算函数（`getKeepIndexByTurns`、`getBudgetAwareKeepIndex`、`findWithinTurnPartSplit`）保留最近 N 轮原文不压缩，其余交给 LLM 总结。落库 `persistCompactionResult` 在 `planCompactionMarks` 中标记旧消息已被压缩并插入一条压缩指示消息，广播 `context_compaction_started` / `context_compacted` / `context_usage_update`。自动压缩在**发送前**和**流式中途 `prepareStep`**（带触发抖动与熔断器）都会检查；若模型支持原生服务端上下文管理（`usesNativeContextManagement`，`native-context-management.ts`）则交给 Provider 处理。
- **回合广播的扇出钩子（`applyThreadSyncSideEffects`）**：`broadcastThreadSync` 每次发消息前还会同步执行一组内部副作用——todo 列表镜像、compaction 状态、把标记为外部 channel 的线程从普通聊天列表广播里过滤掉、触发 `thread.created/deleted` 插件钩子、`turnOutcomes`、转发给 `leadService`、`personalAgent`、`teamCore` 以及回合结束扇出（goal 检查、recipes、crystal 晶体归档、brief 生成）。

## 6. AI Provider 模型工厂与认证细节（`electron/ai-model.ts`）

`getAIModel(provider, modelId, options?)` 外层套了三层包装器：
`withLlmSession(withStreamingFallback(withUniversalMultimodalInput(await getRawAIModel(...))))`
- `withUniversalMultimodalInput`：多模态输入适配（`multimodal-input.ts`）；
- `withStreamingFallback`：流式失败回退策略（`streaming-fallback.ts`）；
- `getRawAIModel` 先走 **`providerForModel`（`electron/provider-key-routes.ts`）**——支持一个 Provider 为不同模型配置不同的 API Key（key routes），再按 `provider.type` 分派具体模型实现。

| `provider.type` | 具体实现与特殊处理（源码核实） |
| --- | --- |
| `openai` | `createOpenAI`（`@ai-sdk/openai`）+ `withResponsesMessageType` + 被拒参数剥离 fallback（`wrapFetchWithRefusedParams`） |
| `anthropic` | `createAnthropic`（`@ai-sdk/anthropic`） |
| `google` | `createGoogleGenerativeAI` + `wrapFetchWithGoogleThinkingLevelFallback`（部分模型不支持新 thinkingLevel 参数时自动降级） |
| `openrouter` | `createOpenRouter`（`@openrouter/ai-sdk-provider`） |
| `deepseek` | 自研 `createDeepSeekLanguageModel`（`electron/deepseek-language-model.ts`），处理 OpenCodeGo DeepSeek 与 Responses API 特性 |
| `aihubmix` | 自研 `createAihubmixChatLanguageModel` / `createAihubmixResponsesLanguageModel`（带 `APP-Code` 请求头与专用模型目录元数据） |
| `azure` | `createAzure`（`isResponseAPI` 决定用 `azure.responses` 还是 Chat Completions，及对应 `api-version`） |
| `copilot` | `createOpenAI` 指向 `https://api.githubcopilot.com` + 专用 Copilot 请求头 + `createCopilotFetch(networkFetch, accountId)` **每次请求前动态获取/刷新 Copilot token**；多账号存 `userData/.copilot_accounts/<id>.json`（GitHub 设备码流登录） |
| `moonshot` | `createOpenAICompatible` 指向 `https://api.moonshot.cn/v1`（可覆盖 baseURL） |
| `kimi-coding-plan` | `createAnthropic` 指向 `https://api.kimi.com/coding/v1`（走 Anthropic 协议格式的 Kimi Coding 套餐 + beta 头） |
| `zai-coding-plan` | `createOpenAICompatible` 指向 `https://api.z.ai/api/coding/paas/v4`（智谱编程套餐） |
| `ollama` | 默认 `http://localhost:11434/v1` |
| `volcengine` | 默认 `https://ark.cn-beijing.volces.com/api/v3`（火山引擎） |
| `opencode-go` | `createOpenCodeGoLanguageModel`（`opencode-go-provider.ts`，按模型决定走 OpenAI Chat 还是 Anthropic 格式） |
| `claude-subscription` | `createAnthropic` + 专用 `claudeSubscriptionFetch`（见下文） |
| `custom` | `createOpenAICompatible`：支持 `customHeaders`、模型级 `customHeaders`/`extraBody`（`model-overrides.ts`）、`{{sessionId}}` 占位符动态请求头（`custom-session-headers.ts`）、自定义 User-Agent、`useMaxCompletionTokens` 改写、`stream_usage`/`cache_control` 被拒时自动降级重试 |
| 插件 Provider | `plugin:<pluginId>:...` 格式 id 通过 `getAIModelForPluginProvider` 按插件声明的 `sdkType`（`openai`/`anthropic`/`google`/`openai-compatible` 及 `useResponsesAPI`）构造模型 |

### 6.1 Claude 订阅（`claude-subscription`）与 OAuth 细节
`electron/claude-subscription-service.ts`（`claudeSubscriptionService`）实现了 Claude Pro/Max 订阅 OAuth 接入：
- 使用 Claude Code 官方 OAuth 客户端参数（`claude.ai/oauth/authorize` 授权页、回调展示 code 页 `console.anthropic.com/oauth/code/callback`、token 端点 `https://platform.claude.com/v1/oauth/token`），支持 `refreshTokens` 自动刷新；
- **请求伪装/兼容层（`buildCloakedRequest`）**：Anthropic 对订阅 token 有客户端指纹校验，所以请求会注入 system billing header（含 `signBillingHeaderCCH` 对 body hash 的签名）、Claude Code 前缀块、`metadata.user_id`、`X-Claude-Code-Session-Id` 及匹配的 `anthropic-beta` 头——使 Alma 能合法复用订阅额度而不被拒（历史背景见 PM-017）；
- Token 通过加密存储保存（也兼容读取 `~/.claude_subscription_token` 或 Claude CLI 的本地凭证文件）；路由 `/api/claude-subscription/{status,tokens,profile,quota}`。

### 6.2 本地代理端点（把 Alma 当网关给其他工具用）
后端除了 `/api/chat/completions`（OpenAI 兼容接口）还提供两个转发代理路由：
- **`POST /proxy/:providerId/v1/responses`（或 `/proxy/:providerId/responses`）**：OpenAI Responses API 格式的代理（转换到 chat completions 逻辑）；
- **`POST /anthropic-proxy/:providerId/v1/messages`**：Anthropic Messages API 格式代理（ACP 场景里 Claude Code 通过它路由到指定 providerId 的模型，见 `acp-proxy-model.ts`）。

### 6.3 推理强度（Reasoning Effort）与档位预算
- 支持的档位全集 `REASONING_EFFORT_VALUES`（`electron/reasoning-provider-options.ts`）：
  **`'off' | 'low' | 'medium' | 'high' | 'xhigh' | 'max' | 'ultra' | 'persistent'`**（比文档常见的 4 档多得多，具体哪些档位显示取决于模型声明的 `levels`）。
- 优先级解析（`effective-reasoning-effort.ts` 的 `resolveReasoningEffort`）：单次请求指定 `requested` → 线程 `reasoning_effort`（默认 `'medium'`）→ 项目默认 → `'medium'`；若模型不支持推理则强制 `'off'`；最后用 `shared/lib/reasoningLevelSnap.ts` 的 `snapReasoningLevel` 对齐到模型实际支持的最近合法档位。
- **Anthropic Thinking Budget 映射**（`getThinkingBudget`）：low → **4096**、medium → **16384**、high → **32768**、xhigh → **131072**、max → **196608**、ultra/persistent → **262144** tokens（Claude 自适应思考模型走 `claudeSupportsAdaptiveThinking` 分支）。
- Google（Gemini）：Gemini 3+ 用 `thinkingConfig.thinkingLevel`，Gemini 2.x 用 `thinkingBudget`；Google 安全过滤 `safetySettings` 设为 `OFF`（避免正常编程/文本讨论被误拦）。
- `fast_mode`（线程字段 `fast_mode`）：开启后给请求加 OpenAI `service_tier: 'priority'` 提示（`network-hints.ts` 的 `applyServiceTierHint`）争取更快的响应队列。
- 辅助调用（工具模型、标题、记忆）由 `aux-reasoning.ts` / `aux-thinking-off.ts` 控制关闭或压低思考（如 Gemini 2.5 Flash 关 thinking）。

## 7. WebSocket 频道完整清单（以 `setupWebSocket` 分派为准）

所有 WebSocket 共用同一个 `WebSocketServer`（挂 HTTP server + `verifyClient` Origin 校验）。连接进来后先做吊销检查与手机 socket 登记，然后依次交给 `handleHerdrSocket`（`/ws/herdr`、`/ws/herdr/chat`、`/ws/herdr/screen`）、`handleHerdrRemoteSocket`（`/ws/herdr-remote/...`），再按 `pathname` 分发：

| 路径 | 用途与协议要点 |
| --- | --- |
| **`/ws/threads`** | 主同步频道：上行 `generate_response` / `steer_generation` / `stop_generation`；下行连上立即发 **`generating_snapshot`**（含 `{ids, compacting, subagents}`），以及下述全部广播事件。带 Go bridge secret 的连接走 `handleGoThreadsBridge`（Go 端所有客户端复用这一条桥 socket 收发信封） |
| `/ws/handoff/user-questions`、`/ws/handoff/tool-approvals` | 跨机/隧道转发的用户提问与工具审批实时订阅（常量定义在 `shared/lib/handoffQuestions.ts` / `handoffApprovals.ts`） |
| `/ws/team` | 团队频道事件（与 `/ws/threads` 同信封但加 `team: true`） |
| `/ws/settings` | 设置同步 `settings_updated`；客户端发 `theme_preview` 会转发给其他打开的窗口做实时主题预览 |
| `/ws/providers` | Provider 变更 `provider_updated`（广播前经过 `publicProvider` **脱敏去掉 apiKey 并剔除超大 `availableModels` 字段**防消息过大） |
| `/ws/memory` | 记忆向量重建进度与「睡眠整理」进度条实时推送 |
| `/ws/skills`、`/ws/mcp-resources` | 技能列表同步、MCP 资源订阅更新 |
| `/ws/debug-sse` | 调试窗口专用：把原始 LLM SSE 调试事件（`onSSEDebugEvent`）推给调试 UI |
| `/ws/browser-relay` | Chrome 扩展中继连接（`?token=` 校验） |
| `/ws/terminal/:sessionId` | PTY 终端流：首包先发当前尺寸让客户端 `terminal_resize`，然后回放 `scrollbackBuffer` 滚动缓冲再实时推送 |
| `/ws/workspace/:workspaceId` | 工作区文件树与变更监听（`buildFileTreeShared` 带 SHA-256 内容去重防同一树反复重传）、客户端发 `set_show_hidden_files` 切换隐藏文件 |
| `/ws/bun/:executionId` | Bun 沙箱脚本 stdout/stderr 实时输出 |
| `/ws/iab-rtc-bridge` | 内置 WebRTC 桥接隐藏页回调（带 per-run token） |
| `/ws/iab-host` | 原生桌面端注册为 IAB 应用内浏览器宿主（`IAB_NATIVE_HOST_WS_PATH`，Go 桥模式下标记 `bridged: true`） |
| `/ws/iab/:threadId` | 手机端 Browser 页面的实时画面推送与远程输入（`attachIabLiveSocket`） |
| `/ws/plugins` | 插件 UI 宿主桥（`PLUGIN_UI_HOST_PATH`，`electron/plugins/uiHost.ts`——插件的 QuickPick/InputBox/状态栏通过这里往返原生桌面端） |
| `/ws/screen` | 整机/单窗口远程屏幕：支持 `?bin=1` 二进制 JPEG 帧、`ack=1` 帧确认、`fit` 缩放、`relockWhenPhoneLeaves`（手机断开自动锁屏） |
| `/ws/chrome` | Chrome Relay 指定标签页的远程浏览器画面与音频（参数 `tab`、`ack`、`audio`） |
| `/ws/simulator/:udid` | iOS / Android 模拟器画面流（`attachSimulatorLiveSocket`） |
| `/ws/preview/:workspaceId` | 工作区预览服务器启动状态推送 |

### 广播事件类型与背压保护（`broadcastThreadSync`）
- 信封统一为 `{ type, data, timestamp }`（`server.ts:22251`）。
- 常见下行事件：`message_added`、`message_updated`、`message_delta`、`message_rollback`、`subagent_message_delta`、`thread_generating`、`generation_completed`、`generation_error`、`generation_retry`、`generation_stopped`、`title_generating`、`title_generated`、`context_compaction_started`、`context_compacted`、`context_usage_update`、`thread_created/updated/deleted`、`thread_messages_reloaded`、`thread_workspace_set`、`workspace_created/updated/deleted`、`terminal_created/closed`、`todo_update`、`settings_changed`、`providers_changed`、`plan_update`、`loop_updated`、`goal_updated`、`cron_state_changed`、`remote_host_*`、`team_status`、`swarm_changed`、`legion_changed`、`lead_changed`、`ptc_inner_call`（PTC 内部嵌套调用展示）、`image_generating`、`time_clues_changed`、`tool_group_summary`、`usage_migration_progress`。
- **慢客户端背压保护（`canSendTo`）**：如果一个客户端接收太慢导致缓冲积压，Alma 会优先丢弃那些「可以后续通过重新拉取快照重算出来」的大批量广播类型（常量 `DROPPABLE_WHEN_BEHIND`），而不是把服务器内存撑爆（OOM）；积压超过硬上限才断开该客户端连接。这是服务器在高负载下保命的关键设计。

## 8. REST API 路由分组总表

下面按业务域汇总主要路由前缀（多数同时有 Go 镜像；想查精确某条 URL 是否在 Go 有镜像及测试覆盖情况，查 `server-go/contract/ROUTES.md`）：

| 业务域 | 主要路由前缀与端点 |
| --- | --- |
| 会话与消息 | `/api/threads`（CRUD、`/:id` 支持 `?tail`/`?before&limit` 分页、`/turns`、`/goal`、`/loop`、`/scheduled-send`、`/sidebar-pin`、`/branch`、`/activate`、`/switch`、`/compact`、`/dedupe-replies`、`/regenerate-title`、`/batch-delete`）、`/api/threads/:id/messages`、`/subagent-messages`、`/context-usage`、`/diff-stats`、`/traces`、`/send`、`/run-status`；`/api/messages/:id/trace`；`/api/trash`（30 天回收站恢复/清空）；`/api/search/threads`（FTS 全文搜索）；`/api/thread-labels`；`/api/todos`；`/api/loops` |
| 聊天补全与模型代理 | `POST /api/chat/completions`（OpenAI 兼容，支持 SSE 流式）、`/api/chat/:chatId/send-text`、`/api/chat/:chatId/send-photo`、`/send-document`、`/send-video`、`/send-audio`、`/send-voice`；`/proxy/:providerId/v1/responses`、`/anthropic-proxy/:providerId/v1/messages` |
| 服务商与模型 | `/api/providers`（CRUD、`/:id/test`、`/:id/authenticate`、`/:id/logout`、`/:id/accounts`、`/:id/refresh-quotas`、`/:id/models` GET/PUT/fetch）；`/api/models`；`/api/tool-model`（`/memory`、`/test`）；`/api/image`（`/models`、`/generate`）；`/api/claude-subscription/*`；`/api/copilot/accounts`；`/api/plugin-sign-in`（无浏览器环境下插件登录提示） |
| 工具与子代理 | `/api/tools/invoke`（供 CLI `alma tool call` 和 PTC 沙箱回环调用工具的入口！）、`/api/tools/list`、`/api/tool-cookies`、`/api/agents`、`/api/subagents/:taskId/send`、`/api/subagents/:taskId/stop`、`/api/acp`（ACP 用量与子代理详情） |
| 设置、系统与安全 | `/api/settings`（CRUD、`reset`、`test-proxy`、`test-telegram`、`detect-telegram-users`）、`/api/secrets`、`/api/system`、`/api/health`、`/api/alma/vitals`（运行指标）、`/api/update/*`、`/api/data`（`export`/`import`/`storage`/`reclaim` 空间回收）、`/api/cloud-sync`、`/api/rtk`（RTK 节省 token 统计）、`/api/ptc`（PTC 统计） |
| 记忆与向量 | `/api/memories`（CRUD、`status`、`stats`、`search`、`embedding-model`、`rebuild`、`rebuild-progress`、`cancel-rebuild`、`archive` 归档与恢复、`sleep/*` 睡眠整理状态/预览/运行/取消）；`/api/local-embeddings`（本地嵌入模型下载/列表/删除） |
| MCP、技能、插件、钩子 | `/api/mcp-servers`（含 `oauth/*`）、`/api/mcp-client`（状态/工具/资源/订阅/重连/刷新）、`/api/mcp-marketplace`、`GET /mcp/oauth/callback`；`/api/skills`、`/api/skills-path`；`/api/plugins`（含启用/禁用/设置/权限/更新/命令/UI 宿主应答/状态栏执行/进度取消/刷新）、`/api/plugins-path`；`/api/hooks`（含 `app-will-quit`） |
| 工作区、Git 与终端 | `/api/workspaces`（CRUD、`resolve-path`、`session`、`make-project`、`worktree/cleanup`）；`/api/workspaces/:id/files/*`（文件树、读写、上传、mkdir/rename/copy/move）；`/api/workspaces/:id/preview/*`（本地预览服务启停与检测）；`/api/workspaces/:id/git/*`（status/stage/commit/log/diff/branches/checkout/push/pull/fetch/stash/rebase/worktrees/`generate-commit-message`）；`/api/workspaces/:id/github/*`（PR 查询/创建/合并/CI 日志）；`/api/fs`、`/api/files-abs`；`/api/terminal`（`create`/`exec`/input/output）、`/api/bun`（Bun 执行）；`/api/remote-hosts`；`/api/worktrunk` |
| 提示词 | `/api/prompt-apps`（含 `reorder`、`execute`）、`/api/prompt-app-executions`、`/api/prompts`（含 `reorder`）、`POST /api/prompt/optimize`（提示词优化） |
| 外部渠道 | `/api/channels`、`/api/discord`（服务器/频道/发消息/贴纸/DM/表情）、`/api/feishu`（扫码连接状态/开始/取消/断开/发消息）、`/api/weixin`、`/api/groups/:chatId`（群聊 pin/send/leave）、`/api/raft`、`/api/voice`、`/api/voice-notes`、`/api/reaction`；`registerEmailRoutes` 挂载的邮件管理 API |
| 远程访问与设备控制 | `/api/mobile-relay`（状态/启停/token/OAuth/重连/重生成二维码/LAN 防火墙/设备管理）、`/api/mobile/push-devices`、`/api/chrome-relay`（状态/token/启动浏览器/tabs/导航/点击/截图/读取/DOM 等约 21 条）、`/api/browser-relay`（扩展专用 config）、`/api/iab`（约 36 条：navigate/screenshot/click/type/eval/scroll/cdp/profiles/history/pip 等）、`/api/pip`（画中画）、`/api/simulators`、`/api/computer-use`（30 条操控与审批）、`/api/screen-live`、`/api/window-capture`、`/api/native-power`（防休眠）、`/api/remote-launch` |
| 多智能体编排 | `registerBoardRoutes`（`/api/boards`）、`registerSwarmRoutes`（`/api/herdr/swarm...`）、`registerLeadRoutes`（`/api/lead...`）、`registerLegionRoutes`（`/api/legion`）、`electron/personal` 与 `electron/team` 路由；herdr 80+ 条 `/api/herdr/*`（`electron/herdr/index.ts`）与 `/api/herdr-remote/`（`electron/herdr-remote`） |
| 自动化、规划与知识 | `/api/cron`（CRUD/toggle/run/runs）、`/api/heartbeat`、`/api/plan`（计划评审 submit/review/resolve/claim/block）、`/api/plan-mode`（进出计划模式）、`registerReferenceRoutes`（双链引用）、`registerCrystalRoutes`（晶体）、`registerThreadBriefRoutes`（线程简报）、`registerLiveTranslateRoutes`（实时翻译）、`/api/rearview`（后视镜隐私账本 status/entries/stats/freeze/ack） |
| 活动记录与客服 | `/api/activity-recorder`（22 条：状态/会话/摘要/搜索/权限/配置）、`/api/people`（人物档案列表/详情/头像）、`registerSupportRoutes`（`/api/support` 官方客服） |
| 语音与媒体 | `/api/tts`（16 条：状态/setup/generate/test/引擎安装/分句合成，SSE `/api/tts/speech/events`）、`/api/speech`（`transcribe`/`test`）、`/api/whisper`（模型列表/下载/删除）、`/api/dictation/polish`（语音听写文本润色）、`/api/gallery`、`/api/attachments`（含分块上传）、`/api/presentations`（PPT 预览/渲染）、`/api/generative-ui/document` |

## 相关页面
- [Go 服务端架构](Server-Go-Architecture.md) — Go 前端与 Node 子进程协作细节
- [Agent 循环、工具与记忆](Agent-Tools-and-Memory.md) — 工具激活、审批与记忆整理
- [Postmortems](Postmortems.md) — PM-011 / PM-012 / PM-448 等规则背后的故事
