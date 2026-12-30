# shadowrocket-rules

个人专属的 **Shadowrocket（小火箭）** 高性能策略分流配置，与 `tqsmmm-xyz` 订阅中心、家用/F50 **Honk eBPF 透明代理**及 [mihomo-tauri-proxy](https://github.com/tqsmmm/mihomo-tauri-proxy) 保持语义同构。

基于 `tqsmmm-xyz` 实测打标的 **6 大 AI 独立能力短标签**（`oai`/`ant`/`gem`/`cur`/`xai`/`meta`）与 `default` 主池精准分流，聚焦 **AI 生产力、DevOps、社媒与常用生态**，并配合 iOS 按需连接规避在透明代理 Wi-Fi 下二次套娃。

---

## 🚀 快速导入与配套设置

### 1. 导入远程配置
在 iOS 端打开 **Shadowrocket** → **配置** → 右上角 **`+`** → 粘贴 URL（二选一）：

```text
# 官方 Raw 直连地址
https://raw.githubusercontent.com/tqsmmm/shadowrocket-rules/master/lazy_group.conf

# 国内镜像加速地址
https://ghproxy.net/https://raw.githubusercontent.com/tqsmmm/shadowrocket-rules/master/lazy_group.conf
```

点击 **下载** 并选中生效。

### 2. 配套节点订阅参数（推荐）
从 `tqsmmm-xyz` 导入节点订阅时，使用跨网宽池参数并保留 `[g:...]` 分组与能力标签：

```text
?profile=honk&group=default,ai&keepOriginal=1&scene=roam
```

### 3. 配合家里 / F50 透明代理避免二次套娃
家里网关（`192.168.100.99`）与中兴 F50（`192.168.77.1`）均已开启 Honk 全局透明代理。建议在 Shadowrocket → **设置 → 按需连接（On Demand）**：
- 开启 **按需连接**；
- 在 **跳过代理的 Wi-Fi 列表（Exclude Wi-Fi）** 中填入 **家里 Wi-Fi SSID** 与 **`ZTE-F50-OpenWrt`**；
- 外出切回 5G/蜂窝或外部 Wi-Fi 时自动拉起 Shadowrocket，回到家里或连上 F50 自动断开让透明代理接管。

---

## 🎯 核心分流设计

| 策略分组 | 覆盖服务 / 规则 | 默认通道 |
| :--- | :--- | :--- |
| **OpenAI** | ChatGPT、`chat.com`、`sora.com`、`oaistatic.com`、`oaiusercontent.com` 等 | `OpenAI节点` (`g:oai`) |
| **Anthropic** | Claude 网页端及 API、`claude.com`、`claud.de`、`claudeusercontent.com` 等 | `Anthropic节点` (`g:ant`) |
| **Gemini** | Google Gemini、Antigravity (AGY)、DeepMind、CloudCode / `generativelanguage` | `Gemini节点` (`g:gem`) |
| **Cursor** | Cursor / Grok Build（CDN、插件市场与 `agentn` 直连，API 与 SpaceXSI 走代理） | `Cursor节点` (`g:cur`) |
| **xAI** | `x.ai`、`grok.com`、`grokipedia.com`、`grok.x.com` | `xAI节点` (`g:xai`) |
| **Meta** | `meta.ai`、`muse.ai`、`api.meta.ai`、`dev.meta.ai`、`auth.meta.com` | `Meta节点` (`g:meta`) |
| **GitHub** | GitHub 代码仓库、CDN、Raw、Assets、Gist | `PROXY` (`g:default`) |
| **DevOps** | Docker Hub、Cloudflare API / CDN | `PROXY`（可切 `DIRECT`） |
| **Telegram / Discord / YouTube / Google / Binance** | 社媒、流媒体、搜索与交易所 | `PROXY` |
| **苹果 / 微软 / 哔哩哔哩** | Apple 全家桶、微软生态、Bilibili | `DIRECT`（可手动切代理/换区） |
| **国内应用 & 自有域名** | 微信、百度、网易云、知乎、小红书、抖音、`tqsmmm.xyz`、机场入口域名等 | `DIRECT` |
| **全局兜底** | 取消 `China.list` 防中资出海域名误直连；`Global.list` 走代理，`GEOIP,CN` 直连，其余兜底代理 | `FINAL,PROXY` |

---

## ⚡ 地区自动测速选优

内置各地区 `url-test` 节点池（每 10 分钟测速选优，兼容 `keepOriginal=1` 原始机场名与统一命名）：
- 🇭🇰 **香港节点** · 🇹🇼 **台湾节点** · 🇯🇵 **日本节点** · 🇸🇬 **新加坡节点** · 🇺🇸 **美国节点** · 🌍 **其他节点**（含韩/欧/加/澳）

---

## 🛡️ 网络与安全配置

- **DoH / 系统 DNS 分离**：腾讯/阿里 DoH 搭配 `dns-direct-system = true`，2 秒超时回退系统 DNS，不绕开内网解析。
- **WebRTC 防泄露**：内置 STUN 伪造响应（`1.1.1.1` / `::1`）。
- **QUIC 优化**：针对代理流量屏蔽 UDP 443（`block-quic = all-proxy`），回退 HTTP/2 防止国际 UDP 限速丢包。
- **Tailscale / 局域网旁路**：`tun-excluded-routes` 放行 `100.64.0.0/10` 与私有网段。

---

## 🔄 配置同步与更新

在 Shadowrocket 的 **配置** 列表找到 `lazy_group.conf`，左滑点击 **从 URL 更新** 即可拉取最新配置。
