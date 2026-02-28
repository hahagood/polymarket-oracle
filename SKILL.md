---
name: polymarket-verify
description: >
  通过 Polymarket 预测市场的赔率异动验证新闻真假。
  当用户说"验证新闻"、"帮我验证"、"消息真假"、"确认消息"、"市场验证"、
  "polymarket verify"、"这个消息是真的吗"、"新闻真假"时触发。
  也适用于用户提供一条新闻并要求确认其真实性的场景。
---

# Polymarket 新闻验证

## 工作流程

### Step 1: 提取关键词

从用户提供的新闻中提取**英文关键词**，用于搜索 Polymarket：
- 人名（如 Trump, Khamenei, Biden）
- 地名（如 Iran, Ukraine, Taiwan）
- 事件动词/名词（如 strike, bomb, resign, election）
- 生成 3-5 个核心关键词

### Step 2: 搜索 Polymarket 市场

**重要**: Gamma API 的 `title` 搜索参数不可靠，必须拉取大量活跃事件后在本地过滤。

分两批拉取共 200 条高交易量活跃事件：

```bash
curl -s "https://gamma-api.polymarket.com/events?limit=100&closed=false&order=volume&ascending=false&offset=0"
curl -s "https://gamma-api.polymarket.com/events?limit=100&closed=false&order=volume&ascending=false&offset=100"
```

从返回的 JSON 中：
1. 提取每个 event 的 `title`、`description`、`markets` 数组
2. 用 Step 1 的关键词在 `title` 和 `description` 中做**不区分大小写**匹配
3. 对匹配到的 event，记录其 `markets` 数组中每个 market 的：
   - `question`（市场问题）
   - `clobTokenIds`（用于查价格历史的 token ID）— 这是一个 JSON 数组字符串如 `["token1", "token2"]`，第一个是 Yes token，第二个是 No token
   - `outcomePrices`（当前价格）— 同样是 JSON 数组字符串如 `["0.95", "0.05"]`，对应 Yes/No 价格

**实现方式**: 用 `curl` 拉取后，用 `jq` 或 Python 解析过滤。推荐用 Python 一次性完成搜索和过滤：

```bash
python3 -c "
import json, sys, urllib.request

keywords = ['keyword1', 'keyword2']  # 替换为实际关键词
matches = []

for offset in [0, 100]:
    url = f'https://gamma-api.polymarket.com/events?limit=100&closed=false&order=volume&ascending=false&offset={offset}'
    req = urllib.request.Request(url, headers={'User-Agent': 'Mozilla/5.0'})
    data = json.loads(urllib.request.urlopen(req).read())
    for event in data:
        title = event.get('title', '').lower()
        desc = event.get('description', '').lower()
        text = title + ' ' + desc
        if any(kw.lower() in text for kw in keywords):
            for mkt in event.get('markets', []):
                matches.append({
                    'question': mkt.get('question'),
                    'token_ids': json.loads(mkt.get('clobTokenIds', '[]')),
                    'prices': json.loads(mkt.get('outcomePrices', '[]')),
                    'event_title': event.get('title')
                })

print(json.dumps(matches, indent=2))
"
```

如果没有匹配到任何市场，直接跳到 Step 4 输出"无相关市场"结论。

### Step 3: 拉取价格历史

对每个匹配到的市场，用 **Yes token**（`token_ids[0]`）查询最近 1 周价格历史：

```bash
curl -s "https://clob.polymarket.com/prices-history?market=TOKEN_ID&interval=1w&fidelity=60"
```

参数说明：
- `market`: Yes token 的 ID
- `interval`: `1w`（1 周）、`1d`（1 天）、`1m`（1 个月）
- `fidelity`: 数据点间隔分钟数，`60` 表示每小时一个点

返回格式：
```json
{"history": [{"t": 1740700800, "p": 0.01}, {"t": 1740704400, "p": 0.02}, ...]}
```

从价格历史中计算：
- **当前价格**: 最后一个数据点的 `p` 值
- **24 小时前价格**: 找到约 24 小时前的数据点
- **1 周前价格**: 第一个数据点的 `p` 值
- **最大变化幅度**: `当前价格 - 最近 N 小时内的最低价`（或最高价，取绝对值大的）

### Step 4: 分析异动并输出报告

**异动判定标准**（基于 24 小时内变化）：

| 变化幅度 | 判定 | 含义 |
|---------|------|------|
| >10% | **市场强确认** ✅ | 赔率剧烈波动，消息大概率属实 |
| 5-10% | **市场弱确认** ⚠️ | 有一定反应，消息可能属实但不确定 |
| <5% | **市场无反应** ❌ | 赔率基本不变，消息可能是假的或市场不关注 |
| 无市场 | **无相关市场** 🔍 | Polymarket 上没有对应标的，无法验证 |

## 输出格式

```
## Polymarket 验证报告

**新闻**: [用户提供的新闻摘要]
**验证时间**: [当前日期时间]

### 相关市场

1. **[市场问题]**
   - 当前赔率: XX.X%
   - 24小时前: XX.X%
   - 变化: ↑/↓ XX.X%
   - 判定: **市场强确认** ✅ / **市场弱确认** ⚠️ / **市场无反应** ❌

2. **[市场问题]**
   - ...

### 综合结论

[基于所有相关市场的综合判断，给出新闻可信度评估]
```

## 注意事项

- 价格值范围 0-1，对应 0%-100% 概率，输出时转为百分比显示
- 如果找到多个相关市场，全部列出，综合判断
- 关键词匹配应宽松一些，宁多勿少，避免漏掉相关市场
- 如果第一批关键词没匹配到，可以尝试扩展关键词（同义词、相关词）再搜索一次
- API 不需要认证，直接调用即可
- 注意时区：`t` 字段是 Unix 时间戳（秒）
