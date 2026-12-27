# 移动端与远程访问（iOS / Android / 远程屏幕 / SSH 远程）

Alma 的手机 App（iOS / iPadOS 与 Android）是**纯「薄客户端」**：手机本地没有数据库模型推理，也没有本地 Agent 循环——所有消息、模型、工具、MCP、技能和 herdr Agent 全部运行在你的电脑（或 Linux 服务器上的 `alma-server`）上，手机负责显示、发送、收推送以及远程看屏幕/点鼠标。

> **选型避坑提示**：仓库里有三个名字很像但完全不同的「远程」目录，先分清楚：
> - 手机/另一台电脑通过 Alma Relay 连本机：`electron/mobile-relay-client.ts` 与 `server-go/internal/mobilerelay/`；
> - 一台桌面 Alma 操控另一台装有 Alma 的电脑（herdr 面板、远程聊天）：`electron/herdr-remote/`（前缀 `/api/herdr-remote/`、`/api/alma-remote/`）；
> - 通过 **SSH** 连一台**没装 Alma** 的 Linux/macOS 服务器当工作区：`electron/remote/`（运行 `alma-remote-daemon.mjs`），与 Relay 隧道无关。

## 1. 连接拓扑与四种直达路径

手机与电脑之间可以同时存在多条候选链路，客户端会智能测速并做 **make-before-break（先连新再断旧）** 平滑切换：

```
                        ┌─────────────────────────────┐
                        │  iPhone / Android (薄客户端) │
                        └───────┬─────────┬───────────┘
          ① LAN / Tailnet      │         │  ③ Alma Relay (WebSocket, 全程 E2E)
          (ws://…:23019/…)     │         │  (wss://relay.alma.now/…, 仅密文)
                               │         │
                               │         │  ② WebRTC DataChannel 直连 (NAT 打洞)
                               │         │  经隧道 POST /__alma_rtc__ 交换 SDP
                               ▼         ▼
                        ┌─────────────────────────────┐
                        │ 电脑上的 Alma Server        │
                        │ (Go mobilerelay + Node 响应方)│
                        └─────────────────────────────┘
```

### 路径优先级与路由选择（`RouteChoice` / `RoutePreference`）
- **路径 ① 局域网直连（LAN Direct）**：永远优先尝试。电脑侧服务端在首选端口 **`23019`**（`LAN_DIRECT_PREFERRED_PORT`，被占则取下一个空闲）监听 WebSocket **`/__alma_e2e__`**，并提供 `GET /__alma_lan__`。
  - **注意：没有 mDNS/Bonjour 自动浏览**。候选地址来自 `GET /__alma_lan__`（手机先通过已有隧道或缓存拿到它）：返回 `<hostname>.local`、私有 IPv4（`lanHosts()` 会过滤掉 VMware/Docker/代理 TUN 虚拟网卡，`en0` 优先）、Tailscale `100.64.0.0/10`（`tailnetHosts()`）、EasyTier/ZeroTier/WireGuard 等 mesh 网段（`meshHosts()`），以及公网 IPv6 或 UPnP IGD 映射出的公网 IPv4（Go 版 `landirect_public.go`）。
  - 连接数上限 16，单帧最大 payload 64MB；Windows 自动添加防火墙规则 “Alma LAN direct”，Linux 检测 ufw/firewalld 并在设置里提示怎么放行（`lanfirewall*.go`）。
- **路径 ② Tailnet / 虚拟网**：`RouteChoice` 规则：LAN 永远优先；Tailnet 只有在实测 **RTT 不慢于中继** 时才采用，切回中继要求中继慢 1.3 倍以上（防抖）；`TailnetBench` 测速失败会按 5 分钟 → 15 分钟 → 1 小时退避。用户可在手机设置里选路由偏好 `automatic` / `noTailnet` / `relayOnly` / `tailnetOnly`（存 `relay.routePreference`）。
  - `HedgedDial` 实现**错峰双拨**（先拨一条，稍等片刻另一条也一起拨，谁先通用谁），降低公网/隧道首包等待。
