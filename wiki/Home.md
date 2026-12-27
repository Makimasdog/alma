# Alma 项目 Wiki

> 本 Wiki 基于 **Alma 当前源码（`package.json` version `0.4.3096` 附近）** 整理，面向想**读懂架构、二次开发、贡献代码或深度使用** Alma 的开发者与进阶用户。
> 用户向入门文档也可以查看仓库自带的官方文档源 `website/docs-src/zh/`（对应线上 `https://alma.now/docs/zh/`）。

## Alma 一句话介绍

**Alma 是一个本地优先、记忆优先的跨平台 AI Agent 平台**，同时是 **[herdr](https://herdr.dev) 编程智能体管理器的全平台图形客户端**——把 Claude Code、Codex、pi 等跑在终端里的编程 Agent 变成干净、能在桌面和手机远程回复的聊天，并支持多智能体军团、看板和自动化协作。

## 最重要的 4 个架构认知（先读这 4 条再动手）

1. **所有 UI 都是 Go + MyGo（`desktop-native/`），React/Electron UI 已删除**：
   桌面 App 是原生 GPU 绘制应用；浏览器 Web UI 是**同一个 Go 程序编译成 WebAssembly（`GOOS=js GOARCH=wasm`）**，不是另一套 React 前端。`electron/main.ts` / `preload.ts` 是死代码。
2. **默认服务端是「Go 在前 + Node 在后」的绞杀者（Strangler）混合架构**：
   `server-go/cmd/alma-server` 占对外端口（默认 `23001`），自己服务 220+ 个 Go 内部包的路由；未移植的请求反代给它拉起的 `bin/server.mjs`（源码在 `electron/`）。Go 和 Node 共享同一个 SQLite WAL 数据库。
3. **Skill-first（技能优先）架构**：
   不轻易新增内置工具，新能力做成 `SKILL.md` 技能，通过 `Bash` 调用 `bin/alma` CLI 或 MCP / 插件扩展。自动模式下由「工具模型（Tool Model）」在 2 秒内挑选工具与技能，选不中的靠 `ToolSearch` 对话中动态加载。
4. **消息一致性与 UI 身份有铁律（来自 600+ 篇 Postmortem 血泪教训）**：
   快照绝不允许无凭证覆盖实时消息（Thread State Ledger，`reconcileSnapshot`）；消息列表 key 与动画状态用 `SendKey`（`optimisticId`）而非裸 id；`reason: 'reset'` 广播不触发回合完成副作用。改相关代码前必看 [Postmortems](Postmortems.md) 和 [贡献规范](Contributing-and-Governance.md)。

## Wiki 目录导航

### 一、总览与快速上手
| 页面 | 内容 |
| --- | --- |
| [Overview](Overview.md) | Alma 的双重定位、系统全景架构图、完整仓库目录地图、技术栈清单、数据存放位置 |
| [Contributing-and-Governance](Contributing-and-Governance.md) | CLAUDE.md / AGENTS.md 规则详解、P0 消息规则、数据库迁移真实现状、PR 规范与报告者署名 |
| [Build-Test-Release](Build-Test-Release.md) | 环境要求、构建脚本与产物、Headless 服务端与 TUI、5 套测试体系、CI 4 个 job、发版流程与独立核对、官网部署 |

### 二、后端架构（Go + Node 混合）
| 页面 | 内容 |
| --- | --- |
| [Server-Go-Architecture](Server-Go-Architecture.md) | `server-go` 绞杀者架构、路由与 `ErrDefer` 退回、Lazy Node 懒启动、Go↔Node 双向桥、SQLite WAL 协调、Go 版 AI SDK 与黑盒契约测试 |
| [Server-Architecture](Server-Architecture.md) | `electron/server.ts` 组织方式、安全模型（Origin/Host/幂等/设备头）、SQLite 表与迁移、消息树 `slot_id`/`activePath`/`savedTails`、流式生成端到端流程、模型工厂、WS 与 REST 全表 |
| [Agent-Tools-and-Memory](Agent-Tools-and-Memory.md) | 工具动态激活（ToolSearch 与宽容补激活）、Bash 三道风险检查与审批卡、子代理步数预算、PTC `run_script` 沙箱、Goal 与 Loop、Shell 钩子 `hooks.json`、语义记忆与睡眠整理、Crystal |
| [Skills-and-MCP](Skills-and-MCP.md) | 技能 Frontmatter、加载目录与精确优先级（源码核实：内置技能与 pin 规则）、手动/自动触发、56 个内置技能分类清单、MCP 传输/OAuth/命名清洗 |
| [Plugin-Development](Plugin-Development.md) | 插件安全模型（无沙箱跑在 Node）、Bun 即时编译与缓存、18 个源码权威 Hook 列表、盲审隔离规则、UI API（HTML Panel 与原生桥）及官方设计文档差异避坑 |
| [Browser-Automation](Browser-Automation.md) | 内置浏览器 IAB vs Chrome 扩展中继、Manifest V3 权限、标签页组隔离原则、商店版构建、回执机制与 `alma browser` CLI |

### 三、herdr、ACP 与多智能体协作
| 页面 | 内容 |
| --- | --- |
| [Herdr-Integration](Herdr-Integration.md) | herdr 与 Herdr Core 两代 socket、10 种支持的编程 Agent、启动流程、三层状态来源（transcript 解析 / 屏幕抓取 TUI 检测）、多电脑隧道与额度 |
| [ACP-Integration](ACP-Integration.md) | `type: 'acp'` Provider 与 herdr 的区别、内置 ACP Agent 预设、Session 生命周期与空闲回收、权限/问答桥接、上下文重放预算与自动压缩、子代理 transcript 补齐 |
| [Multi-Agent-Orchestration](Multi-Agent-Orchestration.md) | 一张表分清 **Lead / Board / Legion / Swarm / Team / Personal Agent** 定位，各机制完整规则、军衔与队形、预算与冲突管理，外加 Poppy、Magpie、官方客服 Support |
| [Bots-and-Channels](Bots-and-Channels.md) | Telegram / Discord / 飞书（lark-cli 扫码）/ 微信 / Raft / Email 桥接原理、渠道映射与 Go 脑模式、持久化个人 Bots 与 Rooms |

### 四、客户端、移动端与共享协议
| 页面 | 内容 |
| --- | --- |
| [Desktop-Native-App](Desktop-Native-App.md) | `main.go` 启动全链路、`sidecar` 孤儿清理/端口选择/监督、MyGo 编程模型与补丁、UI 线程模型与 `internal/app` 文件前缀字典、WASM 构建托管、`almapack` 打包、Electron 接管与 `nupdate` 更新器、测试器 `ui.NewTester` |
| [Mobile-and-Remote](Mobile-and-Remote.md) | 四种连接路径（LAN / Tailnet / WebRTC P2P / Relay）与路由选择、配对二维码与设备吊销、推送架构（密钥只在 Relay、iOS Live Activity、Android FCM 与保活服务）、iOS / Android 工程结构、SSH 远程 |
| [Shared-Contracts](Shared-Contracts.md) | `shared/` 目录清单、跨语言共享夹具与字节向量测试、E2E 加密完整规范（P-256 ECDH + HKDF-SHA256 + AES-256-GCM、防重放窗口、内帧压缩编码、多路复用） |
| [Native-Tools](Native-Tools.md) | macOS 原生助手（`caltool`、`haptictool`、`simtool`、`computer-use`）、Windows 安全桌面、Activity Recorder / Rearview、系统权限与 `eval/` 容器基准评测 |

### 五、用户进阶与历史经验
| 页面 | 内容 |
| --- | --- |
| [User-Guide-Features](User-Guide-Features.md) | 聊天/分支、推理强度、Prompts vs Prompt Apps、Artifacts、工作区、定时任务、记忆使用要点、快捷键大全、主题与界面 |
| [Providers-and-Settings](Providers-and-Settings.md) | 支持的 Provider 类型全集（含 Claude 订阅、Copilot、Kimi/智谱 Coding 套餐、Magpie）、工具模型硬超时与推荐、推理档位与代理设置、数据备份与隐私 |
| [Postmortems](Postmortems.md) | 为什么有 600+ 篇复盘、自动生成为何撞号、**8 个里程碑级 P0/P1/P2 事故深度解析**（PM-011 消息消失、PM-012 歧义广播、PM-364 气泡浮入两次、PM-448 网页调本地 API、PM-415 连接池死锁、PM-024 sqlite-vec、PM-474 记忆静默失效、PM-019 流式 delta）与性能通病模式 |

## 推荐阅读路径

- **第一次接触 Alma，只想跑起来用一用**：
[  [User-Guide-Features](User-Guide-Features.md)[ → [Providers-and-Settings](Providers-and-Settings.md)[ → [Herdr-Integration](Herdr-Integration.md)
- **想给 Alma 改功能或修 bug（包括让 AI Agent 帮你改）**：
[  [Overview](Overview.md)[ → [Contributing-and-Governance](Contributing-and-Governance.md)[ → 找到对应模块页 → **在 `postmortem/` 搜相关报告** → [Build-Test-Release](Build-Test-Release.md) 跑测试
- **想给 Alma 写扩展（不改编译主体）**：
[  优先 [Skills-and-MCP](Skills-and-MCP.md)[（写一个 `SKILL.md` 最轻、跨平台）→ 需要工具/Provider/钩子用 [Plugin-Development](Plugin-Development.md)
- **想搞懂「为什么桌面是 Go、后端又是 Go 又是 Node」**：
[  [Desktop-Native-App](Desktop-Native-App.md)[（sidecar 部分）→ [Server-Go-Architecture](Server-Go-Architecture.md)[ → [Server-Architecture](Server-Architecture.md)

## 说明与版权

- 本 Wiki 中所有文件路径均相对仓库根目录；涉及外部仓库（`yetone/alma-releases`、`yetone/alma-plugins`、`yetone/alma-relay`）的内容以各仓库最新发布为准。
- Alma 源码采用 **MIT License**；内嵌第三方组件（如 vendored MyGo）保留其各自许可证（见 `desktop-native/THIRD_PARTY_NOTICES.md`）。
