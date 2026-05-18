---
name: yao-advisory-report
description: Yao 完整 Top-down 顧問報告系統。整合 L1→L2→L3→L4，內嵌信心等級與適合工具判斷，輸出客戶版與內部版。
version: 2.0.0
author: Yao
trigger:
  - "顧問報告"
  - "advisory"
  - "投資建議"
  - "客戶"
  - "報告"
  - "完整報告"
  - "top-down"
  - "分析報告"
---

# Yao 顧問報告系統

## 核心功能
1. **信心等級**：🟢確認（4維度支持）/ 🔵參考（2-3維度）/ ⚠️觀察（1維度）
2. **適合工具**：現股 / 權證 / 牛熊證 自動判斷
3. **Top-down 分析**：總經→產業→技術→資金→標的→商品→風控
4. **雙版本輸出**：客戶版（結論）+ 自用版（過程）

## 信心等級定義

| 等級 | 標記 | 條件 | 建議倉位 |
|------|------|------|---------|
| 確認 | 🟢 | 總經+產業+技術+資金 全部支持 | 可正常倉位 |
| 參考 | 🔵 | 2-3個維度支持 | 降低倉位 |
| 觀察 | ⚠️ | 僅1個維度支持或數據不足 | 觀望或極輕倉 |

## 適合工具判斷邏輯

| 情境 | 推薦工具 | 原因 |
|------|---------|------|
| 短線突破、方向明確、可盯盤 | 牛熊證 | 對標的位移反應直接、無時間價值 |
| 波段持有、容忍震盪 | 權證 | 無硬觸價風險、可接受時間價值 |
| 中期持有、風險事件、條件不佳 | 現股 | 避免衍生品複雜性 |

詳細判斷規則：
- 持有天數 1-3天 + 方向明確 + 可盯盤 → 牛熊證
- 持有天數 5天以上 + 可能震盪 → 權證
- 重大事件前後 + 不確定性高 → 現股
- 商品條件差（價差寬/量薄/IV過高）→ 現股

## 分析維度（Top-down）

### L1 總經/政策/新聞
- 美國：Fed、殖利率曲線、美元指數、 CPI/PMI、NFP
- 台灣：出口、景氣燈號、央行政策、匯率
- 地緣政治：台海、南海、中美貿易
- 產業新聞：AI/半導體大廠動態

### L2 產業分析
- 受惠產業 vs 受害產業
- 主流資金 vs 純題材
- 技術面結構：突破/整理/過熱

### L3 標的篩選
- 主線池標的技術位置
- 信心等級評估
- 進場/停損/目標

### L4 商品化決策
- 適合工具判斷
- 進場價位
- 停損設定
- 倉位配置
- 風控規則

## 輸出格式

### 客戶版（結論導向）
```
📊 顧問報告 {日期}

## 市場判斷
[總經方向 + 產業主線 + 市場情緒]

## 關注標的
1. 🟢 台積電 (2330) | 現股/價內權證 | [簡評]
2. 🔵 緯創 (3231) | 牛熊證 | [簡評]
...

## 交易計畫
| 標的 | 工具 | 方向 | 進場區 | 停損 | 目標 | 倉位 |
|------|------|------|--------|------|------|------|
| 2330 | 現股 | 多 | xxx | xxx | xxx | 10% |

## 風險提醒
[重大風險事件]
```

### 自用版（過程導向）
```
📋 自用分析 {日期}

## L1 總經數據
[數據事實]

## L2 產業判斷
[產業方向]

## L3 標的評估
[詳細分析]

## L4 商品決策
[工具選擇邏輯]

## 維度評分表
| 維度 | 支持度 | 證據 |
|------|--------|------|
| 多因子市場 | 🟢/🔵/⚠️ | composite={composite} signal={signal} |
| 總經 | 🟢 | [具體數據] |
| 產業 | 🟢 | [具體狀況] |
| 技術 | 🔵 | [技術結構] |
| 資金 | 🟢 | [資金流向] |
```

## 執行流程