- **路径 ③ WebRTC DataChannel 直连（NAT 打洞）**：中继不在传输层打洞，而是直接建立 P2P WebRTC DataChannel：
  - 手机经现有隧道发 `POST /__alma_rtc__ { sdp }` 与桌面交换 SDP offer/answer（Go 侧 `server-go/internal/mobilerelay/rtcdirect.go`，手机侧 iOS `Relay/RTCDirect.swift`、Android `relay/RtcLink.kt`）；
  - 这条信令路径**不用 TURN**，打不通洞就直接留在中继，不浪费等待时间；数据通道按 ≤16KB 分片（首片类型字节 `0x00`/`0x01`、续片 `0x02`/`0x03`、`0x04`/`0x05` 为 ping/pong），通道之上**照样跑同一套 E2E 加密握手与 AEAD 帧**。
  - 中继另外配置了 Cloudflare TURN（`TURN_PROVIDER=cloudflare`），主要给远程浏览器实时画面（live browser view）的 WebRTC 穿透用。
- **路径 ④ Alma Relay 中继（兜底与公网主力）**：电脑**主动出站** WebSocket 连接 `<serverUrl>/agent?th=<tokenHash>`，发 `{t:'register', tokenHash, name, key, proto: 3}`（协议版本 `RELAY_PROTOCOL = 3`）注册隧道；约每 20 秒心跳 ping，支持拨号对冲与 watchdog。关闭码含义：`4000` = 另一台电脑用同一个配对码注册了隧道（抢占提示，`RELAY_CLOSE_REPLACED`）；`4401` = Alma 账号门禁 token 无效/过期被拒绝。

## 2. 配对流程与二维码

### 桌面生成配对码
- `connectCode` 由 `randomBytes(32).toString('base64url')` 生成（**43 字符，256 bit 熵**），保存在 `settings.mobileRelay`。
- **配对链接格式**：
  - **E2E 模式（默认，推荐）**：`alma://connect?u=<relay origin>&k=<connectCode>&e2e=1`——密钥 `k` **只在二维码/链接参数里，不会作为 URL 路径发给 Relay**；
  - 明文模式（旧版或手动关闭 E2E）：`alma://connect?u=<serverUrl>/c/<code>`。
- 二维码在 Go 服务端用 `server-go/internal/qrpng` 生成 PNG，桌面端展示在 **设置 → 远程访问**。

### 手机端解析与设备身份
- 手机扫码（iOS `QRScannerView.swift` 用 AVFoundation；Android 用 CameraX + ML Kit 条码识别）或粘贴链接后，由 `PairingLink` 解析：检查 scheme 为 `alma`、host 为 `connect`、`u` 为 http/https；保留 `u` 里自带的路径前缀以兼容放在反向代理子路径下的自托管 Relay；只有 `e2e=1` 且 `k` 非空才启用 E2E。
- **设备身份（`DeviceIdentity`）**：每台手机对每个配对生成独立 UUID，保存在 iOS Keychain / Android AndroidKeyStore 加密的存储里；此后每个请求都带请求头 **`x-alma-device: <uuid>`**。
- **单台踢下线与吊销**：电脑在设置里移除某台手机会记录它的设备 id。被吊销的设备再发请求或连 WebSocket 时，服务端返回 **403 `{"error":"device_revoked"}`** 或 **WS close code `4403` (`device_revoked`)**；手机识别后自动标记该配对失效。
- **多电脑与备份安全**：手机支持同时记住多台电脑（iOS `UserDefaults` `pairings.v2` 存列表、Keychain 存各配对 code；`PairingStore` 支持 `activeId` 切换和旧版迁移）。从备份恢复电脑数据时强制保留本机原有配对码（`importedRelay` 逻辑），防止两台电脑拿同一个配对码互抢中继隧道。
- **在线状态探测（`PairingPresence`）**：E2E 配对探测 `GET /c/<routingToken>/__alma_presence__`（中继在桌面离线时直接回 `502` 带 `x-alma-tunnel-offline` 头）；纯 LAN 配对直接读 `/api/health`（顺便拿机器名字、display 分辨率等信息）。

### Alma 账号 Token 门禁（官方公共 Relay）
- 官方 Relay（`relay.alma.now`）和 Alma 账号服务（`alma.now`）共享密钥 `RELAY_TOKEN_SECRET`：
  1. 用户登录账号服务后，前端 `POST /relay/token` 铸造一个 **HS256 JWT**（`aud = "alma-relay"`，带 `sub` 用户 id，有过期时间）；
  2. 桌面端通过 **设置 → 远程访问 → 登录 Alma 账号** 自动获取（走 OAuth loopback 流程 `electron/mobile-relay-oauth.ts`），或手动粘贴 token；桌面注册隧道时把它作为 `key` 交给 Relay；
  3. Relay 验证签名、aud、过期时间与 `sub`，失败返回提示消息并以 `4401` 关闭连接。每个隧道因此绑定 user id，官方可据此做免费额度计量与滥用封禁。
