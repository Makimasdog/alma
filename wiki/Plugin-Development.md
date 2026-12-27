# 插件系统与插件开发指南

Alma 支持通过插件扩展 AI 工具、命令、主题、AI 服务商和交互面板。本页以**当前源码实测行为**为主（`electron/plugins/`），并结合官方开发文档（`website/docs-src/plugins/`）与 `docs/plugin-system-design.md`。阅读时注意文末的「设计文档 vs 现状差异」，避免被早期 React 时代的描述误导。

## 1. 插件的安全模型（必读）

设计文档第一条原则写得非常直白：

> **Plugins are not sandboxed. They run inside Alma's server process with the user's own access, so install only plugins you trust.**
> （插件没有沙箱。它们运行在 Alma 服务端进程内部，拥有当前用户本身的全部权限，所以只安装你信任的插件。）

含义：
- 插件 JS 代码通过 Node 的 `await import('file://…')` 直接执行在 **Node 服务端子进程**里，能访问 `fs`、`child_process`、网络等一切 Node API；
- 正因为插件跑在 Node 里，**插件系统是「Node 不可完全被 Lazy Node 替代」的主要原因之一**（Go 服务端默认保持/唤醒 Node 插件宿主，相关路由在 `server-go/internal/plugins` 镜像、实际执行回调 Node，见 [Go 服务端架构](Server-Go-Architecture.md)）；
- `manifest.json` 里的 `permissions`（如 `filesystem:read`、`shell:execute`、`network:localhost`）主要用于安装时向用户声明与授权确认，不是进程级隔离沙箱（有专门测试 `pluginManager.permissions.test.ts` 检查权限声明校验）。
- 官方文档中的 API 包名为 `alma-plugin-api`（早期设计文档写的是 `@alma/plugin-api`，以当前 `npm` 上的 `alma-plugin-api` 与 `plugin-creator` 技能模板为准；相关内置技能在 `electron/skills/bundled/plugin-creator/SKILL.md`）。

## 2. 插件类型与目录结构

`PluginType`（`electron/plugins/types.ts`）：

| 类型 | 作用 |
| --- | --- |
| `tool` | 注册 AI 可调用的工具（如天气查询、特定 API 封装） |
| `ui` | 状态栏项、工具栏按钮、侧边面板（HTML Panel）、对话框交互 |
| `theme` | 提供配色主题（manifest 里 `contributes.themes` 声明颜色，加载后自动注册到 `themeManager`） |
| `provider` | 注册自定义 AI 模型提供商（`providerRegistry.ts`） |
| `transform` | 转换消息/提示词/回复（`turnTransforms.ts`） |
| `integration` | 外部服务集成 |
| `composite` | 同时包含上述多种能力 |

`type` 字段可以是单个字符串或数组（如 `["tool", "ui"]`）。

### 目录结构示例
```text
my-plugin/
├── manifest.json          # 必填：元数据、入口 main、类型、权限、contributes
├── src/ 或根目录
│   ├── index.ts           # 主入口（也可直接用编译好的 .js）
│   ├── tools/             # 工具实现（Bun 会打包本地 import）
│   └── ...
├── locales/               # 可选 i18n（en.json、zh.json 等）
├── assets/                # 图标等资源
└── package.json           # 若用 npm 依赖（zod 被标记 external 由宿主提供）
```

### manifest.json 核心字段
```json
{
  "id": "my-first-plugin",
  "name": "My First Plugin",
  "version": "1.0.0",
  "description": "A demo plugin",
  "author": { "name": "Your Name" },
  "main": "main.js",
  "engines": { "alma": "^0.4.0" },
  "type": ["tool", "ui"],
  "permissions": ["filesystem:read"],
  "activationEvents": ["onStartup"],
  "contributes": {
    "commands": [{ "id": "my-plugin.hello", "title": "Say Hello" }],
    "themes": [
      {
        "id": "my-theme",
        "name": "My Theme",
        "type": "dark",
        "colors": { "background": "#1e1e2e", "foreground": "#cdd6f4", "primary": "#89b4fa" }
      }
    ],
    "configuration": {
      "title": "My Plugin Settings",
      "properties": {
        "myPlugin.apiUrl": { "type": "string", "default": "https://example.com", "description": "Endpoint" }
      }
    }
  }
}
```
主题颜色只需给少量基础色（`background`、`foreground`、`primary` 等），`pluginManager.ts` 的 `transformManifestColors` 会自动推导 card/popover/muted/对比前景色等完整色板。

## 3. 安装、加载与热更新机制（源码实测）

