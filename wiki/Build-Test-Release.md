# 构建、测试、CI 与发布

本页整理 Alma 仓库所有构建命令、产物、测试层级、CI 流水线与发版流程，方便你在本地搭环境、跑测试和排查 CI。

## 1. 环境要求与首次构建

- **Go**：桌面端要求见 `desktop-native/go.mod`（当前 `go 1.27.3`）；`server-go/go.mod` 为 `go 1.26`。
- **Node.js**：22+（CI 使用 Node 22）。
- **pnpm**：10.x（`package.json` 指定 `packageManager: "pnpm@10.14.0"`）。
- **移动端**：iOS 需要 macOS + Xcode + `xcodegen`；Android 需要 JDK 17/21 与 Android SDK。

### 最小跑通桌面端
```bash
pnpm install                 # postinstall 会自动跑 patch-package 和 patch-ai-clone.mjs
pnpm build:server            # 生成 Node 后端 bundle：bin/server.mjs（Go sidecar 起服务时需要）
cd desktop-native
go run .                     # 启动原生桌面应用
```
`desktop-native` 启动时如果发现 `23001`（或 `ALMA_PORT`）上已有健康的 Alma 服务会直接 attach（复用），否则自己拉起 sidecar。

### 常用根目录脚本（`package.json`）

内置工具数量核对：`electron/tools/builtInTools.ts` 的 `rawBuiltInTools` 中注册的常驻内置工具 key 共约 **55 个**（不含插件与 MCP 工具——它们通过动态激活机制按需挂载），其余能力全部走 Skills（`electron/skills/bundled/` 下 **52 个内置技能目录**）。

| 命令 | 实际执行 | 产出 / 作用 |
| --- | --- | --- |
| `pnpm dev` | `cd desktop-native && go run .` | 运行桌面原生应用 |
| `pnpm build` | `pnpm build:server && cd desktop-native && go build .` | 编译 Node 后端与桌面原生二进制 |
| `pnpm build:server` | `tsx scripts/build-server.ts` | esbuild 打包 `electron/headless/server-entry.ts` → **`bin/server.mjs`**（单文件 ESM）+ 7 个 Worker bundle |
| `pnpm build:web` | `cd desktop-native && go run ./cmd/almapack -web-only build/web` | 把 MyGo 桌面应用编译为 WASM（`GOOS=js GOARCH=wasm`）→ `desktop-native/build/web` |
| `pnpm serve` | `node bin/server.mjs` | 直接运行 headless Node 后端（`ALMA_HEADLESS=1`） |
| `pnpm build:tui` / `pnpm headless` | `tsx scripts/build-tui.ts` / `node bin/tui.mjs` | 构建/运行终端里的 Ink/React TUI 客户端 |
| `pnpm package` | `pnpm build:server && cd desktop-native && bash scripts/package.sh` | 本地打桌面安装包 |
| `pnpm package:server` | `tsx scripts/build-server-package.ts` | （仅 Linux）生成独立的 `alma-server-<ver>-linux-<arch>.tar.gz` |
| `pnpm download-vendors` | 下载 bun、uv、rtk、lark-cli | 写入 `vendor/`（gitignore），供打包或测试使用 |

### `scripts/build-server.ts` 的细节
- 入口是 `electron/headless/server-entry.ts`，而非 `electron/main.ts`（Electron shell 已死）。
- 通过 `electron/headless/electron-shim.ts` 替换所有 `import ... from 'electron'`，让后端脱离 Electron 运行。
- banner 注入 `// alma-version: <version>`（让 Go 服务器在 Node 未启动时就能回答版本查询）与 CJS 兼容垫片（`createRequire`、`__dirname`）。
- **外部化（不打包进 bundle）的原生/重型模块**：`better-sqlite3`、`node-pty`、`@fugood/whisper.node`、`sqlite-vec-*`、`@napi-rs/canvas`、`jieba-wasm`、`@huggingface/transformers`、`playwright`、`discord.js` 等——它们放在包内 `lib/node_modules` 运行时加载。
- 同时构建 `scripts/server-workers.ts` 列出的 Worker 线程脚本到 `bin/*.worker.js`（`messageScan`、`embedding`、`whisper`、`jpegEncoder`、`presentationCompiler`、`presentationRenderer`、`presentationMaterialExtractor`）。`desktop-native/cmd/almapack/stage_workers_test.go` 会检查打包时没漏掉它们。

