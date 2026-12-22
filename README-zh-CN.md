# 央行官方汇率 MCP 服务器 — @allratestoday/central-bank-mcp

[English](./README.md) | 简体中文

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-allrates-today-central-bank-mcp-2d0da9e5/badge.svg)](https://www.tensorblock.co/mcp/servers/github-allrates-today-central-bank-mcp-2d0da9e5)

让 AI 助手直接查询**官方汇率**的 Model Context Protocol（MCP）服务器。Claude Code、Cursor、Claude Desktop、Windsurf 等 MCP 客户端可通过它获取 [140 多家央行和 60 多家税务及海关机关](https://allratestoday.com/zh/central-bank-rates-api/)的官方汇率，包括中国人民银行、中国海关总署、欧洲央行、美联储和日本银行。

安装后，您可以直接提问：

- “今天中国人民银行的美元兑人民币中间价是多少？”
- “12 月报关应使用的海关计征汇率是多少？”
- “HMRC 三月份的发票应该用哪个汇率？”
- “比较各国央行的官方 USD/CNY 汇率。”

## 官方汇率与市场中间价

本服务器返回的都是官方汇率：由机构确定，附有该机构自己的日期，适用于报税、报关和审计，并不是实时市场价。需要实时中间价时，请使用 [`@allratestoday/mcp-server`](https://github.com/AllRates-Today/mcp-server/blob/main/README-zh-CN.md)。

## 获取 API 密钥

在 [allratestoday.com/zh/register/](https://allratestoday.com/zh/register/) 注册即可获取免费 API 密钥，无需信用卡。按日期查询和时间序列需要付费套餐。

## 安装

**Claude Code**

```bash
claude mcp add central-bank-rates -e ALLRATES_API_KEY=art_live_xxxxx -- npx -y @allratestoday/central-bank-mcp
```

**Cursor、Claude Desktop、Windsurf**（写入客户端的 MCP 配置文件）

```json
{
  "mcpServers": {
    "central-bank-rates": {
      "command": "npx",
      "args": ["-y", "@allratestoday/central-bank-mcp"],
      "env": { "ALLRATES_API_KEY": "art_live_xxxxx" }
    }
  }
}
```

**托管端点**（无需安装，适用于支持远程 MCP 的客户端）：

```
https://allratestoday.com/api/mcp
```

请求时附带 `Authorization: Bearer art_live_…`。

## 工具

| 工具 | 用途 |
|---|---|
| `list_central_banks` | 列出所有覆盖的机构及代码 |
| `get_official_rates` | 某机构的最新官方汇率表或单一货币对；指定 `date` 需要付费套餐 |
| `get_official_rate_history` | 官方汇率时间序列（付费套餐） |
| `compare_official_rates` | 比较各机构对同一货币对的官方汇率 |
| `get_publication_calendar` | 某机构的汇率发布日期 |
| `request_trial_key` | 获取临时试用密钥 |

机构未直接给出的货币对只在该机构自己的汇率表内推算，并标记为 `derived`，不会混用不同机构的数据。参数和故障排查见[英文 README](./README.md)。

## 相关链接

- [AllRatesToday 中文官网](https://allratestoday.com/zh/)
- [汇率 API](https://allratestoday.com/zh/exchange-rate-api/) · [API 文档](https://allratestoday.com/zh/docs/) · [套餐与价格](https://allratestoday.com/zh/pricing/)
- [央行官方汇率 API](https://allratestoday.com/zh/central-bank-rates-api/) · [中国人民银行人民币汇率中间价](https://allratestoday.com/zh/central-bank-rates-api/pboc/) · [国家外汇管理局折算率](https://allratestoday.com/zh/central-bank-rates-api/safe/)
- [税务与海关汇率 API](https://allratestoday.com/zh/tax-authority-rates-api/) · [中国海关计征汇率](https://allratestoday.com/zh/tax-authority-rates-api/gacc/)
- [中国内地银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/cn/) · [香港银行外汇牌价 API](https://allratestoday.com/zh/bank-exchange-rate-api/hk/)

## 许可证

MIT，见 [LICENSE](./LICENSE)。