实现主体在 `electron/plugins/pluginManager.ts`（`PluginManager`）。

### 插件来源与安装位置（以 `pluginManager.ts` 源码为准）
- **全局插件目录**：默认 **`~/.config/alma/plugins/`**（可用环境变量 `ALMA_PLUGINS_DIR` 覆盖，代码字段 `globalPluginsPath`）。
- **工作区本地插件目录**：`<workspace>/.alma/plugins/`（字段 `localPluginsPath = '.alma/plugins'`）——只在使用该工作区时加载。
  - （注意：`website/docs-src/plugins/` 文档里写的 `~/Library/Application Support/Alma/plugins/` 是早期 Electron 时期的表述，当前源码默认读取上面两个目录；测试环境通过设置独立目录隔离测试插件。）
- **GitHub 仓库 URL 安装**：输入 `owner/repo` 或 GitHub 链接，Alma 下载 `https://github.com/<owner>/<repo>/archive/refs/heads/<branch>.zip` 解压，支持仓库子目录下的插件（找 `manifest.json`），并记住来源用于后续检查更新。
- **内置插件市场（Marketplace）**：注册表默认 URL 是 **`https://raw.githubusercontent.com/yetone/alma-plugins/main/registry.json`**（环境变量 `ALMA_TEST_PLUGIN_REGISTRY_URL` 仅供测试覆盖）。市场包在列表里展示最新版本，`pluginManager` 会对比本地 `manifest.json` 版本与市场 registry 里的版本，提示更新（UI 会通过 `/ws/settings` 广播 `plugin_updates_available` 等通知，见 `PARITY.md`）。
- 提交插件到官方市场需要：`manifest.json` 合规、编译好的 JS 入口、README 说明、MIT 或兼容许可证、无恶意代码。官方仓库 `yetone/alma-plugins`。

### TypeScript 即时编译（Bun，而不是 esbuild）
源码加载一个插件（`activatePlugin` 附近）的流程：
1. 读取 `manifest.json`，Zod 校验（`PluginManifestSchema`）。若 `main` 指向的 `.js` 不存在，会尝试同目录同名 `.ts` 文件。
2. 如果入口是 `.ts`：调用 `compileTypeScript(tsPath)` 用内置/系统的 **Bun** 编译打包：
   - 命令行等价于：
     `bun build <entry> --outfile <cache>/<hash>.mjs --target node --format esm --external electron --external zod`
   - 缓存目录：`<userData>/plugin-cache/`。缓存文件名 hash 由入口路径 + **整个插件源码目录里最新文件的 mtime（`latestSourceMtime`）** 计算——因此改了被 import 的 `lib/*.ts` 子模块也会使缓存失效（注释里专门提到旧版只看入口 mtime 导致缓存不失效的坑）。
   - 若源码里出现 `__filename` 或 `__dirname` 字样，Bun ESM 打包前会先自动生成一个 wrapper 注入 `fileURLToPath(import.meta.url)` shim。
   - Bun 路径解析：`resolveBunPath()`（打包安装包自带 bun 二进制，超时 120 秒）。
3. 通过带 cache-busting 时间戳的动态导入加载：`await import(moduleUrl + '?t=' + Date.now())`。所以禁用再启用、修改后重载插件**不需要重启 Alma**。
4. 调用导出函数：`pluginModule.activate || pluginModule.default`（必须导出 async `activate(context)`，可另外导出 `deactivate()`）。`activate` 返回 `{ dispose() }` 对象。
5. **卸载超时保护**：`dispose()` 最多等 **5 秒**（常量 `PLUGIN_DISPOSE_TIMEOUT_MS = 5000`），防止一个写死的插件卡死禁用/重载/更新流程（`pluginManager.dispose.test.ts`）。

## 4. 插件入口与 PluginContext API

最小示例（`main.ts`）：

```typescript
import type { PluginContext, PluginActivation } from 'alma-plugin-api';
import { z } from 'zod';

export async function activate(context: PluginContext): Promise<PluginActivation> {
    const { logger, ui, tools, events } = context;
    logger.info('Plugin activated');

    const toolDisposable = tools.register('weather', {
        description: 'Get current weather for a location',
        parameters: z.object({
            city: z.string().describe('City name'),
        }),
        execute: async (params, ctx) => {
            return { city: params.city, temp: 22 };
        },
    });

    const hookDisposable = events.on('chat.message.willSend', (input, output) => {
        // 可修改发送内容或设置 output.cancel = true
    });

    ui.showNotification('My plugin loaded!', { type: 'success' });

    return {
        dispose: () => {
            toolDisposable.dispose();
            hookDisposable.dispose();
        },
    };
}
```

