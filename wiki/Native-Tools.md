# 原生辅助工具、Computer Use 与评测工具

Alma 为了能「像人一样操作电脑」，在仓库根目录和维护在桌面仓库里配套了一组**小型原生二进制工具**。它们大多用 Swift / Objective-C 编写，直接调用系统私有或底层 API（EventKit、触控板力反馈、CoreSimulator、辅助功能 AX、ScreenCaptureKit）。

这些工具统一通过 `pnpm build:native-helpers` 构建（macOS 以外平台自动跳过对应脚本）：

```json
"build:native-helpers": "pnpm build:caltool && pnpm build:haptictool && pnpm build:simtool && pnpm build:computer-use && pnpm build:computer-use-mcp"
```

每个工具的 `build.sh` 一般都会：
- 用 `swiftc` 分别编译 `arm64` 和 `x86_64`，再用 `lipo` 合成 **universal（通用）二进制**；
- 做 **ad-hoc 签名**（`codesign --sign - --identifier ...`）使其带有稳定的代码标识，避免 macOS 权限授权（辅助功能、屏幕录制、日历权限）在每次重编后失效；
- 非 macOS 平台直接跳过退出 0。

## 1. 各原生工具一览

### 1.1 `caltool/` —— 日历读写（macOS）
- **源码**：Swift（`src/main.swift`、`src/days.swift`），基于系统 **EventKit**。
- **产物**：`CalTool.app`（`Contents/MacOS/caltool`，ad-hoc 签名 identifier `com.yetone.alma.caltool`）。单独拆成小 App bundle 是因为 macOS 日历权限要求有独立 bundle identifier 才能稳定弹窗授权。
- **子命令**：
  - 默认 `events`：读取日程，支持 `--from` / `--to` / `--from-at` / `--to-at`（指定日期或精确时刻）、`--json` 输出 JSON、按日历过滤；`days.swift` 按用户本地时区日期整理事件时间。
  - `add`：创建事件（标题、起止时间、地点、备注、是否全天）。
- **脚本**：`pnpm build:caltool`；自带 `test.sh`。

### 1.2 `haptictool/` —— MacBook 触控板震动反馈（macOS）
- **源码**：Swift（`src/main.swift`），用 AppKit `NSHapticFeedbackManager` + IOKit / 私有框架 `MultitouchSupport`（MTActuator）。
- **产物**：`HapticTool.app`（通用二进制，ad-hoc 签名）。
- **交互协议（极简）**：从 **stdin 逐行读取序列**（逗号分隔的脉冲名与毫秒延迟）：
  - 官方脉冲：`generic`、`alignment`、`level`；
  - 私有震动强度：`weak`、`medium`、`strong`；
  - 例：输入 `weak,30,strong` 回车即先轻震、停 30ms、再重震；stdin 关闭时程序退出。
- **脚本**：`pnpm build:haptictool`。

### 1.3 `simtool/` —— iOS 模拟器画面与操控（macOS）
- **源码**：Objective-C（`src/main.m`），链接 Foundation/AppKit/IOSurface/CoreImage/ImageIO/CoreGraphics，**运行时动态加载 Xcode 私有框架 `CoreSimulator` 和 `SimulatorKit`**。
- **产物**：`SimTool.app`（通用二进制）。
- **用途**：**不需要打开 Simulator.app，甚至不需要外接显示器**，就能在后台读取已启动 iOS 模拟器的屏幕画面，并注入触摸、键盘和硬件按键——手机端 Alma 远程看/操作电脑上的 iOS 模拟器就是靠它。
- **协议**：
  - 启动：`SimTool serve <udid> [maxEdge] [quality] [maxFps]`；
  - **stdout**（长度前缀帧）：
    - `kind 1`：`u16 宽` + `u16 高` + **JPEG 图像数据**；
    - `kind 2`：**JSON 事件行**（`ready`、`waiting`、`gone`、`error`）；
  - **stdin**（每行一个 JSON 指令）：`touch`（down/move/up，支持双指）、`button`（home / lock / side / siri / 音量加减）、`key`（HID 键码 + 修饰键 mods）、`orientation`（横竖屏旋转）。
- **脚本**：`pnpm build:simtool`。

### 1.4 `computer-use/` —— macOS 桌面操控守护进程（Computer Use）
- **源码**：Swift，要求 **macOS 13+**，约 30 个源文件位于 `computer-use/src/`。链接 AppKit、ApplicationServices、CoreGraphics、**ScreenCaptureKit**（屏幕捕获）、**Vision**（OCR/视觉识别）、Carbon、AVFoundation、Network 等。
- **产物**：`Alma Computer Use.app`（二进制名 `AlmaComputerUse`，target `macosx13.0`）。
- **核心子命令**：
  - `daemon [--socket PATH] [--idle-seconds N] [--lens/--no-lens]`：常驻后台守护进程，通过 Unix socket 接收截图、鼠标键盘、窗口管理、远程控制等指令，空闲超时自动退出；
  - `mcp`：以 MCP Server 模式运行（stdio JSON-RPC）；
  - `version` / `help`。
