# Ad Manager（AdX） · 隔离测试 / Ad Manager (AdX)

![CPSENSE](./assets/cpsense.svg)

在已授权网络中查找、运行和续读互动报表。可按日期查看 AdX 收入和展示，匹配不到已有报表时允许自动创建隐藏报表。可提案资源的报表管理由工作台人工审批。

Find, run, and continue interactive reports in authorized Ad Manager networks. Query AdX revenue and impressions by date, with automatic creation of a hidden report when no match exists. Report management proposals require workspace review.

## 可以这样问 / Starter prompts

- 列出 Ad Manager 保存的互动报表，标出收入和展示字段。 / List saved Ad Manager reports. Flag revenue and impression coverage.
- 确认网络后用 get_adx_report 查上周每日收入。无匹配时允许自动创建隐藏报表。 / Use get_adx_report for daily revenue. Allow a hidden report if none matches.
- 按上次的 Ad Manager 请求号续读报表，避免重复运行。 / Continue the Ad Manager report by request ID. Avoid a duplicate run.

## 验证连接 / Verify connection

> 请在 Ad Manager（AdX） 连接调用 get_connection_status()，核对产品、工作区、资源与实际权限。若工具不可用，请用 get_capabilities 和 list_connected_accounts。可用时用 cpsense_help(path="tools/get_adx_report") 检查当前产品的工具是否可见。只核对连接并报告实际结果；没有结果时说明原因。

> In the Ad Manager (AdX) connection, call get_connection_status() to verify the product, workspace, resources, and permissions. If unavailable, use get_capabilities and list_connected_accounts. If available, use cpsense_help(path="tools/get_adx_report") to check tool visibility. Report actual connection results and explain any missing results.

[帮助 / Help](https://ads-mcp.cpsense.com/#contact-title) · [隐私政策 / Privacy](https://ads-mcp.cpsense.com/privacy.html) · [服务条款 / Terms](https://ads-mcp.cpsense.com/terms.html)
