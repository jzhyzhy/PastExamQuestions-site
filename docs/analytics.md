# 访客统计（Cloudflare Web Analytics）

本站自 2026-12-29 起使用 [onlinechoice.com.au](https://onlinechoice.com.au/)。GitHub Pages 从 `main` 分支根目录发布，根目录的 `CNAME` 只写一行 `onlinechoice.com.au`。
访客统计用 **Cloudflare Web Analytics**，由 Cloudflare 在边缘自动注入 beacon。

**本仓库里没有任何统计代码，也不需要有。** 见下方「不要手动加 beacon」。

## 当前架构

```
访客 → Cloudflare 边缘（代理，注入 beacon）→ GitHub Pages（源站）
```

- 域名在 Crazy Domains 注册，DNS 由 Cloudflare（Free）托管。
- 权威 NS 为 `cecelia.ns.cloudflare.com` 和 `curt.ns.cloudflare.com`。
- Cloudflare 到 GitHub Pages 的 SSL/TLS 模式为 **Full (strict)**。

## DNS 记录清单

以下记录在 Cloudflare 的 `onlinechoice.com.au` 区域管理。`@` 表示根域名。

| 类型 | 名称 | 内容 | 代理 |
|---|---|---|---|
| A ×4 | `@` | `185.199.108.153` / `185.199.109.153` / `185.199.110.153` / `185.199.111.153` | 橙云 |
| AAAA ×4 | `@` | `2606:50c0:8000::153` / `2606:50c0:8001::153` / `2606:50c0:8002::153` / `2606:50c0:8003::153` | 橙云 |
| CNAME | `www` | `jzhyzhy.github.io` | 橙云 |
| TXT | `_github-pages-challenge-jzhyzhy` | GitHub 域名归属验证串，**不可删除** | 仅 DNS |
| MX ×5 | `@` | Google 邮件服务，保留现有目标和优先级 | 仅 DNS |
| CNAME ×5 | `calendar`、`docs`、`groups`、`mail`、`sites` | `ghs.googlehosted.com` | 灰云 |

Google 的 MX 和 CNAME 记录与网站无关，迁移或排查网站时请保持原样。

## 旧域名跳转

Cloudflare Redirect Rule 将 `onlinechoice.online` 和 `www.onlinechoice.online` 以 HTTP 301 跳转至 `https://onlinechoice.com.au/`。
旧域名将于 2027-02-17 到期，不续费。到期后请直接使用新域名。

## 遇到 HTTP 526 时

1. 在新域名的 Cloudflare DNS 中，将 `@` 的 A、AAAA 记录和 `www` 的 CNAME 临时切为灰云（仅 DNS），保留原记录值。
2. 等待 GitHub Pages 重新签发证书，确认根域名和 `www` 的 HTTPS 均正常。
3. 将上述记录切回橙云，保持 **Full (strict)**。复查首页返回 200、[CNAME](https://onlinechoice.com.au/CNAME) 只含 `onlinechoice.com.au`，并按下文验证统计注入。

## 统计是怎么开的

Cloudflare Dashboard → **Analytics & Logs → Web Analytics** → 站点 `onlinechoice.com.au`
→ **Manage site** → Real User Measurements (RUM) 选 **Enable**
（"The JS Snippet will be automatically injected"）。

选 Enable 的前提是域名已经橙云代理。Cloudflare 会在边缘往每个 HTML 页面注入
beacon，上报端点是本域名下的 `/cdn-cgi/rum`。

当前站点已启用 RUM 自动注入。临时切为灰云期间，访问会绕过 Cloudflare，统计可能出现空缺。

## 不要手动加 beacon

**不要**往 HTML 里贴 `static.cloudflareinsights.com/beacon.min.js` 的片段。
边缘已经注入了，再贴一份会变成两个 beacon，可能重复计数。

这一点对上游 master 仓库的页面模板同样适用 —— 本仓库的页面是生成出来的，
但统计不依赖生成产物，所以模板里也什么都不用加。

## 在哪里看数据

**Analytics & Logs → Web Analytics**（账户层级，不在域名菜单里）：

- 访问量（page views）、独立访问（visits）
- 热门页面、来源站点（referrers）
- 国家/地区、设备、浏览器、操作系统
- Core Web Vitals（LCP / INP / CLS）

数据有几分钟延迟。

## 两套统计的区别

| | Web Analytics | 域名 → Analytics（zone 层） |
|---|---|---|
| 原理 | 浏览器 JS beacon | 边缘服务端计数 |
| 会被广告拦截器挡 | 会 | 不会 |
| 包含爬虫/机器人 | 默认过滤 | 全部计入 |
| 适合看 | 真人访问行为 | 总流量、带宽、缓存命中、错误率 |

两边数字对不上是正常的。看真人用前者，看流量用后者。

## 怎么验证注入还在工作

1. 浏览器打开站点，Ctrl+U 看源码，`</body>` 前应有一个
   `<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/…"`
   并带 `integrity` 属性 —— 这两个特征说明是边缘注入的，不是手写的
2. F12 → Network → 过滤 `rum` → 刷新，应有一条 `/cdn-cgi/rum` 请求返回 **204**

如果第 1 步搜不到，先确认记录还是橙云；如果第 2 步被 blocked，是本机广告拦截插件，
换无痕窗口测。

## 可选：更细的自建统计

想统计「某一道题被点开多少次」这类业务指标，Web Analytics 做不到。
需要另做 Cloudflare Worker + KV/D1：页面 `fetch()` 上报事件，Worker 写 KV，
再做一个受 Cloudflare Access 保护的后台页读取。目前未实现。
