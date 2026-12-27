# 桌面原生应用（desktop-native / Go + MyGo）与 Web (wasm) 构建

自 **0.4.491（2026-11-07）** 起，Alma 的桌面应用就是 `desktop-native/` 这个纯 Go 程序：所有界面用 **MyGo** 在 GPU 上直接绘制（没有 HTML 渲染器，也没有 React）。本页深入它的启动流程、MyGo 编程模型、`internal/app` 代码约定、WebAssembly 构建和四平台打包细节。

## 1. 两个入口：桌面原生与浏览器 wasm

| 入口 | 构建标签 | 平台 | 做什么 |
| --- | --- | --- | --- |
| `desktop-native/main.go` | `//go:build !js` | macOS / Windows / Linux | 完整桌面原生应用：窗口、托盘、全局快捷键、sidecar 后端、原生更新器、子进程 |
| `desktop-native/main_js.go` | `//go:build js` | 浏览器（`GOOS=js GOARCH=wasm`） | 编译成 WebAssembly：只建一个 `mygo.Window`，`a.Connect(location.origin)` 直连同源后端；**无本地后端、无 updater、无托盘、无子进程**（"the server is the computer"） |

### 1.1 桌面 `main()` 的完整启动顺序（`desktop-native/main.go`）
读一遍启动顺序能快速理解桌面端处理了多少边界情况：

1. `app.LaunchMark("main")`：仅当 `ALMA_LAUNCH_TRACE=1` 时记录启动里程碑（首帧、聊天列表首次绘制的时间、CPU、堆内存）。
2. `nupdate.KeepInheritedFDs()`：Linux 下把 AppImage 运行时用于保活的管道 FD 从子进程继承列表里剔除（防止子进程意外退出导致 AppImage 挂载消失）。
3. `sidecar.Z1RunAsNode(exe, args)`：**Electron 兼容陷阱**——如果环境变量 `ELECTRON_RUN_AS_NODE` 被设置（老版 computer-use MCP 通过 `ELECTRON_RUN_AS_NODE=1 Alma` 启动 Node 脚本），则用捆绑的 Node 执行参数后**直接退出**，绝不启动第二个 GUI 应用。
4. 特殊子命令直接分派退出：
   - `herdr.SlVDHelperArg` / `SlVDProbeArg`：手机屏幕比例的虚拟显示器辅助进程（macOS，Alma 关闭其 stdin 来终止它）；
   - `--self-test`：无窗口自检模式（见下文 1.4）。
5. `app.Z1AppImageExitAfterInstall()`：electron-updater 刚装完新 AppImage 时立即退出，交棒给新二进制。
6. `mygo.App.RequestSingleInstanceLock()`：**单实例锁**（Unix socket 按应用名 + identifier hash 派生）。第二个实例把 `args` / `workingDir` / Wayland activation token 通过 JSON 发给第一个实例后自己退出；第一个实例在 `OnSecondInstance` 里处理传入路径或 `alma://` 链接。
7. 日志、生命周期日志与 Electron 数据迁移：
   - `app.Fa6Logs()` → `userData/logs/native.log`、`main-crash.log`；`app.LcInstall()` → `userData/lifecycle.log`；
   - `app.Z1MigrateElectron()`：首次运行从 Electron 迁移（marker 文件 `<config>/alma-native/electron-imported`，可用 `ALMA_NO_ELECTRON_IMPORT=1` 跳过）——导入 `window-state.json`、Electron localStorage 的 LevelDB 值（未读状态、面板宽度等偏好）、登录项设置，并清理 `alma-updater` / Squirrel 缓存。用户的数据库因为本来就在同一个 userData 目录，无需搬家。
8. `app.Fa6WindowsIdentity()`：在任何窗口创建前设置 Windows `AppUserModelID = com.yetone.alma`（保证开始菜单/任务栏图标归并正确）。
9. `app.InitMemoryPolicy()`（`mem_cache.go`）：设置默认软 `GOMEMLIMIT`（`ALMA_DESKTOP_MEMLIMIT` 可覆盖）、调优 `GOMAXPROCS` 和 `gctune.Pacer` 定期把闲置堆内存还给 OS。
10. `ui.LogSlowFrames(300 * time.Millisecond)`：**任何超过 300ms 的卡帧自动记到 `native.log`**（附带文本排版耗时和最大文本块尺寸），方便用户反馈卡顿时定位根因。
11. `a := app.New()`：
    - `a.MenusRegisterOpenHandlers()`：在 `mygo.App.Run()` 之前注册 `alma://` URL 与 Finder「打开方式」/ Dock 拖放文件回调（macOS 冷启动带参数唤醒时事件可能在 Run 之前就到达，先排队）；
    - `a.SetSidecarHolder(&server)`：用 `atomic.Pointer[sidecar.Server]` 持有后端进程句柄——**应用在后端启动途中被用户关掉时也能立刻把它停掉**；支持设置里在本地 sidecar 与后台守护 daemon 之间实时切换；
    - `app.Gd1Prefetch()`：开窗口之前预读启动目标（本机 / 上次记住的远程电脑 / client-only 模式）。
12. `mygo.App.WhenReady` 里创建主窗口：
    - `WindowOptions`：`1200×800`（最小 `500×600`），`StateKey: "main"`（自动记忆窗口尺寸位置），`TitleBarStyle: mygo.TitleBarHidden` 隐藏原生标题栏；macOS 保留交通灯按钮位置 `{19, 21}`，**Windows/Linux `HideWindowButtons: true`** 由视图自绘窗口控制按钮（支持 Win98/XP 复古样式）；
    - macOS 圆角（26px 或系统大圆角）与 Win11 Mica 毛玻璃背景（`Vibrancy`）；
    - `win.OnReadyToShow` 记录 `"first-frame"` 首帧；`a.Attach(win)`；`a.Gd1Boot(opensLocal)`（**client-only 模式在这里直接 return**——它只连远程电脑，本机不启动后端、不建托盘、不占端口）；
    - `a.SetupSystem()`：安装 macOS 菜单栏、全局快捷键（Quick Chat、Prompt Apps）、托盘图标、`OnBeforeQuit` 钩子（调 `POST /api/hooks/app-will-quit` 触发 `app.willQuit` 插件钩子，超时上限 3 秒）与长按 `Cmd+Q` 确认退出逻辑；
    - 后台异步任务：往 `~/.local/bin/alma`（Windows `%LOCALAPPDATA%\Alma\bin\alma.cmd`）写 `alma` CLI wrapper（用捆绑的 `bun` 跑 `resources/cli/alma`）；清理旧版 NSIS 原地升级遗留的旧 Web 文件（`wb1_webprune.go`）。
