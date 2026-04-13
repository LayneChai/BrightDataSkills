---
name: bright-data-price-monitor
description: "Amazon + eBay + Temu 价格监控工作流。使用 Bright Data MCP Web Scraper API 抓取产品关键词/ASIN/URL，解析价格、评分、销量字段，输出结构化 JSON 并导出 CSV。"
---

# Bright Data 价格监控 - 场景 A

本 skill 实现 Amazon、eBay、Temu 平台的价格监控工作流。

## 何时使用

当用户需要以下功能时，必须使用此 skill：
- 监控多个电商平台的产品价格
- 批量获取 ASIN/关键词对应的商品信息
- 抓取价格、评分、销量等字段
- 导出数据为 CSV 格式

## 工作流架构

```
输入节点 → MCP工具节点 → LLM节点 → 输出节点
(关键词/ASIN) → (Bright Data) → (解析字段) → (JSON/CSV)
```

## 前置要求

### 1. 安装 Bright Data MCP

**方式一：通过 npx 本地运行**

```bash
# 配置 MCP（添加环境变量 API_TOKEN）
npx @brightdata/mcp
```

**方式二：配置 OpenCode MCP（推荐）**

在 OpenCode 配置文件中添加：

```json
{
  "mcpServers": {
    "Bright Data": {
      "command": "npx",
      "args": ["@brightdata/mcp"],
      "env": {
        "API_TOKEN": "<your-api-token-here>"
      }
    }
  }
}
```

**获取 API Token**：
1. 访问 https://brightdata.com/products/mcp
2. 注册账户并获取 API Token
3. 可选：启用 Pro Mode 获取全部 60+ 工具

### 2. 环境验证

```bash
node --version  # 需要 Node.js 18+
npm --version
npx @brightdata/mcp --help  # 验证安装成功
```

## 使用方法

### Step 1: 确定输入类型

| 输入类型 | 示例 | 适用场景 |
|---------|------|---------|
| 产品关键词 | "wireless earbuds" | 批量搜索监控 |
| ASIN | "B09V3KXJPB" | 特定商品监控 |
| URL | "https://amazon.com/dp/B09V3KXJPB" | 精确商品页面 |

### Step 2: 配置抓取参数

根据不同平台选择对应配置：

**Amazon**
- 域名：`amazon.com`、`amazon.co.uk`、`amazon.de` 等
- 字段：价格、评分、销量、Prime标识、FBA标记
- 反爬策略：使用 Web Unlocker zone

**eBay**
- 域名：`ebay.com`、`ebay.co.uk` 等
- 字段：价格、评分、销量、卖家信息

**Temu**
- 域名：`temu.com`
- 字段：价格、评分、销量、拼团信息

### Step 3: 调用 MCP 工具

使用 Bright Data MCP 提供的工具进行抓取：

```
工具：web_scraper
输入：目标 URL 或搜索关键词
输出：原始 HTML/JSON 数据
```

### Step 4: LLM 解析字段

使用 LLM 解析抓取的数据，提取：

```json
{
  "product_title": "Wireless Earbuds Bluetooth 5.0",
  "price": {
    "amount": 29.99,
    "currency": "USD",
    "original_price": 49.99,
    "discount_percent": 40
  },
  "rating": {
    "score": 4.5,
    "review_count": 1234
  },
  "sales": {
    "estimated": "1k+",
    "rank": "Electronics > 50"
  },
  "seller": {
    "name": "Official Store",
    "verified": true
  },
  "metadata": {
    "platform": "amazon",
    "asin": "B09V3KXJPB",
    "url": "https://...",
    "scraped_at": "2026-04-12T10:00:00Z"
  }
}
```

### Step 5: 输出格式

**JSON 输出**
```bash
# 导出为 JSON
output.json
```

**CSV 导出**
```bash
# 导出为 CSV（包含表头）
product_title,price,rating,review_count,sales,platform,asin
"Wireless Earbuds","29.99","4.5","1234","1k+","amazon","B09V3KXJPB"
```

