# AGENTS.md

Read `CLAUDE.md`: it is the rulebook for every agent in this repository,
not only Claude Code. The rule agents break most:

## Every UI is MyGo (`desktop-native/`); the React/Electron UI is gone

- The Alma desktop app users run (0.4.491 and later) is the native app in
  `desktop-native/` (Go + MyGo). Every desktop UI change goes there.
- The browser Web UI of `alma-server` is the same native app built for
  browsers (`desktop-native/main_js.go`, GOOS=js GOARCH=wasm): `pnpm
  build:web` builds it into `desktop-native/build/web`, and every package
  stages it as `resources/web` (`cmd/almapack/web.go`).
- The React renderer (`src/`, `web/`, `connected.html`) is removed. Don't
  add a web/React UI back: a new UI surface is MyGo. Contracts the backend
  and the clients share live in `shared/`.
- `electron/` is the backend (`alma-server`). Its Electron shell
  (`main.ts`, `preload.ts`, windows, IPC) is retired: don't fix or extend it.

## Credit who reported it

A fix or feature that came from someone's report names them, so the
contributors wall (alma.now/docs/contributors) credits them on the next
regeneration (`node scripts/contributors/cli.mjs`):

- Put `(Discord: name)`, `(X: @handle)` or `(GitHub: alma-releases#N)` at the
  end of the subject, or a body line `Reported by <name> on <platform>.`
  Several reporters: `(Discord: Kano, tangcuyu)`.
- A patch someone sent: `Co-authored-by: Name <their public GitHub noreply address>`.
- Names only, as they appear publicly. Never an email of a reporter.
- A credit left out of an old commit goes in
  `scripts/contributors/contributors-credits.txt` as `<sha> <name> on <platform>`.

## 分支与发版约束（尤其是 `learn` 分支）

- `CLAUDE.md` 中「写完立刻提交、合并 `main`、升版本号、打 tag 发版」的要求，**仅适用于明确有发版权限并要求发版的主仓库发布场景**。
- 在 `learn` 等本地学习、阅读或实验分支上工作时，**不要**擅自合并进 `main`、修改 `package.json` 的 `version`、打 `v*` tag 或执行 `git push`。除非用户明确要求，也不要擅自 `git commit`。
- 提交代码时使用 Conventional Commits（如 `docs(wiki): …`、`feat(desktop-native): …`），只 `git add` 本次相关的明确文件路径，绝不使用 `git add -A` 把无关改动混进来。

## 双后端现状：Go 前置 + Node 子进程（不要再当成纯 Node 后端）

- 桌面安装包和官方 `alma-server` 默认由 **`server-go/cmd/alma-server`（Go）占对外端口（默认 23001）**，未在 Go 实现或主动 `ErrDefer` 的路由通过反向代理交给它拉起的 Node 子进程（`electron/` 打包出的 `bin/server.mjs`）。
- **改路由或 API 行为时必须同时考虑两侧**：
  - Node 侧：`electron/server.ts`（无 `express.Router()`，路由大多内联在 `setupRoutes()` 或外部 `register*Routes`）；
  - Go 侧：`server-go/internal/<group>/` 并在 `server-go/internal/server/server.go` 注册。
- 涉及 Go 侧已实现的路由时，运行/检查 `server-go/contract` 黑盒契约测试（`contract.sh node` / `contract.sh go`），契约测试以 Node 行为为基准；发现 Node 本身的 bug 不要改测试期望，按现状断言并标 `// NODE-BUG:`。
- Go 与 Node 共享同一个 SQLite（WAL）库文件：Node 运行期间 Go 不做 schema 迁移；同一资源的写操作归属单一进程；读-改-写使用 `BEGIN IMMEDIATE`（Go DSN `_txlock=immediate`）单事务。

## 代码与文档不一致时，以源码为准（已核实的漂移点）

官方文档、`website/docs-src/` 和部分注释存在过时描述。查事实先读源码，不要被下面几个已知旧说法误导：

1. **数据库迁移没有 `runMigrations()` 函数**：`CLAUDE.md` 提到的 `runMigrations()` 在当前 `electron/database-sqlite.ts` 中已不存在。实际在 `createTables()` 里执行：
   - 新字段同步写进 `CREATE TABLE` 并在其后加幂等迁移 `try { sqlite.exec('ALTER TABLE ...') } catch {}`；
   - 复杂一次性数据迁移用 `migrations` 表（`hasMigrationRun(name)` / `markMigrationComplete(name)`）；
   - 同时同步 `database-schema.ts`（Drizzle）与 `server-go/internal/schema`（Go 镜像，受 `schema-golden.sh` 对拍约束）。