13. 并行拉起/附着后端：`sidecar.StartWith(ctx, sidecar.Options{Attach: true, EnvLater: ..., AppVersion: ...})`：
    - 其中 `EnvLater` 用 `sync.OnceValue(app.SafeStorageEnv)` **延迟到真正要 spawn 子进程时才去 OS 钥匙串读加密密钥**（把钥匙串查询开销和后端端口探测重叠起来，不阻塞 UI 启动）；
    - 成功后 `a.Connect(s.BaseURL)` 建立 HTTP/WS 连接；失败显示后端错误页（带重试入口）。
14. `mygo.App.OnQuit`：刷新本地偏好存储（`LocalFlush`）与统计（≤2s）、关窗口，**只有 `s.Owned == true`（自己拉起的后端）才 `s.Stop()`**——如果是附着到已运行的服务则绝不动它。

### 1.2 托盘、深链与窗口体系
- **托盘（`menus_tray.go`）**：托盘菜单包含显示主窗口、Quick Chat、Activity Recorder 子菜单、设置、退出。macOS 用模板图标的黑白轮廓自动适配深浅菜单栏；Windows/Linux 用彩色图标（Windows 可切单色）。`general.hideTrayIcon` 控制隐藏（macOS 隐藏 Dock 图标时不允许连托盘一起藏，否则用户找不到应用）。
- **深链（`alma://`）**：
  - `alma://thread/<id>[/message/<slot>]`：跳转到指定线程甚至某条消息；
  - `alma://team` / `alma://team/join?link=...`：加入团队频道；
  - `alma://new?prompt=...`：新建对话并**把 prompt 预填进输入框（不自动发送，需用户确认）**；
  - `alma://open?path=...`：打开本地文件/路径。
- **次级窗口全部通过 `mygo.NewWindow` 原生创建**：Settings（980×740）、Quick Chat 浮窗（AlwaysOnTop，拥有独立的第二个 `*App` 实例和自己的 `/ws/threads` socket）、Gallery（1200×800）、Lightbox 大图（1000×700）、Share Conversation 分享图导出、Prompt Apps 管理/编辑器/运行器、Live Coding（Strudel 音乐编程，音频引擎跑在隐藏 webview 里）、通知堆叠卡片、iOS/Android 模拟器窗口、独立聊天窗口、浏览器画中画 PiP、权限引导浮层以及 Win98 扫雷彩蛋。

### 1.3 `internal/sidecar/`：后端进程的拉活与守护（42 个文件）
包原则：**永远优先附着（attach）到已经健康的 `alma-server`（无论是用户自己跑的、Electron 时代留下的还是后台 daemon），否则才拉起一个并接管它的生死**。

- **端口与默认地址**：`DefaultPort = 23001`，读环境变量 `ALMA_PORT`（合法 1–65535），`BaseURL = http://127.0.0.1:<port>`。健康检查：`GET /api/health` 800ms 超时返回 200。
- **附着判断与孤儿清理（`fa6_claim.go`）**：先 `GET /api/health` 解析 `HealthInfo{status, uid, daemon, version, goVersion, versionMismatch, dataDir, execPath}`：
  - `uid` 属于**另一个 OS 用户** → 不附着（防多用户同机串号），另找空闲端口起自己的；
  - 是托管后台 daemon（`daemon: true`）→ 若 daemon 的二进制路径或版本跟当前 App bundle 不一致，会**自动重写 launchd LaunchAgent / systemd user unit 并重启升级它**，期间循环等待 daemon 恢复（`fa6DaemonComing`），**绝不另起第二个 server 去抢同一个 SQLite 数据库目录**；
  - 通过 Unix pid 文件（`<DataDir>/native-server-<port>.pid`，内容三行：server pid、程序路径、属主 app pid）判断：如果是本 bundle 拉起的 server，但属主 app pid 已经死了（上次 App 崩溃遗留的孤儿 server），则**杀掉它并清理 pid 文件，重新拉起新版**（避免用户更新了 App 却还连着旧版 server——PM-353 `desktop-stuck-on-leftover-server` 就是这类问题）；
  - 端口被占但 `/api/health` 不应答：在 `port+1` 到 `port+100` 之间找第一个空闲端口使用（避免 App 死等一个跳了端口的 server）。
- **登录 Shell PATH 修复（`fa6_path.go`）**：macOS 从 Dock 启动 GUI 应用时 PATH 很贫瘠。sidecar 会执行 `$SHELL -ilc`（用 `_ALMA_SHELL_ENV_` 标记包裹 `env` 输出解析）拿到用户终端里真正的 PATH（合并顺序：登录 shell 优先，进程独有 PATH 补充），超时 10s（空了再试 20s），并在构建窗口时**提前并行预热（`PrewarmPath`）**。
- **启动可执行文件选择（`sidecar_launch.go` 的 `Resolve()`）** 优先级：
  1. 环境变量 `ALMA_SERVER_CMD`（自定义命令）；
  2. 打包 bundle：`go/alma-server[.exe]`（Go 版服务器，默认存在就优先用它，`ALMA_GO_SERVER=0` 关闭）→ 给它传 `ALMA_NODE_BIN=<bundle>/runtime/node` 和 `ALMA_NODE_SERVER=<bundle>/lib/server.mjs`，由 Go server 当 Node 的父进程；若 Go 二进制被杀软删掉/缺失（`GoMissing`）则退回直接用 `runtime/node lib/server.mjs`；
  3. 旧式 `bin/alma-server`；
  4. 开发模式：向上查找仓库里的 `bin/server.mjs` 用系统 `node` 启动。
  - 细节：包里的 Node 可执行文件被改名为 **`runtime/alma-server[.exe]`**（所以用户在 macOS「活动监视器」或 Windows 任务管理器里看到的后端进程名是 `alma-server` 而不是陌生的 `node`；`runtime/node` 在 Unix 是指向它的符号链接，Windows 启动时建硬链接）。环境变量会清理 `__CFBundleIdentifier`（防 macOS 生成第二个 Dock 图标），默认 `ALMA_TOOL_APPROVAL=ask`（桌面有人值守所以默认询问审批；纯 Linux headless 服务默认 `auto`）。
