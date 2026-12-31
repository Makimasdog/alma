# 共享契约（shared/）与端到端加密（E2E）协议

`shared/` 存放 Alma 后端与多个客户端（Go 桌面、WASM Web、iOS、Android）**共同遵守的数据契约、规则书和算法参考实现**。本页讲清 `shared/` 里有什么、多语言之间如何保证实现一致（黄金测试夹具），以及端到端加密协议的完整字节级细节。

## 1. `shared/` 目录清单

| 子目录/文件 | 内容 | 谁在用 |
| --- | --- | --- |
| **`lib/threadStateLedger.ts`**（482 行）+ `.test.ts`（788 行） | **线程消息对账「唯一规则书」参考实现**：`reconcileSnapshot`、`applyCacheMetadata`、`markLiveWrite`、`addTombstone`、`isGenuineEntryFetch`、`decideSnapshotApplication`、`findIllegitimatelyLostMessages` / `restoreLostMessages` 等。常量 `MAX_ENTRIES = 1000`、`PENDING_REPLACEMENT_TTL_MS = 5min` | TS 参考 + Vitest 测试表；Go 桌面（`internal/ledger`）、iOS、Android 各自手工移植同一规则（注意：**TS 里不含 `RowKeys`/`SendKey`**，`SendKey` 在各客户端 ledger 中实现，由 `CLAUDE.md` 铁律约束） |
| **`lib/relayE2E/`** | `crypto.ts`（密钥派生与 AEAD 流）、`session.ts`（E2ESession 握手状态机）、`frames.ts`（内帧编码与压缩）、`client.ts`（`RelayE2EClient` 单 socket 多路复用 HTTP/WS）及各自 `*.test.ts` | TS/Node/浏览器 WebCrypto 参考实现；Go、Swift、Kotlin 各自移植 |
| **`lib/herdr/`** | `prompt.ts`（从终端可见文本解析编号选项、`[✔]` 多选、光标与 Submit 位置）、`terminal.ts`（ANSI SGR 颜色、宽字符 CJK 字宽、终端软换行重排 reflow）、`taskCards.ts` | 最初由 iOS 的 `PendingPrompt` / `ANSIText` 移植到 TS 共享，再由 Go 桌面端 `internal/herdr` 移植回去（跨平台共用同一行为） |
| **`lib/references/`** | `core.ts`：**`alma://<kind>/<id>` 双链引用语法唯一来源**；`dateRange.ts`、`timeClues.ts`（解析「上周五」「下周三」等时间线索） | 后端生成引用、桌面输入框 `@` 引用解析 |
| `lib/remoteHandoff.ts` | 校验跨机 handoff 链接 `alma://connect?...e2e=1&k=<43位base64url>` | 项目/对话交接给另一台电脑 |
| 其他 `lib/*.ts` | `handoffApprovals.ts` / `handoffQuestions.ts`（工具审批与问题挂起结构）、`noOutputReply.ts`（模型空回复兜底判定）、`managedAgents.ts`、`messageReactions.ts`（emoji 表态）、`messageReply.ts`（回复引用）、`duplicateReply.ts`（重复回复检测）、`recoveryMessage.ts`（断点恢复文案）、`sidebarPins.ts`、`teamInvite.ts`、`teamMentions.ts`、`artifactParser.ts`（解析 AI 输出里的 Artifact 代码块）、`reasoningLevelSnap.ts`（推理档位吸附）、`autoCompactDefaults.ts`（自动压缩默认值）、`aihubmix.ts`、`provider-constants.ts` 等 | Node 后端、`server-go` 通过测试对拍或移植复用 |
| **`lib/__fixtures__/`** | 跨语言共享 JSON 测试夹具：`deltaAccumulator.cases.json`、`live-translate-chunks.json`（以及 `lib/noOutputReply.cases.json`） | **TS、Go、Swift、Kotlin 四方测试共同读取同一 JSON 文件对拍** |
| **`types/`** | `chat.ts`（407 行：`ChatMessage`、`ChatThreadWithMessages`、`ChatThreadMetadata`、`BroadcastMessage` 等）、`index.ts`（630 行：`AppSettings` 等）、`api.ts`（204 行）、`mcp.ts`（217 行）、`artifact.ts`、`auto-update.ts`、`prompt.ts` | TypeScript 类型契约（Go 桌面 `internal/api/types.go` 手工镜像，未解释的字段保留 `Extra`/`Raw`） |
| **`themes/base46/themes.json`** | 74 个 Base46 配色主题（catppuccin、aquarium、tokyo-night 等） | 主题系统 |
| **`locales/`** | **`en.json`、`zh.json`、`ja.json`、`ru.json` 共 4 种语言**（每个约 420–620KB） | 后端与桌面 `internal/i18n`（经 `sync-locales.sh` 同步后 `go:embed`，有测试检查一致）；**iOS/Android 不直接读它**（iOS 用 `.strings`，Android 拷 iOS 的 `.strings`；推送文案只用 `en`/`zh`/`ja`） |
| `components/generative-ui/assemble-document.ts` | 生成式 UI（GenUI）Widget 卡片拼装完整 HTML shell/full 文档（morphdom 流式 diff + 主题 CSS 变量） | Widget 渲染 iframe |