2. **原生桌面更新 feed 没有独立的 `native-*.yml`**：当前 `internal/nupdate` 与 `almapack` 使用与 Electron 相同的 `latest-mac.yml` / `latest.yml` / `latest-linux*.yml`，靠 feed 顶层的 `product: alma-native` 标记区分（原生更新器拒绝没有该标记的 feed）。`PARITY.md` 中的 `native-*.yml` 是旧规划残留。
3. **插件与 Hook 的事实**：
   - 插件**没有沙箱**，TS 代码由内置 **Bun `bun build`**（不是 esbuild）编译到 `<userData>/plugin-cache/` 后在 Node 进程内 `import()` 执行；插件 UI 用原生桥接命令与 `ui.createPanel`（HTML + `window.alma.postMessage`），**不是 React 组件**。
   - 插件钩子以 `electron/plugins/hooks.ts` 的 `HookDefinitions`（当前 18 个）为准：没有 `chat.message.didSend`；外部 Shell 钩子读 `~/.config/alma/hooks.json`，以 `priority: -10` 注册（低于插件默认的 0）。
   - 插件默认目录是 `~/.config/alma/plugins/`（全局，`ALMA_PLUGINS_DIR` 可覆盖）与 `<workspace>/.alma/plugins/`（项目级）。
4. **Skill 与内置工具事实**：
   - 内置技能目录在 `electron/skills/bundled/`，当前共 **52 个**；同名覆盖优先级遵循 `skillsManager.ts`（内置技能压过 `~/.config/alma`、`~/.claude`、`~/.agents`，但可被 Codex/项目覆盖；`PINNED_BUNDLED_SKILLS = {'herdr'}` 任何来源都不可覆盖）。`herdr`/`lead`/`legion`/`board` 四个 `HANDOFF_SKILLS` 不发给 Task 子代理。
   - 记忆自动检索在 `getMemorySettings()` 的代码默认值是 `maxRetrievedMemories: 5`、`similarityThreshold: 0.1`（官网旧文档写 10 / 0.7，以代码为准）。
   - `@anthropic-ai/sandbox-runtime` 仅在 `package.json` 声明，源码未调用；`run_script`（PTC）用的是 `electron/bunSandbox.ts`（Bun 子进程 + 临时目录），嵌套工具调用仍各自走审批门。
5. **移动端与加密的硬边界**：
   - 消息身份 `SendKey` / `RowKeys` 在各客户端的 `ledger` / `ThreadLedger` 实现中（TS `shared/lib/threadStateLedger.ts` 里没有 `RowKeys`）。
   - E2E 加密为 **P-256 ECDH + HKDF-SHA256 + AES-256-GCM**（协议标签 `alma-relay-e2e/v1`），不是 Curve25519/NaCl。
   - 手机推送的 APNs / FCM 签名密钥只放在云端 Relay（Cloudflare Worker），桌面通过隧道发 `push` 帧由 Relay 代发，不在桌面本地直连苹果/谷歌推送服务器。
   - 区分三个「remote」：手机连本机中继 `mobile-relay-client.ts` / `mobilerelay`；电脑操控另一台 Alma `herdr-remote/`；SSH 连未装 Alma 的主机 `remote/`。
   - 平台版本号独立演进：桌面 `0.4.x`、iOS `1.x`（`MARKETING_VERSION`）、Android `10.x`（`versionCode`），互不绑定；Android 与 iOS 功能保持同步，以 iOS 实现为参考基准。

## 本机安全边界（PM-448 红线）

- `127.0.0.1` 不是安全边界——浏览器会替任意网页向本机发请求。本地服务的 HTTP 和 WebSocket 必须保留 `origin-guard.ts`（Go 侧 `internal/originguard`）的 `Origin` / `Host` / `Sec-Fetch-Site` 校验（拒绝跨源 POST 与非本机 Host，防 DNS rebinding）。
- Chrome 扩展来源（`chrome-extension://`）仅放行 `/api/browser-relay/config` 与 `/ws/browser-relay`。
- 新的内部 Go↔Node 回调接口放在 `/__alma_go/*` 下并校验 `X-Alma-Go-Secret`（Go 前置代理必须剥掉外部请求自带的该头）。

## 仓库内 Wiki（`wiki/`）维护约定

- `wiki/` 是面向开发者与学习者的中文架构 Wiki（入口 `wiki/Home.md`，另有 GitHub Wiki 风格的 `_Sidebar.md` 与 `_Footer.md`）。
- 修改了架构、API 分组、内置技能/插件机制、安全模型或发布流程时，同步更新 `wiki/` 下对应页面，保持与源码一致。
- Wiki 内的页面互链使用标准 Markdown 相对文件名链接（如 `[桌面原生应用](Desktop-Native-App.md)`），确保在仓库文件浏览和 GitHub Wiki 中都能打开；链接文字不要混入列表符号或表格竖线。
- **架构图 / 流程图禁止使用 ASCII 文本图（`┌─┐` 代码框画图）**：必须调用绘图 Skill（架构/流程示意图用 `nature-figure` 的 vector schematic 路线；数据图表用 `dataviz`）绘制为矢量图。产物放在 `wiki/assets/`（同时保存可编辑的 `.svg` 与高分辨率 `.png`），正文用 `![说明](assets/xxx.png)` 嵌入并附 SVG 链接；纯文件目录结构树（`tree` 文本）不属于架构图，可用 `text` 代码块保留。
- 绘图交付前必须运行 Skill 自带的审核脚本（如 `nature-figure/scripts/audit_svg_schematic.py`）并实际渲染查看图片，确认无文字重叠、箭头压字或越界后再写入正文。
- 不要把学习笔记、临时调查脚本或构建产物（`bin/server.mjs`、`build/`、`vendor/`、`node_modules/`）混入 wiki 提交。