### PluginContext 属性一览
`id`、`extensionPath`（插件目录绝对路径）、`storagePath`（本地存储路径）、`globalStoragePath`，以及以下 API 模块：

| 模块 | 主要能力 | 关键签名 / 注意点 |
| --- | --- | --- |
| `logger` | `info` / `warn` / `error` / `debug` | 输出到服务端日志 |
| `storage` | `storage.local`、`storage.workspace`、`storage.secrets` | 均 async Promise 接口（`get/set/delete/keys/clear`）；`secrets` 为加密存储（`pluginSecrets.test.ts`） |
| `tools` | `tools.register(id, { description, parameters: z.ZodType, execute, outputSafetyMode? })` | 返回 `Disposable`；`execute(params, { threadId, messageId, abortSignal })` 异步返回结果；`outputSafetyMode` 可设 `'exact' \| 'compact' \| 'passthrough'` 控制大结果清洗策略 |
| `commands` | `commands.register(id, handler)` | 注册命令，供工具栏按钮、快捷键、命令面板或 `execute-command` 调用 |
| `events` | `events.on(hook, handler, { priority? })`、`events.once(...)` | `priority` 越大越先执行（默认 0）；返回 `Disposable` |
| `ui` | 通知、对话框、进度、状态栏、工具栏按钮、Panel 面板、主题监听 | 见下一节 |
| `chat` | 访问线程与消息（如 `chat.getMessages(threadId)`） | `isolation.ts` 限制下不返回隔离盲审线程的内容 |
| `providers` | 注册/管理自定义模型 Provider | 配套 `providerRegistry.ts` |
| `workspace` | 文件系统操作（读/写工作区文件等） | |
| `settings` | 读写本插件的持久化配置（对应 manifest `configuration` schema） | 变更时广播 `plugin_settings_updated` |
| `i18n` | 读取 `locales/*.json` 多语言字符串 | |

## 5. Hooks（生命周期钩子）完整列表

`electron/plugins/hooks.ts` 实现钩子总线（含隔离过滤 `hooks.triggerFor.test.ts`）。

### 三类触发语义与权威 Hook 列表
- **Observable（只读观察）**：回调只接收 `input`，返回值被忽略（如 `chat.subagent.didComplete` 注释标明 observe-only）；
- **Modifiable / Transform（可修改）**：接收 `(input, output)`，直接改 `output` 的字段影响后续流程（`triggerTransform` 串行执行）；
- **Cancellable（可取消）**：设置 `output.cancel = true` 终止当前操作（`triggerWithCancel`）。

以 `electron/plugins/hooks.ts` 的 `HookDefinitions` 接口（`export type HookName = keyof HookDefinitions`）为准，**当前生效的 Hook 共 18 个**：

| 分类 | Hook 名 | 类型与用途 |
| --- | --- | --- |
| 聊天消息 | `chat.message.willSend` | Modifiable, Cancellable。发送用户消息前触发，`output.content` 改文本、`output.parts` 整体替换含附件的 parts（优先级高于 `content`）、`output.cancel = true` 取消。**时机细节**：用户消息此时**已经写入数据库**，`chat.getMessages(input.threadId)` 能读到包含本条在内的完整历史（首条消息也一样）；AI 回复还不存在 |
| | `chat.message.didReceive` | Observable（Modifiable 只限特定字段按文档/类型）。AI 回复**写入数据库之后**触发（`input.message` 就是落库的 assistant 消息），带 `response.usage`（token 数）和 `pricing`（价格，美元/百万 token），以及 `finishReason` / `finishReasonNormalized`（ACP/代理未返回时留 `undefined` 绝不伪造）。只对报告 usage 的**顶层回合**触发——子代理回合走 `chat.subagent.didComplete` |
| | `chat.subagent.didComplete` | Observe-only。子代理完成时触发 |
| | `chat.system.transform` | Transform。转换发送给模型的系统提示词 |
| | `chat.params.transform` | Transform。转换模型调用参数 |
| 工具与权限 | `tool.willExecute` | Modifiable, Cancellable。工具执行前，可改 `output.args` 或 `output.cancel = true` 拦截 |
| | `tool.didExecute` | Modifiable。工具完成后，可改结果 |
| | `tool.onError` | Modifiable。工具抛错时处理 |
| | `permission.request` | 工具权限请求拦截（在审批流程中触发；盲审隔离线程下依然会执行的安全钩子之一） |
| 线程 | `thread.created` | Observe-only。新建线程 |
| | `thread.deleted` | Observe-only。删除线程 |
| | `thread.activated` | Observable。切换到某线程（携带该线程历史 usage） |
| 渲染与外观 | `artifact.willRender` | Artifact 渲染前转换 |
| | `theme.willChange` | 主题切换前转换 |
| 应用生命周期 | `app.ready` | Observable。Alma 完成加载 |
| | `app.willQuit` | Cancellable。Alma 退出前（Go 服务端桥接 `/api/hooks/app-will-quit` 会等 `app.willQuit` 钩子，超时上限 **3 秒**） |
| Provider | `provider.authenticate` | 自定义 Provider 鉴权转换 |
| | `provider.models.transform` | 转换 Provider 拉取到的模型列表 |