- 自建 Relay 时若不要求账号门禁，则不需要配 `RELAY_TOKEN_SECRET`。默认官方地址为 `https://relay.alma.now`（兼容旧地址 `alma-relay.yetoneful.workers.dev`）。

## 3. 推送通知（APNs / FCM）：密钥只在云端 Relay

这是架构上一个精心设计的点：**桌面电脑本身不持有苹果 APNs 私钥，也不持有 Firebase FCM service account 私钥**——两把推送签名密钥只配置在 Cloudflare Worker 版 Relay 的 Secrets 里。桌面想发推送时，只需把一条加密隧道上的 **`push` 帧**发给 Relay，由 Relay 代为调用 APNs / FCM。

```
桌面 MobilePushService ──{ t:'push', notifications:[...] }──▶ Alma Relay (Cloudflare Worker)
      ▲                                                         │  (APNs HTTP/2 或 FCM HTTP v1)
      └──────────────────{ t:'pushed', results:[...] }──────────┤  签名密钥仅存在 Relay Secrets
                                                                ▼
                                                      APNs / FCM ──▶ 手机系统通知
```

### 3.1 桌面侧 `MobilePushService`（`electron/mobile-push.ts`，Go 镜像 `server-go/internal/mobilepush`）
- **设备注册**：手机拿系统推送 token 后，向它配对的每台电脑（`peerBackends`）发 `POST /api/mobile/push-devices`：
  - body 含 `platform`（`"ios"` 或 `"android"`）、`environment`（DEBUG 包为 `development`，Release 为 `production`）、`deviceId`（即 `x-alma-device` 用的 UUID）、`token`（APNs 为 hex 字符串，FCM 为 token）以及用户通知偏好 `notify`；
  - 响应会告知 `pushCapable`（当前中继隧道是否已连上）。
- **通知偏好（`MobilePushPrefs`，`mobile-push-prefs.ts`）**：`level`（`all` 全推 / `needs` 只推需要你的 / `off` 关）、`sound`（提示音）、`batch`（合并通知间隔：`0` 立即 / `5` / `15` / `60` 分钟摘要）、`mirrors`（同步到哪些地方）、`lang`（推送文案语言：`en` / `zh` / `ja`）。
- **通知 payload 构造**：iOS 包成 `aps: { alert: {title, body}, sound: 'alma-chime.wav' 或 passive, thread-id, category }` 加自定义字段字典 **`alma: { kind, threadId, mac, paneId, screen, quiet, digest, mesh, legionOp, legionAsk, lead, computerId... }`**；Android 转换成 **data-only** 格式（`payload: { data: { title, body, category, ...alma 字段扁平字符串 } }`）。
  - `collapseId` 用 `<kind>:<threadId>`（相同会话的新回复折叠替换旧通知，不刷屏）；载荷限制在 **4KB** 内，超长自动截断正文。
- **「人就在电脑前就不推手机」判定（`userIsAtDesk()`）**：桌面检测到用户在电脑前活跃时（macOS 系统闲置时间 `<60s` 无窗口焦点 / `<300s` 有窗口焦点），**不会给手机发通知打扰**；人离开电脑后才推送。测试可用 `ALMA_MOBILE_PUSH_IGNORE_IDLE=1` 关闭该抑制。
- **推送回执处理**：Relay 调用 APNs 后返回 `{t:'pushed', id, unsupported?, results:[{token,status,reason}]}`，桌面据此清理已被苹果判定失效的设备 token。

