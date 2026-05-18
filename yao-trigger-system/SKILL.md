---
name: yao-trigger-system
description: Yao 顧問報告觸發系統：依市場波動、重大事件、產業催化與信心變化決定快報 / 標準晨報 / 完整顧問報告。
version: 1.1.0
trigger:
  - "觸發"
  - "trigger"
  - "快報"
  - "事件"
  - "波動"
  - "市場"
  - "催化"
  - "報告類型"
  - "晨報"
  - "完整報告"
---

# Yao 顧問報告觸發系統

## 報告類型判斷邏輯

### 等級 1：快報（Quick Brief）

當以下條件全部滿足時，只跑快報：
- 沒有重大事件（Fed決策/台積電法說/CPI/PMI）
- Taiex 单日涨跌 < 1.5%
- 沒有產業突破性新聞
- 標的池沒有重大信心等級變化

快報內容：
- 指數收盤
- 主流標的報價+日變化
- 簡評（1-3句）

### 等級 2：標準晨報（Standard Morning Brief）

當滿足以下任一條件時，跑標準晨報：
- Taiex 单日涨跌 >= 1.5%
- 台積電法說/財報前後
- Fed官員談話（非決策會議）
- 重大政策（央行理監事會、AI補助政策）
- 產業突破性新聞（例如：台積電 ADR 大漲、AI 供應鏈重大催化、上游材料/供應鏈衝擊）
- 標的池中某檔信心等級改變

標準晨報內容：
- 市場概況
- 重點標的報價
- 頭條新聞摘要
- 當日操作建議（1-3個方向）

### 等級 3：完整顧問報告（Full Advisory Report）

當滿足以下任一條件時，跑完整 Top-down 顧問報告：
- Fed FOMC決策會議
- 美國CPI / NFP / GDP 重大數據
- 台灣GDP、出口、PMI 官方數據發布
- 台積電財報或法說
- 地緣政治重大事件（台海/南海/中美貿易）
- Taiex 單日涨跌 >= 2.5% 或 連續3日累計涨跌 >= 4%
- 標的池信心等級大面積改變（>30%標的）

完整顧問報告內容：
- Top-down 市場判斷（總經→產業→技術→資金）
- 所有關注產業方向
- 標的池複查與信心更新
- 現股/權證/牛熊證交易計畫
- 資金配置建議
- 風險預警

## 觸發條件代碼

| 觸發類型 | 條件 | 報告等級 |
|---------|------|---------|
| 常規日 | 沒有任何觸發 | 快報 |
| 市場波動 | Taiex 日涨跌 >= 1.5% | 標準 |
| 市場極波動 | Taiex 日涨跌 >= 2.5% 或連續累計 >= 4% | 完整 |
| Fed決策 | FOMC 會議期間 | 完整 |
| 台積電 | 法說或財報前後各3天 | 完整 |
| 官方數據 | CPI/PMI/GDP/就業 發布日 | 完整 |
| 政策 | 央行理監事會/重大產業政策 | 完整 |
| 地緣政治 | 台海/南海/中美貿易重大事件 | 完整 |
| 信心變化 | >30% 標的池等級改變 | 標準 |
| 產業突破 | 台積電 ADR 大漲 / AI 供應鏈重大催化 / 成本衝擊 | 標準 |

## 快速判斷演算法

（可在 Python 中实现）

```python
def get_report_level(event_flags, taiex_change, confidence_changes):
    # 完整報告條件
    if (event_flags['fomc'] or 
        event_flags['taiwan_macro'] or
        event_flags['tsmc_event'] or
        event_flags['geopolitical'] or
        abs(taiex_change) >= 2.5 or
        confidence_changes > 0.3):
        return 'full_advisory'
    
    # 標準報告條件
    if (abs(taiex_change) >= 1.5 or
        event_flags['fed_speaker'] or
        event_flags['policy'] or
        event_flags.get('industry_breakthrough') or
        confidence_changes > 0):
        return 'standard_brief'
    
    # 快報
    return 'quick_brief'
```

## Cron 設定建議

- 每日 06:15（Pre-market）：自動 trigger → dispatch → health check → Discord
- 每日 07:00：顧問報告發送（讀取 dispatch_report.json）
- 台積電法說前1天/後3天：自動提升為完整報告
- Fed FOMC 期間：每日完整報告

## 實作架構（2026-04-24 部署）

- `trigger_evaluator.py`：事件 flags + TAIEX + 信心變化 → 等級判斷
- `dispatch.py`：根據等級分流，快報/標準晨報/完整顧問報告
- 06:15 cron job（`3b9dd0e41641`）：執行 trigger → dispatch → health → Discord
- 報告發送：讀取 `/home/ubuntu/.openclaw/cache/advisory/dispatch_report.json`

## 實務修正（2026-04-25）

### 不要盲信舊的 `dispatch_report.json`
- `dispatch_report.json` 可能仍是前一天或前一輪 cron 的結果。
- 若當日任務是「直接執行顧問報告」，**必須重新驗證**：
  1. `macro_data.json` 的 `market.breadth.change_pct`
  2. 最新新聞快取（如 `raw-YYYYMMDD-HHMM.json`）是否出現 `台積電ADR`、AI 供應鏈、重大政策、地緣政治關鍵字
  3. 當前日期 / cache timestamp 是否已切到今天
- 如果 `dispatch_report.json` 與最新 market/news 明顯衝突，**以最新市場事實為準，不以舊 dispatch 為準**。

### 不要盲信 `trigger_evaluator.py` 單次輸出
- `trigger_evaluator.py` 依賴 cache；若 macro/news 尚未刷新，可能錯把應該升級的日子判成 `quick_brief`。
- 實務上只要出現以下任一條件，即使 evaluator 尚未更新，也應人工升級：
  - `TAIEX` 單日漲跌幅 >= 2.5%
  - `台積電 ADR` 大漲 / 大跌（可視為產業突破催化）
  - AI 供應鏈明確重大新聞
- 也就是：**trigger_evaluator 是起點，不是最終裁決器。**

## 事件日曆（每季更新一次）

### 2026 Q2 已知重大日期
- 2026/05/xx：Fed FOMC（待確認）
- 2026/05/xx：台積電法說（待確認）
- 2026/06/xx：台灣GDP初步統計
- 2026/06/xx：美國CPI超級央行日
