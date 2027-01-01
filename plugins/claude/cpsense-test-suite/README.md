# CPSENSE 综合版 · 隔离测试 / CPSENSE All-in-One

![CPSENSE](./assets/cpsense.svg)

用同一个已授权工作区查看 Google Ads 投放、GA4 流量、AdSense 与 Ad Manager（AdX）变现。对照已绑定网站的花费与预估收入，分别展示平台口径、币种、时区和数据缺口。Google Ads 可按账号权限预览并提交提案。

Review Google Ads delivery, GA4 traffic, and AdSense and Ad Manager (AdX) monetization in one authorized workspace. Compare spend and estimated revenue for a linked site while preserving metric definitions, currency, time zone, and data gaps. Preview and propose Google Ads changes where your account permissions allow.

## 可以这样问 / Starter prompts

- 让我选择网站，分列上周花费与预估收入，标注币种、时区和缺项。 / Compare last week’s site spend and estimated revenue. Flag gaps and mismatches.
- 比较最近两周的 Ads 点击和 GA4 会话，不把点击当成会话。 / Compare two weeks of Ads clicks and GA4 sessions. Keep the metrics distinct.
- 列出网站项目可查数据源，标出需要补授权或关联的来源。 / List site data sources. Flag missing permissions and links.
- 确认网络后用 get_adx_report 查上周每日收入。无匹配时允许自动创建隐藏报表。 / Use get_adx_report for daily revenue. Allow a hidden report if none matches.

## 验证连接 / Verify connection

> 请在 CPSENSE 综合版 连接调用 get_connection_status()，核对产品、工作区、资源与实际权限。若工具不可用，请用 get_capabilities 和 list_connected_accounts。可用时用 cpsense_help(path="tools/get_website_profit") 检查当前产品的工具是否可见。只核对连接并报告实际结果；没有结果时说明原因。

> In the CPSENSE All-in-One connection, call get_connection_status() to verify the product, workspace, resources, and permissions. If unavailable, use get_capabilities and list_connected_accounts. If available, use cpsense_help(path="tools/get_website_profit") to check tool visibility. Report actual connection results and explain any missing results.

[帮助 / Help](https://ads-mcp.cpsense.com/#contact-title) · [隐私政策 / Privacy](https://ads-mcp.cpsense.com/privacy.html) · [服务条款 / Terms](https://ads-mcp.cpsense.com/terms.html)