## 2. 多语言实现如何保持一致（没有代码生成，靠夹具对拍）

仓库**不使用 protobuf 或代码生成器**给 Swift/Kotlin/Go 生成代码，而是采用「**TS 写参考实现和测试用例 → 各语言手写移植 → 共享 JSON 夹具 / 固定字节向量对拍**」的模式：

### 2.1 共享 JSON 夹具对拍（一个 JSON 喂四端测试）
| 夹具文件 | 读取它的各端测试 |
| --- | --- |
| `shared/lib/__fixtures__/deltaAccumulator.cases.json` | Android `chat/DeltaContractTest.kt`、iOS `AlmaTests/DeltaContractTests.swift`、桌面 Go `internal/api/delta_contract_test.go` 以及 TS 测试 |
| `shared/lib/__fixtures__/live-translate-chunks.json` | Android `LiveTranslateTest.kt`、iOS `LiveTranslateTests.swift`、Go 桌面 `internal/livetr/chunks_test.go`（保证各端切块一致，服务端才能按文本块缓存译文） |
| `shared/lib/noOutputReply.cases.json` | TS `noOutputReply.test.ts`、Go 服务端 `internal/nooutput/nooutput_test.go`、桌面 `internal/app/n4_silent_test.go`、iOS `SilentReplyTests.swift`、Android `SilentReplyTest.kt` **五方共读** |

### 2.2 ThreadLedger 与 RowKeys 的行为对拍
各端 `ThreadLedger` 是各自手写的，靠：
- 规范测试集 `shared/lib/threadStateLedger.test.ts`（Vitest 直接跑，CI 必绿）；
- 各语言各自的场景测试：`desktop-native/internal/ledger` 移植测试表；iOS `ThreadLedgerOrderTests.swift`、`RowKeysTests.swift`；Android `ThreadLedgerEmptySlotTest.kt`、`ThreadFetchRaceTest.kt`、`ThreadResyncWindowTest.kt`、`RowKeysTest.kt`。CI 工作流 `tests.yml` 专门设了 fences job 跑桌面 ledger 与 Android 关键测试。

### 2.3 E2E 加密的「字节级一致」向量测试
E2E 加密要求手机加密的一个字节，Go/Node 桌面解出来必须分毫不差（反之亦然），所以测试直接锁定**具体十六进制字节**：
- iOS `InnerFrameTests.swift` 头部注释明确写着：「The hex vectors are what the Mac's encoder (`shared/lib/relayE2E/frames.ts`) emits; `frames.test.ts` pins the same bytes」——即 TS 测试和 Swift 测试硬编码了**同一组十六进制密文/内帧向量**；
- 异步并发封包保序测试：TS `session.test.ts`、iOS `AeadStreamOrderTests.swift`、Android `AeadStreamOrderTest.kt` 验证多 goroutine/Task 同时 `seal` 时帧计数器与线上发送顺序严格一致；
- 跨进程黑盒脚本：`scripts/relay-e2e.mjs`（走真实中继隧道收发 HTTP/WS）、`scripts/relay-e2e-crypto.mjs`（**断言中继日志里只有密文，看不到明文内容**）、`scripts/relay-auth-e2e.mjs`（用 `wrangler dev` 起本地 Worker，设置 `RELAY_TOKEN_SECRET` 测试有效、过期、错 audience、错密钥等 token 情况）。

---

## 3. 端到端加密（E2E）协议详解

> **先纠正常见猜测**：Alma 的 E2E **不是 Curve25519/X25519/NaCl**，而是基于各平台原生 WebCrypto/CryptoKit/JCA/Go crypto 标准库都支持的 **NIST P-256 ECDH + HKDF-SHA256 + AES-256-GCM**。协议标签为 **`alma-relay-e2e/v1`**。