- **进程监督（`fa6_supervise.go`）**：Unix 用独立进程组 + Pdeathsig 绑定，Windows 用 **Job Object**（保证 App 进程一死，Windows 内核连带杀掉整个 Node/工具孙进程树）。server 意外退出时按 `1s → 2s → 5s → 10s → 30s` 退避自动重启（连续稳定运行超过 5 分钟则重置退避计数），重启后最多等 60 秒健康检查。
- **后台托管 Daemon（`internal/daemon` + `daemon_spec.go`）**：可以把后端安装成常驻系统服务（macOS launchd LaunchAgent、Linux systemd `--user` unit，要求打包安装且非 AppImage 挂载路径）。**安全红线：明文密钥绝不写入 plist / unit 文件**，daemon 启动时自己从 OS 凭据库读 `ALMA_SAFE_STORAGE_KEY`（`server-go/internal/secrets`）。

### 1.4 `--self-test` 自检
执行 `Alma --self-test [--allow-dev] [--update <feed-url>]` 不开窗口，在临时沙箱 HOME/数据目录下验证：能否解析并启动捆绑后端、`/api/health` 是否 200、所有 Worker bundle 能否在捆绑 Node 下加载、`@fugood/whisper.node` 原生模块能否加载；输出 JSON 报告（`ALMA_SELFTEST_REPORT` 指定路径）。`almapack -self-test` 在打包流程末尾自动调用它。

---

## 2. MyGo 框架（`third_party/mygo/`）：编程模型与 Alma 定制

### 2.1 它是什么？
- 依赖版本：`github.com/egoist/mygo v0.7.4`，`go.mod` 用 `replace` 指向本地 `./third_party/mygo`。
- **纯 Go、零 cgo（`CGO_ENABLED=0`）**：调用 macOS AppKit/CoreText/Metal 通过 `purego`（`internal/darwin`），Linux 用 purego/syscall，Windows 用 syscall。好处是可以直接 `GOOS=js GOARCH=wasm` 交叉编译而不受 cgo 限制，也没有 C 工具链依赖。
- 主线程模型：所有 UI 方法必须在主线程调用（内部通过 `loop.go` 的 `onMain/postMain/await` 调度，公共 API 保证 goroutine-safe）。

### 2.2 核心编程模型：带保留状态的 Immediate-mode（帧函数风格）
如果你熟悉 Dear ImGui 或 Rust 的 egui，MyGo 的 `ui` 包是同一类思想，但多了一层按位置/Key 保留的状态：

1. **视图是应用状态的函数**：`WindowOptions.Content` 传的是 `ui.View(func(c *ui.Context))`（Alma 传的是 `a.View`）。每次输入事件、窗口 `Invalidate` 或动画帧，都在主线程重新执行一次构建函数。
2. **`Element` 是短命值，绝不跨帧保存**：
   - 例如 `ui.Column(c).Fill().Gap(12).Children(func() { ... })`、`ui.Text(c, "Hi").FontSize(13)`、`ui.PrimaryButton(c, "Send").Clicked()`。
   - `Element` 在下一帧 build pass 前就会过期——**绝不能把 `Element` 存进 `App` 结构体字段或传给后台 goroutine**（这是 MyGo 新手最容易犯的错）。
   - 事件读取有两种方式：链式 `.Clicked()`（构造时立即读取本帧点击状态）或 `.OnClick(fn)`；`OnChange`/`OnSubmit` 回调在构造后、下一次重建前触发。
3. **跨帧状态挂在「兄弟位置或 Key」上**：焦点、滚动位置、正在编辑但未提交的文本、动画进度都由框架按控件在树中的位置或显式 `.Key(...)` 自动保留；复杂组件可用 `ui.Local(e, key, init)` 挂载键控本地状态，或用 `Handle` 拿持久句柄。
4. **高性能虚拟列表 `ui.ListState`**：聊天长列表靠它——`Key func(row int) any` 提供稳定行 key（Alma 传的是 `SendKey`！），只构建屏幕可见行 + 少量 overscan，支持滚动锚点保持（`anchor`：往上翻历史消息时视口不跳）与 `ScrollToEnd`。
5. **子包生态**（`third_party/mygo/ui/`）：
   - `ui/editor`：代码编辑器（含 `diffview`、多语言高亮 `languages`、LSP 支持、多光标、snippet）；
   - `ui/markdown`（含 `parser/`）：Markdown 排版与渲染（Alma 的聊天气泡主体）；
   - 还有 `ui/chart`（图表）、`ui/svg`、`ui/table`、`ui/shader`、`ui/richtext`、`ui/router` 等。
6. **GPU 后端与 Web**：原生平台用 Metal（macOS）、Direct3D 11（Windows）、OpenGL（Linux），文本排版用 Core Text / DirectWrite 等系统引擎（Alma 给 Core Text 打了 Unicode 断行补丁）；Web 平台（`backend_js.go`）用 **WebGL2 canvas** 绘制（不支持 WebGL2 时回退 2D 内存光栅）。

### 2.3 Vendored 与补丁（`third_party/mygo.patch`）
Alma 不是直接用原版 MyGo v0.7.4，而是 vendor 后打了**一个很大的补丁文件** `desktop-native/third_party/mygo.patch`（`diff -ruN` 格式，涉及约 279 个文件，`internal` 内核 165 个、`ui` 83 个）：

