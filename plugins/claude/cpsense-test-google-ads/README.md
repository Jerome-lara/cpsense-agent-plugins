# Google Ads · 隔离测试

![CPSENSE](./assets/cpsense.svg)

核对投放账号、搜索词、预算、转化和图片表现。预览否词、预算或创意变更，生成待审草稿，并按原请求号复盘。提交和审批取决于工作区及账号授权，提交提案后默认由人工审批。

Review Google Ads accounts, search terms, budgets, conversions, and image performance. Preview negatives, budget, and creative changes, prepare drafts for review, and evaluate results by request ID. Workspace and account permissions govern proposals and approvals. Proposals go to human review by default.

## 可以这样问 / Starter prompts

- 查过去 7 个完整日的搜索词，只列否词候选。 / Review the last 7 full days of search terms for negative candidates.
- 基于上周投放，给预算建议与依据，不创建提案。 / Recommend budgets from last week’s performance. Keep it advisory.
- 用原请求号复盘变更前后的购买与 CPA。 / Use the original request ID to compare purchases and CPA.
- 让我选择广告账号，对比最近 7 个完整日与前 7 天。按花费增幅列出转化减少的广告系列，附上花费和转化数。 / Let me select an ad account. Compare the last 7 full days with the previous 7. List campaigns with fewer conversions, ranked by increase in spend. Include spend and conversion counts.
- 按国家或地区汇总上周的花费、点击和转化，按原币花费从高到低排列，标出数据缺口。 / Summarize last week’s spend, clicks and conversions by country or region. Sort by spend in the original currency, highest first, and flag data gaps.

## 验证连接 / Verify connection

> 请在 Google Ads 连接调用 get_connection_status()，核对产品、工作区、资源与实际权限。若工具不可用，请用 get_capabilities 和 list_connected_accounts。可用时用 cpsense_help(path="tools/get_google_ads_performance") 检查当前产品的工具是否可见。只核对连接并报告实际结果；没有结果时说明原因。

> In the Google Ads connection, call get_connection_status() to verify the product, workspace, resources, and permissions. If unavailable, use get_capabilities and list_connected_accounts. If available, use cpsense_help(path="tools/get_google_ads_performance") to check tool visibility. Report actual connection results and explain any missing results.

[帮助 / Help](https://ads-mcp.cpsense.com/#contact-title) · [隐私政策 / Privacy](https://ads-mcp.cpsense.com/privacy.html) · [服务条款 / Terms](https://ads-mcp.cpsense.com/terms.html)
