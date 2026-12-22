# Muse × QQ 机器人 Webhook 接入实战：Cloudflare Pages + D1 部署手册

> 把 Muse 云端 Agent 接到 QQ 的完整复盘：最终可用架构、所需账号与变量、逐步配置、真实踩过的坑、验证方法和运维注意事项。
>
> 记录时间：2026-12-22（Asia/Shanghai）。平台 UI、免费额度、域名可达性都会变化，本文是个人实战记录，不是任何平台的官方文档。文中的密钥、账号、OpenID、子域名全部已脱敏，请全部替换成你自己的值。

## 目录

- [1. 最终成果](#1-最终成果)
- [2. 最终架构](#2-最终架构)
- [3. 需要准备哪些账号和项目](#3-需要准备哪些账号和项目)
- [4. 完整部署过程](#4-完整部署过程)
- [5. 中转接口约定](#5-中转接口约定)
- [6. 踩过的坑与注意事项](#6-踩过的坑与注意事项)
- [7. 排障速查表](#7-排障速查表)
- [8. 定时轮询与额度](#8-定时轮询与额度)
- [9. 验收记录](#9-验收记录)
- [10. 安全清单与上线后维护](#10-安全清单与上线后维护)
- [11. 参考项目（来自前期调研会话）](#11-参考项目来自前期调研会话)

---

## 1. 最终成果

最终跑通的链路：

- QQ 开放平台的机器人接入方式为 **Webhook**；
- 公网入口是 **Cloudflare Pages** 的 `https://<project-name>.pages.dev/webhook`；
- 消息队列是 **Cloudflare D1**，入队接口由同账号下的内部 **Cloudflare Worker** 提供；
- 回复不再依赖旧的本地 WebSocket 守护进程，而是由 Pages 上的 `/send` 调用 **QQ 开放平台 HTTP API**；
- Muse 云端 Agent 通过定时任务轮询队列、生成回复、写回 QQ；
- **网页关闭后仍可收消息并自动回复**，代价是回复延迟取决于轮询间隔。

实测（关掉全部 Muse 网页标签后）：

| 事件 | 时间 |
|---|---|
| 关闭 Muse 网页 | 15:38 |
| QQ 客户端发出测试消息 | 15:46:17 |
| Muse 生成并发出回复 | 15:47:02 |
| QQ 窗口实际看到回复 | 15:47:12 |

即：网页关闭状态，发出到收到约 **45 秒**，正好赶上一次定时轮询。

适合的场景：想用 QQ 当个人 AI 助手的入口，要求有连续记忆、能接活，并且关掉电脑网页后仍能收消息。轮询有分钟级延迟，不适合要求秒回的高并发客服。

---

## 2. 最终架构

```mermaid
flowchart LR
    U[QQ 用户] -->|私聊消息| QP[QQ 开放平台]
    QP -->|Webhook POST /webhook<br/>Ed25519 签名| PG[Cloudflare Pages Function<br/>your-project.pages.dev]
    PG -->|验签、解析事件<br/>带 QUEUE_TOKEN| WK[内部 Cloudflare Worker<br/>/enqueue]
    WK --> DB[(Cloudflare D1<br/>消息队列)]
    PG -.->|D1 绑定 DB，用于查询/诊断| DB
    MT[Muse 定时任务<br/>网页关闭后的兜底] -->|领取待处理消息| DB
    MT -->|生成回复| PG
    PG -->|/send 鉴权后<br/>AppID + AppSecret 换 token| QAPI[QQ 开放平台 HTTP API]
    QAPI --> U
    MW[网页在线时的本地快速监听<br/>约每 5 秒轻量检查] --> DB
```

### 组件职责

| 组件 | 作用 | 备注 |
|---|---|---|
| QQ 客户端 | 用户发消息、收回复 | 测试账号需在机器人可用范围内 |
| QQ 开放平台机器人 | 事件来源、消息出口 | 需要 AppID + AppSecret；接入方式选 Webhook |
| Cloudflare Pages 项目 | 公网 HTTPS 入口、验签、回复出口 | 域名 `*.pages.dev`；本项目实测可被 QQ 回调 |
| Cloudflare Worker | 内部入队 API | 保留 `QUEUE_TOKEN`；不是给 QQ 回调的公网入口 |
| Cloudflare D1 | 持久化消息队列 | 绑定变量名示例 `DB`，数据库名示例 `qq-bridge-queue` |
| Muse 云端 Agent | 读队列、理解上下文、生成回复、调用 `/send` | 专用侧聊保持记忆连续 |
| Muse 定时任务 | 网页关闭时唤醒 Agent 轮询 | 有每日运行次数上限，见第 8 节 |

> 不要把旧的 `*.workers.dev` 当作 QQ 回调入口，也不要把已经废弃的 Vercel 入口当生产入口。最终被 QQ 平台接受的是 Pages 域名。

---

## 3. 需要准备哪些账号和项目

### 3.1 账号与服务

| 项目 | 是否最终必需 | 用途 | 成本/条件（实测时） |
|---|---|---|---|
| QQ 开放平台开发者账号 + 机器人 | 必需 | 提供 AppID/AppSecret、私聊事件、发消息 API | 免费；个人主体可能显示“未认证”，能力受限，见坑点 |
| 一个可登录的 QQ 测试号 | 必需 | 给机器人发消息、接收回复 | 需加入开发体验用户或处于可用范围 |
| Cloudflare 账号 | 必需 | Pages + Worker + D1 | 免费套餐足够个人使用，无需绑卡 |
| Muse 账号及可用网络 | 必需 | 运行云端 Agent、建侧聊、设定时任务 | 中国大陆访问可能需要代理；云端执行不需要你的本地代理 |
| GitHub 账号 | 仅本文发布/登录用 | 代码托管；部分平台的 OAuth 登录 | 最终链路不依赖 GitHub |
| 自定义域名 | 不需要 | — | 我们最后用 `*.pages.dev` 成功，无需买域名 |
| 支付卡 | 不需要 | — | 我们走的路线全程未绑卡 |

### 3.2 最终保留的 Cloudflare 资源

示例名称可按自己喜好改，但要保证变量引用一致。

| 类型 | 示例名称 | 说明 |
|---|---|---|
| D1 数据库 | `qq-bridge-queue` | 存待处理消息、状态、诊断记录 |
| Worker | `qq-bridge-relay` | 内部入队端点 `/enqueue`，绑定上面的 D1 |
| Pages 项目 | `qq-bridge-relay` | 公网 `/webhook`、`/health`、`/send`；绑定 D1 与下列变量 |

### 3.3 Pages 生产环境变量

在 Cloudflare Dashboard → Workers 和 Pages → 你的 Pages 项目 → 设置 → 变量和密钥 → 生产 中配置。

| 名称 | 类型 | 示例/说明 |
|---|---|---|
| `CF_ENQUEUE_URL` | 文本 | `https://<worker-name>.<your-subdomain>.workers.dev/enqueue` |
| `QQ_BOT_APP_ID` | 文本 | 你的机器人 AppID；不是密钥，但本文仍用占位符 |
| `QQ_BOT_SECRET` | **密钥（加密）** | 机器人 AppSecret；只能在平台后台亲自粘贴，绝不入聊天/仓库 |
| `QUEUE_TOKEN` | **密钥（加密）** | 随机长字符串；Pages、Worker、Muse 轮询脚本三方共享的内部凭据 |
| `OWNER_OPENID` | **密钥（加密）** | 允许操作的测试用户 openid；不是 QQ 号，按机器人维度生成 |

绑定：

| 绑定类型 | 变量名 | 目标 |
|---|---|---|
| D1 数据库 | `DB` | `qq-bridge-queue` |

一份可复制的空白模板见 [`examples/env.example`](examples/env.example)。它只有变量名和占位符，没有真实值。

### 3.4 Worker 侧变量

| 名称 | 类型 | 说明 |
|---|---|---|
| `QUEUE_TOKEN` | 密钥 | 与 Pages 中保持同一个值 |
| `DB` | D1 绑定 | 指向同一个 D1 数据库 |

> 最终实际部署时，Cloudflare 账户里还保留过一个旧的 Vercel 项目和早期 Worker 试验配置。**Vercel 已不参与链路，可删除或撤销其密钥**；Worker 作为内部入队端点仍被 Pages 引用，不要误删。

---

## 4. 完整部署过程

### 第 0 步：先明确目标与边界

1. QQ 只是入口，真正干活的是 Muse 云端 Agent；
2. 消息必须持久化，网页关闭/Agent 休眠时不丢；
3. QQ 平台主动回调必须走公网 HTTPS，不能是纯本机长连接；
4. AppSecret 属于高敏感凭据，只放在平台加密变量里；
5. 先做可逆的验证，再切换 QQ 接入方式。

### 第 1 步：准备 QQ 机器人

1. 登录 QQ 开放平台，创建/进入机器人管理后台。
2. 在「开发设置」记下 **AppID**；AppSecret 点击查看/复制，**不要点重置**。
3. 在「开发设置 → 开发体验号码设置 → 可添加机器人为好友的开发体验用户」添加测试 QQ 号。
   - 我们实测时主体为「未认证」，服务范围里的公开好友私聊开关是关闭的；
   - 页面说明关闭后仅管理员或开发体验成员可添加/使用；
   - 名单上限显示 `20`，我们只加了自己的管理员号 `1 / 20`，随后个人测试可用。
4. 先不要急着切 Webhook，等 Pages 中转部署好并能响应校验再切。

### 第 2 步：准备 Cloudflare D1 和内部 Worker

1. 在 Cloudflare 创建 D1 数据库，例如 `qq-bridge-queue`。
2. 部署内部 Worker，提供受 `QUEUE_TOKEN` 保护的入队/队列 API；绑定 D1，绑定名 `DB`。
3. Worker 配置加密密钥 `QUEUE_TOKEN`。
4. 记住 Worker 的 `/enqueue` 完整 URL，填入 Pages 的 `CF_ENQUEUE_URL`。
5. 用健康检查或受保护测试确认 Worker 正常，例如 `/health` 返回 `{"ok":true}`。

> 本仓库是部署复盘，不包含 Muse 私有实现的源码。你可以用 Muse 的 Cloudflare 连接器生成同类 Pages/Worker 代码，或自行实现第 5 节的接口约定。

### 第 3 步：部署 Cloudflare Pages 中转

1. 在 Cloudflare 创建 Pages 项目（我们的名称是 `qq-bridge-relay`），部署带 Functions 的版本。
2. 绑定 D1：变量名 `DB` → `qq-bridge-queue`。
3. 在 Production 环境添加上表 5 个变量，其中 `QQ_BOT_SECRET`、`QUEUE_TOKEN`、`OWNER_OPENID` 必须选「密钥」类型。
   - `QQ_BOT_SECRET` 由用户在 Cloudflare 弹窗里亲手粘贴 AppSecret；
   - 不要把 AppSecret 发到聊天、Issue、截图或提交到 Git。
4. **重新部署**。Cloudflare 页面明确提示环境变量更改在下次部署生效。
5. 访问 `https://<project-name>.pages.dev/health`，期望所有布尔值为 `true`，例如：

```json
{"ok":true,"qq_bot_secret":true,"qq_bot_app_id":true,"queue_token":true,"cf_enqueue_url":true,"owner_openid":true,"d1":true}
```

若刚填完密钥仍显示 `false`，先确认是否已经重新部署。

### 第 4 步：配置 QQ 平台 Webhook

1. QQ 开放平台 → 机器人 → 开发设置 → 事件订阅与回调。
2. 接入方式选择 **Webhook**。
3. 回调地址填写：`https://<project-name>.pages.dev/webhook`。
4. 保存。平台会发送验证请求，Pages 必须按 QQ 规范完成签名校验并返回正确挑战应答。
5. 看到「Webhook 接入配置已保存」后，**刷新页面确认当前接入方式确实是 Webhook**。
6. 配置「接收事件配置」：
   - 最简单：选择「全部接收」并点该区域的**保存**；
   - 或选择「部分接收」，至少勾选 `C2C_MESSAGE_CREATE`（单聊）以及需要时的 `GROUP_AT_MESSAGE_CREATE` 等群事件，再保存。
7. **刷新页面再次确认事件模式与勾选真的持久化了**。我们这里第一次保存后实际落库成了「部分接收 0/58」，这是后来收不到私聊事件的根因。

### 第 5 步：让机器人处于可用状态

1. 回到开发设置，确认机器人标题旁状态变为绿色「在线」。
2. 确认测试 QQ 在开发体验用户名单里。
3. 若此前加过旧机器人好友，必要时删掉重加，或从机器人资料卡重新进入会话发一条新消息。
4. 用 QQ 给机器人发一条新私聊。此时应在 Pages 日志/D1 诊断表看到入站事件。

### 第 6 步：让 Muse 消费队列并回复

1. 给 QQ 建专用侧聊（我们叫「QQ · 月璃」），并保留会话记忆文件/最近收发记录，让每条 QQ 消息都带着连续上下文，而不是每次都是新 Agent。
2. 轮询脚本从队列领取未处理消息，交给该侧聊生成简短、任务优先的回复。
3. 回复写入发件箱后调用 Pages 的 `/send`；Pages 用加密保存的 `QQ_BOT_SECRET` 和 `QQ_BOT_APP_ID` 换取 QQ access token，再调用官方消息接口发回。
4. 配置 Muse 定时任务做兜底轮询。我们最终的配置见第 8 节。
5. 在网页保持打开时，本地约每 5 秒的轻量监听可让回复保持秒级；它不消耗定时任务额度。

### 第 7 步：端到端验收

按顺序检查每一段，不要只看「平台保存成功」：

- [ ] `/health` 全为 `true`；
- [ ] QQ 平台刷新后仍是 Webhook，回调地址正确；
- [ ] 接收事件模式刷新后仍正确（全部接收，或明确勾选了 C2C 事件）；
- [ ] 测试 QQ 在开发体验用户/可用名单中；
- [ ] 机器人显示在线；
- [ ] QQ 发消息后，Pages 收到带签名的请求（诊断记录有新增）；
- [ ] D1 队列出现待处理消息；
- [ ] Muse 轮询领取并生成回复；
- [ ] `/send` 成功，QQ 客户端真实看到回复；
- [ ] **关闭全部 Muse 标签页**后重复一次，确认定时唤醒仍能回复。

---

## 5. 中转接口约定

这是最终运行中观察到的接口行为，可作为自建实现的契约参考。

| 方法与路径 | 鉴权 | 作用 |
|---|---|---|
| `GET /health` | 无 | 只返回配置是否存在的布尔值，不返回任何密钥 |
| `POST /webhook` | QQ 请求签名 | 校验来源、处理 URL 验证挑战、解析消息事件并入队 |
| `POST /send` | 内部鉴权（无凭据应返回 401） | 用保存的 AppID/AppSecret 调 QQ HTTP API 发送回复 |
| `POST /enqueue`（Worker） | `QUEUE_TOKEN` | Pages 把验签通过的事件写入 D1 队列 |

实现要点：

- 只信任通过 QQ 签名校验的事件；验证挑战要按官方文档返回正确结构。
- `/send`、`/enqueue` 必须校验内部凭据；不要把带发消息能力的接口裸露成任意代理。
- `/health` 只暴露布尔状态，不输出 Secret、token、OpenID 明文。
- 日志脱敏，不打印 `Authorization`、AppSecret、完整 openid、消息私密内容。
- 队列处理要幂等，发送成功再标记完成，避免重复回复或丢回复。

---

## 6. 踩过的坑与注意事项

这一节是整篇文章最重要的部分。下面每一条都是本次实际遇到或验证过的。

### 坑 1：QQ 报「签名校验不通过」，不一定是签名算法错

- 现象：Vercel 部署健康检查正常，模拟校验也能签名，但 QQ 后台保存回调一直提示「保存失败：签名校验不通过」。
- 排查：查中转访问日志，QQ 平台那次请求根本没到 Vercel；只有我们自己的测试请求。
- 原因：QQ 服务器连不上 `*.vercel.app`。平台收不到正确应答，只给出笼统的签名错误。
- 结论：**保存失败先看请求有没有到达入口**。本地能访问 ≠ QQ 服务器能回调。
- 最终：换 `*.pages.dev` 后保存成功，并实际收到 QQ 的私聊事件。

### 坑 2：`workers.dev`、`vercel.app`、Deno Deploy 的死路

| 方案 | 实测结果 | 教训 |
|---|---|---|
| `*.vercel.app` | 本地 `/health` 正常；QQ 平台回调保存失败，日志无入站请求 | 免费域名可达性优先于代码正确性 |
| `*.workers.dev` | 之前已确认 QQ 平台连不上；后来仅作为内部入队 API | 内部可用不等于可做公网回调 |
| Deno Deploy `*.deno.dev` | GitHub 授权成功，但 `console.deno.com` 返回 `403 SIGNUP_UNAVAILABLE`，页面公告 2027-04 关停 | 新用户注册已关闭，代码写好也没用；动手前先确认能否注册 |
| `*.pages.dev` | QQ 保存回调成功，随后真实事件到达 | 最终采用 |

> 可达性有地域和时间差异。本文结论仅代表 2026-12-22 这次实测。上线前应先用最小请求验证目标域名能否被 QQ 平台回调。

### 坑 3：免费域名的门槛

- 某免费子域名注册需要 GitHub OAuth，实际操作没走通；
- `pp.ua` 免费但下单/激活要绑定支付卡做验证，测试账号没有卡；
- 结论：不要一开始死磕自有域名。先试平台自带的 `*.pages.dev`，成功就完全不需要域名和绑卡。

### 坑 4：重置 AppSecret 会让所有旧客户端一起失效

- 现象：本地守护进程从 02:58 起不断报 AppID 或 Secret 无效，重启几十次。
- 原因：在 QQ 后台点了「重置」后旧 Secret 立刻作废，本地守护进程还保存旧值。
- 处置：先停掉重启循环和看门狗，别拿旧凭据反复撞接口。
- 注意：查看 Secret 时只点「查看/复制」，**不要点重置**；确实要轮换时，更新所有使用方：Pages 的 `QQ_BOT_SECRET`、其他中转/旧客户端，并重新部署验证。
- 教训：Secret 有多个副本时，重置是高影响操作。

### 坑 5：切到 Webhook 后，旧的 WebSocket 扫码绑定不再可用

- 我们一度打算用 QQ 扫码给旧本地守护进程重新绑定新凭据。
- 实际扫码提示：**「Webhook模式不支持此操作」**。
- 原因：平台切到 Webhook 后，原 WebSocket 接入的扫码绑定流程不可用。
- 解决：不再修旧守护进程。改为由 Pages `/send` 用 AppID + AppSecret 换 access token，直接调 QQ HTTP API 发消息。新架构彻底去掉了本地 WebSocket 守护进程和二维码。

### 坑 6：「在线」和「回调保存成功」不代表事件会推送

- 平台绿色「在线」只说明回调地址校验被认可。
- 我们保存成功后，私聊事件仍然零入站；必须继续检查事件订阅、测试用户范围、机器人状态。
- 不要看到绿色在线就认为链路完成，要做真实 QQ 私聊测试。

### 坑 7：事件订阅刷新后变回「部分接收 0/58」——最隐蔽的根因

- 第一次配置时页面看起来选的是「全部接收」。
- 后来刷新页面发现实际保存状态是：**部分接收，已选 0/58 项**。
- 因此 URL 验证能过、平台显示在线，但任何消息事件都不会推。
- 解决：切到「全部接收」→ 点击该区域的保存 → 刷新确认「全部接收」仍高亮；或显式勾选 `C2C_MESSAGE_CREATE` 等事件并保存后刷新核对。
- 教训：**保存 ≠ 生效，界面当前态 ≠ 持久化态。刷新后再核对。**

### 坑 8：未认证主体的可用范围限制

- 账号主体显示「未认证」；服务范围里「好友（私聊）允许其他 QQ 用户添加」开关关闭，说明关闭时仅管理员或开发体验成员可用。
- 在「开发设置 → 开发体验号码设置 → 可添加机器人为好友的开发体验用户」里添加测试 QQ 后显示 `1/20`。
- 本次最终成功需要「事件订阅修复 + 测试号在名单中」同时满足。
- 如果你想让任意 QQ 用户使用，需要按 QQ 平台规则完成认证/上线/服务范围设置，不能假设个人未认证机器人对公网开放。

### 坑 9：Cloudflare 环境变量保存后必须重新部署

- 第一次保存 `QQ_BOT_SECRET` 后 `/health` 仍返回 `qq_bot_secret:false`。
- Cloudflare 页面提示：此更改将在下次部署时生效。
- 重新部署后 `qq_bot_secret:true`；后来加 `QQ_BOT_APP_ID` 同样需要再次部署才变为 `qq_bot_app_id:true`。
- 教训：改完变量先重新部署，再查 `/health`。

### 坑 10：AppID 和 AppSecret 不要混，AppID 也不是密钥

- AppID 在 QQ 开发设置页可见，本项目用普通文本变量 `QQ_BOT_APP_ID`。
- AppSecret 必须用加密密钥 `QQ_BOT_SECRET`，只在 Cloudflare 后台亲自粘贴。
- 不要把 AppSecret 发到聊天、Issue、提交记录或截图里；Muse 等 Agent 也不应该经手明文。

### 坑 11：怎么无副作用验证发送凭据是否有效

- `/send` 未带内部鉴权应返回 `401 {"error":"unauthorized"}`，说明接口有保护。
- 用一个明显不存在的测试目标调用发送时，QQ 接口返回类似「user_id 无效」。这反而证明：AppID + AppSecret 已成功换到 access token，请求到达了发消息 API，只是目标不存在。
- 这比直接给真实用户发测试消息更安全；不要用伪造目标之外的方式刷接口。
- 真实发送还需要正确的用户 openid；`OWNER_OPENID` 来自事件，不是 QQ 号。

### 坑 12：IP 白名单会影响主动发消息

- QQ 后台「服务器 IP 白名单」未设置时允许所有来源；我们保持未设置。
- Cloudflare Pages/Workers 的出口 IP 不固定，无法给一个永久固定 IP；如果业务环境强制要求白名单，需要改成固定出口的架构，例如固定公网出口的反向代理/服务器，并把该出口 IP 填进去。
- 设置白名单后，不在名单里的出站调用可能失败；先验证再启用。

### 坑 13：Agent 的「失忆」与人设压过任务

这不是网络配置，但直接影响 QQ 体验：

- 早期桥把每条 QQ 消息都当成一个全新回合，只读当前消息；历史在磁盘里也没人读，于是答非所问、重复打招呼、前后矛盾。
- 主聊天与 QQ 不共享上下文，QQ 侧不知道部署进展。
- 人设改得太强时，撒娇卖萌压过正事，回复又长又腻。
- 解决：
  1. 给 QQ 建从主聊天分叉的专用侧聊，累积独立上下文，不污染主聊天；
  2. 维护 `session-context.md` 等会话记忆，记录未决事项、故障结论、偏好；
  3. 回复前先读会话记忆和最近收发记录；连发消息合并理解；
  4. 指令任务优先、回复简短、不要重复自我介绍；
  5. 回复后把本轮结论写回记忆。

### 坑 14：不要把定时额度按「每次轮询一次」硬算

- 最初以为每 5 分钟一次就是每天 288 次独立运行，必然超 200 次上限。
- 实际实现可以按小时启动一个任务档，档内每 5 分钟检查一次（一档 12 次），每档只算一次定时运行。
- 但不要自己假设平台一定这样计费；以你的平台实际运行记录为准。详见第 8 节。

### 坑 15：旧资源要清理，但别删错

- 旧的 Vercel 项目已不在链路中，却可能仍保存着 `QQ_BOT_SECRET` 副本；确认 Pages 稳定后应删除项目或撤销其中的敏感变量。
- 旧的本地 WebSocket 守护进程、看门狗、扫码脚本已无用，可停用。
- 旧的 Cloudflare Worker 是内部入队端点，**仍被 Pages 使用，不要删除**；旧的 8 分钟定时任务只是暂停保留，也不再运行。
- 撤销不再使用的 GitHub OAuth 授权（例如给已放弃的 Deno Deploy 的授权）是好习惯。

---

## 7. 排障速查表

| 症状 | 最可能原因 | 处理 |
|---|---|---|
| 保存回调报签名校验不通过 | QQ 请求没到入口，域名不可达；或签名实现错 | 看入口访问日志；换可达域名如 `pages.dev`；核对官方签名算法 |
| 保存成功但显示离线/服务不可用 | 回调未被平台认可、凭据错误、平台状态未刷新 | 核对 Webhook 地址与 AppID/Secret，重新部署，刷新；之后用真实消息验证 |
| 平台在线，但完全没有入站事件 | 事件订阅落成部分接收 0 项；测试号不在可用范围；不是好友 | 刷新核对订阅；选全部接收或勾 C2C 并保存；加开发体验用户；重进会话发新消息 |
| `/health` 某项 false | 变量没配、类型错、配完没重新部署 | 检查 Production 变量名和类型，重新部署再看 |
| AppID 或 Secret 无效 | Secret 被重置；变量值有空格/复制不全；用了别的机器人凭据 | 只复制不重置；重新保存为加密变量并部署；核对 AppID 与 Secret 属于同一机器人 |
| 扫码绑定提示 Webhook 模式不支持 | 平台已切 Webhook，旧 WebSocket 流程失效 | 不要扫码；改用 `/send` + QQ HTTP API |
| 网页在线回复很快，关网页很慢/不回 | 定时任务被暂停、超出额度、时间窗口外 | 看任务运行记录；恢复/调整档位；夜间消息留到 10:00 |
| `/send` 返回 user_id 无效 | 凭据其实有效，目标 openid 不对 | 从真实入站事件获取正确 openid |
| `/send` 返回 401 | 没带内部鉴权或 `QUEUE_TOKEN` 不一致 | 核对 Pages/Worker/调用方三处 token |
| 晚上 01:00–10:00 发消息没回 | 设计上暂停轮询 | 消息应在队列，10:00 第一次轮询处理；急用可临时改窗口 |

---

## 8. 定时轮询与额度

### 8.1 上限是什么

- 当时 Muse 账号的**定时任务每天最多运行 200 次**，所有定时任务共享。
- 这是 Muse 平台的调度额度，不是 QQ 发消息频率，也不是 Cloudflare 请求额度。
- 超额后后续运行会被跳过，队列消息可能积压。

### 8.2 最终配置（2026-12-22 调整后）

- 网页在线：本地约每 **5 秒**轻量检查一次，不占定时额度，消息到即触发，回复通常秒级。
- 网页关闭：Muse 侧按小时建了 **15 个每日档位**：
  - 10:00–23:00 每个整点一档；
  - 次日 00:00 一档；
  - 每档内部每 5 分钟查一次，一档 12 次。
- 01:00–10:00 暂停轮询；云端队列不删除、不清空，10:00 第一次检查处理积压。
- 旧的「全天每 8 分钟」任务已暂停保留，不再运行。
- 月璃按平台实际计法回报：轮询约 **15 次/天**，加其他定时任务合计约 **16 次/天**，剩约 **184 次**额度（具体以账号运行记录为准）。
- 实测网页关闭时，消息 15:46:17 发出，回复 15:47:02 生成。

### 8.3 为什么之前算 5 分钟全天会超额

如果每次检查都是独立定时触发：

| 间隔/范围 | 约每天次数 | 结论 |
|---|---|---|
| 全天每 8 分钟 | 180 | 可行，但夜间也跑、延迟高 |
| 全天每 5 分钟 | 288 | 超过 200，不可行 |
| 10:00–次日 01:00 每 5 分钟（独立触发） | 约 180–181 | 勉强可行；实际用小时档更省 |
| 全天每 1 分钟 | 1440 | 远超 |

注意：轮询间隔越密，留给 AI 日报、提醒等其他任务的额度越少；超出后任务被跳过。

### 8.4 修改排程的方法

在 Muse 右侧「预定任务」点对应任务 →「在聊天中编辑」→ 补全规则发送，例如：

> 仅在每天北京时间 10:00 到次日 01:00 每 5 分钟检查队列；其余时间暂停但不清空队列；网页打开时的本地轻量检查保持不变；其他定时任务不变。

改完检查侧栏任务列表、下一次运行时间和运行记录。若平台以后改为按每次检查计数，应重新核算额度。

---

## 9. 验收记录

2026-12-22 本次部署关键结果（已脱敏）：

| 检查项 | 结果 |
|---|---|
| Pages `/health` | `ok`、`qq_bot_secret`、`qq_bot_app_id`、`queue_token`、`cf_enqueue_url`、`owner_openid`、`d1` 全部 `true` |
| `/send` 无鉴权 | `401 {"error":"unauthorized"}` |
| 发送凭据 | 用无效目标测试，QQ 返回 user_id 无效 → 说明换 token 成功 |
| QQ 接入方式 | Webhook，刷新后保持 |
| 事件订阅 | 全部接收，保存并刷新确认；此前错误状态为部分接收 0/58 |
| 测试用户 | 管理员 QQ 已加入开发体验用户，显示 1/20 |
| 机器人状态 | 绿色在线 |
| 网页在线收发 | 已走通，15:28 回复 SENT |
| 网页关闭收发 | 15:46:17 发 → 15:47:02 回复生成 → 15:47:12 QQ 看到 |
| 旧 WebSocket 守护进程 | 已废弃，不再需要扫码或本地长连接 |

---

## 10. 安全清单与上线后维护

### 10.1 绝不入库/入聊天

- QQ AppSecret
- Cloudflare `QUEUE_TOKEN`、`OWNER_OPENID` 等密钥
- Muse/Cloudflare/Vercel/Deno 的 OAuth token、Cookie、Session
- 真实 OpenID、完整回调日志中的用户内容
- `.env`、备份文件、带密钥的截图

仓库已带 `.gitignore` 忽略 `.env`、日志和密钥文件。提交前仍应人工检查 `git diff`。

### 10.2 最小权限

- Cloudflare API Token/连接器权限按需最小化；不再使用及时撤销。
- QQ 机器人只对需要的测试用户/场景开放；未认证阶段不要假设公开可用。
- `/send` 必须鉴权；`/webhook` 必须验签；内部入队接口不要公开无鉴权。
- 日志只记录必要元数据，敏感字段打码。

### 10.3 日常巡检

- 看 `/health` 是否仍全绿；
- 看 Muse 任务运行记录是否连续成功、是否接近额度；
- 看 D1 队列是否有积压或失败重试；
- 看 QQ 机器人是否在线；
- 每月检查一次 QQ AppSecret/Cloudflare 密钥是否需轮换，轮换后同步更新并重部署。

### 10.4 变更时的顺序

1. 先在 Pages/Worker 侧兼容新配置；
2. 更新加密变量并重新部署；
3. 查 `/health`；
4. 用真实 QQ 消息端到端验证；
5. 最后清理旧入口和旧密钥。

---

## 11. 参考项目（来自前期调研会话）

> 本节只列会话 `session-0348728d-3d30-44cb-8337-2f1c7c136ffd` 里实际调研或部署过的开源项目，不是泛泛的生态清单。会话先研究了 `sirba666/qq-for-muse`，随后实际部署过 `Doulor/muse-qq-bridge`，并调研了 Muse API、Magpie 插件和其他 QQ 桥接方案。最终本手册采用的是自建的 Pages + Worker + D1 实现，没有复制这些仓库的代码，它们也不是运行时依赖。
>
> 完整分类、Muse API / 协议 SDK / Magpie 插件清单和风险提醒见 **[docs/REFERENCES.md](docs/REFERENCES.md)**。

### 11.1 Muse → QQ 核心参考项目

| 项目 | 路线 | 会话中的参考点 |
|---|---|---|
| [Doulor/muse-qq-bridge](https://github.com/Doulor/muse-qq-bridge) | QQ 官方机器人 | 会话里实际安装部署过的技能包，回复由原 Muse 智能体生成；功能全但组件多，也暴露了回合记忆、人设压过任务等问题 |
| [sirba666/qq-for-muse](https://github.com/sirba666/qq-for-muse) | 固定 IP 服务器 + Muse 隧道 | 会话开头拿来问部署的仓库；主要是实战文档和模板，没有现成桥接程序，不是一键部署包 |
| [tan000tan/qq-for-muse](https://github.com/tan000tan/qq-for-muse) | QQ 官方机器人 + Muse Hook | 部署指南和运维脚本，底层是 `unable-byte/qq-muse-bridge`；会话时很新，正式环境尚未充分验收 |
| [unable-byte/qq-muse-bridge](https://github.com/unable-byte/qq-muse-bridge) | QQ 官方机器人 WebSocket | 官方 SDK 长连接、本地收件队列、Hook 唤醒、巡检自愈；依赖 Muse VM 的常驻能力 |
| [anan-21/muse-qq-bridge](https://github.com/anan-21/muse-qq-bridge) | 官方机器人 / OneBot | 沿用原 Muse 会话与记忆；会话记录其当时仅支持单授权对象纯文本私聊，需要 Linux、Python 3.12+、Tailscale 与 Hook |
| [AesonDotNet/qq-muse-relay](https://github.com/AesonDotNet/qq-muse-relay) | 官方机器人 + 独立前端 | QQ 前端常驻另一台服务器，Muse VM 通过 SSH 拉消息；会话认为较成熟，适合作为 Muse 休眠掉线时的升级方向 |
| [elyue-0/muse-runtime-bridge-qq](https://github.com/elyue-0/muse-runtime-bridge-qq) | 官方机器人 + Side Chat | 单主人私聊桥，带账本、额度与防重复；要求完整 systemd/Hook，偏 root 技术预览 |
| [znc15/MuseConnect](https://github.com/znc15/MuseConnect) | 个人 QQ / OneBot v11 + muse.ai | 自托管 Docker 网关，接 QQ、Telegram、Web；会话在“只用个人 QQ + Muse”约束下把它列为首选，建议放在常开电脑/VPS 而不是 Muse VM |
| [NapNeko/NapCatQQ](https://github.com/NapNeko/NapCatQQ) | 个人 QQ 协议端 | 给 MuseConnect 等网关提供 OneBot v11；需要另一个机器人 QQ 号，属于非官方路线，有失效和风控风险 |
| [h4rcakedv/muse2gate](https://github.com/h4rcakedv/muse2gate) | MuseConnect 改版 | 多平台自托管网关；会话建议同路线优先看上游 MuseConnect |
| [Bao-qing/muse-im-bridge](https://github.com/Bao-qing/muse-im-bridge) | 多平台 Muse 桥 | 支持 QQ 官方机器人、OneBot v11、Telegram、微信 iLink；README 提醒不要把网关直接放在 Muse VM |
| [DoDo-nb/muse-qq-bridge](https://github.com/DoDo-nb/muse-qq-bridge) | 官方机器人 + Cloudflare Worker/D1 | 思路与本手册的 Worker + D1 队列最接近的参考实现；仓库较新，采用前应自行审代码与权限 |
| [oeaf/muse-qq-bridge](https://github.com/oeaf/muse-qq-bridge) | 官方 SDK + 文件队列 + Hook | 桥接模板，借鉴腾讯 `dsh-qqbot` 的做法；会话仅作候选核对 |
| [site-chenwei/qq-muse-bridge](https://github.com/site-chenwei/qq-muse-bridge) | 官方机器人 + 阿里云常驻前端 | Node.js 官方 SDK 常驻收发，Muse 本体生成回复；可与 AesonDotNet 的 SSH 拉取式方案对照 |

会话还抽查过 `Ybuqi/qq-bot`、`202883844/qq-muse-bot`、`norlingdumar-arch/muse-domestic-bridge`、`Seann-dev/musegateway` 等较新或非 QQ 专用的项目，说明与边界见附录。

### 11.2 同会话调研的 Muse API / 协议 / Magpie 生态

这些主要解决“把 Muse 模型接给编码客户端”或“把 muse.ai 转成 OpenAI 兼容 API”，不是让原 Muse 智能体在 QQ 回复，完整表格见 [docs/REFERENCES.md](docs/REFERENCES.md)：

- **网关 / 协议 SDK**：[czg86389-hub/muse2api](https://github.com/czg86389-hub/muse2api)、[DaBinBinah/muse-bridge](https://github.com/DaBinBinah/muse-bridge)、[CoolkHz/muse-protocol-go](https://github.com/CoolkHz/muse-protocol-go)、[DhabeRushabh/muse-pool](https://github.com/DhabeRushabh/muse-pool)
- **Magpie 插件**：[sonvivu/magpie-muse-auth](https://github.com/sonvivu/magpie-muse-auth)、[DylanLIiii/magpie-muse-bridge](https://github.com/DylanLIiii/magpie-muse-bridge)、[JohnWangggg/magpie-muse-web](https://github.com/JohnWangggg/magpie-muse-web)、[weisyr/magpie-muse-ai](https://github.com/weisyr/magpie-muse-ai)、[teddyztd/magpie-plugin-muse2api](https://github.com/teddyztd/magpie-plugin-muse2api)、[DaBinBinah/muse-bridge-magpie](https://github.com/DaBinBinah/muse-bridge-magpie) 等

### 11.3 从会话里带出来的边界提醒

- **官方机器人路线 ≠ 个人 QQ 路线**：前者要 AppID/AppSecret 或官方扫码，受被动回复窗口与审核限制；后者靠 NapCat/OneBot，需要额外机器人 QQ，非官方且有风控风险。
- **“Muse 本人在 QQ 回复” ≠ “调用 Muse 模型”**：前者要保留原会话、记忆与工具，后者多为网页逆向或第三方网关，可能触发限流、封号或服务条款风险。
- **同名项目很多**：`magpie-muse-bridge` 是官方 CLI/SDK 路线，`MuseBridge`/`muse-bridge-magpie` 是网页反代路线；`MuseWork` 系列并不是 Meta Muse API。低星新仓库先读源码，不要把 Cookie、AppSecret 或高权限环境直接交出去。

---

## 附：一句话版本

> 用 Cloudflare Pages 做 QQ Webhook 的公网验签入口，用 Worker + D1 做可靠队列，用 Pages `/send` 调 QQ HTTP API 回消息，Muse 侧聊负责记忆和生成回复，网页关闭时靠定时任务轮询。真正难的不是写代码，而是：域名可达性、事件订阅持久化、测试用户范围、密钥轮换和「保存成功不等于生效」。逐段验证，别只看一个绿色在线。
