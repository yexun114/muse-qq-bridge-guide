# 参考项目与延伸阅读

> 来源：根据本工作区会话 `session-0348728d-3d30-44cb-8337-2f1c7c136ffd` 的调研与实际部署记录整理。2026-12-22 用 GitHub API 核对了链接、语言、许可和归档状态；star、维护状态和 README 会变化，以仓库当前内容为准。
>
> 这些项目不是本手册的运行时依赖，本文没有复制它们的代码。会话先研究了 `sirba666/qq-for-muse`，随后实际部署过 `Doulor/muse-qq-bridge`；最终跑通的 Pages + Worker + D1 中转是本手册描述的自建实现。下面把它们作为先例、对照和继续开发的起点，不代表官方背书或推荐排名。

## 1. 与 Muse → QQ 最相关的项目

| 项目 | 形态 | 会话中的定位 | 采用前注意 |
|---|---|---|---|
| [Doulor/muse-qq-bridge](https://github.com/Doulor/muse-qq-bridge) | Python / MIT | 会话里**实际安装部署过**的 QQ 官方机器人桥接技能包；回复由原 Muse 智能体生成，覆盖私聊、群 @、频道、图片、文件、语音、主动推送、watchdog | 功能全但组件多；会话部署后遇到过每条 QQ 消息像新回合、主聊天与 QQ 记忆不互通、人设压过任务等问题。它不是本手册 Pages 中继的源码 |
| [sirba666/qq-for-muse](https://github.com/sirba666/qq-for-muse) | 文档 / 模板 | 会话最开始拿来问“怎么部署”的仓库；思路是固定 IP 服务器跑 QQ 本体、Muse 侧做隧道和桥接，用来扛 Muse 云 VM 被更新替换 | 会话核对后认为它更像实战笔记：主要是文档、规则和少量模板，桥接程序要自己实现，不是一键部署包 |
| [tan000tan/qq-for-muse](https://github.com/tan000tan/qq-for-muse) | Shell / MIT | 部署指南与运维脚本，底层使用 `unable-byte/qq-muse-bridge`，让 QQ 官方机器人对接 Muse 个人智能体，含聊天、提醒、识图 | 会话调研时仓库很新；作者实测集中在沙箱文字私聊、提醒、收图，发图和正式环境尚未充分验收 |
| [unable-byte/qq-muse-bridge](https://github.com/unable-byte/qq-muse-bridge) | Python / MIT | `tan000tan/qq-for-muse` 的底层桥：QQ 官方机器人 WebSocket 网关、本地收件队列、Hook 唤醒、代码巡检自愈 | 依赖 Muse 云 VM 的 Hook/systemd 能力；与本文的 Webhook + Pages 中继是两条路线 |
| [anan-21/muse-qq-bridge](https://github.com/anan-21/muse-qq-bridge) | Python / MIT | 回复由原来的 Muse 会话、记忆和工具生成；既可接 QQ 官方机器人，也可接自备 OneBot 小号协议端 | 会话记录其当时只支持单授权对象纯文本私聊，需要 Linux、Python 3.12+、Tailscale 以及 Muse 的 Hook/shell，部署比 MuseConnect 麻烦 |
| [AesonDotNet/qq-muse-relay](https://github.com/AesonDotNet/qq-muse-relay) | Python / MIT | QQ 官方机器人 ↔ Muse 中继；QQ 前端放在一台常驻服务器，Muse VM 通过 SSH 拉消息，回复由 Muse 本体写 | 会话时约 25 stars，认为较成熟；但它需要另一台常驻机器。若以后发现 Muse 休眠导致桥掉线，这是值得研究的升级架构 |
| [elyue-0/muse-runtime-bridge-qq](https://github.com/elyue-0/muse-runtime-bridge-qq) | JavaScript / MIT | 单主人、专用 Side Chat 常驻的 QQ 私聊桥，带账本、授权额度、防重复机制 | 会话记录其要求完整的 systemd/Hook 环境并全 root 部署，偏技术预览 |
| [znc15/MuseConnect](https://github.com/znc15/MuseConnect) | Python / MIT | 自托管 Docker 网关，把 muse.ai 账号接到 QQ（OneBot v11）、Telegram 和 Web 控制台；会话在“只用个人 QQ + Muse”约束下把它列为首选 | 非官方网页协议路线，可能因 muse.ai 或 QQ 改版失效，也有风控/封号风险；通常要 NapCat 和**另一个**专门当机器人的 QQ 号，建议放在常开的自己电脑/VPS，而不是 Muse VM |
| [h4rcakedv/muse2gate](https://github.com/h4rcakedv/muse2gate) | Python / MIT | MuseConnect 的改版，支持 WhatsApp、Telegram、Web、API 等 | 会话认为同路线优先选上游 MuseConnect；使用前自行对比分叉差异 |
| [NapNeko/NapCatQQ](https://github.com/NapNeko/NapCatQQ) | 协议侧框架 | 会话在个人 QQ 路线中用它提供 OneBot v11，把机器人 QQ 登录成协议端，再交给 MuseConnect 等网关 | **非官方个人号路线**，与本文的 QQ 开放平台机器人、AppID/AppSecret、Webhook 完全不是一套体系；需要单独机器人 QQ，有账号风控风险 |
| [Bao-qing/muse-im-bridge](https://github.com/Bao-qing/muse-im-bridge) | Python / MIT | 多平台 Muse 消息桥：统一接入 QQ 官方机器人、OneBot v11、Telegram Bot、微信 iLink，支持对话、审批、凭证、动态转发 | 会话只查阅未采用；README 提醒不要把网关直接部署在 Muse 虚拟机本机，容易出现连接不稳定 |
| [DoDo-nb/muse-qq-bridge](https://github.com/DoDo-nb/muse-qq-bridge) | JavaScript / MIT | 把 Muse 接入 QQ 官方机器人的桥接技能，GitHub 描述为 **Cloudflare Worker + D1 队列** | 架构思路与本手册的 Worker + D1 队列最接近，值得对照；仓库很新、社区验证少，采用前要自己审代码与权限 |
| [oeaf/muse-qq-bridge](https://github.com/oeaf/muse-qq-bridge) | JavaScript | QQ 官方机器人 SDK 长连接 + 文件队列 + Hook 唤醒的桥接模板，README 称借鉴腾讯官方 `dsh-qqbot` 的做法 | 模板性质，低星；会话仅作候选核对，没有作为本手册运行时 |
| [site-chenwei/qq-muse-bridge](https://github.com/site-chenwei/qq-muse-bridge) | JavaScript / MIT | QQ 官方机器人 ↔ Muse 中继：阿里云上的常驻前端用官方 Node.js SDK 收发，回复由 Muse 本体生成 | 同样需要另一台常驻前端；与 AesonDotNet 的 SSH 拉取式思路可横向比较 |
| [Ybuqi/qq-bot](https://github.com/Ybuqi/qq-bot) | TypeScript / MIT | QQ 官方机器人 → Muse（Dash）的拉取式桥，Node 24、零依赖 | 会话检索时很新、社区验证少，仅作参考线索 |
| [202883844/qq-muse-bot](https://github.com/202883844/qq-muse-bot) | Python / MIT | 由 Muse 驱动的 QQ AI 机器人，可发文字、图片、视频 | 会话调研时更新停在 10 月，路线与维护活跃度需自行确认 |
| [norlingdumar-arch/muse-domestic-bridge](https://github.com/norlingdumar-arch/muse-domestic-bridge) | Python / Apache-2.0 | 自托管 Meta Muse 主聊天桥，可选微信、飞书或 QQ，支持文本、图片、文件，作者标为 Beta | 会话仅抽查 README，未实测 |
| [Seann-dev/musegateway](https://github.com/Seann-dev/musegateway) | Python / MIT | 自托管网关，把 Muse 账号接到 WhatsApp、Telegram、Discord、Web 以及 OpenAI/Anthropic 兼容 API | 不是 QQ 专用方案，会话未采用 |
| [chuzzhang/muse-qqbot](https://github.com/chuzzhang/muse-qqbot) | 文档 | 会话搜索时被提到的另一个 QQ 官方机器人对接 Muse 项目，仓库描述为交接文档 | 资料很少，只作为线索 |
| [yzfh-ty/astrbot_plugin_muse2api](https://github.com/yzfh-ty/astrbot_plugin_muse2api) | Python | 会话下载核对过的 AstrBot 插件，用于接入 muse2api | 仓库当时无说明、无许可、低星，不建议直接作为起点 |
| [SSSPZ64/qflarebot-plugin-muse-bridge](https://github.com/SSSPZ64/qflarebot-plugin-muse-bridge) | TypeScript | 会话下载核对过的插件线索 | 当时缺少清晰说明与许可，未实测，不列入推荐 |

### 官方机器人路线与个人 QQ 路线的区别

- **QQ 官方机器人路线**：`Doulor/muse-qq-bridge`、`qq-for-muse`、`anan-21/muse-qq-bridge`、`AesonDotNet/qq-muse-relay`、`elyue-0/muse-runtime-bridge-qq` 等，需要开放平台机器人、AppID/AppSecret 或官方扫码绑定，受被动回复窗口和平台审核约束。本手册最终也属于官方机器人路线，只是把收发改成 Pages Webhook + `/send`。
- **个人 QQ 协议路线**：`MuseConnect`、`muse2gate` + `NapCatQQ`，只登录个人 QQ 和 muse.ai，不用开放平台凭据，但通常需要两个 QQ 身份，且属于非官方协议，存在失效和风控风险。
- 会话还澄清过：若只有一个 QQ 身份，既当机器人又给自己发消息并不可靠；如果坚持全部跑在 Muse 云 VM 里，应选官方机器人 + Muse Hook 类项目，而不是 NapCat 常驻路线。

## 2. Muse API、协议 SDK 与网关

这些项目是会话在找“Muse API / 把 muse.ai 接成 OpenAI 兼容接口”时核对过的，不等于 QQ 接入方案。

| 项目 | 语言 / 许可 | 作用 | 风险或限制 |
|---|---|---|---|
| [czg86389-hub/muse2api](https://github.com/czg86389-hub/muse2api) | Python / MIT | 把 muse.ai 逆向封装为 OpenAI 兼容接口，支持对话、文生图、文生视频、图生视频、多账号池轮转、48 小时自动续期；是 Magpie 多个适配器依赖的上游网关 | 非官方网页协议自动化，依赖浏览器/账号/Cookie，页面或风控变化会失效，存在账号风险 |
| [DaBinBinah/muse-bridge](https://github.com/DaBinBinah/muse-bridge) | Python / MIT | 面向 CC Switch、Codex CLI 的 Muse AI 开源 API 反向代理；另有 Magpie 适配器 `muse-bridge-magpie` | 第三方网关封装，不是 Meta 官方 API；不要与 `DylanLIiii/magpie-muse-bridge` 混淆 |
| [CoolkHz/muse-protocol-go](https://github.com/CoolkHz/muse-protocol-go) | Go / MIT | 纯 Go 的 Muse 协议 SDK：调用方自行提供密码/OTP 登录，封装 Noise/Hatch RPC、聊天与媒体 | 偏底层协议实现，更新停在 2026-10；协议逆向可能随官方更新失效 |
| [DhabeRushabh/muse-pool](https://github.com/DhabeRushabh/muse-pool) | Python / MIT | 把多个 muse.ai 账号聚合成本地 OpenAI 兼容 API，可接 VS Code Copilot Chat | 多账号池与网页自动化，低星，存在风控风险 |

## 3. 同会话调研的 Magpie / Muse 插件生态

会话当时在 Magpie 中搜索 `muse`，并直接核对 GitHub README。下面的分类与提醒来自那次调研；它们主要服务于“在 Magpie/编码客户端里用 Muse 模型”，与把 Muse 本人接到 QQ 不是同一条链路。

宿主项目：[yetone/magpie](https://github.com/yetone/magpie)（Go / MIT）——会话用它来查插件，最终部署不依赖它。

### 3.1 声称直连 Meta Muse API 或官方 CLI

| 项目 | 会话结论 |
|---|---|
| [sonvivu/magpie-muse-auth](https://github.com/sonvivu/magpie-muse-auth) | 设备码 OAuth → `dca:` 凭据 → 换取 API key → 请求 `api.meta.ai/v1/responses`；提供 muse-wonder / muse-spark 系列、工具调用、图片等。README 警告模拟 Muse CLI 可能触发 `403 client_attestation_denied` 或账号处罚，不是正式授权的第三方接入 |
| [CodingChiao/magpie-muse-code](https://github.com/CodingChiao/magpie-muse-code) | 较早的直连路线，也能复用 `muse login` 登录态；会话时已停更，2026-12-22 API 显示仓库已归档。仅作对照 |
| [DylanLIiii/magpie-muse-bridge](https://github.com/DylanLIiii/magpie-muse-bridge) | 通过 `@muse-code/sdk` 驱动真正的 `muse serve`，把客户端工具作为 MCP server 桥给 Muse。仍有订阅凭据使用范围、单账号、不返回内部 reasoning、历史图片降级等限制 |
| [cduyzh/magpie-muse-serve-auth](https://github.com/cduyzh/magpie-muse-serve-auth) | 会话查阅时 README 明确写着 `skeleton / draft`，模型目录也是静态快照，当时不建议当可用方案；之后元数据有更新，采用前重新核对实现 |

### 3.2 把 muse.ai 网页账号接成 Magpie 供应商

| 项目 | 会话结论 |
|---|---|
| [JohnWangggg/magpie-muse-web](https://github.com/JohnWangggg/magpie-muse-web) | 这一类里会话认为最成熟：无头 Chromium 经 CDP 操作 muse.ai，多账号选号与额度卡片，工具调用是提示词协议；仅文本，网页改版可能失效。同仓库还有分离式 `connector`，与完整版 provider id 冲突，只能选一个 |
| [weisyr/magpie-muse-ai](https://github.com/weisyr/magpie-muse-ai) | 纯 JS、零依赖，走 Noise/Hatch 协议，支持聊天、图片、视频与多种登录；会话时很新、低星，作者提醒可能风控、限流或封号 |
| [jinlongsha955-gif/dsh-magpie-plugins](https://github.com/jinlongsha955-gif/dsh-magpie-plugins) | 内含 `magpie-muse/`，实验性 hatch 协议与 Gadget 工具调用，可触达 shell、手机操控、自启动等；权限远高于普通模型插件，会话不建议直接装在主环境 |
| [nircikt/magpie-muse](https://github.com/nircikt/magpie-muse) | `muse-web` 类改版，增加指纹浏览器 CDP、独立登录代理等；低星、缺少验证、provider id 冲突，仅作观察 |
| [SigridNyberg/magpie-muse2api](https://github.com/SigridNyberg/magpie-muse2api) | 自包含 CDP 网页桥，多账号、模拟工具调用、Anthropic Messages；低星且 provider id 冲突，仅作观察 |

### 3.3 第三方 muse2api / MuseBridge 适配器

| 项目 | 会话结论 |
|---|---|
| [teddyztd/magpie-plugin-muse2api](https://github.com/teddyztd/magpie-plugin-muse2api) | 连接自建或远程 muse2api；把生图/生视频做成工具；需要 Python/uvicorn、Chromium、账号与 API key |
| [Muse-vpn/magpie-muse](https://github.com/Muse-vpn/magpie-muse) | 只连本机 muse2api，透传图片/视频模型；不支持结构化工具调用。provider id 与上一项冲突，二选一 |
| [d0nkey8urger-bot/magpie-muse2api-plugin](https://github.com/d0nkey8urger-bot/magpie-muse2api-plugin) | 可自动安装并拉起 muse2api、导入浏览器账号；方便但会读 Cookie、起后台进程、下载运行网关，信任成本高 |
| [DaBinBinah/muse-bridge-magpie](https://github.com/DaBinBinah/muse-bridge-magpie) | `DaBinBinah/muse-bridge` 的 Magpie/OpenCode 适配器，需要另行运行 MuseBridge 服务端；不要和官方 CLI 路线的 `magpie-muse-bridge` 混淆 |

### 3.4 反向让 MusePi 使用 Magpie 的模型

| 项目 | 会话结论 |
|---|---|
| [MuseLinn/magpie-agent-musepi](https://github.com/MuseLinn/magpie-agent-musepi) | 把 MusePi 加到 Magpie 的 Agent 页面，让 MusePi 使用 Magpie 网关里的模型，并写会话亲和请求头。方向相反：它是 MusePi 接入 Magpie，不是 Magpie 接入 Muse |

### 3.5 会话中刻意排除的同名 / 间接方案

- **MuseWork / MuseWork Plus 系列不是 Meta Muse API**：会话查到它们主要接的是 MuseWork/Muse AI 工作伙伴账号与其他模型，且存在大量转载改版，不列入本清单。
- **LiveKit 转售路线**：会话核对过 `huameiwei-vc/magpie-livekit-auth`（调研时名称），它通过 LiveKit Inference 的模型目录间接提供 muse 系列，不是 Muse 官方 API；GitHub API 现在提示该仓库已迁移。
- **同名或宿主不同**：`opencode-muse*` 属 OpenCode，`pi-muse-*` 属 Pi，`@linuxdynasty/debrief` 是遥测工具，均不是 Magpie 的 Muse 插件，会话没有把它们算入参考项目。

## 4. 从这些项目里得到的选型结论

1. **要保留 Muse 本人（记忆、人格、工具）**：看 `Doulor/muse-qq-bridge`、`anan-21/muse-qq-bridge`、`AesonDotNet/qq-muse-relay` 或本手册的侧聊 + Pages 中继；这类方案不靠第三方模型 API key，但需要 QQ 官方机器人或 Muse Hook 能力。
2. **只想免费把个人 QQ 接到 muse.ai**：看 `MuseConnect + NapCat`，接受额外机器人 QQ、常开设备、非官方协议与风控风险。
3. **只需要把 Muse 模型接给编码工具**：再去看 `muse2api`、`muse-bridge`、`magpie-muse-web` 等；不要把它们和“Muse 本人在 QQ 回复”混为一谈。
4. **看仓库先看边界**：是否要官方 AppID/AppSecret、是否要额外常驻机器、是否依赖 Muse Hook/systemd、是否逆向网页协议、许可与最近更新时间。低星新仓库尤其要先读源码，不要直接把账号 Cookie、AppSecret 或高权限环境交出去。
