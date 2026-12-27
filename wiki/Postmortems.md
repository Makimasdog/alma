# Postmortem 文化与经典事故

`postmortem/` 是这个仓库最独特的资产之一：**600 多篇真实生产事故复盘**（从 `001` 排到 `610+` 号）。

项目的铁律（`CLAUDE.md` 置顶要求）：
> **在调查问题、修 bug 或开发新功能之前，先搜索 `postmortem/` 目录里相关的报告。** 里面记录了根因、出问题的代码模式和修复方式、以及预防措施。不要重蹈覆辙。

## 1. 为什么会有 600 多篇？从哪来？

这些报告有三个来源叠加：

1. **发版自动生成（早期主力）**：
   - GitHub Actions 工作流 `.github/workflows/postmortem-generate.yml` 监听每次 `v*` tag 推送；
   - 运行 `scripts/postmortem-generate.ts`：取出上一个 tag 到当前 tag 之间所有 commit message 带 `fix` 的提交（含 diff），按问题类别分组；
   - 调用 DeepSeek API（`DEEPSEEK_MODEL` 默认 `deepseek-v4-pro`）生成中文结构化报告（模板参考 `003`、`025`、`004` 等早期报告，包含事故概述表、时间线、根因、Commit 列表、经验教训）；
   - 自动用 `create-pull-request` 开分支 `postmortem/<tag>` 发 PR（label `documentation`, `automated`），然后 `gh pr merge --squash --auto` **自动合并**，无需人工审核。
2. **修 bug 随手写（近期主力）**：2026 年下半年起，大量 fix 和性能优化提交本身就是代码 + 一篇编号 postmortem 放在同一个 commit 里（例如 `5085b053f perf(server): ...` 与 `postmortem/610-a-word-in-a-line-was-reason-to-parse-it-whole.md`）。这类报告通常非常精炼、带实测数据表。
3. **重复编号现象**：目录里存在 **16 个重复数字前缀**（例如有 3 个 `011-*`，2 个 `012-*`，`411`、`467`、`501`、`504` 等都有重号）。原因是自动脚本按「现有最大前 3 位数字 +1」分配编号，而人工/多个 Agent 并行写报告时也会自己编号，两边撞号。此外编号超过 999 后自动脚本按字符串截前 3 位会出现碰撞风险。
   - `postmortem/README.md` 里的统计索引只更新到了 PM-001..026，**严重滞后，不要拿它当目录用**——直接按文件名关键词搜索或 `Grep` 搜内容最靠谱。

### 检索建议
- 按模块搜内容（最准）：在 `postmortem/` 下 `Grep` 关键词，如 `replaceAtSlot`、`activePath`、`float`、`herdr`、`WebRTC`、`Origin`。
- 报告文件名的 slug 非常直白（例如 `any-web-page-could-use-the-local-api`、`room-of-four-froze-the-server`），`ls postmortem | grep <关键词>` 常常一步定位。
- 报告的格式分三代：
  - **旧式自动生成**：`# Postmortem: ...` + `## 事故概述` 属性表（含 `**严重级别**` 行）；
  - **中期手写**：`# Postmortem: ...`（如 PM-364）+ 根因/回归分析；
  - **新式极简**（约 500 号以后）：`# 609: The squad stood still and nobody was told` 加一行日期/平台/报告者，然后 `## 现象` / `## 根因` / `## 修复` / `## 教训`（或英文 `What happened` / `Cause` / `Fix` / `Lesson`）。
  - 附带影响：`scripts/postmortem-check.ts` 用正则提取旧式表格里的 `**严重级别**` 和根因字段，对新式报告会提取不全（显示 Unknown）。
  - `postmortem-check.yml` 工作流（仅手动触发）用 LLM 对照 base..head 的提交检查是否重犯历史错误，`fail_on_issues=true` 时可让检查失败。

## 2. 不可不知的 8 个里程碑事故（已写进 CLAUDE.md 铁律）

这 8 个案例定义了 Alma 最核心的架构红线，**改相关代码前必读原文**：