参考规范源码：`shared/lib/relayE2E/crypto.ts`、`session.ts`、`frames.ts`、`client.ts`。

### 3.1 为什么用 ECDH 临时密钥还要加配对码？
只做 ECDH 的话，公网中间的 Relay 可以执行**中间人攻击（MITM）**：分别跟手机和电脑换自己的公钥，两端各建一条密道，Relay 在中间解密再转发。
Alma 的防 MITM 手段是：**把配对码（connect code，256 bit 高熵随机串）作为 HKDF 的 salt 混入密钥派生**，并把「你是谁」绑定在完整握手摘要里——只有真的通过扫码拿到了同一个 `connectCode` 的两台设备才能派生出相同的会话密钥；Relay 不知道 `connectCode`，派生不出会话密钥，也无法伪造确认标签（confirmation tag）。

### 3.2 密钥派生（`deriveSessionKeys`，`crypto.ts`）
参数：本端临时 ECDH 私钥、对端临时 ECDH 公钥 `peerPublicKeyRaw`、配对码 `code`、双方公钥 `initiatorPublicKeyRaw`/`responderPublicKeyRaw`、双方随机数 `initiatorNonce`/`responderNonce`（各 16 字节）。

1. **ECDH 共享秘密**：`dh = ECDH_P256(priv, peerPub)`（256 bit），导入为 HKDF 的 IKM（`dhKey`）。
2. **握手摘要（transcript）防篡改**：
   ```
   transcriptHash = SHA256( "alma-relay-e2e/v1" || epk_initiator || epk_responder || nonce_initiator || nonce_responder )
   ```
   把双方公钥顺序和双方随机 nonce 全部哈希进去——任何中间人替换或拼接握手消息都会导致 transcript 哈希不一致。
3. **HKDF-SHA256 派生 4 把 256-bit 密钥**（`salt = utf8(connectCode)`）：
   | 标签 info | 用途 |
   | --- | --- |
   | `c2s|transcriptHash` | **client → server** 方向加密密钥（手机/发起方 → 电脑/响应方） |
   | `s2c|transcriptHash` | **server → client** 方向加密密钥（电脑 → 手机） |
   | `confirm-r|transcriptHash` | **响应方密钥确认标签**（`cr`，证明电脑确实算出了正确密钥） |
   | `confirm-i|transcriptHash` | **发起方密钥确认标签**（`ci`，证明手机确实算出了正确密钥） |

   收发使用**两把不同的 AES 密钥**（`c2s` 与 `s2c`），彻底避免双向 nonce 重用风险。

### 3.3 握手三步流程（`session.ts`，`E2ESession`）
角色：`initiator`（发起方，通常是手机）与 `responder`（响应方，通常是桌面）。握手帧为明文 JSON 文本帧，协商能力标志位：

![E2E 握手三步与加密帧流程](assets/flow-e2e-handshake.png)

> 图：E2E 三步握手（hi → hi+cr → ok+ci）与确认失败分支、双向 AEAD 通道帧结构（可编辑矢量原图：[E2E 握手三步与加密帧流程 SVG](assets/flow-e2e-handshake.svg)）。

1. **发起方 → 响应方**：
   ```json
   { "t": "hi", "epk": "<base64url 65字节未压缩 P-256 公钥>", "n": "<16字节 nonce base64>", "bin": 1, "sb": 1, "rw": 1, "gz": 1, "so": 1 }
   ```
2. **响应方 → 发起方**：
   ```json
   { "t": "hi", "epk": "<响应方临时公钥>", "n": "<响应方16字节 nonce>", "cr": "<confirm-r 标签>", ...能力位 }
   ```
3. **发起方校验 `cr`**（使用常量时间比较 `timingSafeEqual` 防止时序侧信道）：
   - 若 `cr` 不匹配（密码/配对码不一致或存在 MITM），发 `{ "t": "err", "message": ... }` 终止握手；
   - 若匹配，发送 `{ "t": "ok", "ci": "<confirm-i 标签>" }`，响应方也校验 `ci` 后双方正式建立双向 `AeadStream`。

**能力协商字段（在 `hi` 中可选协商，握手后生效）**：
- `bin`：二进制内帧格式（省 base64 膨胀，适合大 payload / 图片）；
- `sb`：流式请求体（大文件上传分块边发边加密，不用先全读进内存）；
- `rw`：响应窗口（接收方可以给响应端发接收窗口更新 `hrack`，做流控背压）；
- `gz`：对 `wmsg` 文本内帧启用 raw-deflate 压缩；
- `so`：严格顺序模式，配合 `sync` / `synced` 消息在短暂断线后恢复漏掉的帧序号（strict order + resync）。