- 补丁补充了 Electron 级精确列表布局、音频输入采集（macOS AudioQueue/VPIO、Linux/Windows 音频路由，`mygo/audio`）、通知动作回调（`NotificationAction`）、Win 代码签名/NSIS 钩子、毛玻璃材质等 Alma 必需能力。
- Alma 用到的 MyGo 官方插件只有 **`plugins/glass`**（Liquid Glass 模糊材质，`glass.Blur`，用于对话框和命令面板的毛玻璃效果 `dn_modal.go` / `palette.go`）。
- 注意：终端插件 `plugins/terminal`（基于 Ghostty `libghostty-vt`）在 MyGo 仓库里，但 Alma 当前**没有直接 import 它**（Alma 终端视图在 `artifacts_term*.go` 自绘 VT）。
- 更新 MyGo 版本没有自动脚本，需要人工重新对齐并 replay `mygo.patch`。构建发布版时会带 `-tags mygo_noinspector` 去掉自动化检查插件。

### 2.4 `internal/app/` 代码组织与线程模型
`internal/app/` 是一个超大型单包（2700+ 文件，其中约一半是测试）。理解它的约定能帮你快速定位：

- **UI 线程铁律**（`app.go` 头注释）：`App` 结构体的所有字段**只属于 UI 主线程**。网络 goroutine（WebSocket 读循环）**绝不允许直接修改 `App` 字段**，必须通过 `a.update(fn)` / `win.Update(fn)` 把闭包投递回主线程执行。
  - `a.updateMainOnly(fn)`：只刷新主窗口，不重绘设置等次级窗口（用于高频流式 delta，省 CPU）；
  - `a.updateIf(fn) bool`：只有 `fn()` 返回 true 才触发重绘（脏检查，状态没变不画）。
- **根视图（`view.go` 的 `App.View(c *ui.Context)`）**：唯一的视图组装入口。先解析 `p := a.palette(c)` 主题色板，然后依次叠放底层内容 + 几十种浮层（远程控制层、herdr 全屏层、侧栏、主聊天视图 `main`、Lead 面板、Artifacts dock、工具栏、命令面板 `commandPalette`、主题选择器、Toast 通知 `toaster`、弹窗等）。
- **状态组织**：巨型 `App` 结构体内嵌按前缀划分的子状态 struct（如 `sf sfState` 流式状态、`hds hdsState` herdr 侧边栏、`rc rcState` 远程聊天、`bd bdHosts` 看板）或 `threadState`（每个打开线程一份：`data *api.ThreadWithMessages`、`ledger *ledger.Ledger`、`accs map[string]*api.Accumulator` 流式增量累加器、`list ui.ListState`、`lt ltWindow` 长线程窗口化切片）。`maxLiveThreads = 12` 限制同时驻留热状态的线程数量。
- **消息流入与唯一写入点**：`a.onSocketEvent` → `message_delta` 走 `a.sfDelta`（`sf_frames.go` 帧化节流，只对屏幕正在看的会话高频帧化）或 `handleEvent`（`events.go` 分发到各模块 `xxxOnEvent`）。列表消息变更统一收口在 **`a.setMessages(ts, next, reason)`**：
  - 内部调用 `ts.ledger.FindIllegitimatelyLost` 和 `RestoreLost` 执行 **VanishGuard 自愈守卫**（一旦误丢触发 `thread_messages_vanish_guard_triggered` 日志与统计事件）；
  - 调用 `mpNoteWrite` 记录写入事件（用于消息入场动画判断）；
  - 实时合并走 `ledger.MarkLiveWrite` + `Merge`，删除走 `AddTombstone`；列表 row key 统一走 `ts.rowKey`（内部取 `ledger.SendKey`）。

### 2.5 `internal/app` 文件前缀速查（看文件名就知道干什么）
| 前缀 | 功能领域 | 典型文件 |
| --- | --- | --- |
| `chatview_*` | 主聊天页布局、路由前进后退、分屏、Team 页、上下文用量环、新手引导 | `chatview_list.go`、`chatview_split.go`、`chatview_team*.go` |
| `messages*` / `msg*` / `mp_*` / `turnfold.go` / `lt_window.go` / `sf_frames.go` | 消息气泡渲染、流式增量累加、工具卡片折叠、长线程窗口化、帧节流 | `sf_frames.go`、`lt_window.go` |
| `composer*` | 输入框全部逻辑（49 个文件）：模型/思考档位选择、`@` 引用（物化成 `@[Title](alma://…)`）、`/命令`、排队消息、附件、草稿暂存 | `composer.go`、`composer_model*.go`、`composer_refs*.go` |
| `sidebar*` / `sb_*` | 侧栏 Simple / Project / GTD 三种模式、折叠动效、窄屏自适应、拖拽、状态灯 | `sidebar_gtd.go`、`sb_groups.go` |
| `artifacts*` / `art_*` | 右侧 Artifacts 工作台（文件树、代码预览、Git diff/分支/PR、内置终端 VT、会话状态持久化） | `artifacts_git*.go`、`artifacts_term*.go` |
| `ap_*` | 文件预览器：PDF/视频/音频/DOCX（经本机回环 server 给 webview 渲染）与表格/压缩包/PPT 原生绘制、草稿本（scratchpad） | `ap_preview.go`、`ap_preview_office.go` |
| `bp_*` / `br_*` | 内置浏览器（IAB）面板：标签条、地址栏、`/ws/iab-host` 原生 WebView 桥、画中画 PiP、Chrome/Safari cookie 导入导出与解密、生成式 UI（GenUI）图表卡片 | `bp_iab.go`、`bp_cookies*.go`、`bp_genui*.go` |
| `hds_*` / `hdc_*` / `hdt_*` | herdr 三大块 UI：侧栏（`hds`）、聊天视图（`hdc`，`ChatStore` + 子代理/swarm 条/回退）、终端屏幕/远程屏幕/模拟器画面（`hdt`） | `hds_sidebar.go`、`hdc_chatview.go`、`hdt_screen.go` |
| `lg_*` / `lead*` / `bd_*` | Legion 军团页/战斗简报/兵营/六边形棋盘、Lead 面板与嵌套任务、Board 看板页（`/agents/boards`） | `lg_battle.go`、`lg_board.go`、`bd_page.go` |
| `settings_*` | 设置窗口（184 个文件，左侧导航 + 搜索 + 脏跟踪 + 自动保存：点击立即、打字 300ms 防抖） | `settings_providers*.go`、`settings_general.go` |
| `palette*` | 命令面板（`palette_gen.go` 从旧 TS 命令表自动生成） | `palette.go` |
| `qw_*` / `gw_*` | Quick Chat、通知卡片、Prompt Apps 窗口（`qw`）；Gallery 瀑布流、Lightbox 大图与批注（`gw`） | `qw_qc.go`、`gw_lightbox.go` |
| `rc_*` | Remote Chat：通过 herdr 隧道回环代理在本地界面里操作**另一台电脑**上的 Alma 聊天（每台远程电脑独立 `App` 实例） | `rc_host.go`、`rc_loopback.go` |
| `sl_*` / `ws1_*` | 屏幕采集与远程桌面（WebRTC、macOS ScreenCaptureKit / Windows / X11 采集、隐私幕布）；Windows 解锁安全桌面 | `sl_rtcbridge.go`、`ws1_unlock_windows.go` |
| `x3_*` | OS 钥匙串/凭据保护（macOS Keychain、Windows DPAPI、Linux libsecret 及 KWallet） | `x3_safestorage*.go` |
| `gwlive_*` / `z2_synth.go` | Live Coding（Strudel 音乐编程）与音效合成 | `gwlive_window.go` |