### PM-011：`011-thread-state-snapshot-clobber.md` —— 线程消息被陈旧快照吞噬（P0）
- **现象**：新聊天第一轮回复流式结束后整条消失（刷新才回来）；在同一线程发第二条消息时，第一轮 user + assistant 全部消失（“二轮灭史”）。DB 里数据都在，纯粹是前端渲染状态丢了。
- **根因**：同一份线程消息有 **6 个互相竞争的事实来源**（组件 state、SWR cache、deltaAccumulator、activePathRef、乐观消息、服务端 DB），代码在多处做「无凭证的整体覆盖」，谁最后写谁赢。git 考古发现它由相隔数月的 3 个看似无害的 commit 分三次埋下：
  1. `bf2cda90` 引入 SWR 缓存整体同步到当前线程的 effect；
  2. `c1ef3b1c` 新聊天握手给缓存预热了「只有乐观 user 消息的冻结快照」，流式更新从不回写它；
  3. `0333eb8c` 每次生成开始/结束给 cache 打 `isGenerating` 补丁，换了快照对象引用，**每一轮生成都扣动覆盖扳机**。
- **根治方案**：引入 `threadStateLedger`（参考规范 `shared/lib/threadStateLedger.ts`）以及 CLAUDE.md 的 9 条规则：
  - 永不直接 `setCurrentThread(snapshot)`，必须走 `reconcileSnapshot(prev, snapshot, requestedAt)`（`requestedAt` 在请求发出前捕获）；缓存元数据走 `applyCacheMetadata()` 绝不碰消息数组；
  - **快照要删一条消息必须有证明**：id 已被 tombstone，或本次 fetch 是在该消息最后一次 live write **之后**才发起的；否则一律 merge-only；
  - 所有实时 WS 写入调 `markLiveWrite(messageId)`，删除/回滚调 `addTombstone(messageId)`；
  - `activePath` 由调和后的消息列表推导，绝不单独被快照覆盖；
  - 内置自愈守卫 **VanishGuard**：一旦触发就按新 P0 处理，不允许屏蔽守卫了事；
  - 路由入口的旧缓存只能提供元数据，不能当可提交历史（防 `prev=null` 绕过账本复活半截历史，规则 8）；
  - retry/edit 的路径截断、新消息插入、activePath 更新必须在**同一个 SQLite 事务**完成（规则 9，`replaceAtSlot`）。

### PM-012：`012-ambiguous-broadcast-semantics.md` —— 广播事件语义复用（P1）
- **现象**：点 Regenerate 出现「消息消失 → 闪回 → 数秒后才真消失」的三连闪，重新生成完全不可用。
- **根因**：是 3 个 bug 叠加——VanishGuard 在「旧版本移除、新版本未广播」的数秒窗口内误判把消息复活；第三方滚动库用同一参数反复调 ref 回调导致 setState 死循环；最关键的：**`stopGeneration` 在空闲线程上也广播 `thread_generating:false` 用来解锁卡住的停止按钮**，这帧「假完成」在 retry 开始后 ~50ms 到达，清掉了 retry 状态让旧消息闪回。
- **教训（不变量）**：
  - **广播事件禁止语义重载**：复位/同步型广播必须显式带 `reason: 'reset'`，客户端用 `isTurnTransition = reason !== 'reset'` 门控所有「回合完成」副作用（retry 状态清理、技能 pin 释放、占位清理等），绝不挂在裸的 `thread_generating:false` 上。

### PM-364：`364-sent-bubble-floats-in-twice.md` —— 发出的气泡浮入两次（P2，反复回归之王）
- **现象**：用户发一条消息，气泡在桌面端浮入（float-in）动画播完约半秒后，**又从下面浮上来一次**。作者自述「修过无数次，每次修完过几天就回来」。
- **根因**：**「要不要播入场动画」是在绘制时推断的，并且按裸 `message.id` 记住结果**：
  1. 发送时先插乐观气泡 `optimistic-<ms>`；
  2. 服务器落库后广播真实行 `message_added`，id 换成正式 UUID，ledger 按 `optimisticId` 匹配替换乐观气泡；
  3. 旧规则是「某个 id 第一次被画出来且创建时间在 4 秒内 → 播动画」，结果按 `m.id` 存——id 一变又被当成「第一次画」，动画重播，列表 key 变化还导致整行重建高度重测。
