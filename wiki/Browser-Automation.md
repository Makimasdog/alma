# 浏览器自动化（IAB 内置浏览器 / Chrome 扩展中继 / 远程浏览器）

Alma 有两种操作浏览器的方式，解决的问题完全不同：

| 方式 | 操作对象 | 是否带用户登录态 | 适用场景 |
| --- | --- | --- | --- |
| **IAB（应用内/内置浏览器）** | Alma 自己打开的浏览器页面（原生 WebView 或 artifact `<webview>`） | 默认不带（独立会话，可导 cookie） | 不需要登录的网页抓取、预览、让 AI 看页面 |
| **Chrome 扩展中继（Chrome Relay）** | 用户自己正在用的 Chrome / Edge / Brave 等 Chromium 浏览器 | **带**，直接沿用你已登录的网站 | 读 GitHub 通知、翻 Gmail 找发票、填表单等需要登录的操作 |

此外还有面向手机的 **Remote Browser（远程浏览器实时画面与点击）**。

## 1. Chrome 扩展：架构与目录

扩展源码在 `electron/chrome-extension/`（Manifest V3，名称 **Alma Browser**，版本 2.1.0，要求 Chrome 116+）：

- `manifest.json` 权限：
  - `debugger`（通过 Chrome DevTools Protocol 读 DOM、点击、输入、截图——工作时浏览器顶部会出现「正在调试此浏览器」的提示条，停止操作约 20 秒后消失）；
  - `tabs`、`tabGroups`（管理自己的标签页组）；
  - `storage`（记住端口、连接 token、扩展实例随机 UUID）；
  - `alarms`（浏览器或 Alma 重启后定时重连）；
  - `host_permissions`：**仅限 `http://127.0.0.1/*` 和 `http://localhost/*`**——扩展只跟本机的 Alma 通信，没有任何自己的后端服务器，也不做数据收集分析。
- `background.js`：后台 service worker（module 类型）。负责：
  - 读取连接信息：本地解包版读扩展目录旁的 `config.json`（`STORE=false`）或 storage 中保存的端口/token，请求 `GET /api/browser-relay/config?instance=<uuid>` 拿中继端口和认证 token，建立 WebSocket 并做心跳/断线重连；
  - 连接后发送 `hello` 上报扩展版本号和 agent 标识（服务端据此判断版本是否过旧，见下）；
  - 派发 CDP 命令与输入模拟。
- `agent.js`：为每个会话（Agent）管理**独立的标签页组（tab group）**。
- `cdp.js`：Chrome `chrome.debugger` attach、发送 CDP 命令、事件转发与截图。
- `human.js` / `input.js`：输入模拟（本地解包版用 `human.js`，商店审核版用 `input.js`）。
- `keys.js`、`layout.js`、`snapshot.js`：把页面可交互元素整理成带 ref 编号的快照（如 `e12`），供 AI 和 `alma browser snapshot` 使用。
- `popup.html` / `popup.js`：点扩展图标弹出的状态窗（显示是否已连上本机 Alma、连接状态、操作按钮）。

### 商店版构建（`electron/chrome-extension-store/` 与 `scripts/build-chrome-store.mjs`）
商店上架版（Chrome Web Store Item ID `meaojblmncdbfbkgfefiimiekddebmhd`）与本地版有少量差异，通过覆盖目录合并生成：
- `electron/chrome-extension-store/build.js` 设 `STORE = true`；把 `human.js` 替换为 `input.js`（去掉 `reload.html/js` 自刷新调试页与 `config.json`）；
- 补充 `_locales/{en,ja,ru,zh_CN}` 国际化与 `LISTING.md`（商店介绍文案）；
- 运行 `node scripts/build-chrome-store.mjs` 会校验无残留 `human`/`key` 引用，产出 `dist/chrome-store/extension`（可直接 load unpacked）和 zip 包。
- 本地解包版放在本机目录 `chromeExtensionDir`：macOS / Windows 默认 **`~/alma/chrome-extension`**，Linux 默认 **`<dataDir>/chrome-extension`**（由服务端自动落盘写入，不要在加载后移动或删除这个文件夹）。