### 2.6 其他内部包（`desktop-native/internal/`）
| 包 | 职责 |
| --- | --- |
| `api` | 后端 HTTP/WS 客户端与数据类型（镜像 `shared/types`），无鉴权仅连 `127.0.0.1`（远程/浏览器场景会把 server 自报的 `localhost` URL 重写到 `Client.Base`）。`/ws/threads` socket 断线按 1s→8s 退避重连；`delta.go` 按 `seq` 序号维护流式 `Accumulator`（丢帧时触发重新拉取）；`revalidate.go` 用 ETag 304 缓存减少远程流量 |
| `ledger` | **`threadStateLedger.ts` 的 Go 完整移植**（含 `ReconcileSnapshot`、`MarkLiveWrite`、`AddTombstone`、`ApplyCacheMetadata`、`FindIllegitimatelyLost`/`RestoreLost`）以及 `SendKey(m)` 身份函数；测试表与 TS 参考对齐 |
| `theme` | 设计 token `Palette`（`Light`/`Dark`/`SoftDark`「柔暗」三套，源自 Magpie 风格配色），`Palette.UI()` 转成 `ui.Theme`；内嵌字体（IoskeleyMono、JetBrainsMono Nerd Font、Slabo27px 等）与图标资源 |
| `i18n` | 读取 `shared/locales/{en,ja,zh,ru}.json`（经 `scripts/sync-locales.sh` 拷入 `internal/i18n/locales/` 供 `go:embed` 打包；有测试 `i18n_test.go` 强制两边文件保持一致，不一致测试失败）。支持 `{{name}}` 插值与英文回退 |
| `herdr` | herdr 非 UI 客户端逻辑（244 个文件）：快照与增量、终端 SGR/折行、各 Agent 提示弹窗解析（`prompt_*.go`）、整机屏幕 `/ws/screen` 与 **WebRTC 传输（`rtc_*.go`，含 macOS VideoToolbox、Windows Media Foundation 硬件 H.264 编码）**、远程隧道与回环代理 `RemoteHosts`（`RemotePrefix` / `ChatPrefix`） |
| `nupdate` | 原生自动更新器（详见第 5 节） |
| `livetr` | 实时翻译客户端切块与语言判定（受共享 golden fixture `shared/lib/__fixtures__/live-translate-chunks.json` 约束，保证 Go 与 Node 切块完全一致，服务端才能按块缓存译文）；UI 在 `app/lt_*.go`（300ms 成批、每批 ≤12 块/4000 字符、并发 2 批，只翻译当前可见块） |
| `secdesk` | Windows 安全桌面（Secure Desktop：锁屏、登录界面、UAC 弹窗）远程访问：通过 LocalSystem 服务 `alma-screen.exe service` 启动当前会话 SYSTEM agent，每次抓屏/点击前切到 `OpenInputDesktop` 并 `SetThreadDesktop`，本机命名管道 `\\.\pipe\AlmaScreen` 通信（限制只有 SYSTEM 和控制台登录用户能连） |
| `asdaemon` | Appshots（应用快照）的 NDJSON Unix socket 客户端，连接 macOS `AlmaComputerUse` 守护进程 |
| `daemon` | 管理 launchd / systemd user 后台常驻服务（写 plist / unit、安装、重启、查状态） |
| `gctune` / `fileicon` / `lazyre` / `searchlist` | GC 动态 pacing 与 `GOMAXPROCS` 调优（`gctune`，`server-go` 也有同名包）；Material 文件类型图标集；正则懒编译（避免启动编译 470 个正则分配 3.3MB）；Web 搜索结果列表解析（与 `server-go` 共享同一份 Go 文件） |

### 2.7 特色实现小细节
- **Mermaid 图表渲染**：没有用浏览器渲染，而是把 beautiful-mermaid 打包压缩内嵌成 `m2_bm.js.gz`，用 **goja（纯 Go 写的 JS 引擎）** 在 Go 进程内执行生成 SVG，再交给 MyGo 原生绘制 SVG（`m2_svg.go`）！
- **图标自动生成**：大量 `*_icons_gen.go` 文件由 `scripts/genlucide.py` 从 `lucide-react` 包提取 SVG 路径生成 `ui.SVG` 常量；Twemoji 表情由 `scripts/gen_twemoji.py` 生成。
- **自定义测试钩子解耦**：`internal/app` 里常见 `init()` 给跨模块钩子变量赋值（如 `palOpenBeside`、`palTeamJoin`）或 `map[*App]*xState` 懒状态模式，用来绕开巨型单包内的复杂相互引用问题。

---

## 3. 浏览器 Web UI（WASM 版）是怎么构建和工作的？

Web UI 与桌面版共享 99% 的 UI 代码，差异全部通过**编译期常量 `webBuild`**（`web.go` 中 `webBuild = false`，`web_js.go` 中 `webBuild = true`）和 `*_js.go` 平台文件隔离：