- **关键源码模块**（`computer-use/src/`）：
  - `AXBridge.swift`：Accessibility 无障碍树读取（获取窗口控件角色、位置、label）；
  - `EventDispatch.swift`：鼠标点击/移动/键盘事件底层注入（Quartz Event Services / Carbon）；
  - `Capture.swift` / `DisplayModes.swift`：ScreenCaptureKit 屏幕截图与显示缩放模式适配（高分屏 Retina 坐标换算）；
  - `FocusStealth.swift` / `LockScreen.swift`：窗口焦点与锁屏处理（computer-use 试图尽量不抢用户当前鼠标焦点，见 research 目录）；
  - `Overlay.swift` / `PIPWindow.swift`：屏幕高亮浮层与画中画窗口；
  - `RemoteControl*.swift`（Session/Scroll/Windows）：面向远程控制的会话封装；
  - `MCPServer.swift`：内置 MCP 协议服务；
  - `Appshot*.swift`：应用窗口快照（appshot 飞入输入框特效）。
- **配套资料**：`computer-use/research/` 存放了大量技术验证报告（`FINAL-REPORT.md`、焦点提升 `Q1-first-responder-promotion.md` 等实验结论）；`EchoApp/` 是测试用的被控小程序；`scripts/` 有 dtrace 探针与性能基线脚本。
- **脚本**：`pnpm build:computer-use`；演示 `computer-use/demo.sh`。

### 1.5 Computer Use MCP（`scripts/build-computer-use-mcp.ts`）
- 不是独立原生目录，而是用 esbuild 把 `electron/mcp-servers/computer-use.ts` 打包成单文件 Node ESM **`bin/alma-computer-use-mcp.mjs`**：
  - 内联 `@modelcontextprotocol/sdk` 和 `zod`，把各应用的 playbook（`.md` 文件）作为文本内联进去；
  - Alma 的 MCP 客户端以 `node <path>/bin/alma-computer-use-mcp.mjs` 作为 stdio MCP server 启动，AI 通过 MCP 工具调用 computer-use 能力。
- 构建命令：`pnpm build:computer-use-mcp`。
- 相关技能与 playbook：
  - 内置技能：`electron/skills/bundled/computer-use/SKILL.md`；
  - 针对特定应用的预设操作手册（playbooks）：`electron/skills/bundled/computer-use/playbooks/` 下有 `AppleMusic.md`、`Clock.md`、`IPhoneMirroring.md`、`NetEaseMusic.md`、`Notion.md`、`Numbers.md`、`Spotify.md` 等。
- 服务端路由：Go `server-go/internal/computeruse`（契约测试覆盖 30/30 路由）。

### 1.6 其他原生/系统辅助
| 位置 | 语言 / 平台 | 作用 |
| --- | --- | --- |
| `native/macos-window/` | Objective-C++ N-API（macOS） | 编译出 `alma-macos-window.node`。在旧 Electron 时代隐藏标题栏时用 AppKit 真实交通灯按钮接管（如 `setStandardButtonsAlpha`），利用 AppKit 命中测试忽略 alpha 的特性；原生桌面端有自己的窗口 chrome 逻辑 |
| `desktop-native/cmd/almascreen/`（`alma-screen.exe`） | Go（**仅 Windows**） | Windows 系统级后台屏幕服务（`service` / `agent` / `install` / `uninstall` / `probe`），配合 `desktop-native/internal/secdesk`，让手机远程看屏/解锁并应答 UAC 提权弹窗（UAC 运行在 Secure Desktop 上，普通进程截不到也点不了） |
| `server-go/cmd/activity-helpers/` | Swift 源码 + Go 打包工具（macOS） | 预编译 Activity Recorder（活动记录器）用的三个 Swift 辅助小程序：`alma-ocr`（本地 Vision OCR 文字识别）、`alma-input-monitor`（输入活动监测）、`alma-browser-tab`（读浏览器当前标签页），随安装包一起发布——这样即使用户 Mac 没装 Command Line Tools（`swiftc` 不可用），也能开箱用活动记录 |
| `desktop-native/cmd/almapack/` | Go | 跨平台打包、签名、更新 feed、Electron → 原生应用接管工具（详见 [桌面原生应用](Desktop-Native-App.md)） |
| `desktop-native/cmd/` 其他工具 | Go | `framebench`（真实窗口帧时间基准）、`scrollmem`（滚动内存）、`streambench`（流式吞吐基准）、`herdrfeed`、`honetprobe`、`z4probe`（网络/WebRTC 诊断探针） |

## 2. Activity Recorder（活动记录器）与 Rearview（后视镜）

