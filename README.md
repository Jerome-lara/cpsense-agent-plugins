# CPSENSE Agent Plugins

CPSENSE 的官方插件目录，面向 Codex 与 Claude Code 用户。你可以通过自然语言查看广告投放、网站流量和变现表现。

**测试版 0.2.1** · `develop` 分支 · 仅查询。需要已开放的 [CPSENSE 测试工作区](https://test-ads-mcp.cpsense.com/console/) 和获分配的资源。`main` 保留给正式版，尚未开放安装。两个环境的市场、插件和授权分别管理。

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

| 插件和安装标识 | 适合用来做什么 | 可以这样问 |
| --- | --- | --- |
| CPSENSE 综合版 `cpsense-test-suite` | 在一个连接里分析多个已授权平台 | 核对同一网站上周的广告花费和预估收入，标出无法对齐的数据。 |
| Google Ads `cpsense-test-google-ads` | 查看广告投放和转化 | 最近 7 个完整日，哪些系列的花费上升、转化却减少了？ |
| Google Analytics 4 `cpsense-test-ga4` | 分析流量和用户行为 | 哪些国家或地区贡献了最多的新增会话？ |
| Google AdSense `cpsense-test-adsense` | 比较网站和广告单元的变现 | 上周哪些网站的预估收入下降最多？ |
| Google Ad Manager（AdX） `cpsense-test-ad-manager` | 查询广告网络中的互动报表 | 列出已保存的互动报表，说明哪些可以分析收入。 |

跨平台分析优先选择综合版。只使用一个平台时可以选择专版。通常无需同时安装综合版和对应专版。

## 连接与权限

插件包含远程 MCP 配置和使用指南（Skills）。可用工具和数据取决于工作区分配及本人授权。登录和资源选择在浏览器中完成。安装插件本身不会授予广告审批或写入权限。

请勿在对话或 GitHub Issues 中粘贴密码、令牌、验证码、客户账号或含业务数据的截图。

先登录测试工作台。逐个在浏览器中确认客户端、工作区和需要的资源，再新开会话，发送以下问题。

> 请调用 `get_capabilities` 和 `list_connected_accounts`，核对当前 CPSENSE 测试连接的权限与资源，只报告工具实际返回的结果。

如提示端口占用，请先完成其他登录流程再重试。Codex 使用本机 49001 端口，Claude Code 使用 49002。未看到资源时请检查所选工作区与成员权限。若要停止访问，请在工作台「连接 Agent」撤销对应授权，卸载插件不会撤销服务端授权。

---

Test channel only. Pin the marketplace to `develop` and authorize each plugin separately in the test workspace. The production channel on `main` is not available yet.
