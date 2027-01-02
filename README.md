# CPSENSE 插件目录

版本 `2.1.0`。环境 `production`。包含 MCP 配置的客户端为 codex、claude-code。综合版、Google Ads、AdSense 和 Ad Manager 按后台权限支持提交提案。GA4 仅查询。

## 安装

正式版请明确指定 `main` 分支。已安装测试市场时可单独添加正式市场。添加一次后可选装下列插件。

- `cpsense-suite` · CPSENSE 综合版
- `cpsense-google-ads` · Google Ads
- `cpsense-adsense` · AdSense
- `cpsense-ad-manager` · Ad Manager（AdX）
- `cpsense-ga4` · Google Analytics 4

跨平台分析可安装综合版。只用某些平台时可分别安装对应专版。通常无需同时安装综合版和专版。每个连接都需要本人授权。

## 双语介绍与提问 / Plugin guides and starter prompts

- CPSENSE 综合版 · [Codex](./plugins/codex/cpsense-suite/README.md) · [Claude Code](./plugins/claude/cpsense-suite/README.md)
- Google Ads · [Codex](./plugins/codex/cpsense-google-ads/README.md) · [Claude Code](./plugins/claude/cpsense-google-ads/README.md)
- AdSense · [Codex](./plugins/codex/cpsense-adsense/README.md) · [Claude Code](./plugins/claude/cpsense-adsense/README.md)
- Ad Manager（AdX） · [Codex](./plugins/codex/cpsense-ad-manager/README.md) · [Claude Code](./plugins/claude/cpsense-ad-manager/README.md)
- Google Analytics 4 · [Codex](./plugins/codex/cpsense-ga4/README.md) · [Claude Code](./plugins/claude/cpsense-ga4/README.md)

[帮助 / Help](https://ads-mcp.cpsense.com/#contact-title) · [隐私政策 / Privacy](https://ads-mcp.cpsense.com/privacy.html) · [服务条款 / Terms](https://ads-mcp.cpsense.com/terms.html)

请保留命令中的分支后缀。以下以综合版为例，安装专版时请替换为上方的插件名。

### Codex

```sh
codex plugin marketplace add Jerome-lara/cpsense-agent-plugins@main
codex plugin add cpsense-suite@cpsense-marketplace
```

### Claude Code

```sh
claude plugin marketplace add Jerome-lara/cpsense-agent-plugins#main
claude plugin install cpsense-suite@cpsense-marketplace
```

安装后从新会话选择所需 MCP，在浏览器确认工作区与资源授权。请登录[正式工作台](https://ads-mcp.cpsense.com/console/login)。安装不会自动授予批准权。每次完成一个产品的授权后再进行下一个。Codex 使用本机 49003 端口，Claude Code 使用 49004。移除插件后，如需撤销服务端授权，请在 CPSENSE「连接 Agent」撤销对应连接。