### 本地版与商店版的权限差异
- 本地解包版随 Alma 升级自动同步文件（提示用户在扩展页点一次刷新或自动重载）。
- 商店版在 Chrome Web Store 上架（`electron/chrome-extension-store/LISTING.md`），上架构建在 Alma 的发布流程里通过 `scripts/build-chrome-store.mjs` 打包并上传到商店，更新有一定审核延迟。

## 2. 「标签页组隔离」设计原则

为了让 AI 用你的浏览器而不打扰你正常上网，2.0 版本起强制采用 **Tab Group 隔离**：

1. 每个聊天会话的浏览器操作都在一个属于自己的标签组里（命名为 `Alma`、`Alma 2` …），并且**在当前标签页后面后台打开**，不抢占焦点。
2. Alma 不切换你正在看的标签，也不在你已经打开的页面里打字。
3. 你主动点某个组里的标签想看进展，或者让它展示页面时，它的标签才会到前台。
4. Alma 自己点击链接新开的标签页，会自动归入同一个 `Alma` 标签组。
5. 如果你想让 Alma 看你已经打开的一个页面，它会把那个 URL **在自己的组里重新打开一份**，你的原标签保持原样不动。
6. 多个聊天可以同时在浏览器里干活，各自用各自的标签组，互不踩脚。
7. 你可以随时关闭整个 Alma 标签组，或点浏览器调试提示条上的「取消」立即终止它的控制。

### 服务端版本兼容错误码
Go 端 `server-go/internal/chromerelay/agent.go` 定义了明确的扩展连接状态错误（Node 端 `electron/tools/chromeRelayManager.ts` 同样支持）：
- `EXTENSION_NOT_INSTALLED`：还没装扩展 → 在聊天里弹出交互式引导卡片（一键打开扩展管理页、教用户开开发者模式并拖入文件夹）；
- `EXTENSION_AWAY`：装了扩展但浏览器没开（或扩展未连上）→ 提示打开浏览器，Alma 会自动继续等待；
- `EXTENSION_OUTDATED`：扩展版本太旧（`firstOwnTabs = "2.0.0"`，即不支持标签组隔离的版本）→ 提示在 `chrome://extensions` 里点一次刷新。
- 浏览器扩展连接的接口有严格 Origin 限制：`GET /api/browser-relay/config` 要求 `Origin` 为 `chrome-extension://` 开头，否则返回 **403 `{"error":"forbidden"}`**（见 PM-448 安全模型）。

## 3. 工具接口与 CLI

### 3.1 AI 内置工具（`ChromeRelay*` 系列）
定义在 `electron/tools/chromeRelay.ts`（通过 `chromeRelayManager` 派发命令）：
`ChromeRelayListTabs`、`ChromeRelayNavigate`、`ChromeRelayClick`、`ChromeRelayType`、`ChromeRelayScreenshot`、`ChromeRelayRead`、`ChromeRelayReadDom`、`ChromeRelayEval`、`ChromeRelayScroll`、`ChromeRelayBack`、`ChromeRelayForward`、`ChromeRelayUpload`。

特点：
- **返回回执（Receipt）而不只是 `ok`**：一次点击/输入会返回匹配到的元素信息、触发的页面跳转 URL、新开的标签页等结果，让模型确认动作真的生效了（有专门测试 `chromeRelayReceipts.test.ts`）。
- 页面正文转 Markdown 有长度上限（`MAX_MARKDOWN_CHARS = 60_000`），避免把超长网页塞进上下文。
- 一次 Alma 同一时间只操作一个浏览器实例；若第二个浏览器也装了扩展并连上，会提示 `Alma is using another browser`，可在扩展弹窗点 **Use this browser** 切换。