注意：`website/docs-src/plugins/hooks-events.md` 表格里列的 `chat.message.didSend`、`chat.thread.created`、`chat.thread.deleted` 在**当前 `HookDefinitions` 源码类型里并不存在**（分别对应 `thread.created`/`thread.deleted` 以及顶层回合结束后的 `chat.message.didReceive`）——写插件订阅事件时以上面 18 个为准。

### 盲审隔离（Isolation）的特殊规则
`electron/plugins/isolation.ts` 是一个容易被忽略但很重要的机制：当线程是 `alma lead spawn --isolated` 创建的**盲审线程**（`metadata.isolated = true`，要求记忆、背景、其他线程上下文都不进不出）时：
- **不会投递给插件的钩子**（常量 `CONVERSATION_HOOKS`）：`chat.message.willSend`、`chat.message.didReceive`、`chat.subagent.didComplete`、`chat.system.transform`、`thread.created`、`thread.activated`、`tool.didExecute`、`tool.onError`；
- 插件 `chat` API 也不能列出或读取隔离线程；
- **仍然会触发的安全守卫钩子**：`tool.willExecute` 和 `permission.request`（盲审也需要安全规则把关）。
- 历史原因（注释记载，Discord: Been 报告）：曾有记忆插件（Nowledge Mem）通过 `willSend` 把记忆召回进盲审简报、又通过 `didReceive` 把盲审内容同步出去，破坏了盲审独立性。

## 6. UI API（原生桌面端是怎么画插件 UI 的？）

原生桌面端没有 React DOM，但插件的 UI API 依然可用——它是通过**宿主 UI 桥接协议**实现的：

- **后端管理器**：`electron/plugins/statusBarManager.ts`（状态栏项状态与更新）、`panelManager.ts`（Panel 面板 HTML 与消息路由）、`uiHost.ts`（向当前打开的 UI 客户端发送 UI 请求并等待 Promise 结果）。
- **原生桌面客户端接收**：`desktop-native/internal/app/br_pl.go` 等通过插件通道处理来自服务端的请求——输入框弹窗（InputBox）、快捷选择（QuickPick）、确认框（Confirm）、状态栏项、工具栏按钮以及 `execute-command`（运行命令）。相关 `server-patches/plugins-channel.patch` 已合并进后端主仓。

### 可用的 UI 方法
1. **通知**：`ui.showNotification(message, { type: 'info'|'success'|'warning'|'error', duration: 0, action?: { label, callback } })`、`ui.showError`、`ui.showWarning`（`duration: 0` 表示常驻直到手动关闭）。
2. **对话框（返回 Promise）**：
   - `ui.showQuickPick(items, { title, placeholder, canSelectMany })`：`items` 为 `{ label, description?, detail?, value }[]`，选中返回对应 `value`（取消返回 `undefined`）；
   - `ui.showInputBox({ prompt, placeholder, value, validateInput? })`：返回输入字符串；
   - `ui.showConfirmDialog(message, options)`：返回 `boolean`。