### 内置第三方二进制（`vendor/`）
`scripts/download-*.ts` 下载固定版本并带校验：
- **Bun** `1.3.14`（Linux/Windows x64 用 **baseline** 变体，避免老 CPU 没有 AVX2 指令集导致 `SIGILL` 崩溃）——给 Agent 跑 JS/TS 用；
- **uv** `0.6.6`——给本地 TTS Python 环境用；
- **RTK** `1.3.0`（oss 版）——压缩 shell 命令输出以节省 token；
- **lark-cli** `1.0.51`——飞书/Lark 渠道通信；
- **LibreOffice 运行时**（`download-presentation-renderer.ts`）——演示文稿渲染，**已移出默认 `download-vendors` 和安装包**，改为用户第一次用时按需下载。

### `scripts/patch-ai-clone.mjs`（重要性能补丁）
Vercel AI SDK `ai@7.0.30` 的 `readUIMessageStream` 默认每个流式 chunk 都 `structuredClone(state.message)`——在带大量工具的长回合里会造成内存分配风暴，把 V8 默认 4GB 堆打爆。
这个脚本把 clone 改成直接 enqueue 活对象：
- 在 `postinstall` 自动执行（幂等）；
- 找不到唯一匹配代码点会**直接报错退出**，防止升级 `ai` 版本后补丁静默失效；
- 因为 CI 用 `pnpm install --ignore-scripts` 跳过了 postinstall，CI 测试前**必须手动跑 `node scripts/patch-ai-clone.mjs`**，并有专门测试 `electron/tools/aiSdkDeClone.test.ts` 断言补丁已生效。

---

## 2. Headless 服务端与终端客户端（`electron/headless/`）

`electron/headless/` 让 Alma 能脱离桌面 GUI 跑在 Linux 服务器、Docker 或终端里：

- `server-entry.ts`：Node 后端入口；`cli.ts` 提供 `pair`、`unpair`、`status`、`chat`、`update` 等子命令。
- `alma-server` 命令行（在 Go 二进制下同样支持）：
  - `alma-server` / `alma-server serve`：启动服务（默认 `127.0.0.1:23001`）；
  - `alma-server pair --token <token>`：用手机扫打印出的二维码配对；`pair` 重显配对码，`pair --new-code` 重置配对码踢掉所有手机；`unpair` 关闭中继；`status` 查看连接状态；
  - `alma-server chat`：直接在终端打开聊天界面；
  - `alma-server update` / `update --check`：立即更新 / 检查更新。
- **自更新机制**（`self-update.ts`）：默认每 30 分钟检查一次更新，下载并校验 size + sha256 后解压到 `<data-dir>/server/versions/<ver>/`，等到**没有回复在写、没有定时任务到期、没有 herdr agent 在工作**时重启切入新版本；若新版本启动失败自动回滚旧版本。环境变量 `ALMA_AUTO_UPDATE=download`（只下载不安装）或 `=0`（关闭自动检查）。
- **TUI 终端界面**（`pnpm headless` / `node bin/tui.mjs`）：源码在 `bin/tui/`（Ink + React，含 Markdown、工具调用、thinking、mermaid-ascii、kitty graphics 渲染）。会自动探测已运行的 Alma 后端，找不到时自己 fork `bin/server.mjs`（`--no-serve` 可禁止）。
- **`bin/alma` CLI**：仓库里直接跟踪的大型 Node CLI 脚本（打包进安装包的 `resources/cli/alma`），供 Agent 在 Bash 中调用——`alma browser ...`、`alma herdr ...`、`alma board ...`、`alma legion ...`、`alma lead ...`、`alma bot ...`、`alma activity`、`alma usage`、`alma computer` 等。**Skill-first 架构就靠它落地**（见 [Skills 与 MCP](Skills-and-MCP.md)）。

---

## 3. 测试体系总览

