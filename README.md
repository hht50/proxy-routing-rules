# Proxy Routing Rules · 代理分流规则

为 Surge、Mihomo 和 OpenClash 维护的个人分流规则集。每份规则描述匹配条件，出口策略由客户端配置决定。

[快速接入](#快速接入) · [规则目录](#规则目录) · [维护说明](#维护说明)

## 常用规则

| 规则集 | 用途 | 订阅地址 |
| --- | --- | --- |
| [飞书 · Lark](Services/Feishu.list) | 飞书中国版和 Lark 国际版 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Services/Feishu.list) |
| [合并推送](Apple/Push-Unified.list) | Surge 的 Apple APNs 与极光推送 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Apple/Push-Unified.list) |
| [小米互联](Xiaomi/HyperConnect.list) | 实测域名和 IP | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Xiaomi/HyperConnect.list) |
| [越南通用](vngeneral) | 越南地区通用规则 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/vngeneral) |
| [远程桌面直连](Network/Remote-Desktop.list) | ToDesk、向日葵、RustDesk、AnyDesk、TeamViewer、Splashtop、Windows 远程桌面、快速助手、RayLink、网易 UU 远程、Parsec、Moonlight、Sunshine、腾讯会议远控、Windows App、NoMachine、RealVNC、TightVNC、DWService、RemotePC 与 HopToDesk。含 NoMachine 后台组件及 TeamViewer QuickSupport。网关无法识别下游设备进程。QQ 远程协助沿用原分流，尚未验证独立端点。Chrome 远程桌面专用域名由客户端单独分流到 Google | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Network/Remote-Desktop.list) |
| [合并直连](Network/Combined-Direct.list) | 局域网域名、指定网段、115 网盘、酷安头像、Parallels、字节跳动 SDK 与 Rex 官方 API、资源和更新下载 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Network/Combined-Direct.list) |

## 快速接入

以下以飞书和 Lark 直连为例。复制 Raw 链接，规则优先放在可能提前命中的通用分类及兜底规则之前。

### Surge

在 `[Rule]` 中加入：

```ini
RULE-SET,https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Services/Feishu.list,DIRECT,update-interval=86400
```

### Mihomo / OpenClash

把 provider 和规则分别合并到现有的 `rule-providers` 和 `rules`。

```yaml
rule-providers:
  feishu-lark:
    type: http
    behavior: classical
    format: text
    url: https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Services/Feishu.list
    path: ./ruleset/feishu-lark.list
    interval: 86400

rules:
  - RULE-SET,feishu-lark,DIRECT
```

[代理配置仓库](https://github.com/hht50/proxy-client-configs) 提供现有 Mihomo 配置和客户端资料。

### 远程桌面分流验证

- Surge Mac 在本机配置中按应用包路径识别辅助进程。共享列表只存放域名与精确进程名。
- Mihomo 的 Windows 定制 AnyDesk 另按标准安装路径匹配。便携版改名后，应按实际进程补充精确规则。
- OpenClash 使用同一份 classical 列表，按可见的 nomachine.com、teamviewer.com、teamviewer.cn、anydesk.com 等域名分流。下游设备连接裸 IP 时，在客户端核对进程和目标地址，不按公共端口统一直连。
- 验收时分别检查控制会话、文件传输和中继连接的实际策略。仅命中官网不代表远控通道也已命中。

## 规则目录

### 办公与设备

| 规则集 | 用途 | 订阅地址 |
| --- | --- | --- |
| [飞书 · Lark](Services/Feishu.list) | 飞书中国版和 Lark 国际版 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Services/Feishu.list) |
| [Microsoft 直连](Microsoft/Direct.list) | Microsoft 通用域名直连 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Microsoft/Direct.list) |
| [小米互联](Xiaomi/HyperConnect.list) | 实测域名和 IP | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Xiaomi/HyperConnect.list) |
| [公司办公与认证](Services/Company-Office.list) | 企业服务域名 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Services/Company-Office.list) |
| [求职](Jobfind) | 求职站点 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Jobfind) |

### AI 专用规则

