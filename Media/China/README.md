# 🇨🇳 中国大陆 · 直连规则

**通用规则集**  [ChinaShortDrama.list](ChinaShortDrama.list)（包含国内短剧、悦听吧 `yuetingba.cn`、蜘蛛直播与绿茵直播六个域名等，客户端绑定 `DIRECT`）。

普通直连域名追加到通用规则集。以下业务需要单独设置优先级。

- [小红书与 RedNote](XiaoHongShu.list) 绑定 `DIRECT`，排在 [监测端点拦截](../../Overrides/Reject.list) 之后、浏览器进程规则之前。共享风控域名 fengkongcloud.com 保留在客户端原有的普通直连位置。
- [国内字节跳动业务](ByteDance-Direct.list) 绑定 `DIRECT`，优先于 [TikTok](../Social/TikTok.list)。共享图片 CDN 只补充已确认的具体主机。

旧顶层副本已删除，统一使用本目录主规则集。