仓库测试分为 5 套不同技术栈的体系，修改哪一层就跑哪一层：

### 3.1 TypeScript / Node 测试（Vitest）
| 配置 | 命令 | 范围与说明 |
| --- | --- | --- |
| `vitest.config.ts` | `pnpm exec vitest run`（或 `pnpm test`） | `shared/**/*.test.ts`、`electron/**/*.test.ts`、`bin/tui/**/*.test.ts`。**最重要的护栏**是 `shared/lib/threadStateLedger.test.ts`（编码了 PM-011 消息消失 bug 家族的所有历史形态） |
| `vitest.native.config.ts` | `pnpm test:native` | `electron/**/*.etest.ts`：必须用**真实编译的 `better-sqlite3` 原生绑定**跑的测试（如规则 9 的 `replaceAtSlot` 单事务原子性 `database-sqlite.replaceAtSlot.etest.ts`）。配置 `pool: 'forks'`、`singleFork: true` 串行执行，超时 30s 防临时目录竞态 |

注意跑测试前先构建好原生绑定：`npm rebuild better-sqlite3`，并按 CI 方式执行 `node scripts/patch-ai-clone.mjs`。部分测试还需要 `pnpm download-rtk` 下载真实 RTK 二进制。

### 3.2 Go 桌面端测试（`desktop-native/`）
- **单元测试**：`cd desktop-native && go test ./...`。仅 `internal/app` 就有 **1300+ 个 `_test.go` 文件**，其中包含数百个 `TestE2E*` 测试。
- **Headless UI 测试器（`ui.NewTester`）**：MyGo 提供不创建真实 OS 窗口的测试器（在 `internal/app` 里被 600+ 测试文件使用）——逐帧 `Advance/Frame` 把界面渲染成 RGBA 图像，模拟键盘/鼠标/焦点，可以直接断言像素（`tt.Image()`）或设 `SetScale`/`SetDark`。
  - 截图输出：设 `ALMA_*_SHOTS=<目录>` 时，`ct_shots_test.go` 等测试会把关键界面渲染成 PNG 供人工设计审阅。
- **E2E 测试脚本**：从仓库根运行 `desktop-native/scripts/e2e.sh`：
  - 自动构建 `bin/server.mjs`（`E2E_REBUILD=1` 强制重编），创建沙箱 HOME/数据目录和端口（默认 23571）；
  - 环境变量 `E2E_SERVER=node`（默认）或 `E2E_SERVER=go` 选择后端；
  - 实际执行 `go test -tags e2e -run TestE2E -timeout 10m ./internal/app`（`E2E_RUN`、`E2E_TIMEOUT`、`ALMA_E2E_SHOTS` 可微调）。
- **回归护栏测试（Fences）**：CI 专门锁定运行的关键测试：
  - `internal/ledger`：完整移植 `shared/lib/threadStateLedger.ts` 及其测试表；
  - `internal/app/sent_float_once_test.go`（PM-364「发出的气泡浮入两次」护栏）：走 `sendTo`、`message_added`、`applySnapshot` 真实路径，逐帧检查气泡 Y 坐标，确保入场动画只播一次。CI 匹配表达式为 `-run 'TestMp|TestSentMessageFloatsInOnce|TestArrivedMessageFloatsInOnce|TestEntryMotionIsEarnedNotDrawn|TestSendKey'`。