### 3.2 iOS 端通知与灵动岛实时活动（Live Activity）
- 权限与 token：`Alma/App/PushNotifications.swift` 拿到 APNs device token 转成 hex 后调用 `AppModel.didReceivePushToken` 注册；`PushCenter` 处理前台展示（**如果用户正在看这条会话的聊天页，前台就不弹横幅**）和点击路由（点击打开对应 thread、agent pane 或 Legion 战斗页）。
- **可操作通知按钮**（`Agents/AgentNotificationActions.swift`）：Agent 等你批准权限时，推送自带 **Allow / Deny** 按钮（`herdr.blocked` 分类）；Agent 完成时可快捷 **Reply** 文本输入（`herdr.done` 分类）。Allow 和 Reply 要求解锁手机后才执行，回调直接打到桌面完成审批。
- **灵动岛 / 锁屏实时活动（Live Activity）**：
  - `AlmaWidgets` Extension 里的 `AgentsLiveActivity.swift` 绘制锁屏和灵动岛 UI，共享模型是 `Shared/AgentsActivityAttributes.swift`；
  - 启动时机：App 在**前台**时启动 Live Activity（`Alma/Agents/AgentsActivity.swift`），并把 activity 专用的 push token 交给桌面；之后即使 App 在后台或被杀掉，**桌面通过中继发送 `pushType: 'liveactivity'` 的帧就能更新灵动岛上的 Agent 进度**（桌面内容构造在 `electron/herdr/live-activity.ts`）。

### 3.3 Android 端通知与前台保活
- Firebase 配置：`app/google-services.json`（project `alma-1ea26`），依赖 Firebase BOM + `firebase-messaging`。
- 消息入口：`app/AlmaMessagingService.kt`（`FirebaseMessagingService`）：
  - `onNewToken` → 上报桌面更新 FCM token；
  - `onMessageReceived` → 因为桌面发的是 **data-only 消息**，无论 App 在前后台都走这个回调，交给 `PushCenter.postRemote(data)` 自己构建并显示通知（channel 分 `alma.replies.chime` 有声与 `alma.replies.quiet` 静音两种）。
- **前台保活服务与 Android 16 实时更新（Live Update）**：
  - `app/ReplyKeepAlive.kt`：当手机自己刚发消息等回复时，启动 `FOREGROUND_SERVICE_TYPE_DATA_SYNC` 前台服务保持 `/ws/threads` 连接不被系统休眠杀掉，通知栏常驻显示当前回复进度并带 Stop/Reply 按钮；
  - `app/AgentsOngoing.kt` + `LiveUpdate.kt`：后台 herdr Agent 工作或等待你处理时，用常驻通知 + **Android 16 的 promoted ongoing（Live Update）** 显示状态，并对**小米（Xiaomi HyperOS）焦点通知岛（`XiaomiFocus.kt`）**做了专门适配。
  - （小提示：`ReplyKeepAlive.kt` 顶部还留着「Android 还没有推送通道」的旧注释，那是过时的——FCM 早已接入，该服务现在主要负责本地实时进度保活。）
- 权限：`AndroidManifest.xml` 声明了 `POST_NOTIFICATIONS`、Android 16 的 `POST_PROMOTED_NOTIFICATIONS`、`FOREGROUND_SERVICE` + `DATA_SYNC` 等。

## 4. iOS / iPadOS 客户端结构（`ios-native/`）

- **工具链与语言**：Swift 6.0（开启 `SWIFT_STRICT_CONCURRENCY: complete` 严格并发检查），最低系统 **iOS 17.0**，使用 **XcodeGen**（`project.yml` 生成 `.xcodeproj`，工程文件不入 Git）：
  ```bash
  cd ios-native && xcodegen generate && open Alma.xcodeproj
  ```
  包名（Bundle ID）`me.yetone.alma`；当前 `MARKETING_VERSION` 为 `1.69`，通过 TestFlight 公测分发。Info.plist 开了 `NSAllowsArbitraryLoads`（为了局域网 `ws://` 明文直连——连接内容本身由上层 E2E AES-GCM 加密保护）与 `NSSupportsLiveActivities`。
- **5 个 Xcode Target**：
  | Target | 目录 | 作用 |
  | --- | --- | --- |
  | `Alma` | `Alma/` + `Shared/` | 主 App |
  | `AlmaWidgets` | `AlmaWidgets/` | WidgetKit 扩展：`AgentsLiveActivity.swift`（灵动岛/锁屏实时活动）+ `QuickChatWidget.swift`（桌面/锁屏小组件，四种快捷动作：新对话、Personal 主对话、语音输入、Agent 列表，通过 `alma://widget/<action>` 深链跳回 App） |
  | `AlmaShare` | `AlmaShare/` | 系统分享扩展（Share Extension）：在其他 App 里点分享 → 选 Alma，把文本/URL/图片/文件写入**共享 App Group Keychain**（`ShareInbox.swift`，单文件 ≤20MB 按 512KB 分块），再拉起 `alma://share` 让主 App 弹窗让你选要发进哪个会话 |
  | `AlmaTests` | `AlmaTests/`（300+ 文件） | 单元测试（消息账本、E2E 字节向量、Markdown、RowKeys 等） |
  | `AlmaUITests` | `AlmaUITests/`（150+ 文件） | UI 交互与截图回归测试 |

  （没有 watchOS target。）