### `webBuild = true` 时关掉/替换的能力
- 不启动本机插件 UI 宿主（`brPlStart`）、IAB 宿主（`brIabStart`）、原生更新宿主（`k2UpdateHostStart`）、屏幕捕获宿主（`fa6CaptureHostStart`）——因为这些在浏览器里没有本机权限；
- 偏好设置不写磁盘（`local_store.go` 在 `webBuild` 时改写到浏览器 **`localStorage`**，key 前缀 `alma-native:<name>`）；
- 文件下载通过隐藏 `<a download>` 触发浏览器原生流式下载，避免把几百 MB 文件读进 WASM 内存撑爆页面；
- 窗口自绘按钮隐藏（浏览器有自己的窗口边框）。

### 构建命令与产物（`pnpm build:web` → `cmd/almapack/web.go` 的 `buildWeb`）
执行 `GOOS=js GOARCH=wasm go build -trimpath -tags mygo_noinspector -ldflags "-s -w -X github.com/egoist/mygo.production=1 -X main.version=<ver>"` 生成 `alma.wasm`，然后：
1. 从 Go 工具链（`go env GOROOT`）拷贝 `lib/wasm/wasm_exec.js`（Go 官方 wasm 运行时胶水）；
2. 做**内容哈希文件名 + gzip 预压缩**：`alma.<hash>.wasm.gz`、`wasm_exec.<hash>.js`（gzip 只压一次，省去每次 HTTP 请求实时压缩 42MB+ wasm 的开销）；
3. 生成带加载动画、主题色、PWA 图标引用和 `WebAssembly.instantiateStreaming` 错误提示的 `index.html`；
4. 原子替换输出目录（`build/web`）。

### 服务端托管方式（URL 为根路径 `/`）
- `electron/headless/server-entry.ts` 启动时查找 `resources/web/index.html`（或环境变量 `ALMA_WEB_DIR`），打包安装包里每个版本都会内置 `resources/web`（`almapack` 每次打包自动 `buildWeb` 到该目录）；
- 在 Node 后端（`ALMA_HEADLESS=1`）：`server.ts` 在 `/api` 和 `/ws` 路由**之后**挂载静态资源：`.wasm` 请求走专门的 `web-wasm.ts` handler（客户端支持 gzip 时直接发 `.gz` 并带 `Content-Encoding: gzip`、`application/wasm` 和 `Cache-Control: immutable` 一年强缓存；不支持 gzip 则边解压边发）；其余静态文件 `maxAge: 7d` 但 `index.html` 设 `no-cache` 保证更新后及时刷新。
- 在 Go 前置服务端：`server-go` 的 `nodeServesWeb()` 发现 Node 配置了 `ALMA_WEB_DIR` 时，把 Web 页面请求交给 Node 静态目录处理（或 Go 对应路由直接托管）。
- 所以本地运行 `pnpm build:web` + `pnpm serve` 后，浏览器打开 **`http://127.0.0.1:23001/`** 就是完整的 MyGo 界面；Linux 远程服务器则通过 `ssh -N -L 23001:127.0.0.1:23001 user@host` 转发端口访问。

---

## 4. 打包与分发（`cmd/almapack` + `scripts/package.sh`）

### 4.1 打包流程一句话
`pnpm package`（即 `pnpm build:server` 后 `cd desktop-native && bash scripts/package.sh`，内部是 `go run ./cmd/almapack`）执行：
`ensureServer`（必要时跑 `pnpm build:server`、校验服务端补丁 markers）→ `stage`（准备 `alma-server` bundle、下载 vendor 工具、生成 `mygo.json` 和 `app-update.yml`）→ `go tool mygo build`（编译并生成原生 App bundle）→ 架构与 macOS 最低版本检查 → 签名公证 → 生成 zip/dmg/NSIS/AppImage/deb/rpm、`.blockmap` 差分块映射和更新 feed（`latest*.yml`）→ 可选 `-self-test` 沙箱自检。

### 4.2 各平台产物命名与格式（全部遵循 electron-builder 命名习惯，以兼容 Electron 旧版自动更新器）
命名模式：`alma-<version>-<mac|win|linux>-<arch>.<ext>`（arch 按平台惯例拼写：`arm64`/`x64`/`x86_64`/`amd64`）：

| 平台 | 产物 | 细节 |
| --- | --- | --- |
| **macOS** | `alma-<v>-mac-<arch>.zip`（主更新产物，`ditto` 打包保留符号链接）、`alma-<v>-mac-<arch>.dmg`（磁盘镜像）、`.blockmap` | arm64 与 x64 **分开构建，不出 universal 包**（两个 arch 的 zip 合并在同一个 `latest-mac.yml` 的 `files` 列表里）；最低支持 **macOS 12.0**（`LSMinimumSystemVersion=12.0`，有专门检查防止链接到要求更高 macOS 版本的二进制） |
| **Windows** | NSIS 安装器 `alma-<v>-win-<arch>.exe`（主更新产物）、绿色便携 `alma-<v>-win-<arch>.zip` | NSIS 安装脚本 `almapack-installer.nsh` 负责 Electron 旧版接管（同一卸载注册表 GUID `53efb302-...`）、快捷方式 AUMID、卸载清理；包内额外带 Windows 安全桌面服务 `alma-screen.exe`（放在 `Alma.exe` 旁） |
| **Linux** | `alma-<v>-linux-x86_64.AppImage`、`.deb`（`alma-<v>-linux-amd64.deb`）、`.rpm`（纯 Go 代码 `x4_rpm.go` 生成，含文件 SHA-256 与从 ELF soname 推导的依赖 `Requires`）、`.zip` | deb/rpm 包名 `alma`，安装到 `/opt/alma`（写 `/opt/alma/package-type` 标记供更新器识别走哪种包管理器）；AppImage 需要 `mksquashfs` |

### 4.3 包内目录布局（`BundleDir`）
每个安装包内部都自包含完整运行时，用户机器**不需要装 Node、Bun、Python**：