### 3.2 `alma browser` CLI（Skill-first 的典型入口）
Skills 和外部脚本通过 `bin/alma` 调用浏览器（不依赖 AI 内置工具选择）：

```bash
alma browser status                 # 查看扩展是否已连接
alma browser open https://github.com/notifications
alma browser snapshot --interactive # 获取可交互元素快照，每项带 ref 如 e12
alma browser click e12
alma browser type e14 "hello" --enter
alma browser screenshot
alma browser help                   # 完整子命令列表
```

**重要使用规则**：`ref`（如 `e12`）只在产生它的那一次 `snapshot` 里有效。页面发生变化（点击跳转、动态渲染）后必须**重新 snapshot 再拿新 ref**，不能继续用旧 ref 盲点。

### 3.3 Go 服务端实现位置
- `server-go/internal/chromerelay/`：Go 版中继中心（`hub.go` 管理 WS 连接、`agent.go` 会话标签组隔离与版本判断、`extension.go` 释放扩展文件到本地目录、`tools.go` 工具定义、`routes.go` 路由）。在契约测试里 `chrome-relay` 组 21 条路由覆盖了 20 条。

## 4. IAB（应用内浏览器）vs Chrome Relay：底层差异

代码里有三条浏览器控制路径，容易混淆（`electron/tools/iabManager.ts` 头注释解释得很清楚）：

1. **经典 IAB（`iabManager.ts`）**：驱动聊天 Artifact 侧边栏里的 `<webview>` guest，通过 Electron `webContents.debugger` 直接发 CDP 命令，按 workspace 映射——**不需要扩展，也不用走 WebSocket 中继**。
   - 因为 Electron shell 已退役，原生桌面端里的 IAB 改由**原生 WebView 宿主（IAB Native Host）**承担：
     - Node 侧桥接：`electron/iab-native-host.ts`（把 `alma iab` CLI 请求转给原生 WebView 宿主）、`electron/tools/nativeIabBrowser.ts`、`iab-tabs.ts`、`iab-live.ts`（实时画面推送给手机）。
     - 原生桌面宿主：通过 WebSocket `/ws/iab-host` 与后端通信（桌面端代码在 `desktop-native/internal/app/br_iab.go` 等）。
     - Go 服务端实现：`server-go/internal/iabhost/`（`hub.go`、`node.go`、`phone.go`、`rtc.go`、`vdisplay.go`、内嵌页面引擎 `iab_page_engine.js` 等）和 `internal/iabfetch`（抓取网页内容）。契约测试 `iab` 组 36 条路由 36 条全覆盖。
2. **Chrome Relay（扩展中继）**：如上所述，通过扩展 WebSocket + CDP 操作你真实的 Chromium 浏览器，继承你的登录态。
3. **AI 决策选哪个**：
   - 不需要登录的公开网页 → 优先用内置 IAB，不碰用户浏览器；
   - 用户明确说「用我自己的浏览器」或任务需要登录（Gmail、GitHub 私有仓库等） → 走 Chrome Relay。

## 5. 浏览器安全与隐私边界

- 扩展不会读取浏览器历史记录或已保存的密码，也不会读不在 Alma 控制范围内的其他标签页。
- 扩展读取到的页面文字/图片只流向三个地方：
  1. 本机的 Alma 进程（保存在本机聊天记录里）；
  2. 你在 Alma 里配置的 AI 模型提供商（为了回答你的问题）；
  3. 你自己配对的手机/另一台电脑（走 E2E 加密直连或 Relay）。
- 隐私政策全文在 `website/docs-src/privacy.md`（以及中文站 `/zh/privacy`）。

## 相关页面
- [Postmortems](Postmortems.md) — PM-448（任意网页调用本地 API 漏洞）与本机端口安全
- [Mobile and Remote](Mobile-and-Remote.md) — 手机端 Remote Browser 体验