- **SwiftPM 主要依赖**：`MarkdownUI` + `swift-cmark`（Markdown 渲染）、`Highlightr`（代码高亮）、`SwiftMath`（LaTeX 数学公式）、`WebRTC`（stasel/WebRTC，远程画面 P2P）、`SwiftTerm`（终端模拟器视图）、本地包 `Packages/SherpaOnnx`（**本地 SenseVoice 语音输入转文字**，手机上说话本地识别成文字再发给电脑）。
- **`Alma/` 源码模块导览**：
  - `App/`：`AlmaApp.swift`（入口与深链路由）、`AppModel.swift`（约 3000 行核心状态：配对、多台 Mac 切换、推送注册、连接状态）、`PushNotifications.swift`、`NotifyPrefs.swift`；
  - `Pairing/`：配对链接解析、二维码扫描、Keychain 存储与在线探测；
  - `Relay/`：E2E 加密（`RelayCrypto.swift`）、中继隧道（`RelayTunnel.swift` actor，约 2500 行）、LAN 直连（`LanDirect.swift`）、WebRTC 直连（`RTCDirect.swift`）、对冲拨号（`HedgedDial.swift`）、断链日志（`LinkDropJournal.swift`）；
  - `Networking/`：`Backend.swift` 抽象（`DirectBackend` 直连 vs `RelayBackend` 中继，支持 `x-alma-gzip` 压缩、`x-alma-etag` 缓存、**`X-Alma-Idempotency-Key` 幂等重发窗口 30s**——断网重发不会把同一条消息发两遍）、`ThreadSocket.swift`（`/ws/threads` actor 自动重连）、审批与 Lead/Legion API；
  - `Chat/`（80 文件）：`ThreadModel.swift`、`ThreadLedger.swift`（含 `RowKeys`）、`DeltaAccumulator.swift`、`ChatCollectionView.swift`（高性能原生列表）、`SendOutbox.swift`（弱网离线发件箱）；
  - `Agents/`（67 文件）：herdr Agent 侧边栏、聊天、屏幕视图、允许/拒绝通知动作、Swarm；
  - `Artifacts/`（54 文件）：实时浏览器 RTC、远程屏幕、SwiftTerm 终端、文件预览与 Diff；
  - `Personal/`（26 文件）：个人助理主页、持久化 Bots、吉祥物、Routines 日常流程；
  - `Markdown/`、`Design/`（含 Metal 着色器特效）、`Settings/`、`Boards/`、`Lead/`、`Legion/`、`Support/`。
- **多语言本地化**：iOS 用标准的 `en.lproj` / `zh-Hans.lproj`（`Localizable.strings`）——Android 的中文文案直接复用 iOS 的 `zh-Hans.strings`（存放在 `android-native/app/src/main/assets/l10n/` 下，外加 Android 专属补充文件），而不是直接读 `shared/locales/*.json`。

## 5. Android 客户端结构（`android-native/`）

- **构建栈**：Kotlin 2.2.0 + Jetpack Compose（BOM 2025.07.00）+ Material3，AGP 8.12.0，compileSdk / targetSdk 36、minSdk 28。包名 `me.yetone.alma`。
  ```bash
  cd android-native
  ./gradlew :app:assembleDebug          # 打 Debug 包
  ./gradlew :app:testDebugUnitTest      # 跑 JVM 单元测试
  ```