## 实现代码示例

### Python 实现

```python
import asyncio
import csv
import json
from datetime import datetime
from brightdata import BrightDataClient

async def scrape_product(client: BrightDataClient, url: str):
    """抓取单个商品页面"""
    result = await client.web_scraper.scrape(url)
    return result

async def parse_product_data(raw_html: str, platform: str):
    """使用 LLM 解析商品数据"""
    prompt = f"""
    从以下 {platform} HTML 中提取产品信息：
    {raw_html[:5000]}
    
    返回 JSON 格式：
    {{
        "product_title": "...",
        "price": {{"amount": 0, "currency": "USD"}},
        "rating": {{"score": 0, "review_count": 0}},
        "sales": {{"estimated": "..."}},
        "url": "..."
    }}
    """
    # 调用 LLM 解析
    return parsed_data

async def main():
    client = BrightDataClient(api_token="YOUR_API_TOKEN")
    
    # 输入：商品 ASIN 列表
    asins = ["B09V3KXJPB", "B08N5WRWNW", "B07YTF92Z9"]
    platforms = {
        "amazon": "https://amazon.com/dp/{asin}",
        "ebay": "https://ebay.com/itm/{asin}",
        "temu": "https://temu.com/item/{asin}"
    }
    
    results = []
    for asin in asins:
        for platform, url_template in platforms.items():
            url = url_template.format(asin=asin)
            try:
                raw = await scrape_product(client, url)
                parsed = await parse_product_data(raw, platform)
                parsed["asin"] = asin
                parsed["platform"] = platform
                results.append(parsed)
            except Exception as e:
                print(f"Failed to scrape {url}: {e}")
    
    # 导出 JSON
    with open("price_monitor.json", "w") as f:
        json.dump(results, f, indent=2)
    
    # 导出 CSV
    with open("price_monitor.csv", "w", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=[
            "product_title", "price", "currency", "rating", 
            "review_count", "sales", "platform", "asin"
        ])
        writer.writeheader()
        for item in results:
            writer.writerow({
                "product_title": item.get("product_title"),
                "price": item.get("price", {}).get("amount"),
                "currency": item.get("price", {}).get("currency"),
                "rating": item.get("rating", {}).get("score"),
                "review_count": item.get("rating", {}).get("review_count"),
                "sales": item.get("sales", {}).get("estimated"),
                "platform": item.get("platform"),
                "asin": item.get("asin")
            })

if __name__ == "__main__":
    asyncio.run(main())
```

### JavaScript/Node.js 实现

```javascript
const { BrightData } = require('@brightdata/sdk-js');

async function scrapeAndMonitor(config) {
  const client = new BrightData({ token: config.apiToken });
  
  const inputs = config.keywords || config.asins || config.urls;
  const results = [];
  
  for (const input of inputs) {
    const url = buildUrl(input, config.platform);
    const raw = await client.webScraper.scrape(url);
    const parsed = await parseWithLLM(raw, config.platform);
    results.push(parsed);
  }
  
  // 导出 CSV
  exportToCSV(results, 'price_monitor.csv');
  
  return results;
}
```

## 常见问题

### Q1: 如何处理反爬机制？
使用 Bright Data Web Unlocker：
```json
{
  "env": {
    "WEB_UNLOCKER_ZONE": "your-zone-name"
  }
}
```

### Q2: 如何批量监控多个关键词？
使用 SERP API：
```bash
# 搜索关键词，获取排名前 10 的商品
npx @brightdata/mcp serp-search --query "wireless earbuds" --num 10
```

### Q3: 抓取频率限制？
在配置中设置 RATE_LIMIT：
```json
{
  "env": {
    "RATE_LIMIT": "100/1h"
  }
}
```

## 相关链接

- Bright Data MCP: https://brightdata.com/products/mcp
- GitHub: https://github.com/brightdata/brightdata-mcp
- Web Scraper API: https://brightdata.com/products/web-scraper
- SERP API: https://brightdata.com/products/serp-api