| 规则集 | 用途 |
| --- | --- |
| [ChatGPT.list](AI/ChatGPT.list) | ChatGPT、OpenAI、Codex |
| [Gemini.list](AI/Gemini.list) | Gemini、AI Studio、NotebookLM |
| [AI-Overseas.list](AI/AI-Overseas.list) | AI·全球 |
| [Apple-Intelligence.list](AI/Apple-Intelligence.list) | Apple Intelligence、Siri、Apple Relay |
| [Copilot.list](AI/Copilot.list) | Microsoft Copilot、Designer 和 GitHub Copilot，优先于 Microsoft 通用直连 |

### AI 上游规则参考

[VPSDance Global AI（Surge 订阅地址）](https://cdn.jsdelivr.net/gh/VPSDance/ai-proxy-rules@main/rules/surge/global.list) 收录全球 AI 服务的分流规则，可用于检索域名、核对覆盖范围和补充本仓库的 [AI·全球规则集](AI/AI-Overseas.list)。[上游项目](https://github.com/VPSDance/ai-proxy-rules)

如需在 Surge 中单独引用，可以在 `[Rule]` 中加入以下规则，策略组名称按实际配置填写。

```ini
RULE-SET,https://cdn.jsdelivr.net/gh/VPSDance/ai-proxy-rules@main/rules/surge/global.list,AI·全球
```

### 通信与推送

| 规则集 | 用途 | 订阅地址 |
| --- | --- | --- |
| [合并推送](Apple/Push-Unified.list) | Surge 统一走 `Apple 推送` 策略组 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Apple/Push-Unified.list) |
| [Apple 推送](Apple/Push.list) | APNs 域名、IPv4 和 IPv6 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Apple/Push.list) |
| [极光推送](AppServices/JPush.list) | JPush 服务 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/AppServices/JPush.list) |
| [LINE](LINE) | LINE 服务 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/LINE) |
| [Zalo](zalo.list) | 越南即时通信 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/zalo.list) |
| [Yeetalk](yeetalk.list) | 语言交流应用 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/yeetalk.list) |
| [Meta AI · Muse](Meta/Muse.list) | Muse 和 Meta AI 域名 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Meta/Muse.list) |

### 媒体规则 · 统一目录

所有媒体规则已集中归档到 **[Media 媒体总目录](Media/README.md)**，下设中国大陆、日本、韩国、Proxy、Global、Emby、Metadata、Social、Adult 子目录。

| 常用入口 | 说明 |
| --- | --- |
| [中国大陆直连](Media/China/ChinaShortDrama.list) | 国内短剧、悦听吧、体育直播、Emby 直连 |
| [日本媒体](Media/Japan/JapanMedia.list) | 日本出口 |
| [韩国媒体](Media/Korea/KoreaMedia.list) | 韩小圈、SOOP |
| [媒体代理合并清单](Media/Proxy/Media-Proxy.list) | Surge 香港智选，覆盖追番、图片、歌词、TMDB、Trakt 和 IntroDB |
| [基础媒体代理](Media/Proxy/Proxy.list) | Mihomo 仍使用的基础清单 |
| [Emby 专项](Media/Emby/) | 服务、直连及代理线路 |
| [影视元数据与歌词](Media/Metadata/) | TMDB、Trakt、IntroDB、歌词 |
| [媒体社交](Media/Social/) | TikTok |
| [成人媒体](Media/Adult/General.list) | 通用及越南版 |

Surge 的影视区使用 Emby 直连、Emby 代理、媒体代理合并清单和成人媒体四份规则。Mihomo 仍有独立的媒体订阅。

### 地区与网络

| 规则集 | 用途 | 订阅地址 |
| --- | --- | --- |
| [通用代理](Proxy/Proxy.list) | Surge 绑定香港智选 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Proxy/Proxy.list) |
| [越南通用](vngeneral) | 越南地区通用规则 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/vngeneral) |
| [英国](unitedkingdom) | 英国地区规则 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/unitedkingdom) |
| [俄罗斯](russia.list) | 俄罗斯地区规则 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/russia.list) |
| [韩国](korea.list) | 韩国地区规则 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/korea.list) |
| [新加坡线路](Network/Singapore.list) | 指定使用新加坡线路的主机 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Network/Singapore.list) |