```text
Contents/Resources/            (Windows/Linux 在 Alma 可执行文件同级的目录中)
├── app-update.yml             更新配置（url、channel=latest、product=alma-native）
└── alma-server/
    ├── runtime/
    │   ├── alma-server[.exe]   Node 22 运行时（改名为 alma-server；macOS 固定 Node 22.23.4 ABI 127）
    │   └── node[.exe]          指向 alma-server 的符号链接（Windows 运行时建硬链接）
    ├── lib/
    │   ├── server.mjs          Node 后端单文件 bundle
    │   ├── tui.mjs             终端聊天 TUI（如有）
    │   ├── *.worker.js         7 个 worker bundle（缺失直接打包失败）
    │   └── node_modules/       外部原生模块（better-sqlite3、node-pty、@napi-rs/canvas、sqlite-vec、
    │                         @huggingface/transformers、@fugood/whisper.node[含 Vulkan] 等，剪掉非目标平台 prebuild）
    ├── go/
    │   └── alma-server[.exe]   Go 版服务器（CGO_ENABLED=0 编译，默认前置入口）
    ├── VERSION                "alma-server <v>\nnode <v>\nabi <abi>\nplatform <goos>/<goarch>"
    ├── caltool/CalTool.app     macOS 指向 resources 的符号链接
    └── resources/
        ├── web/               本版本内置的 WASM Web UI
        ├── bundled-skills/    内置技能
        ├── cli/alma           alma CLI 脚本
        ├── chrome-extension/  Chrome 扩展文件（落盘给用户加载）
        ├── AppIcons/          应用与模型提供商图标
        ├── bun/ uv/ rtk/ lark-cli/   内置 vendor 二进制（下载时固定版本 + 校验 SHA-256）
        ├── activity-helpers/  macOS OCR/输入监控 Swift 辅助程序（用户无 CLT 也可用）
        └── CalTool.app SimTool.app HapticTool.app "Alma Computer Use.app"   (macOS 原生助手，universal 编译)
```

macOS 特别注意：Node 固定使用 **22.23.4** 而非更新版，因为 Node 23+ 官方二进制要求 macOS 13.5，违背 Alma 的 macOS 12 下限承诺。hardened runtime 下 Node 需要 JIT entitlement（`allow-jit` 等写在 `packaging/entitlements.mac.plist`，主程序和 `runtime/alma-server` helper 都用这套 entitlement 签名）。

### 4.4 Electron → 原生应用的平滑接管（Takeover）
Alma 历史包袱很有意思：**必须让已经装了老 Electron 版的用户通过 Electron 自带的 `electron-updater` 自动更新到全新的 Go 原生 App**，且用户数据和设置不丢。

- **macOS**：原生 App 保持同一个 bundle id `com.yetone.alma`、同一个 `Alma.app` 名字、同一个 Apple Developer ID Team（Squirrel.Mac 代码签名校验要求 Team ID 匹配），且 `CFBundleVersion` 高于任何旧 Electron 版本。包内专门放一个 **Squirrel.framework 的 ShipIt 存根脚本**（`z1SquirrelStub`）——因为原生 App 里并没有 Squirrel 框架，但 Electron 的更新器在安装时只会调它的 `ShipIt` 可执行文件，这个 stub 脚本接住调用完成整包替换并重启。
- **Windows**：使用 Electron 同款 NSIS 配置——`electron-updater` 会以 `--updated /S --force-run` 静默运行原生 NSIS 安装器：覆盖到原目录 `%LOCALAPPDATA%\Programs\Alma`，**删掉 Electron 遗留的 `resources/`、`locales/`、Chromium DLL**，重建桌面/任务栏快捷方式，保留 `alma://` 协议并立即启动新 App（`--force-run`）。若老版是 per-machine 装在 `Program Files`（HKLM）则通过 UAC 提权调旧卸载器卸载后改装 per-user。
- **Linux**：AppImage 直接替换 AppImage 文件（`APPIMAGE_EXIT_AFTER_INSTALL=true` 让老 App 装完立即退出交棒）；deb/rpm 包名同为 `alma`，postinst/%post 把 `/usr/bin/alma` 从 Electron 的 `update-alternatives` 重定向到 `/opt/alma/alma`（并保留 `/opt/Alma/alma` 兼容链接，因为 electron-updater 重启时认这个路径）。
- **首次启动**：`z1_electron_migrate.go` 自动导入旧 Electron 的窗口尺寸和 localStorage 偏好（标记文件只执行一次）。

### 4.5 原生更新器（`internal/nupdate`）：`latest*.yml` + `product: alma-native` 标记
> 这里是子代理源码核实纠正旧文档的一点：`PARITY.md` 早期写的「单独的 `native-*.yml` 更新频道」**在最终落地时没有采用**——最终方案是让原生版继续发布在 Electron 同一个 `latest` 频道，这样已安装的旧 Electron 版的更新器能直接看到原生版并完成接管。

- **Feed 文件名**：`latest-mac.yml`（mac arm64+x64 共用）、`latest.yml`（Win）、`latest-linux.yml` / `latest-linux-arm64.yml`（Linux），默认 feed 地址 `https://updates.alma.now/`。
- **`product: alma-native` 防伪标记**：所有由原生构建生成的 feed 顶层都写 `product: alma-native`。原生更新器 `Check` 会**拒绝任何不带 `product: alma-native` 标记的 feed**——这样万一 feed 被切回 Electron 构建，原生 App 也绝不会把自己覆盖成 Electron 版！
- **更新源地址校验**：`Check` 只接受 `https://`（或本机回环 `http://127.0.0.1` 用于测试）；只接受 semver 严格大于当前版本的更新，否则返回 `ErrNoUpdate`。
- **支持多种安装方式的升级（`k2_kinds.go`）**：
  - zip 通用交换：下载 zip 校验 `size` 和 `sha512`（base64 编码的 sha512）→ 解压到同级临时目录（防 zip-slip 路径穿越）→ 启动 detached helper 脚本（macOS/Linux `sh setsid`，Windows PowerShell 隐藏窗口）等本进程退出后替换 App 目录并重启；
  - Windows NSIS 安装版：检测到同级有 `Uninstall.exe` → 下载 NSIS `.exe` 改名 `alma-next.exe` 并验证 PE 与相同签名者证书 → 退出后用 PowerShell 调安装器 `/S /D=<目录>` 静默安装；
  - AppImage：下载 `.AppImage` 校验 magic → 替换 `$APPIMAGE` 文件；
  - deb/rpm：读 `package-type` → 下载 `.deb`/`.rpm` → 通过 `pkexec`/`gksudo`/`kdesudo`/`beesu` 调 `dpkg`/`apt`/`dnf`/`yum`/`zypper`/`rpm` 提权安装并重启（不可写目录有管理员密码弹窗兜底 `ad1_admin.go`）。