仓库里有几套围绕「Alma 了解你最近在电脑上干什么」的子系统：

- **Activity Recorder**：通过上述 `alma-ocr`（屏幕截图文字识别）、`alma-input-monitor`、前台窗口与浏览器标签页信息记录用户活动片段，用于活动总结、每日报告（`daily-report` 技能）和上下文感知。Go 侧有 `server-go/internal/activity`，Node 侧有相关路由与服务（前端有 Activity Recorder 托盘菜单开关）。
- **Rearview（后视镜）**：设计文档在 `docs/rearview-design.md`，核心思路是「回头看」——当应用出错、Agent 卡住或行为异常时，自动收集最近的异常摘要、任务状态、环境快照片段（rearview 片段），供诊断（例如官方客服 Support 的四个只读出证器之一就是 rearview 片段）和问题排查使用。
- **Screen Live / Live Translate**：
  - 屏幕实时流：`electron/screen-live.ts`（`/ws/screen`）与桌面端 `screen_*.go`；
  - 实时翻译：`electron/live-translate.ts`、原生端 `internal/livetr/` 与 `server-go/internal/livetranslate/`。

## 3. 系统权限（macOS 权限与设置 → 权限页）

Alma 在 macOS 上可能申请的权限及用途（原生桌面端在 设置 → 权限 和专门的拖拽授权引导窗口里展示）：

| 权限 | 用途 |
| --- | --- |
| 辅助功能（Accessibility） | 模拟鼠标键盘点击、读取其他应用 UI 控件树（Computer Use）、全局快捷键 |
| 屏幕录制（Screen Recording） | Computer Use 截图、远程屏幕（手机看 Mac 桌面）、IAB/Chrome 实时画面 |
| 日历（Calendars） | `caltool` 读取/添加系统日程 |
| 完全磁盘访问（Full Disk Access） | Personal Agent 读取 macOS 通知中心数据库（`macNotifications.ts`）做通知分诊；访问受保护目录文件 |
| 麦克风（Microphone） | 语音输入 / Whisper 听写（`Cmd+Shift+V`） |

## 4. `eval/`：容器化编程基准评测工具

`eval/` 是 Alma 用来跑 **Terminal-Bench 2.1 + DeepSWE** 等业界编程 Agent 基准测试的评测驱动器（说明见 `eval/README.md`）。它不修改被测代码，而是**让真正的 Alma Agent 循环在 Docker 容器里干活**，再用基准测试官方自带的 verifier 打分，测出来的分数反映的是 Alma 自身能力而非外部脚手架。

### 工作流程（`eval/runner.mjs`）
对任务清单里的每一个任务：
1. `docker run` 启动该任务固定版本的镜像（支持 `--docker-host ssh://<主机>` 把计算放到远程服务器上跑）；
2. 往容器里注入一个静态 `node` 二进制（Alma 的远程文件守护进程需要 node 运行时）；
3. 通过 `eval/ssh-docker-shim.sh` 配合环境变量 `ALMA_SSH_BIN`（劫持 Alma 内部调用的 `ssh` 命令转成 `docker exec`），把这个 Docker 容器注册为 **headless Alma 的一个 SSH 远程主机**（复用了 [Mobile-and-Remote](Mobile-and-Remote.md#ssh-远程主机没装-alma-的服务器) 的远程文件守护架构！）；
4. 在该主机上创建 workspace 和 thread，通过 `/ws/threads` 发送题目指令（跟真实客户端走的是同一条通道）；
5. 轮询直到回合结束（超时强制停止）；
6. 在容器内运行上游官方 verifier（Terminal-Bench 的 `tests/test.sh`，或 DeepSWE 提取 `model.patch` 放到独立 verifier 镜像里跑测试）记录 pass/fail 与耗时。
- 结果按任务一个 JSON 文件存在输出目录（可断点续跑，已完成的自动跳过）并汇总 `summary.json`。
- 安全护栏：`--expect-provider <model>` 强制检查目标端口是一个**只配了被测模型、无日常聊天历史的隔离评测实例**，防止测试任务跑到日常使用的 Alma 里污染数据。
- `eval/frontierharness/` 目录则包含接入 FrontierHarness 官方评测的适配脚本（`alma_harbor_agent.py`、`alma_pier_agent.py`、`fw-proxy.mjs` 转发 Fireworks 模型流量、`install-alma.sh` 等）。

## 5. 相关技能入口速查

很多原生能力并不是直接暴露成模型内置工具，而是包装成技能让 Agent 按需加载：
- `computer-use`（桌面操控）、`screenshot`（截屏）、`selfie`（带环境画面的自拍反馈）、`video-reader`（看视频）；
- `simtool` / `simulators`（模拟器控制，在工具链或 MCP 中暴露）；
- `daily-report`（每日总结）、`personal-agent`（个人助理）。详见 [Skills 与 MCP](Skills-and-MCP.md)。