3. **进度条**：`ui.withProgress(options, async (progress) => { progress.report({ increment: 50 }); ... })`。
4. **状态栏**：`ui.createStatusBarItem({ text, tooltip, command?, onClick? })`，返回对象可改 `.text`、`.tooltip`、调 `.show()` / `.hide()` / `.dispose()`。
5. **工具栏按钮**：`ui.createToolbarButton({ id, icon /* SVG */, tooltip, onClick })`（原生端渲染在工具栏）。
6. **自定义面板（`ui.createPanel`）—— HTML + 消息桥，不是 React 组件**：
   - 出现在聊天旁边的 Dock 标签页中。你提供 HTML 字符串，页面在 WebView 里跑，通过 `window.alma` 跟插件后端代码互发 JSON 消息：
     - 插件侧：`panel.postMessage(msg)`（无客户端连接时返回 `false`）、`panel.onMessage(handler)`、`panel.show()` / `hide()` / `toggle()`，改 `panel.html` 会整页重载；
     - 页面 JS 里：`alma.postMessage(msg)`、`alma.onMessage(handler)`（返回 `{ dispose() }`）。
   - **开发须知（官方文档重点提示）**：
     - **状态存在插件里，不要存在页面里**：页面没有 `localStorage`；页面加载时先 `alma.postMessage({type:'ready'})` 主动向插件要初始数据（同一面板可能在两个窗口同时打开，或重载多次；`postMessage` 会发给所有打开该面板的页面，最多为尚在加载的页面排队缓存 1000 条消息）。
     - **别频繁重设 `html`**，小改动用 `postMessage` 增量更新（Windows 上 HTML 有 ~2MB 上限）；面板消息必须是可 JSON 序列化的对象。
     - **样式跟随主题 CSS 变量**：`--alma-background`、`--alma-foreground`、`--alma-card`、`--alma-muted`、`--alma-muted-foreground`、`--alma-primary`、`--alma-primary-foreground`、`--alma-accent`、`--alma-border`、`--alma-destructive`。
     - 面板里点链接会跳到系统外部浏览器；**网络请求（`fetch`）要在插件后端里发**，因为面板 origin 是 `null`，多数网站 CORS 会拒绝。
     - 面板需要一个已存在的对话才能停靠（在新聊天页调 `show()` 会提示先打开一个对话）；**Panel 只在桌面 Alma 显示，手机端不支持**。
7. **主题监听**：`ui.theme.current`（`{ id, name, type: 'dark'|'light' }`）、`ui.theme.onChange(cb)`。

## 7. 设计文档 vs 现状（避坑提示）

读 `docs/plugin-system-design.md` 时请注意以下**早期设计与当前实现的出入**：

| 主题 | 早期设计文档（`docs/plugin-system-design.md`） | 当前实现（源码核实） |
| --- | --- | --- |
| 沙箱 | 设计原则第 3 条已明确写「不沙箱」，但章节细项里曾讨论隔离 | **确实无沙箱**，直接 `import()` 进 Node 服务端进程；`permissions` 是声明与确认，不是 OS 隔离 |
| 自定义 UI 组件 | 早期设想 `components` 里贡献 React 组件、自定义 Artifact 渲染器、`createWebviewPanel` | React 渲染器已删。**现用 `ui.createPanel`（HTML + `alma.postMessage`）+ 原生对话框/状态栏/工具栏桥接** |
| 包名 | 示例 `import ... from '@alma/plugin-api'` | 官方文档现为 `npm install alma-plugin-api` |
| TypeScript 加载 | 通用打包提及 esbuild | **实际用内置 Bun `bun build`** 编译到 `<userData>/plugin-cache/*.mjs`，再动态 `import()`（相关早期事故 PM-002 `002-plugin-esbuild-build.md` 记录了构建阶段的演进） |
| 插件来源 | `.alma/plugins/*.ts` 单文件插件、NPM 包 | 主要按**含 `manifest.json` 的插件目录**加载（本地目录、GitHub zip 仓库、官方市场 registry） |

## 8. 调试与开发工作流建议

1. 直接在插件目录里写 `.ts`（入口 `main: "index.ts"`），让 Alma 内置 Bun 即时编译；或者本地 `tsc` / esbuild 编译成 `main.js` 再加载。修改源码后**禁用再启用**插件即可热重载（无需重启整个应用）。
2. 日志用 `context.logger` 打印，查看 `alma-server`（或 Go 服务端转发的 Node 子进程）stdout/stderr 日志。
3. 开发者也可以直接在本仓库里让 AI 帮你写插件：使用内置技能 **`plugin-creator`**（`electron/skills/bundled/plugin-creator/SKILL.md`），它自带脚手架和最新 API 约束。
4. 修改 `electron/plugins/` 宿主代码时，相关单测很多：`pluginManager.dispose.test.ts`、`pluginManager.permissions.test.ts`、`isolation.test.ts`、`hooks.triggerFor.test.ts`、`toolbarAndPanels.test.ts`、`turnTransforms.test.ts`、`pluginSecrets.test.ts`、`statusBarManager.thread.test.ts` 等，记得跑 `pnpm exec vitest run electron/plugins`（Windows 下 vitest 过滤参数用法按 shell 调整）。
