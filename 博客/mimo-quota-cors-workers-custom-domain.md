---
title: 纯静态页面的天花板与破局：给 AI 额度面板接入小米 MiMo 的完整踩坑记录
description: 小米 MiMo 财务接口不开放跨域，纯静态面板直连无门；部署 Cloudflare Worker 转发后却发现
  workers.dev 在国内被 DNS 污染 + SNI 阻断双重封锁。本文记录从 CORS 实测、代理方案设计到自定义域名破局的全过程。
pubDate: 2026-12-04
tags:
  - Cloudflare Workers
  - CORS
  - 纯静态站点
  - 排坑实录
draft: false
slug: mimo-quota-cors-workers-custom-domain
---

## 背景：一个不信任任何服务器的余额面板

我给自己写了个纯静态的 AI 额度面板 [Module](https://fbxiaomo.github.io/module/)：一个 HTML + 几个 JS 文件，部署在 GitHub Pages，浏览器直连各家 AI 服务商的余额接口，凭证用 AES-GCM 加密后只存在本机浏览器里。DeepSeek、Moonshot、SiliconFlow、OpenRouter、OpenCode Go 五家的财务接口都实测允许跨域，纯静态直连没问题。

直到我想加上小米 MiMo。

## 第一个发现：接口是有的，但 CORS 拦死了

小米 2026-11-03（V2.2.0）上线了账务查询 OpenAPI，文档很规范：

| 接口 | 鉴权 | 返回 |
| --- | --- | --- |
| `GET api.xiaomimimo.com/v1/platform/balance` | `sk-` Key | 现金/赠金/冻结/总可用余额 |
| `GET token-plan-cn.xiaomimimo.com/v1/platform/token_plan` | `tp-` Key | 积分总额度/已用/剩余、周期起止 |
| `GET api.xiaomimimo.com/v1/platform/usage/daily` | `sk-` Key | 按日 token 用量与消费金额 |

但实测下来，这三个财务端点**全都不返回 `Access-Control-Allow-Origin`**：

```text
# GET 带 Origin 请求头 → 401 错误体很规范，但响应头没有任何 CORS 声明
HTTP/1.1 401
{"error":{"message":"Invalid API key.","type":"invalid_request_error",...}}

# OPTIONS 预检 → 网关压根不处理
HTTP/1.1 404
{"error":{"message":"Not found.",...}}
```

浏览器里的 fetch 对此只有一个结果：`Failed to fetch`。纯静态页面在 CORS 面前没有任何绕过的余地——这是浏览器的安全模型，不是 bug。

顺带一提，小米的 `/v1/models` 是开放跨域的，说明只是财务端点没放开，不是域名级问题。而桌面端工具（如 token-monitor）走的 Console Cookie 私有接口是另一条路，与 API Key 无关，纯静态页面做不了也不该做。

## 方案：Cloudflare Worker 转发

思路很直接：Worker 做一个「带 CORS 头的反向代理」，把请求原样转给小米，响应原样带回并补上 `Access-Control-Allow-Origin`。关键的安全边界只有三条：

1. **白名单转发**：只允许转发到小米的两个域名、三个财务路径，其他 URL 一律拒绝——防止 Worker 被当成开放代理滥用。
2. **最小头透传**：只透传 `authorization`、`api-key`、`accept`、`content-type` 四个头。
3. **信任边界讲清楚**：用户的 Key 会明文经过这个 Worker，所以只部署给自己用，设置界面里用红字警告。

部署很快：Cloudflare Dashboard → Workers → 粘贴代码 → Deploy，得到 `https://xiaomimimo.<account>.workers.dev`。

然后，真正的坑来了。

## 第二个发现：workers.dev 在国内被双重封锁

把 Worker 地址填进面板，刷新，超时。curl 直接测：

```text
# 本地 DNS 解析
xiaomimimo.xxx.workers.dev  A     31.13.73.9      ← Facebook 的网段！

# 阿里 DoH 权威解析
xiaomimimo.xxx.workers.dev  A     173.244.209.150 ← 也不是 Cloudflare 网段
```

**DNS 污染**。但换 DNS 没用，因为还有第二层：

```text
# 强制连 Cloudflare 真实边缘 IP + 我的 workers.dev 域名 SNI
HTTP 000, 耗时 0.26s    ← 秒断，连接被即刻重置

# 同一台机器、同一个 IP，换 workers.cloudflare.com 的 SNI
HTTP 301, 耗时 0.90s    ← 完全正常
```

这是 **SNI 阻断**的教科书式特征：IP 是好的，TLS 握手一报出 `*.workers.dev` 就被掐。也就是说 GFW 对整个 `workers.dev` 后缀做了「DNS 污染 + SNI 阻断」双重封锁，换什么 DNS 都救不回来。

> 有意思的是，我去年部署在 workers.dev 上的另一个 Worker（博客的 OAuth 代理）当时还是通的。这个封锁是渐进收紧的，今天还能用的域名不代表明天还能用。

## 破局：Worker 绑定自定义域名

我的域名 `xiaomorrow.top` 托管在 Cloudflare（这正好是使用 Worker 的前置条件）。Cloudflare Worker 支持绑定自定义域名（Custom Domain）：把 `mimo.xiaomorrow.top` 这个主机名认领给 Worker，流量直接从 Cloudflare 边缘走，SNI 报的是我自己的域名——不在封锁名单里。

操作路径（Dashboard）：Workers → 目标 Worker → Settings → Domains & Routes → Add → Custom domain。也可以走 API：

```bash
curl -X PUT "https://api.cloudflare.com/client/v4/accounts/<account_id>/workers/domains" \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"zone_id":"<zone_id>","hostname":"mimo.xiaomorrow.top","service":"xiaomimimo","environment":"production"}'
```

绑定后 Cloudflare 自动创建一条占位 AAAA 记录（`100::`），真实流量路由在边缘完成。我域名下原有的 GitHub Pages（根域）、天气 Worker（`weather` 子域）等记录**全部不受影响**——自定义域只认领单个主机名，这是它和路由规则（Routes）的区别。

验证链路，从国内直连：

```text
# DNS 正确解析到 Cloudflare 真实网段
mimo.xiaomorrow.top  A  104.21.30.170 / 172.67.173.67

# 完整转发链路（无效 Key，期待小米原始 401 透传回来）
HTTP/1.1 401 Unauthorized
Access-Control-Allow-Origin: *
{"error":{"message":"Invalid API key.",...}}
```

全链路通了：面板 → `mimo.xiaomorrow.top`（Cloudflare 边缘，不被墙）→ Worker → 小米接口，响应带 CORS 头回浏览器。填上真实 Key，余额数据正常显示。

## 收尾：错误分类也是一种诚实

验收时遇到一个小插曲：`tp-` Key 查询返回 `No active token plan for this API key`，面板把它归类成了「凭证无效」——吓人且误导。实际上这句话的意思是 Key 本身有效，只是名下没有生效中的 Token Plan（未开通或已过期，我的情况是后者）。

修复方式是在适配器里把这类业务错误转成独立错误码：

```js
if (err.code === 'AUTH' && /no active token plan/i.test(err.message)) {
  throw new AdapterError('Key 有效，但该账号没有生效中的 Token Plan（未开通或已过期）', {
    code: 'NO_PLAN',
  });
}
```

前端对应显示「无生效套餐」而不是「凭证无效」。错误提示的分寸感很重要：技术上是同一个 401，用户视角是两件完全不同的事。

## 复盘：三层问题，三层解决

| 层 | 问题 | 解决 |
| --- | --- | --- |
| 应用层 | 小米财务接口不开 CORS | Worker 反向代理补 CORS 头，白名单限定转发目标 |
| 网络层 | `*.workers.dev` 被墙（DNS 污染 + SNI 阻断） | Worker 绑定自己的域名，SNI 不在封锁名单 |
| 产品层 | 公开部署时陌生访客没有代理 | 诚实降级：默认显示「接口未开放跨域」+ 两分钟自建代理的指引；不内置公共代理，因为共享代理 = 所有用户的 Key 明文过我的账号 |

这套方案的可复制性很好：任何「纯静态页面 + 接口不开 CORS」的组合都可以套用。前提只有两个——域名托管在 Cloudflare，以及接受「Key 明文经过自己的 Worker」这个信任边界（自用场景下这不是问题，公开服务就要想清楚了）。

相关代码都在 [Module 仓库](https://github.com/fbxiaomo/module)：适配器在 `docs/adapters/mimo.js`，Worker 模板在 `proxy/worker.js`。
