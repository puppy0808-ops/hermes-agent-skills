---
name: yao-morning-brief
description: Generate Yao's daily morning investment brief. Combines market data (TWSE), technical analysis, news, and calendar events into a structured morning briefing. Use when user asks for 晨報, morning brief, 每日分析, or similar.
version: 2.0.0
author: Yao
trigger:
  - "晨報"
  - "morning"
  - "每日"
  - "今日分析"
  - "盤前"
  - "開盤"
  - "早盤"
  - "morning brief"
license: MIT
metadata:
  hermes:
    tags: [morning, brief, investment, taiwan, daily, routine]
    related_skills: [yao-investment, layer-1-collector, layer-2-analyst, layer-3-writer]
platforms: [linux]
requires_toolsets: [terminal]
---

# Yao Morning Brief

Daily morning investment brief for Yao. Covers Taiwan market, global macro, news, and calendar.

## When to Use

- Every morning (06:00, 07:00 Taiwan time)
- On request: "morning brief" or "晨報"
- After market-moving events

## Brief Structure

```
📊 **晨報 {DATE}**

⏰ 時間: {HH:MM} Taiwan (GMT+8)

## 市場狀態
- 台股: [OPEN/CLOSED/AFTER-HOURS]
- 美股: [OPEN/CLOSED/AFTER-HOURS]
- VIX: {level} ({fear/greed})

## 持股/資金
- 現金: ${amount}
- 持股: [list if any]

## 關注股票 ({COUNT}筆)
{stock list with prices/changes}

## 頭條新聞 ({COUNT}則)
{news bullets}

## 行事曆
{calendar events}

## 分析觀點
{key insights}

## 風險提醒
{risk factors}
```

## Execution Flow

### Step 1: Collect (Layer 1)
- Get Taiwan market status
- Fetch watchlist quotes: 0050, 2330, 2317, 2454, 2303
- Fetch top news headlines
- Get today's calendar events

### Step 2: Analyze (Layer 2)
- Identify market sentiment
- Flag any notable moves (>2%)
- Check for market-moving news
- Assess risk level

### Step 3: Format (Layer 3)
- Structure into brief format
- Keep under 4000 chars
- Use appropriate emoji
- Include actionable insights

### Step 4: Memory (Layer 4) - If significant changes
- Note thesis changes
- Update watchlist if needed
- Record lessons learned

## Watchlist

Yao monitors these Taiwan stocks:
- 0050 (Taiwan Top 50 ETF)
- 2330 (TSMC)
- 2317 (Hon Hai)
- 2454 (MediaTek)
- 2303 (United Microelectronics)

## News Sources

Priority order:
1. Taiwan market news
2. US futures and overnight sentiment
3. Global macro (Fed, China)
4. Tech sector news

## Timing

| Time | Action |
|------|--------|
| 06:00 | Pre-market overview |
| 07:00 | Full morning brief |
| 13:30 | Taiwan close summary |

## Pitfalls

- **Missing data**: Don't fail, return partial with [UNAVAILABLE]
- **Wrong timezone**: Always Taiwan time (GMT+8)
- **Too long**: Trim to 4000 chars max
- **Old data**: Check timestamp freshness

## Verification

- Date correct in header
- All watchlist stocks included
- News sources cited
- Brief under 4000 chars