- **根治铁律（CLAUDE.md「Per-message UI identity」）**：
  1. **列表行 key 和每条消息的 UI 状态一律用发送身份**：`ledger.SendKey(m)`（取 `metadata.optimisticId`，没有才用 `id`）。iOS 用 `ChatMessage.sendKey` / `RowKeys`，Android 用 `RowKeys.of`——乐观气泡和替换它的服务器行**共享同一个 key**，高度、展开状态和动画状态全部延续。
  2. **入场动效必须由事件挣得（earned by an event），绝不在绘制时推断**：只有「本客户端刚发出」或「实时收到 `message_added`」才能播动画；一个消息首次被画出来时如果没有这些事件，直接锁定为静止（latch still）。桌面端对应 `mpNoteWrite` / `mpNoteArrival` / `mpEntryOf`。
  3. **CI 回归护栏**：`sent_float_once_test.go`（桌面）、`RowKeysTests.swift`（iOS）、`RowKeysTest.kt`（Android）。

### PM-019：`019-streaming-delta-performance.md` —— 流式 Delta 卡顿与丢失（P1）
- **现象**：回复不是平滑逐字出现，而是一块块跳跃（chunky streaming）；ACP 的增量更新完全不显示；Anthropic 工具参数不实时；Edit diff 视图显示旧内容；生成完成时整个组件重挂载闪烁。
- **教训**：流式数据通道和 DB 写入顺序必须严格区分「初始化累加器（`message_added`）」与「增量追加（delta）」；不能用 `isInActivePath` 之类的 UI 过滤条件去拦截底层流式 delta 传输；避免用全量 `message_sync` 顶替增量流。

### PM-448：`448-any-web-page-could-use-the-local-api.md` —— 任意网页调用本地 API（P0 安全漏洞）
- **现象**：Alma 监听 `127.0.0.1:23001` 时，浏览器里打开的**任何恶意网页**都能向它发 `POST /api/terminal/exec` 直接在你电脑上执行命令（开源前安全审计发现）。
- **根因**：开发者以为「只绑 127.0.0.1 就安全，能连上的都是本机程序」，但**浏览器本身就在本机**，它替每个网页发请求。三个口子同时存在：
  1. CORS 返回 `Access-Control-Allow-Origin: *`；
  2. WebSocket 握手不受 CORS 约束，接受任意来源；
  3. **DNS Rebinding（DNS 重绑定）**：恶意域名 TTL 过期后重新解析到 `127.0.0.1`，在浏览器眼里就变成同源请求。
  - 注意：只去掉 `ACAO: *` 没用——**简单 POST（无需 CORS 预检）照样会发出去并执行**，网页只是读不到响应而已！
- **修复**：请求进门第一道防线做 **Origin/Host 防护**（Node `electron/origin-guard.ts`，Go `server-go/internal/originguard`），不通过一律 **403**：
  - 有 `Origin`：必须与请求自身的地址同源（连别的本机端口也不行，因为 Artifact 预览网页就跑在别的本机端口上！）；
  - `Host`：必须是 IP、`localhost` 或公网 DNS 不可能分配的名字；
  - 无 `Origin` 但 `Sec-Fetch-Site` 表明来自外站：仅放行登录回调和音视频图片加载；
  - 浏览器扩展仅允许访问 `/api/browser-relay/config` 和 `/ws/browser-relay`；
  - 反代/自建网页用 `ALMA_ALLOWED_ORIGINS` 白名单显式放行。

### PM-415：`415-room-of-four-froze-the-server.md` —— 4 人 Bot 房间冻死整个服务器（P0）
- **现象**：往成员 ≥ 4 的 Bot 房间发一句话，`alma-server` 彻底无响应（连 `/api/health` 都不回），桌面和手机全部失联。
- **根因**：房间改成「全员同时思考」，一条消息并发唤醒所有 Bot。每个 Bot 第一件事调 `GetRoom` 读成员名单，代码在**游标（`rows`）还没关闭的循环里**对每个成员再调 `Registry.GetBot`（占第二个数据库连接）。而主库连接池上限只有 **4** 个连接，4 个 Bot 各占 1 个游标后，全员都在等第 5 个连接——**经典的数据库连接池自死锁**（甚至把健康检查也一起饿死）。
- **教训**：遍历 SQL 结果集时绝不能在持有游标/事务外连接时再去获取新连接查询；要么先把 id 列表读出来立刻 `rows.Close()`，再逐个查详情；要么用一条 `JOIN` 或 `IN (...)` 查询拿全；健康检查路由尽量轻量并独立于业务连接池饱和。