- **独立版本号**：当前 `versionName = "10.63"`、`versionCode = 718`（定义在 `app/build.gradle.kts`）。Android 版本**与桌面 `0.4.x` 和 iOS `1.69` 都无关联**——它最初对齐 iOS 的 1.66/1.67，随后就独立走 `2.0 → … → 10.x` 序列（`build.gradle.kts` 里写着「与 iOS 保持同步」的注释已过时）。发版时 git 提交为 `android: 10.63 (718)`，官网 APK 地址形如 `…/releases/download/android-v10.63/Alma-10.63.apk`。
- **关键依赖**：Haze（毛玻璃模糊）、Navigation Compose、OkHttp、Java-WebSocket、kotlinx-serialization、commonmark + jlatexmath-android（Markdown 与公式）、CameraX + ML Kit 扫码、`stream-webrtc-android`、Termux `terminal-emulator`（终端渲染）、media3、Firebase Messaging、自动下载并校验 SHA-256 的 **sherpa-onnx AAR**（本地语音听写 ASR）。
- **包结构**（`app/src/main/java/me/yetone/alma/`）：
  - `app/`：`AppModel.kt`（约 2700 行状态中心）、`AlmaActivity.kt`（singleTask，处理深链与系统分享 `SEND`/`SEND_MULTIPLE`）、`AlmaMessagingService.kt`、`PushNotifications.kt`、`ReplyKeepAlive.kt`、`AgentsOngoing.kt`、`XiaomiFocus.kt`、`AlmaQuickChatWidgetProvider.kt`（桌面小组件）、`AppIconManager.kt`（通过 `activity-alias` 动态切换 App 图标）；
  - `chat/`（78 文件）：`ThreadLedger.kt`（含 `RowKeys`）、`ThreadModel.kt`、`DeltaAccumulator.kt`、`ChatDerived.kt`（`rowKeys = RowKeys.of(messages)` 供 `LazyColumn` key 使用）、`SendOutbox.kt`、断线补洞 `GapResync.kt` 与漏轮恢复 `MissedTurn.kt`；
  - `relay/`（10 文件）：`RelayCrypto.kt`、`RelayTunnel.kt`（约 2300 行单并发 actor）、`LanDirect.kt`、`RtcLink.kt`、`RouteChoice.kt`、`HedgedDial.kt`；
  - `networking/`：`Backend.kt`（直连与中继双实现、ETag/gzip、幂等重发）、`AlmaApi.kt`、`ThreadSocket.kt`；
  - `agents/`（78 文件）、`artifacts/`（48 文件，含 `LocalASR.kt` / `AlmaDictation.kt` 本地语音输入）、`personal/`（27 文件）、`markdown/`、`design/`（Lucide 图标由脚本生成 `SymIcons.kt`）、`support/`（`Platform.kt` AndroidKeyStore 加密、APK 自更新与 `DeltaApk.kt` 差分 APK 更新）。

## 6. SSH 远程主机（没装 Alma 的服务器，`electron/remote/`）

如果一台服务器没装 Alma，但你可以 SSH 登录它，Alma 可以把你的代码工作区放在远端：

- `remoteHostService.ts` 驱动系统自带 `ssh`（自动尊重 `~/.ssh/config`；参数 `BatchMode`、`accept-new`；用 `ControlMaster` 复用 TCP 连接，省掉每条命令重新认证的开销；Windows 下针对老旧 OpenSSH 7.7p1 慢速问题优先使用 Git for Windows 自带的 `ssh.exe`）。
- `daemonManager.ts` 通过 ssh stdio 在远端启动**零第三方依赖的 `alma-remote-daemon.mjs`**，按内容 hash 缓存在远端 `~/.cache/alma/alma-remote-daemon-<hash>.mjs`，为本机提供远端文件系统 RPC（目录扫描、读写、stat、watch 项目技能等）。掉线自动重连，超时清理僵尸进程并重置 ControlMaster。
- `findRuntime.ts` 负责在远端探测可用的 Node 运行时（远端守护进程需要 Node）。
- 与编码 Agent 配合：
  - ACP 模式的 Agent（Claude Code / Codex 等）可以直接在远端机器上运行，stdio JSON-RPC 走 ssh 管道（`electron/acp-remote-launch.ts`）；
  - herdr 场景下，如果远端装了 Herdr Core，也可以通过远端 machine 执行能力读取 transcript（见 [Herdr 集成](Herdr-Integration.md#72-没装-alma只能-ssh-的电脑)）；
  - `eval/` 基准评测甚至用 `ssh → docker exec` shim 把这套远端文件守护直接跑进了 Docker 测试容器里。

## 相关页面
- [Shared Contracts 与 E2E 加密协议](Shared-Contracts.md) — 握手消息格式、密钥派生、内帧编码与跨语言测试向量
- [Herdr 集成](Herdr-Integration.md#7-多电脑与远程-herdr) — 电脑之间远程管理 herdr 的隧道
- [中继服务端部署](Server-Go-Architecture.md) 与 [浏览器自动化](Browser-Automation.md)（远程浏览器）
