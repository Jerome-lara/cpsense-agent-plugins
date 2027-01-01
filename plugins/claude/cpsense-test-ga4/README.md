# Google Analytics 4 · 隔离测试

![CPSENSE](./assets/cpsense.svg)

查询已授权 GA4 媒体资源的会话、网页浏览和事件。按日期、地区或设备分析流量和事件趋势。GA4 仅查询。

Query sessions, views, and events from authorized GA4 properties. Compare traffic and event trends by date, region, or device. GA4 is read-only.

## 可以这样问 / Starter prompts

- 按国家比较最近两个完整周的 GA4 会话，标注缺数。 / Compare GA4 sessions by country over two full weeks. Flag data gaps.
- 按设备类别列出 GA4 上周的会话、浏览量和会话占比。 / Show last week’s GA4 sessions and views by device, with each device’s share.
- 列出上周触发最多的 GA4 事件和每日趋势。 / List last week’s top GA4 events and daily trends.

## 验证连接 / Verify connection

> 请在 Google Analytics 4 连接调用 get_connection_status()，核对产品、工作区、资源与实际权限。若工具不可用，请用 get_capabilities 和 list_connected_accounts。可用时用 cpsense_help(path="tools/get_analytics_report") 检查当前产品的工具是否可见。只核对连接并报告实际结果；没有结果时说明原因。

> In the Google Analytics 4 connection, call get_connection_status() to verify the product, workspace, resources, and permissions. If unavailable, use get_capabilities and list_connected_accounts. If available, use cpsense_help(path="tools/get_analytics_report") to check tool visibility. Report actual connection results and explain any missing results.

[帮助 / Help](https://ads-mcp.cpsense.com/#contact-title) · [隐私政策 / Privacy](https://ads-mcp.cpsense.com/privacy.html) · [服务条款 / Terms](https://ads-mcp.cpsense.com/terms.html)
