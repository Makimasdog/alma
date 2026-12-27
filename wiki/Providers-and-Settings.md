# AI 服务商、模型解析与网络设置

Alma 模型调用的核心抽象是：**模型在应用内统一用 `providerId:modelId` 字符串引用**（UI 选择器里常显示为 `提供商名称:模型ID`），每个 Provider 实例有自己的 id、类型（type）、Base URL、密钥、启用的模型列表和推理/自定义参数配置。

## 1. 支持的服务商类型

在设置 → 服务商（Providers）中点击「添加服务商」，类型决定了底层用哪个 AI SDK 适配器与鉴权方式：

| 类型（`provider.type`） | 说明 | 鉴权方式 | 备注 |
| --- | --- | --- | --- |
| `openai` | OpenAI 官方 API（GPT 系列） | API Key | 支持推理强度、Responses/Chat 等模式 |
| `anthropic` | Anthropic 官方（Claude 系列） | API Key 或 **Claude 订阅 OAuth** | 支持 Prompt Caching、Thinking |
| `google` | Google Gemini | API Key（AI Studio） | 支持 thinking budget/level |
| `deepseek` | DeepSeek | API Key | 推理模型思考控制有专门适配（`deepseek-language-model.ts`） |
| `azure` | Azure OpenAI | API Key + 部署 Endpoint | |
| `openrouter` | OpenRouter 聚合 | API Key | 一个 Key 用几百种模型 |
| `custom` / OpenAI 兼容 | 任意兼容 `/v1/chat/completions`（或 Responses）的服务：Ollama、LM Studio、vLLM、Groq、Together、Perplexity 等 | 可选 API Key + 自定义 Base URL | 本地 Ollama 默认 `http://localhost:11434/v1`（模型需手动添加 ID 或拉取列表） |
| 订阅类（Codex / Cursor 等） | 通过订阅账号登录使用的模型额度 | 浏览器 OAuth 登录（Codex 回调 `localhost:1455`；Cursor 等） | 无需单独买 API Key |
| `acp` | 外部编程 Agent CLI（Claude Code ACP、Codex ACP、Gemini CLI、Command Code、DeepSeek dsh、agy 等） | Agent 自身登录或指定 env key | 详见 [ACP 集成](ACP-Integration.md) |
| 插件 Provider | 由已安装插件注册的自定义 Provider | 插件自定义 | 插件类型 `provider`，见 [插件开发](Plugin-Development.md) |
| **Magpie**（本地网关） | 接入 Magpie 模型网关/多账号池 | `sk-magpie-...` 网关 key + Magpie Base URL | `electron/magpie-provider.ts` 将其归并为内置 Magpie 卡，支持查询嵌入模型与账户余额 |

### 添加与测试 Provider
1. 填名称、API Key、可选 Base URL（自建代理/中转网关在这里填）→ 保存；
2. Alma 会自动请求模型列表，你可以点「获取模型」刷新，启用/禁用要在选择器中出现的模型，或手动输入不在列表里的模型 ID；
3. 同一类型可加多个 Provider 实例（例如两个不同组织的 OpenAI Key），它们在模型选择器里各自独立显示，互不影响；
4. 点「测试」发送一个最小请求验证连通性、Key 有效性与延迟。

### 加密存储
- API Key 存入本地 SQLite，但敏感字段经过加密保护：加密密钥 `ALMA_SAFE_STORAGE_KEY` 由桌面端/守护进程从**操作系统凭据库**（macOS Keychain、Windows Credential Manager 等）获取后注入后端进程环境（`electron/headless/safe-storage.ts` 负责 headless 环境的加解密）。
- 设置里还有专门的 **密钥（Secrets）** 页：用户保存的令牌加密落盘、**写入后不可读回（write-only）**，只以环境变量形式注入给 Agent 工具调用使用。

## 2. 工具模型（Tool Model）——性能与体验的关键