### 3.4 AEAD 加密帧格式与防重放（`AeadStream`）
- **算法**：AES-256-GCM（128 bit 认证标签，即 16 字节 tag）。
- **Nonce 构造（12 字节）**：前 **4 字节固定为 `0`**，后 **8 字节为严格递增的无符号计数器（大端 u64）**，从 `0` 开始每次 `seal` 加 1。因为同一方向的密钥只用一次握手周期且 nonce 绝不复用，所以 GCM 安全性成立。
- **单帧字节布局**：
  ```
  nonce (12 bytes) || ciphertext (变长) || GCM tag (16 bytes)
  ```
  最小合法帧长 `12 + 16 = 28` 字节，不足直接抛错。
- **发送顺序保证**：调用方（`E2ESession` 内部把 `seal` 操作串进 Promise 链）**必须按加密顺序发送帧**——因为 nonce 就是序号，重排发送虽然能解密但会被重放窗口当迟到帧处理。这就是测试里专门测 `AeadStreamOrder` 的原因。
- **滑动防重放窗口（`ReplayWindow`）**：接收方维护一个类似 DTLS/IPsec 的位图滑动窗口，窗口大小 **`REPLAY_WINDOW = 1024`**（允许乱序到达最远落后最新包 1024 个序号以内的包）：
  - 已经接收过的序号，或者太老落在窗口之外的序号 → `open()` 返回 **`null`**，**静默丢弃该帧而不断开连接**（注释里写得很妙：如果因为收到重放包就断开会话，等于把「一键掐断连接」的 kill switch 白送给中间的 Relay）。

### 3.5 Routing Token 与「换配对码证明」（保护元数据）
在 Relay 的 URL 路径里，电脑并不直接暴露 `connectCode`，而是用一个可公开计算的派生值：

- **Routing Token（`deriveRoutingToken(code)`）**：
  ```
  HKDF(ikm = utf8(connectCode), salt = "alma-relay-e2e/v1/routing", info = "", 输出 128 bit)
  → base64url
  ```
  Relay 用它来找该电脑对应的隧道 Durable Object（如 `/c/<routingToken>/__alma_e2e__`），但它**无法反推出 `connectCode`**。
- **配对替换证明（`pairingReplacedProof(code, initiatorNonce)`）**：
  当电脑重新生成了配对码后，旧手机还在用旧配对码连接，桌面返回 `pairing-replaced` 告诉旧手机「配对码已换，请重新扫码」。为了防止恶意中继伪造这个消息**骗手机放弃当前正常连接**，桌面必须附上一个只有**持有旧配对码的人**才能算出的证明：
  ```
  HMAC-SHA256(key = utf8(旧 connectCode), message = "alma-pairing-replaced" || 发起方本次握手的随机 nonce)
  ```
  绑定了发起方的最新 nonce，所以旧证明也不能被 Relay 录下来重放。

## 4. 内帧编码与「单条 WebSocket 复用一切」（`frames.ts` 与 `client.ts`）

E2E 通道在 Relay 或 LAN 上建立的通常只是**一条 WebSocket 连接**（如 `/__alma_e2e__`），但 Alma 客户端需要并发发几十个 HTTP API 请求和多条 `/ws/threads`、`/ws/herdr` 等 WebSocket——它们全部在这条加密 socket 里多路复用。

### 外层协议帧类型（中继转发层）
无论 E2E 内层是什么，Relay 转发的外层帧使用紧凑短代码（TS `mobile-relay-client.ts` 与 Go `mobilerelay` 定义）：
- HTTP 请求/响应：`hreq`（请求头与元信息）、`hres`（响应头）、`hchunk`（响应体分块）、`hend`（结束）、`hcancel`（取消请求）、`herr`（错误）；
- 流式请求体：`hbody`、`hreqend`、`hack`（请求体确认）；响应窗口流控 `hrack`；
- WebSocket 隧道：`wopen`（请求开子 socket）、`wopened`（确认打开）、`wmsg`（子 socket 消息帧）、`wclose`（关闭）、`werr`（错误）；
- 推送代发：`push`（桌面 → Relay 推 APNs/FCM）、`pushed`（Relay → 桌面回执）。

当开启 `e2eEncryption: true` 时，桌面注册中继用 `deriveRoutingToken(code)` 作为 tokenHash，并且**拒绝处理 Relay 下发的明文 `hreq` 请求**（直接回 403 `E2E_ONLY_MESSAGE`）——防止降级攻击。

