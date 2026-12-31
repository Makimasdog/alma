# 贡献规范与项目治理（CLAUDE.md / AGENTS.md 详解）

Alma 是一个**高度由 AI Agent 协作开发**的开源项目（`yetone/alma`）。它的 `CLAUDE.md` 和 `AGENTS.md` 不是普通的 README，而是**所有参与开发的 Agent 与人类的硬性规则书**。无论你是自己贡献代码，还是在这个仓库里运行 Claude Code / Codex，都必须先理解这些规则。

## 1. 入口文件关系

- `AGENTS.md` 开头指引「读 `CLAUDE.md`，它是本仓库所有 Agent 的规则书，不只是 Claude Code 的」，强调 **所有 UI 都是 MyGo** 与 **报告者署名**，并额外包含一组补充约束（特别是 **`learn` 分支不擅自合 `main` / 发版 / push**、**Go + Node 双后端同步修改与契约测试**、**已核实的代码与文档漂移清单**、**本机 Origin 安全边界**以及**本 `wiki/` 目录的维护约定**）——在仓库里工作前建议完整读一遍 `AGENTS.md`。
- `CONTRIBUTING.md` 面向外部 PR 贡献者，总结了 6 条健康准则（见下文）。
- **Issue 追踪工具（bd / beads）**：`CLAUDE.md` 指定项目用 [beads (`bd`)](https://github.com/steveyegge/beads) 做 issue 跟踪而不是 Markdown TODO 列表（`.beads/` 在 `.gitignore` 中，属于本地状态）。不过并非所有开发环境都装了 `bd`（例如 `desktop-native/PARITY.md` 开头明确注明「本仓库未安装 bd，进度记录在 PARITY.md」）。在未装 `bd` 的环境（比如本机 PATH 里没有 `bd`）按项目习惯把验收清单写进对应文档或直接说明即可，不要伪造 `bd` 调用。

## 2. 六大核心架构准则（CONTRIBUTING + CLAUDE.md）

### 准则 1：所有 UI 都在 `desktop-native/`（MyGo）
- 桌面用户看到的是 Go + MyGo 原生程序；浏览器 Web UI 是**同一个 Go 程序编译成 wasm**（`GOOS=js GOARCH=wasm`，入口 `main_js.go`）。
- **浏览器专属行为**放到 `webBuild` 标志分支后（例如 `desktop-native/internal/app/web_js.go` 与 `main_js.go`），保持非 wasm 构建干净。
- React 渲染器已删除；Electron 窗口 shell（`electron/main.ts`、`preload.ts`、IPC）是死代码，**不要修复或扩展它**。

### 准则 2：Skill-first（技能优先），绝不新增内置工具
- **绝不**为了让 Agent 会一项新技能就去 `electron/tools/` 加新的内置工具。
- 正确做法：写一个 Skill（目录 + `SKILL.md`），让 Agent 通过 `Bash` 调用 `alma ...` CLI 命令（例如 `alma browser`、`alma board`、`alma legion`）或技能自带脚本完成。这样工具定义不占常驻上下文，能力也能自我进化。
- 详情见 [Skills 与 MCP](Skills-and-MCP.md)。

### 准则 3：Thread Message State（P0 规则书，postmortem/011、012）
任何客户端（Go 桌面 `internal/ledger`、iOS `ThreadLedger.swift`、Android `ThreadLedger.kt`、TS 参考 `shared/lib/threadStateLedger.ts`）改消息对账逻辑时必须遵守 9 条铁律：

1. **绝不**用服务端快照对象直接整体替换当前线程消息——服务端拉取必须走 `reconcileSnapshot(prev, snapshot, requestedAt)`（`requestedAt` 在发起 fetch **之前**捕获）；来自缓存的元数据对象只能走 `applyCacheMetadata()`，**永不触碰消息数组**。
2. 快照只能在有**证明**时移除一条消息：该 id 已被 tombstone（墓碑标记），或快照来自**晚于该消息最后一次 live write** 发起的 fetch。其余情况一律只合并不删除（merge-only）。
3. 每次实时 WebSocket 写入必须调 `markLiveWrite(messageId)`；删除或回滚必须调 `addTombstone(messageId)`。
4. **绝不**仅凭事件或快照覆盖 `activePath`——要从调和后的消息列表推导（或与实时路径取并集）。
5. VanishGuard（自愈守卫）触发是新的 P0 事故：**去修违规的状态转换，绝不允许关闭/屏蔽守卫**。历史事件名 `thread_messages_vanish_guard_triggered`。
6. 任何改动必须保持 `shared/lib/threadStateLedger.test.ts` 全绿，并补充新场景的测试用例。
7. **广播事件不得重载语义**：状态重置/同步型广播必须带 `reason: 'reset'`，客户端完成类副作用只在 `reason !== 'reset'`（`isTurnTransition`）时执行；绝不挂在裸的 `thread_generating:false` 上。
8. **路由进入时的缓存不是可提交的历史**：进入线程时旧 SWR/缓存对象只能提供元数据或显式新聊天握手信息；正常历史必须等**晚于本次导航 entry fence** 发起的 fetch 回来（防 `prev=null` 绕过 live 账本复活半截消息数组）。
9. **路径替换必须原子**：绝不在 retry/edit 开始时持久化 `beginReplaceAtSlot()` 过一会儿再插替换消息。路径截断 + 替换行插入 + activePath 更新必须共享**一个 SQLite 事务**，防止切线程读到破坏性的中间态。

### 准则 4：每消息 UI 身份（PM-364）
- 列表行 key 与消息级 UI 状态一律用**发送身份**（`ledger.SendKey(m)`：优先 `metadata.optimisticId`，否则用 `id`），而不是裸 `m.id`。
- 入场动画只由**事件**触发（本端发送、实时收到 `message_added`），**绝不**在绘制时按「第一次画 + 时间戳很新」推断。无事件首次绘制的消息直接锁定静止。
- 桌面 `sent_float_once_test.go` 必须常绿；任何新写用户消息行的路径都要加进该护栏测试。iOS 对应 `RowKeysTests.swift`，Android 对应 `RowKeysTest.kt`。

### 准则 5：数据库 Schema 变更必须写迁移
- 只改 `electron/database-schema.ts`（Drizzle 定义）或 Go `internal/schema` **只对新数据库生效**，老用户升级后会报 `no such column` 崩溃！
- 按 `CLAUDE.md` 与当前源码（`electron/database-sqlite.ts`），迁移代码写在 **`createTables()`** 的建表块之后（`CLAUDE.md` 中写的函数名 `runMigrations()` 在当前代码里已不存在，实际逻辑内联在 `createTables()` 中）。加新字段的标准做法是 `try-catch ALTER TABLE`：
  ```ts
  // Migration: Add new_column to some_table
  try {
      this.sqlite.exec('ALTER TABLE some_table ADD COLUMN new_column TEXT');
  } catch {}
  try {
      this.sqlite.exec('ALTER TABLE some_table ADD COLUMN another_column INTEGER NOT NULL DEFAULT 0');
  } catch {}
  ```
  复杂一次性数据迁移则用 `migrations` 表记录执行过的名字（`hasMigrationRun(name)` / `markMigrationComplete(name)`）。详见 [服务端架构](Server-Architecture.md#33--迁移机制的真实现状claudemd-过时表述纠正)。
- **当前 Go 服务端在前运行时**：还需要同步更新 `server-go/internal/schema`（镜像建表与 SQL 迁移），保证 schema golden 对拍通过（见 [Go 服务端架构](Server-Go-Architecture.md#6-sqlite-共享schema-与-websocket-广播一致性)）。

### 准则 6：iOS 与 Android 保持同步，iOS 是参考基准
移动端功能或修复应同时落到 `ios-native/` 和 `android-native/`，行为以 iOS 实现为参考。两边各自有独立的消息账本和 `RowKeys` 实现，不能一端改了规则另一端漏改。

### 准则 7（前置于一切任务）：先查 `postmortem/`
改任何模块前先搜 `postmortem/` 的相关事故报告（见 [Postmortems](Postmortems.md)）。

## 3. Pull Request 规范

来自 `CONTRIBUTING.md`：

1. **一个 PR 只做一件事**，并为改变的 behavior 附带测试。
2. 跑你改动部分的测试（完整命令见 [构建、测试与发布](Build-Test-Release.md#3-测试体系总览)）：
   - 桌面：`cd desktop-native && go test ./...`
   - Go 服务端：`cd server-go && go test ./...`（路由变更跑契约测试）
   - Node / 共享契约：`pnpm exec vitest run` 与 `pnpm typecheck`（提交前建议 `pnpm lint`）
   - Android：`cd android-native && ./gradlew :app:testDebugUnitTest`
3. **Commit message 使用 Conventional Commits**，并说明**用户能看到什么变化**（而不只是内部重构术语）：
   - 例：`fix(desktop-native): ...`、`feat(ios): ...`、`perf(server): ...`。
   - PR 合并进 `main` 前 CI 必须全绿（Unit tests / Native-runtime tests / Desktop-native fences / Android chat fences 等）。
4. 代码风格工具：ESLint（`.eslintrc.cjs`）+ Prettier（`.prettierrc`），pre-commit 钩子由 Husky（`.husky/`）和 `lint-staged` 执行。

### 报告者署名规则（Credit who reported it）
若修复/功能源自某用户反馈，为了让贡献者墙（`alma.now/docs/contributors`）在下一次 `node scripts/contributors/cli.mjs` 重新生成时记上对方：

- **commit 标题末尾**：`(Discord: name)`、`(X: @handle)` 或 `(GitHub: alma-releases#N)`；多人如 `(Discord: Kano, tangcuyu)`；
- **或在 body 加一行**：`Reported by <name> on <platform>.`；
- 别人提交的补丁，加 `Co-authored-by: Name <their public GitHub noreply address>`；
- **只写公开平台昵称，绝不写报告者的邮箱地址**；
- 已合入但漏署名的旧提交，补进 `scripts/contributors/contributors-credits.txt`：每行 `<sha> <name> on <platform>`。

## 4. 安全问题报告

发现安全漏洞请按 `SECURITY.md` **私下报告**（不要直接公开在 issue 里披露可利用细节）。历史安全审计案例（如任意网页调用本地 API、开放源代码安全检查批次 PM-501/503）表明项目会集中做本地端口鉴权、Origin 检查、路径穿越与插件权限审计。

## 5. 发版策略：为什么这个项目「写完就发版」？

`CLAUDE.md` 的 `Releasing (MUST follow)` 段落用中文大写语气规定：**写完就发版，不要等确认；所有改动立刻提交合进 main、升版本号、打 tag 推送并独立核对线上**（详见 [构建、测试与发布](Build-Test-Release.md#5-发版流程与独立验证claudemd-强制规则)）。

这解释了为什么仓库的 `package.json` 版本号已经到了 `0.4.3096`（每天多次发版，每个版本修几个具体 bug），以及为什么发版后紧跟着 `postmortem-generate.yml` 自动总结上一个 tag 到本次 tag 的 fix commits。普通外部贡献者提交 PR 到 main 即可，合入与发版由仓库维护者执行。