这是 Alma 架构里非常特别的一个设计，也是新手「为什么聊天开头会卡 2 秒」「为什么 Bash 老弹确认」的答案所在（官方文档 `website/docs-src/zh/settings/general.md` 有详细说明）。

**工具模型**是一个独立于聊天模型的、专门干后台脏活累活的小模型。它负责：

1. **自动模式挑选工具和技能**：回复开始前判断这条消息该给哪些内置工具、激活哪些 Skills（技能挑选也可在 设置 → 聊天 里单独指定模型）。
2. **记忆改写与提取**：回复前把你的口语改写成向量检索查询词（最多等 **1.5 秒**，超时直接用原话搜）；回复后提取/整理记忆。
3. **Bash 风险检查**：判断命令是否高危（最多等 **10 秒**，失败则默认弹窗询问用户）。
4. **ToolSearch**：对话进行中模型主动找工具时的检索。
5. **自动命名**：对话标题、git worktree 分支名生成。
6. **后台杂活**：追问建议、技能提取、活动总结、外部 Bot（Discord/Telegram/飞书）的辅助决策。

### 硬超时与自动降级
- **工具/技能挑选最多只等 2 秒**：超时就不再等，直接带着一组保底常用工具（`Read`、`Edit`、`Write`、`Bash`、`Task`、`Skill` 及其辅助工具）+ 当前会话已有工具开始生成，后续让模型用 `ToolSearch` 自己按需启用工具；迟到的挑选结果直接丢弃。
- 因此在工具模型设置页点 **测试模型** 会给出明确诊断：
  - **模型不可用**：响应超过 5 秒；
  - **模型太贵**：输入价格 > $0.80 / 1M tokens 或输出 > $4 / 1M tokens；
  - **模型太慢**：响应超过 2.5 秒（不算完全不可用，但你会每条消息都白等接近 2 秒）；
  - **测试通过**：其他情况。

### 推荐选择与自动检测规则
推荐选**不带推理或能关推理**的快模型：
- OpenAI：`gpt-4o-mini`（若用 GPT-5/6、o 系列等推理模型，Alma 会强制设 reasoning effort 为 `low`，但依然比非推理模型慢）；
- Anthropic：`claude-haiku-4-5`（Claude 默认不主动 thinking）；
- Google：`gemini-2.5-flash` / `gemini-2.0-flash`（2.5 Flash 会关闭 thinking；2.5 Pro / Gemini 3 强制最低档思考）；
- DeepSeek：会关闭思考。

**没手动设置时的自动检测顺序**：依次在 OpenAI、Anthropic、Google 类型的已启用且有密钥/已登录的 provider（插件 provider 按它实现的 API 类型归类）里找首选模型 `gpt-4o-mini` / `claude-haiku-4-5` / `gemini-2.5-flash`（自定义 Base URL 的 provider 只有模型列表里真有这个首选 ID 才会被选中）。全都找不到时就没有工具模型——自动模式改用常用保底工具，Bash 一律先询问。

## 3. 模型参数、上下文与压缩

- **Reasoning effort**：支持的档位全集（`electron/reasoning-provider-options.ts`）共 **8 档**：`off`、`low`、`medium`、`high`、`xhigh`、`max`、`ultra`、`persistent`（界面只展示模型声明支持的档位）。解析优先级（`effective-reasoning-effort.ts`）：本次消息临时指定 → 当前线程 `reasoning_effort`（默认 `medium`）→ 项目默认 → `'medium'`，再经 `shared/lib/reasoningLevelSnap.ts` 对齐模型支持的合法档位。Anthropic thinking budget 映射：low=4096、medium=16384、high=32768、xhigh=131072、max=196608、ultra/persistent=262144 tokens；Google Gemini 3+ 用 `thinkingLevel`、2.x 用 `thinkingBudget`。另有 `fastMode`（快速模式）给支持的模型附加 priority service tier 提示。
- **模型专属参数**：provider 配置可带自定义 body/options 参数（如 temperature、top_p、service tier 等），需确保正确传给请求体（历史 bug 见 `postmortem/037-openai-provider-options-config.md` 与 `458-a-models-own-options-never-reached-the-request.md`）。
- **Auto-Compact 自动压缩**：上下文占比超过设定阈值（设置 → 聊天）时，用摘要模型总结旧消息并保留最近 N 轮原文。历史事故中出现过「压缩丢掉当前正在执行的任务目标」「按停止后压缩状态悬挂未关闭」等问题（如 PM-357、PM-412、PM-469、PM-470），相关护栏在 `acp-compact-guard.ts`、上下文压缩逻辑里持续加固。

