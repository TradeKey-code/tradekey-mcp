---
name: tradekey-sourcing
description: 跨境B2B商品与货源搜索、商品规格与起订量查询、商铺与供应商检索、公开采购信息浏览、参考汇率换算及合同文本模板目录查询。适合用户询问找货源、商品价格、采购市场信息和汇率换算时调用。
---

# TradeKey 跨境货源查询 Skill（魔搭技能广场版）

配合 TradeKey 魔搭专属远程 MCP 端点 `https://www.tradekeyglobal.com/mcp/modelscope` 使用，全部为公开只读查询工具，不收集用户个人信息。

# 魔搭端点工具参数表

以下工具名称与入参均来自线上端点实时 `tools/list` 返回，与服务器实际运行代码完全一致。

### search_products

搜索 TradeKey 平台商品与货源信息。

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | :---: | --- | --- |
| `query` | string | 否 | - | 商品关键词 |

### get_product_detail

查询商品详情参数。

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | :---: | --- | --- |
| `product_id` | string | 是 | - | 商品编号 |

### search_shop_items

查询平台店铺上架商品。

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | :---: | --- | --- |
| `keyword` | string | 否 | - | 商品或店铺关键词 |

### search_suppliers

查询平台供应商目录。

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | :---: | --- | --- |
| `keyword` | string | 否 | - | 关键词 |

### list_public_requests

查询公开求购商机信息。

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | :---: | --- | --- |
| `keyword` | string | 否 | - | 品类关键词 |

### convert_currency

汇率换算参考。

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | :---: | --- | --- |
| `base` | string | 否 | "USD" | 原币种 |
| `to` | string | 否 | "CNY" | 目标币种 |
| `amount` | number | 否 | - | 金额 |

### list_contract_templates

查询公开合同文本模板资料目录与 PDF 地址。

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | :---: | --- | --- |
| `keyword` | string | 否 | - | 模板关键词 |
