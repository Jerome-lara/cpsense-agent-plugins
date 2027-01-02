# CPSENSE Agent Plugins

CPSENSE 的官方插件目录，面向 Codex 与 Claude Code 用户。你可以通过自然语言查看广告投放、网站流量和变现表现。

**测试版 0.2.5** · `develop` 分支。需要已开放的 [CPSENSE 测试工作区](https://test-ads-mcp.cpsense.com/console/) 和获分配的资源。正式版请查看 [main](https://github.com/Jerome-lara/cpsense-agent-plugins/tree/main) 分支。两个环境的市场、插件和授权分别管理。

## 安装测试版

在插件设置中添加市场。Codex 填 `Jerome-lara/cpsense-agent-plugins@develop`，Claude Code 填 `Jerome-lara/cpsense-agent-plugins#develop`。请保留分支后缀。也可以在终端中按下面的步骤安装综合版。市场只需添加一次。

### Codex

```sh
codex plugin marketplace add Jerome-lara/cpsense-agent-plugins@develop
codex plugin add cpsense-test-suite@cpsense-test-marketplace
codex mcp login cpsense-test-suite
```

### Claude Code

```sh
claude plugin marketplace add Jerome-lara/cpsense-agent-plugins#develop
claude plugin install cpsense-test-suite@cpsense-test-marketplace
claude mcp login plugin:cpsense-test-suite:cpsense-test-suite
```

已自动打开授权页时无需重复运行登录命令。使用专版时将安装和登录命令中的每处 `cpsense-test-suite` 替换为下表的插件名。

## 选择适合你的插件

| 插件 / Plugin | 安装标识 / Install ID | 示例 / Example |
| --- | --- | --- |
| CPSENSE 综合版 / CPSENSE All-in-One | `cpsense-test-suite` | 让我选择网站，分列上周花费与预估收入，标注币种、时区和缺项。 / Compare last week’s site spend and estimated revenue. Flag gaps and mismatches. |
| Google Ads | `cpsense-test-google-ads` | 查过去 7 个完整日的搜索词，只列否词候选。 / Review the last 7 full days of search terms for negative candidates. |
| AdSense | `cpsense-test-adsense` | 对比两周各网站的 AdSense 预估收入，标出缺数和原币。 / Compare two weeks of estimated AdSense site revenue. Flag currency and gaps. |
| Ad Manager（AdX） / Ad Manager (AdX) | `cpsense-test-ad-manager` | 列出 Ad Manager 保存的互动报表，标出收入和展示字段。 / List saved Ad Manager reports. Flag revenue and impression coverage. |
| Google Analytics 4 | `cpsense-test-ga4` | 按国家比较最近两个完整周的 GA4 会话，标注缺数。 / Compare GA4 sessions by country over two full weeks. Flag data gaps. |

跨平台分析优先选择综合版。只使用一个平台时可以选择专版。通常无需同时安装综合版和对应专版。每款插件目录随包提供双语介绍、提问和连接验证。也可在 [CPSENSE 测试工作区](https://test-ads-mcp.cpsense.com/console/) 的「连接 Agent」查看同一套示例及验证，或改用常规连接。

[帮助 / Help](https://ads-mcp.cpsense.com/#contact-title) · [隐私政策 / Privacy](https://ads-mcp.cpsense.com/privacy.html) · [服务条款 / Terms](https://ads-mcp.cpsense.com/terms.html)

## 连接与权限

插件沿用后台权限。工作区所有者在已接入且支持变更的资源上默认有相应权限，成员按后台分配使用。Agent 只能在本人授予的范围内操作。后台收回权限后，已有连接也会受限。

- **仅查询**　只有查询权的资源可以查报表。GA4 仅查询。
- **AdX 查询**　综合版和 Ad Manager 专版提供 `get_adx_report` 时，可按日期、维度和指标查询，优先复用，无匹配时自动创建隐藏报表，无需审批。仅使用已有报表时请指定按报表 ID 运行。
- **提交提案**　综合版、Google Ads、AdSense 和 Ad Manager 支持查询和提案。核对客户端、工作区和同步范围后确认一次，无需勾选账号。可以先让 Agent 预览变更，确认后再提交。
- **审批与执行**　提交提案不会直接发布。变现提案由网页人工审批。Google Ads 默认由网页审批，所有者可另行为指定连接和账号设置受限预授权。安装插件不会自动授权审批。

新连接自动同步当前工作区内本产品现在及以后可访问的账号和权限。后台增减账号、调整权限后无需再次授权。若客户端仍显示旧工具，请刷新工具列表或新开会话，用 `list_connected_accounts` 核对可用账号及 `propose=true`。旧版授权需重新授权一次才能开启同步。移出工作区、主动撤销或切换工作区后需重新连接。

请勿在对话或 GitHub Issues 中粘贴密码、令牌、验证码、客户账号或含业务数据的截图。

先登录测试工作台。逐个在浏览器中确认客户端、工作区和需要的资源，再新开会话，发送该产品 README 中的验证问题。

如提示端口占用，请先完成其他登录流程再重试。Codex 使用本机 49001 端口，Claude Code 使用 49002。未看到资源时请检查所选工作区与成员权限。若要停止访问，请在工作台「连接 Agent」撤销对应授权，卸载插件不会撤销服务端授权。

---

Test channel only. Pin the marketplace to `develop` and authorize each plugin separately in the test workspace. For production, see the `main` branch.