0. **讀取多因子評分**（新增）
   - 路徑：`/home/ubuntu/.hermes/investment-engine/data/factor_scores/latest.json`
   - 若檔案不存在或超時（>6小時），先執行：`python3 /home/ubuntu/.hermes/scripts/daily_factor_score.py TAIEX`
   - 取出 `composite`（總分）、`signal`（訊號）、`confidence`（信心）、`factors`（各因子分數）
   - 內嵌至報告「L1 總經/市場情緒」區塊的「多因子評分」小節

1. 觸發條件評估 → 決定報告等級（快報/標準/完整）
2. L1 資料收集
3. L2 分析（維度評分）
4. L3 標的確認（信心等級）
5. L4 商品化決策（適合工具；僅完整報告必做）
6. **持仓儀表板**：執行 `python3 ~/.hermes/scripts/portfolio-view.py --compact` 並附於報告開頭
7. 輸出雙版本報告
8. 存檔到日誌（每日一檔）
9. 若需發送 Discord，優先讀取 `/home/ubuntu/.openclaw/config/system-config.json` 的 webhook 設定再投遞

## 實務補充（2026-04-24 驗證）

### 執行腳本（2026-04-27 更新）
- **新**：統一 L1→L2→L3→L4 腳本
  ```
  python3 ~/.hermes/scripts/investment-pipeline.py              # 全套晨報
  python3 ~/.hermes/scripts/investment-pipeline.py --quick-brief # 快報
  python3 ~/.hermes/scripts/investment-pipeline.py --layer 1  # 僅 L1 資料收集
  python3 ~/.hermes/scripts/investment-pipeline.py --status    # 顯示上次執行狀態
  ```
- **舊**：OpenClaw pipeline（`~/.openclaw/scripts/pipeline/advisory/dispatch.py`）
  - 由 OpenClaw cron job 呼叫（`trigger_evaluator.py` → `dispatch.py`）
  - 兩套並行存在；新腳本可在 OpenClaw 框架外獨立執行

### 兩套系統關係
| 層次 | OpenClaw pipeline | Hermes investment-pipeline.py |
|------|-------------------|------------------------------|
| L1 資料收集 | `macro/fetch.py`, `news/fetch.py` | TWSE API + RSS（自包含） |
| L2 分析 | `fund/fetch.py`, `advisory/fetch.py` | 新聞情緒 + 技術信號分析 |
| L3 格式化 | `morning_brief.py`, `client_report.py` | Discord 格式化 + 存檔 |
| L4 記憶 | 手動 | 自動蒸餾到 `.learnings/` |
| Cron 觸發 | ✅ OpenClaw cron（`3b9dd0e41641`） | ❌ 需手動或獨立設定 |

### Discord 發送注意（2026-04-24 驗證）
- Discord webhook 在此 VM 上，使用 Python `urllib.request.urlopen()` 直接 POST 可能回 `HTTP 403 Forbidden`，即使 webhook URL 正確。
- 同一 webhook 改用 `curl -H 'Content-Type: application/json' -X POST --data-binary @payload.json "$WEBHOOK_URL"` 可正常成功，回應 `HTTP/2 204`。
- 因此：**cron/terminal 報告投遞時，優先用 `curl` 發送 webhook，不要假設 Python urllib 可用。**
- 發送完成後要檢查 HTTP 狀態碼；`204` 視為成功。

## 關鍵檔案位置

- 標的池：`/home/ubuntu/.hermes/investment-pool/stock-pool.yaml`
- 觸發系統：`/home/ubuntu/.hermes/skills/productivity/yao-trigger-system/SKILL.md`
- 報告日誌：`/home/ubuntu/.hermes/reports/advisory/{YYYY-MM-DD}.md`
- Discord Webhook 設定：`/home/ubuntu/.openclaw/config/system-config.json`
  - 一般晨報/顧問報告：`webhooks.morning_brief` 或 `webhooks.stock_monitor`
  - #一般 頻道 ID：`1226485944291688533`

## 觸發時機

- 每日 07:00（台灣）自動評估
- Fed FOMC 期間每日完整報告
- 台積電法說前後各3天完整報告
- 產業突破性新聞（如 ADR 大漲 / 供應鏈重大催化 / 成本衝擊）→ 至少標準報告
- Taiex 日涨跌 >= 1.5% 標準報告
- Taiex 日涨跌 >= 2.5% 完整報告