### 应用例外与拦截

| 规则集 | 用途 | 订阅地址 |
| --- | --- | --- |
| [Quora](quora.list) | 问答平台 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/quora.list) |
| [官服规则](guanfu.list) | 现有官服分流清单 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/guanfu.list) |
| [反诈规则](Fanzha) | 现有反诈相关清单 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Fanzha) |
| [Apple 广告端点](Apple/Ads-PreMatch.list) | Surge 可在引用行配置预匹配 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Apple/Ads-PreMatch.list) |
| [拦截例外](Overrides/Reject.list) | 广告与追踪端点 | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Overrides/Reject.list) |

### 两份配置共用的补充规则

| 规则集 | 用途 | 订阅地址 |
| --- | --- | --- |
| [开发服务直连](Services/Developer-Direct.list) | NewCLI 和 DuckCoding | [Raw](https://raw.githubusercontent.com/hht50/proxy-routing-rules/main/Services/Developer-Direct.list) |

## 维护说明

- [越南通用](vngeneral)用于当前 Mihomo 配置。[vietnam.list](vietnam.list)保留独立条目，合并前逐条核对用途。
- 成人媒体通用版统一使用 [Media/Adult/General.list](Media/Adult/General.list)，Surge、Mihomo 和 Stash 可引用同一个 Raw 地址。
- [台湾 IPv4 清单](dailoanip.list)的来源和生成日期尚未核实。启用前先核对网段归属与更新方式。
- [Gameupdate](Gameupdate)按游戏资源域名匹配。需要补游戏下载节点时，按日志添加具体主机，避免把共享 CDN 的其他业务一起直连。
- [Steam 登录 CM](Game/Steam-Login.list)用于国际版连接管理服务器。放在 SteamCN 及游戏下载直连规则之前，绑定 `Steam`；保留 `steamcontent.com`、连通性探测及原有下载规则。2026-12-26 已在 Surge Mac 回读验证匹配，客户端账号登录结果待确认。
- [Steam 游戏下载](Game/Steam-Download.list)配套 [Steam 非下载业务](Game/Steam-Proxy.list)。先匹配下载直连，再匹配非下载服务走 Steam，最后将 Steam 进程及子进程绑定 Steam。两份列表须位于 SteamCN / GameDownload 等通用直连规则之前。仅游戏内容 CDN 直连；客户端更新、云存档、用户资源及连接检测走 Steam。旧 Steam-Login.list 保留兼容。
- [Meta 社交旧清单](facebook.list)含 Facebook、Instagram 和 ASN 匹配，引用前核对客户端支持与策略范围。


- 域名需要连同子域名匹配时使用 `DOMAIN-SUFFIX`，单一主机使用 `DOMAIN`。共用域名（如 `meta.com`）修改前应核对命中顺序。
- 规则统一在 `main`。成人媒体通用版和越南版分别按各自的匹配范围维护。
- 修改后刷新规则集，用客户端日志检查命中。如果改了 provider 定义、策略或顺序，刷新整份配置。

<details>
<summary>原有 Surge 策略与参数备忘</summary>

| 策略 | 规则与参数 |
| --- | --- |
| `DIRECT` | 小米互联、合并直连、豆瓣、Microsoft、Parallels、字节跳动。IP 直连带 `no-resolve`，公司办公规则带 `extended-matching` |
| `Apple 推送` | Surge 使用 [合并推送](Apple/Push-Unified.list)。Mihomo 仍分别引用 APNs 与极光推送 |
| `REJECT` | 拦截例外。Apple 广告端点在 Surge 引用行带 `pre-matching` |
| 地区策略 | Mihomo 的极光推送用香港负载均衡，Surge 的歌词走香港智选，日本媒体用日本智选，新加坡线路用新加坡智选 |
| `Yellow` | 下载与支付、成人媒体。成人媒体带 `no-resolve` |

</details>
