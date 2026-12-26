# TRADEKEY MCP

TradeKey（跨境通）cross-border B2B trade information and business consulting service, operated by **深圳市趋客易商务咨询有限公司** (Shenzhen Cukyee Business Consulting Co., Ltd.).

- Website: https://www.tradekeyglobal.com/
- ModelScope MCP: https://modelscope.cn/mcp/servers/TRADEKEY/TRADEKEY
- ModelScope Skill: https://www.modelscope.cn/skills/TRADEKEY/tradekey-sourcing

## MCP Server

- Endpoint: https://www.tradekeyglobal.com/mcp/modelscope
- Transport: Streamable HTTP (SSE and Streamable HTTP are supported)
- Authentication: none — public read-only tools

### Available tools (7)

| Tool | Description |
| --- | --- |
| `search_products` | Search TradeKey products and sourcing information |
| `get_product_detail` | Get product details by product ID |
| `search_shop_items` | Search items listed by member shops |
| `search_suppliers` | Search the supplier directory |
| `list_public_requests` | Browse public purchase requests |
| `convert_currency` | Reference currency conversion |
| `list_contract_templates` | Find public contract template materials |

### Client configuration

```json
{
  "mcpServers": {
    "tradekey": {
      "type": "streamable_http",
      "url": "https://www.tradekeyglobal.com/mcp/modelscope"
    }
  }
}
```

## Skill

`SKILL.md` defines the TradeKey sourcing skill for compatible AI agents. It provides instructions for discovering products, suppliers and public purchase requests, converting currencies and finding contract template references.

## About

TradeKey provides cross-border B2B product and supplier discovery, public sourcing opportunities, reference FX conversion and contract template directory lookup. The MCP tools are read-only and operate on public platform information.
