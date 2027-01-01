# AdSense · 隔离测试

![CPSENSE](./assets/cpsense.svg)

查询已授权发布商的网站、广告单元、展示和预估收入。比较已有自定义渠道时保留币种和数据缺口，并标注可能重叠的收入。支持在有提案权的资源上预览渠道变更，由工作台人工审批。

Review sites, ad units, impressions, and estimated revenue for authorized publishers. Compare existing custom channels with currency, data gaps, and overlap visible. Where permitted, preview channel changes for human review in the workspace.

## 可以这样问 / Starter prompts

- 对比两周各网站的 AdSense 预估收入，标出缺数和原币。 / Compare two weeks of estimated AdSense site revenue. Flag currency and gaps.
- 查看上周 AdSense 展示量，列出收入最高的五个广告单元。 / Show last week’s AdSense impressions and the top five ad units by revenue.
- 对比上周 AdSense 自定义渠道的预估收入，标出重叠。 / Compare last week’s AdSense custom-channel revenue estimates. Flag overlap.

## 验证连接 / Verify connection

> 请在 AdSense 连接调用 get_connection_status()，核对产品、工作区、资源与实际权限。若工具不可用，请用 get_capabilities 和 list_connected_accounts。可用时用 cpsense_help(path="tools/get_adsense_report") 检查当前产品的工具是否可见。只核对连接并报告实际结果；没有结果时说明原因。

> In the AdSense connection, call get_connection_status() to verify the product, workspace, resources, and permissions. If unavailable, use get_capabilities and list_connected_accounts. If available, use cpsense_help(path="tools/get_adsense_report") to check tool visibility. Report actual connection results and explain any missing results.

[帮助 / Help](https://ads-mcp.cpsense.com/#contact-title) · [隐私政策 / Privacy](https://ads-mcp.cpsense.com/privacy.html) · [服务条款 / Terms](https://ads-mcp.cpsense.com/terms.html)