### 3.3 Go 服务端测试（`server-go/`）
- 单元测试：`cd server-go && go test ./...`（2200+ 测试文件）。
- 契约对拍测试：`server-go/scripts/contract.sh [node|go|go-proxy]`（见 [Go 服务端架构](Server-Go-Architecture.md#8-黑盒契约测试保证-go-与-node-行为一致)）。
- 性能基准：`internal/perfbaseline` 的 `BenchmarkBaseline`（也可由根目录 `scripts/perf-baseline.sh` 统一跑 Node/Go/桌面三项基准）。

### 3.4 移动端测试
- **iOS**：`ios-native/AlmaTests/`（300+ Swift 测试文件，含消息身份护栏 `RowKeysTests.swift`）+ `AlmaUITests/` 交互截图测试。
- **Android**：`cd android-native && ./gradlew :app:testDebugUnitTest`（400+ `*Test.kt`），消息护栏为 `RowKeysTest`、`LiveOrderTest`、`ThreadFetchRaceTest`；另有 `androidTest` 里的 `*ShotTest.kt` 截图测试。
- 移动端真机/模拟器 Playwright 验证脚本：`scripts/verify-mobile-agent.mjs`、`verify-mobile-connected.mjs`、`verify-mobile-shots.mjs`。

### 3.5 关于「像素对比」的说明
仓库没有全自动像素 diff CI 门禁；像素对齐是半自动流程：
- `desktop-native/scripts/reference.sh` + `reference.mjs`：用 Playwright 启动带假流式 LLM 的参考界面截图；
- 原生端用 `TestE2E*` 配合 `ALMA_E2E_SHOTS` 出图；
- 对齐结果与残余差异记录在 `desktop-native/PARITY.md`（逐项 `[x]` 和 ≈1.7% 之类的 diff 百分比）和 `desktop-native/ALIGNMENT-BACKLOG.md`。

---

## 4. CI 工作流（`.github/workflows/`）

### `tests.yml`（PR 与 push 到 `main` 触发，按 ref 取消旧运行）
文件头注释明确写着：这是 **PM-011（threadStateLedger 消息消失）的回归护栏**。包含 4 个 job：

| Job 名称 | 运行器 | 做什么 |
| --- | --- | --- |
| **Unit tests** | `macos-15` | `pnpm install --frozen-lockfile --ignore-scripts` → `node scripts/patch-ai-clone.mjs` → `npm rebuild better-sqlite3` → `pnpm download-rtk` → `pnpm exec vitest run` |
| **Native-runtime tests** | `macos-15` | 同上准备环境 → `pnpm test:native`（跑真实 SQLite 绑定的 `.etest.ts`） |
| **Desktop-native fences** | `macos-15` | `go test -count=1 ./internal/ledger` + `sent_float_once` 等消息入场护栏测试 |
| **Android chat fences** | `ubuntu-latest`（Java 21） | `./gradlew :app:testDebugUnitTest` 限定跑 `RowKeysTest`、`LiveOrderTest`、`ThreadFetchRaceTest` |

完整的桌面、Android、iOS 全量测试在维护者的测试 Mac 上跑，不在每次 PR 的 GitHub Actions 里全跑。

### `release.yml`（打 tag `v*` 或手动触发）
本仓库的 `release.yml` **本身不编译四平台安装包**，它只做一件事：
- 从 tag 提取版本号（去 `v` 前缀），用 `peter-evans/repository-dispatch` 带着 `secrets.RELEASES_REPO_TOKEN` 向 **`yetone/alma-releases`** 仓库发送 `event-type: release` 事件（payload `{ref, version}`）。
- **真正的四平台构建、代码签名、Apple 公证、安装包上传、生成更新 feed（`latest*.yml` / `native-*.yml`）都在私有/独立的 `yetone/alma-releases` 仓库完成**，构建完成后回写官网与发布页。

### 其他工作流
- `deploy-website.yml`：改动 `website/**` 等文件合入 main 时部署官网和文档（详见下文第 6 节）。
- `postmortem-generate.yml`：每次推 `v*` tag 自动生成事故报告 PR 并自动 squash 合并（见 [Postmortem 文化与经典事故](Postmortems.md)）。
- `postmortem-check.yml`：手动触发，用 LLM 对比两次发布间的提交是否会重犯历史 postmortem 中的错误。

---

## 5. 发版流程与独立验证（`CLAUDE.md` 强制规则）

`CLAUDE.md` 对维护者/Agent 的发版要求非常严格，原文原则是 **「写完就发版，不要等确认」**（针对有发版权限的主仓库协作者；如果你只是在外部 fork 学习，不需要执行发版）：

1. 改动先合进 `main`，PR 的 CI 必须全绿（Unit tests / Native-runtime tests / Workers Builds 等）；
2. 升 `package.json` 的 `version`（如 `0.4.3096`），版本提交信息**直接写纯版本号**（例如提交信息就是 `0.4.3096`），功能修复用 Conventional Commits（`fix(desktop-native): ...`）；
3. 打 tag 推送：
   ```bash
   git push origin main
   git tag v0.4.3097
   git push origin v0.4.3097
   ```
4. **独立核对线上（不能只看 CI 绿灯）**：
   ```bash
   pnpm verify:release --version X.Y.Z
   ```
   脚本 `scripts/verify-release-feed.ts` 会请求 `https://updates.alma.now` 的 `latest.yml`、`latest-mac.yml`、`latest-linux.yml`（逻辑在 `electron/release-feed.ts`），检查：
   - 所有 feed 的版本号一致且等于目标版本；
   - feed 里列出的每个安装包 URL 返回 HTTP 200，且实际字节数与 feed 声明的 size 完全一致。
   - 对 mac 包，还要额外确认 `.dmg` 能正常挂载、`spctl -a -vv <app>` 公证检查通过。
   - 本地核对产物也可以用 `pnpm verify:release --local-dir dist-electron --version X.Y.Z`。
5. **其他独立版本线**：
   - Android 走独立版本号（如 `android: 10.63 (718)`，再跟一条 `website: Android 10.63` 更新官网）；
   - iOS 走 TestFlight 独立版本号。

### 报告者署名（Credit who reported it）
修复或功能来自用户报告时，在 commit 里写明，贡献者墙（alma.now/docs/contributors）下次生成时会自动统计：

- 标题末尾加 `(Discord: name)`、`(X: @handle)` 或 `(GitHub: alma-releases#N)`；多人如 `(Discord: Kano, tangcuyu)`；
- 或在 body 加 `Reported by <name> on <platform>.`；
- 别人直接贡献补丁：加 `Co-authored-by: Name <their public GitHub noreply address>`；
- **只写公开名字，绝不写报告者的邮箱**；漏掉的旧提交可以补到 `scripts/contributors/contributors-credits.txt`（格式：`<sha> <name> on <platform>`）。

---

## 6. 官网与文档部署（`website/`、`wrangler.toml`、`status/`）

- **`website/index.html`**：alma.now 首页（内联了中文 `ZH` 文案字典；`scripts/build-website-zh.mjs` 据此预渲染生成 `website/zh/` 静态中文页，做 SEO 和 hreflang）。
- **文档站（VitePress）**：源码在 `website/docs-src/`（英文 + `zh/` 中文），`npm run build` 输出到 `website/docs/`。
  - 部署时拆成两个 Cloudflare Workers（避免重新部署首页时把 `/docs/` 冲掉）：
    - `wrangler.toml` → Worker `alma`（根路径 `alma.now`）；
    - `wrangler-docs.toml` → Worker `alma-docs`（Workers Route `alma.now/docs/*`，资产目录 `docs-publish`）。
  - 部署后 CI 会在 240 秒内轮询 `https://alma.now/`、`/zh/`、`/docs/` 等关键页面直到返回 200（带随机 `cb` 参数绕缓存）。
- **贡献者墙生成**：`node scripts/contributors/cli.mjs` 扫描所有已发布 commit（首个 `v*` tag 之后），用 `scripts/contributors/credits.mjs` 解析署名，配合 `contributors-x.txt`、`contributors-credits.txt` 等补充文件，生成 `scripts/contributors/contributors.json` 与中英文 `contributors.md`（有单测 `credits.test.mjs` 确保不泄漏邮箱）。
- **状态监控站（`status/`）**：独立的 Cloudflare Worker `status.alma.now`。每分钟 cron 探测 Remote Access Relay、TURN、四条更新 feed、官网/文档与社区服务；连续 2 次失败自动开 incident，保留 90 天历史，提供 `GET /api/status` JSON 接口。测试用 `node --test`（无外部测试框架依赖）。
- **Docker 镜像**：`docker/alma-server/Dockerfile` 基于 `debian:bookworm-slim` 安装官方 Linux tarball；`docker/alma-server/compose.yaml` 使用 `network_mode: host` 方便局域网手机直连，发布镜像为 `ghcr.io/yetone/alma-server`（amd64 / arm64）。