- **差分更新（Blockmap，`c3_differential.go`）**：本地缓存上一份 zip（`<cache>/alma-native-updater`），对比两份 `.blockmap` 算出变化的块，用 **HTTP Range** 请求只下载差异部分拼出新 zip（拼好仍全量校验 sha512，失败自动回退全量下载），大幅省流量。
- **发布校验**：`almapack -verify <dir>` 和 `-publish` 在 `k2_publish.go` 中检查所有 feed 可解析、`product==alma-native`、文件存在且 `size`/`sha512` 匹配、blockmap 完整；上传顺序严格「**先传所有安装包文件，最后才传 feed yaml**」（否则用户会在安装包还没传完时下载到 404 的新 feed）。
- **`/api/update` 桥接**（`k2_update_host.go` + 后端 `electron/update-native-host.ts`）：设置页和 `alma update` CLI 都调后端的 `/api/update/*`，但原生更新器在桌面 App 进程里而不在后端子进程里——所以桌面 App 每次连上后端后，会在本机起一个回环随机端口的 HTTP 端点（用 24 字节随机 token 常量时间比较鉴权）并 `POST /api/update/native-host` 注册给后端，每 30s 心跳续期；后端收到 `/api/update/check|download|install` 时转发给这个原生更新端点。App 退出注销后后端回退默认逻辑。

### 4.6 签名与公证（`x4_sign.go`、`release.go`）
- **macOS**：设置 `ALMA_MAC_SIGN_IDENTITY`（或 `CSC_NAME`）后用 hardened runtime + entitlements 签名，并用 `helperEntitlements` 给嵌套 Node、`.node`、`.dylib`、Go server 二进制逐个签名（最后必跑 `codesign --verify --deep --strict`）。公证在同时具备身份和 API Key（`APPLE_API_KEY`/`APPLE_API_KEY_ID`/`APPLE_API_ISSUER` 或 Apple ID 专用密码或钥匙串 profile）时执行 `xcrun notarytool submit --wait` + `stapler staple`；`ALMA_SKIP_NOTARIZE=1` 可强制跳过。
- **Windows**：`ALMA_WIN_SIGN_COMMAND` 自定义签名命令，或用 `WIN_CSC_LINK`（.pfx 路径或 base64）+ `CSC_KEY_PASSWORD` 由 almapack 的 signtool 子进程（`-x4-win-sign`）对 exe、安装器、卸载器、捆绑 Node 与 `alma-screen.exe` 做 sha1/sha256 双签名加 DigiCert 时间戳（非 Windows 主机用 `osslsigncode`）。
- **Linux**：不签名（与官方惯例一致）。
- 严格开关：`-require-signing`（或 `ALMA_REQUIRE_SIGNING=1`）在缺少签名凭据时直接失败退出；`-sign-dry-run` 只打印脱敏命令不真正签名。
- 注意 `desktop-native/PACKAGING.md` 末尾「已知限制」诚实记录了：开发者本地仓库环境**只演练过 ad-hoc 签名与 dry-run，从未用真实证书本地完整跑过发布**——正式的四平台真实证书构建、公证和上传都在 `yetone/alma-releases` 仓库的发布流水线上执行。

---

## 5. 测试与开发实践（原生端）

原生端测试已在 [构建、测试与发布](Build-Test-Release.md#32-go-桌面端测试desktop-native) 概述，这里补充代码层面的测试写法：

### `ui.NewTester`（无窗口单元/视图测试）
文件 `third_party/mygo/ui/headless.go`，用软件光栅（`internal/raster`）渲染到内存 RGBA，不需要显示器或 GPU 窗口：
- **确定性虚拟时钟**：`tt.Now()` / `tt.Advance(d)` 手动推进时间（动画、防抖定时器在测试里不依赖真实墙钟）；`tt.settle()` 跑到 UI 稳定（最多 20 帧）；
- **输入模拟**：`tt.Move` / `Press` / `Release` / `ClickAt(x, y)` / `tt.Type("hello")`；
- **断言工具**：`tt.HasText("...")` 判断某文本是否渲染、`tt.Find("...")` 拿文本所在矩形（用于断言布局有没有被挤出边界，如 `e2e_qs_test.go`）、`tt.OnFrame(func(*image.RGBA))` 在每一帧抓像素做精确对比；`tt.SetDark` / `SetSize` / `SetScale` / `SetLocale` / `SetRefreshRate` 切换环境。

典型写法：
```go
a := app.New() // 测试内构造 App，注入假的 socket 事件
tt := ui.NewTester(a.View, 1200, 800)
tt.SetDark(true)
// 触发事件 -> tt.settle() -> tt.HasText(...) 或像素断言
```

### E2E 测试（`e2e_*_test.go`，构建标签 `//go:build e2e`）
- 需要真实后端：`desktop-native/scripts/e2e.sh` 在沙箱里启动 `bin/server.mjs`（或 `E2E_SERVER=go` 编译启动 `server-go`），默认端口 `23571`，导出 `ALMA_E2E_URL` 再执行 `go test -tags e2e -run TestE2E ./internal/app`；没设 `ALMA_E2E_URL` 时 `e2e_*` 测试自动 skip，所以直接 `go test ./...` 不会意外连上你本机真实数据库。
- 测试通过 `ALMA_E2E_URL` 直接调真实后端 REST API 播种数据（如建线程、发消息），再驱动 `ui.NewTester(a.View, ...)` 跑真实 UI 渲染与交互。
- 设 `ALMA_E2E_SHOTS=<dir>` 时输出界面截图 PNG，可与 `desktop-native/scripts/reference.sh`（Playwright 截取参考界面）的图片做像素 diff，差异百分比记录在 `PARITY.md` 和 `ALIGNMENT-BACKLOG.md`。

## 相关页面
- [服务端 Go 架构](Server-Go-Architecture.md) — 桌面拉起的后端到底是什么
- [构建、测试与发布](Build-Test-Release.md) — CI、发版核对与 vendor 下载脚本
- [贡献规范](Contributing-and-Governance.md) — 原生端 ledger 与消息入场动画铁律