### E2E 内层帧编码（`encodeInnerFrame` / `decodeInnerFrame`）
内层帧装在 AEAD 加密后的 payload 里，支持两种编码：
1. **纯 JSON 编码**：非二进制消息直接 JSON 序列化（二进制字段 `b` 以 base64 字符串内嵌）；
2. **二进制编码**：以 `0x00` 字节开头，格式为：
   ```
   0x00 || u32 BE headerLen || header JSON (UTF-8) || raw payload bytes
   ```
   - header JSON 里 `"$"` 字段标识帧类型（`"b"` 二进制 / `"s"` 字符串等）；
   - 压缩标记 `"z": 1` 表示 payload 被压缩过（仅在 payload ≥1024 字节且压缩后至少节省 64 字节时才值得压；**JPEG 图片帧前缀 `{"type":"frame",` 直接跳过压缩**，因为 JPEG 已经压缩过了）；
   - 解压设有 **64MB 上限**防 zip bomb 内存攻击。

### 客户端 `RelayE2EClient`（`shared/lib/relayE2E/client.ts`）
这个类对上层应用暴露标准接口，屏蔽底层只有一条加密 socket 的事实：
- `fetch(url, init)`：返回标准的 `fetch` `Response` 对象（body 是 `ReadableStream`，支持流式读取 SSE 聊天 delta）；
- `openWebSocket(path)`：返回一个符合 WebSocket 接口的 shim 对象（通过 `wopen`/`wmsg`/`wclose` 隧道帧与远端真实 `/ws/...` 通信）；
- 支持传入 `directUrl`（如局域网 `ws://192.168.x.x:23019/__alma_e2e__`），连上后**同样走 `E2ESession` 握手**——即便你连错了同一 Wi-Fi 下别人的电脑，没有配对码也过不了 `cr`/`ci` 校验，直接握手失败回退中继。

## 5. 各语言 E2E 实现位置对照表

| 端 | 语言 / 文件位置 | 角色与说明 |
| --- | --- | --- |
| TS 参考实现 | `shared/lib/relayE2E/{crypto,session,frames,client}.ts` | WebCrypto 实现，Node 22 与浏览器通用 |
| 桌面响应方（手机连电脑） | Node：`electron/relay-e2e-responder.ts`（664 行）<br>Go：`server-go/internal/relaye2e/{crypto,session,frames}.go` + `server-go/internal/mobilerelay/responder.go` | 当 responder 解密内层 HTTP/WS 请求后，转发给本机 `127.0.0.1` 本地 API；处理大响应分块（`CHUNK_SIZE = 32KB`）、`x-alma-gzip`/`x-alma-etag`、`/__alma_lan__` 候选地址内联应答 |
| 电脑主动连中继出站隧道 | Node：`electron/mobile-relay-client.ts`（1211 行）<br>Go：`server-go/internal/mobilerelay/{client,mobilerelay,runtime,tunnel,responder}.go` | 主动出站连 `/agent?th=...` 注册隧道（协议 proto 3），收发外层 `hreq`/`wmsg`/`push` 帧并交给 responder 解密处理（设 `ALMA_GO_MOBILE_RELAY_URL` 时隧道由 Go 接管） |
| 手机发起方 | iOS：`ios-native/Alma/Relay/{RelayCrypto,RelayTunnel,InnerFrame,LanDirect,RTCDirect}.swift`<br>Android：`android-native/.../relay/{RelayCrypto,RelayTunnel,InnerFrame,LanDirect,RtcLink,WsLink}.kt` | `initiator` 角色；`RelayTunnel` 是 actor（Swift）/ 单并发 actor（Kotlin）管理单加密 socket 多路复用、心跳、路径平滑切换与重连；Crypto 分别用 CryptoKit 与 JCA（Java Crypto） |
| 电脑连另一台电脑 | `electron/herdr-remote/tunnel.ts`（Node `HostTunnel`）<br>桌面 Go：`desktop-native/internal/herdr/remote_{e2e,client,tunnel,proxy}.go` | 复用同一套 `RelayE2EClient` 协议连接对方的配对码；本机暴露 `/api/herdr-remote/<随机 token>/<host>/...` 回环代理 |

## 相关页面
- [移动端与远程访问](Mobile-and-Remote.md) — 连接策略、推送架构与手机工程结构
- [Postmortems](Postmortems.md) — PM-011 消息账本事故的详细复盘