### PM-024：`024-memory-sqlite-vec.md` —— 记忆系统与 sqlite-vec 原生扩展加载失败（P1）
- **问题**：打包后应用加载不到 `sqlite-vec` 向量扩展，Memory 整个不可用；切换不同维度（如 1536 维换 3072 维）的 embedding 模型时向量表维度不匹配直接报错；首条消息不触发记忆提取。
- **教训**：
  - 原生扩展的路径解析要考虑打包布局（不能用开发环境的相对路径，包命名规范是 `darwin/arm64` 而不是 `macos/aarch64`）；
  - **更换 Embedding 模型必须触发向量表维度重建**，不能沿用旧表。

### PM-474：`474-five-days-of-chat-and-nothing-remembered.md` —— 聊了五天，记忆是空的（P1）
- **现象**：用户只用了一个自定义 OpenAI 兼容网关（没有配置 Tool Model 也没配 Embedding 模型），记忆开关是开的，聊了 5 天「关于你」一片空白，没有任何报错提示。
- **根因**：记忆流水线每一步遇到缺失都「安静地放弃」：
  1. 提取记忆时先要 embedding 向量 → 没配嵌入模型就写一行日志直接 return（**纯文本记忆也被连坐丢弃了**）；
  2. 没有 Tool Model → 自动检测只认识官方 provider，不看自定义 provider，也不拿当前对话模型兜底 → 不提取；
  3. 跳过的轮次依然被打上 `memoryExtracted` 标记 → 以后配好了模型也永远不会回头补提；
  4. 服务端返回的 `noEmbeddingModel` 提示在 Go 跑的分析路径上绕过了 Node 的提示读取器，UI 根本没弹出来。
- **教训**：降级要降级「手段」而不是「丢弃结果」（没向量可以先存文本）；失败/跳过的任务不要打上「已完成」标记；自动检测模型失败时要考虑回落到用户正在用的对话模型；用户功能静默失效数天比直接报错更糟，必须把原因透传到 UI。

## 3. 性能与体验类高频教训（从 350–610 号看趋势）

从近半年报告文件名和抽查内容看，这个仓库投入了大量精力治理**多端性能与资源泄漏**，共性模式包括：

- **「每次更新都重做整张列表」**：移动端（SwiftUI / Compose）和桌面端多次出现「一个 chat 收到一条 push，就把整个会话列表 / 所有打开页面 / 每行 Markdown 全量重建一遍」（如 PM-372/373/374/380/384/414/419/468）。
  - 教训：列表 diff 用稳定 key；row 级派生状态不要每次 composition/body 重算；把大字符串的解析/Markdown 布局缓存起来，不要放进每帧执行的 `body` 里。
- **「看不见的动画也在烧 GPU / 主线程」**：呼吸灯圆点（breathing dot）、thinking orb、角色呼吸立绘（`her face was drawn sixty times a second to breathe`，PM-525）、下雪特效（PM-527）在后台或不可见时仍 60/120fps 刷新屏幕（如 PM-429 `a spinner kept the gpu awake`、PM-431/432/433/525/527）。
  - 教训：装饰性动画在不可见/后台时暂停；状态指示能用低频定时器就不用每帧重绘。
- **「缓存缺失导致每 2 秒重读整个 transcript」**：PM-407（herdr poll 每 2 秒重读所有 Claude 会话文件）、PM-463（agy 日志每次从头读）、PM-607（每次启动读一个月快照）、PM-416（每次启动重读所有 Agent 聊天）、PM-408（每个聊天文件夹反复问 git）。
  - 教训：文件增量读取记录 offset/mtime/inode；跨进程元数据缓存要带正确的失效条件。
- **「大对象在主线程/单块解码」**：手机端在主线程读缓存/解码 1024px 图标/解码整张原图导致首帧卡顿或 OOM（PM-378/388/455/459/460/496）；超长代码块/长表格/长 diff 一次性全部构建布局（PM-493/516/517/567/574/579/595/601）。
  - 教训：图片下采样（thumbnail）+ 后台解码；大文本分块（chunked/block-based）懒布局。

## 4. 修改代码时怎么用 postmortem 防回归

1. 动手前在 `postmortem/` 里搜你要改的模块名、函数名或症状关键词；
2. 找到相关 P0/P1 报告，把里面的「预防措施 / 不变量」逐条对照你的实现检查一遍；
3. 修完 bug 后：
   - 补一个能复现该场景的测试（特别是 `shared/lib/threadStateLedger.test.ts` 或 `sent_float_once_test.go` 这类护栏测试）；
   - 按仓库惯例写一篇 `postmortem/<下一编号>-<简短英文slug>.md`，格式参考近期的 `610-...md`：现象 → 根因 → 修复 → 效果/验证 → 教训。
