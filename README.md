<p align="center"><img src="assets/readme-banner.svg" alt="FreeVPN Node：免费节点订阅聚合" width="100%"></p>

# 免费节点订阅

<p align="center">
  <a href="https://github.com/liao-zc/FreeVPN_Node/stargazers"><img src="https://img.shields.io/github/stars/liao-zc/FreeVPN_Node?style=for-the-badge&logo=github&label=Stars" alt="GitHub Stars"></a>
  <a href="https://github.com/liao-zc/FreeVPN_Node/actions/workflows/update.yml"><img src="https://img.shields.io/github/actions/workflow/status/liao-zc/FreeVPN_Node/update.yml?branch=main&style=for-the-badge&logo=github-actions&label=自动更新" alt="自动更新状态"></a>
  <img src="https://img.shields.io/badge/更新频率-每6小时-16a085?style=for-the-badge" alt="每6小时检查更新">
  <img src="https://img.shields.io/badge/协议-多协议-5661b3?style=for-the-badge" alt="多协议订阅">
</p>

## 🔄 每日自动更新 · 当前订阅更新时间

> ### 🕒 **订阅文件最近更新时间**
> ## **2026-12-29 22:43:13 北京时间**
> UTC：2026-12-29 14:43:13 UTC  ·  [查看自动更新记录](https://github.com/liao-zc/FreeVPN_Node/actions/workflows/update.yml)

本仓库通过 GitHub Actions **每天自动运行 4 次**，按 UTC 时间 00:00、06:00、12:00、18:00 检查并尝试刷新公开节点订阅。GitHub 调度可能延迟；上面的时间以本仓库最近一次发布的订阅文件为准。

## 🌐 节点用途

这里汇集公开来源的免费代理 / VPN 节点，并定时整理为可导入客户端的订阅。将订阅添加到 Clash / Mihomo、V2Ray 等客户端后，可以选择节点转发网络流量，建立个人代理连接；这类节点也常被称作“梯子”或“翻墙节点”。

如果你正在找免费 VPN 节点、Clash / Mihomo 订阅，或 VMess、VLESS、Shadowsocks、SSR、Trojan、Hysteria2 等协议的节点，可以从下方精选订阅开始。节点来自公开来源，可用性会随时间变化。

## 🧩 精选订阅和全量订阅有什么区别？

> **精选订阅是全量订阅中的测速优选子集。** 两者来自同一批已解析的公开来源，区别在于精选订阅增加了真实代理下载测速筛选，并按测速结果排序。

### ⭐ 精选订阅：测速优先

- **收录规则：** 只收录通过速度测试的节点，按实测下载速度从高到低排序，最多保留 30 个。
- **适合场景：** 想快速导入较小的节点列表时使用。

### 📚 全量订阅：尽可能完整

- **收录规则：** 收录来源中成功解析并去重的支持协议节点；不按测速结果过滤，也没有 30 个节点的数量上限。
- **适合场景：** 想自行筛选，或查看更完整的节点集合时使用。

### 精选节点的判定规则

1. 从公开来源解析并去重支持的节点链接；无法解析的内容不会进入订阅。
2. 使用 Mihomo 建立真实代理隧道进行下载测速；默认至少成功下载 256 KiB 才计为测速通过。
3. 将测速通过的候选节点按实测下载速度从高到低排序，精选综合订阅最多保留前 30 个。

> 测速通过只表示本轮测试时节点成功完成下载，不保证之后持续可用；测速失败或未通过的节点仍可能保留在全量订阅中。

## 🚀 快速开始

复制下方订阅链接，导入支持相应格式的客户端即可。手机也可扫描二维码导入。

| 推荐入口 | 格式 | 主订阅 | 备用订阅 |
| --- | --- | --- | --- |
| ⭐ 精选节点 | 多协议 | [复制链接](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/selected.txt) | [备用链接](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/selected.txt) |
| Clash / Mihomo | YAML | [复制链接](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/clash.yaml) | [备用链接](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/clash.yaml) |
| 全量节点 | 多协议 | [复制链接](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/all.txt) | [备用链接](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/all.txt) |

<table align="center"><tr>
<td align="center"><strong>⭐ 精选订阅 · 主站（Raw）</strong><br><a href="https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/selected.txt"><img src="qrcodes/main-selected.png" alt="精选订阅主站二维码" width="220"></a></td>
<td align="center"><strong>⭐ 精选订阅 · 备用站（CDN）</strong><br><a href="https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/selected.txt"><img src="qrcodes/backup-selected.png" alt="精选订阅备用站二维码" width="220"></a></td>
</tr><tr>
<td align="center"><strong>📚 全量订阅 · 主站（Raw）</strong><br><a href="https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/all.txt"><img src="qrcodes/main-all.png" alt="全量订阅主站二维码" width="220"></a></td>
<td align="center"><strong>📚 全量订阅 · 备用站（CDN）</strong><br><a href="https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/all.txt"><img src="qrcodes/backup-all.png" alt="全量订阅备用站二维码" width="220"></a></td>
</tr></table>

## 📦 所有订阅格式

主站使用 GitHub Raw，备用站使用 jsDelivr CDN；若一个地址无法访问，可切换另一个。

| 订阅 | 主订阅 | 备用订阅 |
| --- | --- | --- |
| 精选综合订阅（多协议） | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/selected.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/selected.txt) |
| Clash / Mihomo | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/clash.yaml) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/clash.yaml) |
| V2Ray（VMess / VLESS / Trojan） | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/v2ray.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/v2ray.txt) |
| SS / SSR（兼容） | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/ss-ssr.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/ss-ssr.txt) |
| Shadowsocks | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/ss.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/ss.txt) |
| ShadowsocksR | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/ssr.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/ssr.txt) |
| VMess | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/vmess.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/vmess.txt) |
| VLESS | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/vless.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/vless.txt) |
| SOCKS | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/socks.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/socks.txt) |
| HTTP | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/http.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/http.txt) |
| Trojan | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/trojan.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/trojan.txt) |
| WireGuard | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/wireguard.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/wireguard.txt) |
| Hysteria2 | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/hysteria2.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/hysteria2.txt) |
| 全量节点（多协议） | [Raw](https://raw.githubusercontent.com/liao-zc/FreeVPN_Node/main/subscriptions/all.txt) | [CDN](https://cdn.jsdelivr.net/gh/liao-zc/FreeVPN_Node@main/subscriptions/all.txt) |

## 🧭 节点如何整理

<p align="center"><img src="assets/update-flow.svg" alt="订阅更新流程：收集、解析、去重、连通性与速度筛选、发布" width="100%"></p>

项目从公开来源收集订阅，解析支持的协议，去重并进行连通性与下载速度筛选，再生成多种订阅格式。精选列表按下载速度排序，每组最多保留 30 个节点。

## 📡 公开订阅来源

下列订阅来自其他公开项目，更新时间和可用性由来源仓库决定。

- [free-nodes/clashfree](https://github.com/free-nodes/clashfree) · 更新于 2026-12-29 · ⭐ 17977
  - [订阅文件](https://raw.githubusercontent.com/free-nodes/clashfree/main/sub.yml)
- [chengaopan/AutoMergePublicNodes](https://github.com/chengaopan/AutoMergePublicNodes) · 更新于 2026-12-29 · ⭐ 8646
  - [订阅文件](https://raw.githubusercontent.com/chengaopan/AutoMergePublicNodes/master/snippets/nodes.yml)
  - [订阅文件](https://raw.githubusercontent.com/chengaopan/AutoMergePublicNodes/master/snippets/proxy.yml)
  - [订阅文件](https://raw.githubusercontent.com/chengaopan/AutoMergePublicNodes/master/snippets/nodes_CA.yml)
- [proxifly/free-proxy-list](https://github.com/proxifly/free-proxy-list) · 更新于 2026-12-29 · ⭐ 7284
  - [订阅文件](https://raw.githubusercontent.com/proxifly/free-proxy-list/main/proxies/all/data.txt)
  - [订阅文件](https://raw.githubusercontent.com/proxifly/free-proxy-list/main/proxies/all/data.json)
  - [订阅文件](https://raw.githubusercontent.com/proxifly/free-proxy-list/main/proxies/all/data.yaml)
- [Aethersailor/Custom_OpenClash_Rules](https://github.com/Aethersailor/Custom_OpenClash_Rules) · 更新于 2026-12-29 · ⭐ 6960
  - [订阅文件](https://raw.githubusercontent.com/Aethersailor/Custom_OpenClash_Rules/main/cfg/yaml/Custom_Clash.yaml)
  - [订阅文件](https://raw.githubusercontent.com/Aethersailor/Custom_OpenClash_Rules/main/cfg/yaml/Custom_Clash_GFW.yaml)
  - [订阅文件](https://raw.githubusercontent.com/Aethersailor/Custom_OpenClash_Rules/main/cfg/yaml/Custom_Clash_Full.yaml)
- [VPN-Subcription-Links/ClashX-V2Ray-TopFreeProxy](https://github.com/VPN-Subcription-Links/ClashX-V2Ray-TopFreeProxy) · 更新于 2026-12-29 · ⭐ 5975
  - [订阅文件](https://raw.githubusercontent.com/VPN-Subcription-Links/ClashX-V2Ray-TopFreeProxy/main/combine/v2ray.config.txt)
  - [订阅文件](https://raw.githubusercontent.com/VPN-Subcription-Links/ClashX-V2Ray-TopFreeProxy/main/combine/clash.config.yaml)
- [snakem982/proxypool](https://github.com/snakem982/proxypool) · 更新于 2026-12-29 · ⭐ 2418
  - [订阅文件](https://raw.githubusercontent.com/snakem982/proxypool/main/source/clash-meta-2.yaml)
  - [订阅文件](https://raw.githubusercontent.com/snakem982/proxypool/main/source/v2ray-2.txt)
- [cbusifabcap/daily_free_vpn](https://github.com/cbusifabcap/daily_free_vpn) · 更新于 2026-12-29 · ⭐ 565
  - [订阅文件](https://raw.githubusercontent.com/cbusifabcap/daily_free_vpn/main/sub/URI.yml)
  - [订阅文件](https://raw.githubusercontent.com/cbusifabcap/daily_free_vpn/main/sub/ClashMeta.yml)
- [ts-sf/fly](https://github.com/ts-sf/fly) · 更新于 2026-12-29 · ⭐ 727
  - [订阅文件](https://raw.githubusercontent.com/ts-sf/fly/main/clash)
  - [订阅文件](https://raw.githubusercontent.com/ts-sf/fly/main/v2)
- [ermaozi01/free_clash_vpn](https://github.com/ermaozi01/free_clash_vpn) · 更新于 2026-12-29 · ⭐ 874
  - [订阅文件](https://raw.githubusercontent.com/ermaozi01/free_clash_vpn/main/subscribe/clash.yml)
  - [订阅文件](https://raw.githubusercontent.com/ermaozi01/free_clash_vpn/main/subscribe/v2ray.txt)

## ⚠️ 使用提示

- 免费节点可能随时失效、拥堵或被移除；测速结果不代表任何时刻都能连接。
- 节点由公开来源提供，请自行判断信任程度；避免通过不可信节点传输敏感信息。
- 请遵守所在地法律法规及服务条款，并尊重各来源项目的使用说明。
- 本项目仅整理公开订阅信息，不提供节点服务或可用性保证。

## ☕ 如果这个项目帮到了你

本项目由个人维护。觉得有用的话，欢迎点亮 **⭐ Star**、分享给需要的朋友，或自愿请作者喝杯咖啡。感谢支持！

<table align="center"><tr>
<td align="center"><img src="assets/donate-alipay.png" alt="支付宝赞赏二维码" width="244"></td>
<td align="center"><img src="assets/donate-wechat.jpg" alt="微信赞赏二维码" width="260"></td>
</tr><tr><td align="center">支付宝</td><td align="center">微信支付</td></tr></table>

<sub>赞赏完全自愿，不影响订阅内容或更新。</sub>

---

[⭐ Star 本项目](https://github.com/liao-zc/FreeVPN_Node) · [自动更新记录](https://github.com/liao-zc/FreeVPN_Node/actions/workflows/update.yml) · [提交问题](https://github.com/liao-zc/FreeVPN_Node/issues)