## 4. 网络与代理设置（设置 → 网络）

- **代理类型**：HTTP、HTTPS、SOCKS5，可填服务器 IP（如 `127.0.0.1`）、端口（如 `7890`、`1080`）、可选用户名密码认证。
- **测试代理**：点击后通过代理实际发起一次外网请求，显示响应延迟、出口 IP 和归属地国旗（验证代理链路真的通了，而不只是端口能 TCP 连上）。
- **请求超时**：等待响应的最大秒数（5–120 秒可调）。注意长流式响应和首 token 超时的区别（有专门的 fetch deadline / silent model 处理逻辑，见 PM-512 `a-silent-model-looked-dead.md`）。
- 代理需要覆盖的不只是聊天请求：还包括模型列表拉取、WebSearch / WebFetch 工具、MCP 远程连接、OAuth 换 token（历史上「系统代理没传给 fetch」「Telegram IPv4 解析」等 bug 见 PM-036、PM-038、PM-108 等报告）。
- Go 侧也有对应模块：`server-go/internal/proxy`、`server-go/internal/sysproxy`。

## 5. 网络搜索与网页抓取（设置 → 网络搜索）

- **WebSearch 引擎选择**：Google（默认）、小红书、DeepSeek 等（`electron/tools/webSearch.ts`）。
- **WebFetch 反爬与内容提取**：抓取网页时会把 HTML 转 Markdown（`@mozilla/readability` 提取正文 + `turndown` 转换），超长的结果写入溢出文件（overflow spill，`spillOverflow`）只给模型看摘要和文件路径，避免撑爆上下文；遇到反爬拦截或 JS 重页面会降级用内置浏览器（IAB）渲染（相关历史报告 PM-012 `012-webfetch-websearch-antibot.md`）。

## 6. 数据管理、备份与隐私

### 数据与备份（设置 → 数据）
- 可更改数据存放位置、开启自动备份；
- **导出 / 导入**：按类别勾选导出——设置、服务商（注意分享导出文件前检查是否含密钥）、聊天记录、Prompt Apps、项目/工作区、MCP 服务器、自定义主题、记忆。导入走独立的事务校验逻辑（`server-go/internal/dataimport`、`dataexport`）。
- **记忆完整性注意**：历史上有过「备份文件里只有 100 条记忆」「合并失败后记忆被归档」的 bug（PM-505、PM-508），都已修复并加了回归测试；大量记忆用户备份前建议确认条数。

### 隐私（匿名统计与错误监控）
- Alma 的聊天与页面内容默认**只发往你自己配置的模型提供商**；本地优先，没有聊天内容上传到官方服务器的路径（除非你主动用 Cloud Sync 同步到你自己的 iCloud/文档目录，或开启团队频道主动提交内容）。
- 匿名使用统计（功能使用频率、模型名称等，不含聊天内容）可在 **设置 → 隐私** 关闭；桌面原生端已明确不接入 PostHog 前端追踪（见 `desktop-native/PARITY.md`）。
- 仓库 `.env.example` 里的 `SENTRY_DSN` / `VITE_PUBLIC_POSTHOG_KEY` 是构建期可选注入的环境变量，默认不配置则不上报。

## 相关页面
- [Node 后端与服务端](Server-Architecture.md) — provider 解析与模型请求管线源码位置
- [Skills 与 MCP](Skills-and-MCP.md) — 工具挑选与 ToolSearch 完整流程
