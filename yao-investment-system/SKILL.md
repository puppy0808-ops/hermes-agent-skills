---
name: yao-investment-system
description: Yao 統一投資管理系統 - 全功能版含分批了結、Discord 通知、歷史追蹤、TAIEX 牛熊證風控。
version: 2.0.0
requires_toolsets: [terminal]
trigger:
  - "持倉"
  - "持股"
  - "停損"
  - "風控"
  - "風險"
  - "分批"
  - "了結"
  - "部位"
  - "portfolio"
  - "position"
  - "牛熊證"
  - "discord通知"
---

# Yao 統一投資管理系統

## 概述
Yao 的專屬投資管理技能，整合持倉追蹤、每日選股池、即時價格監控與進出場計算。

**2026-04-22 更新**：已重構為全功能版，含分批了結、Discord 通知、歷史追蹤、TAIEX 牛熊證風控。

---

## 資料檔案

### 持倉資料 (`~/.hermes/investment-portfolio/`)
- `portfolio.yaml` - 統一持倉設定檔（庫存+觀察+選股池+分批了結）
- `positions.json` - 當日持倉狀態快照
- `alerts/YYYY-MM-DD.json` - 每日警示記錄
- `history/positions.jsonl` - 歷史持倉線（JSONL，每行一筆快照）

### 腳本 (`~/.hermes/scripts/`)
- `investment-monitor.py` - 主監控腳本（~850 行）

---

## 指令（investment-monitor.py）

### 基本監控
```bash
python3 ~/.hermes/scripts/investment-monitor.py              # 終端顯示
python3 ~/.hermes/scripts/investment-monitor.py --notify    # + Discord 通知
```

### 確認 Phase 賣出
```bash
python3 ~/.hermes/scripts/investment-monitor.py --confirm-sell 04006C 1
# Phase 1 = 現價了結 50% | Phase 2 = 3.55 了結 30% | Phase 3 = 3.70 清空了結 20%
```

---

## 持倉商品類型支援

| type | 風控邏輯 |
|------|----------|
| `stock` | 一般股票：停損/目標/加碼點 |
| `warrant` | 權證：+ Theta 警示（距到期 ≤60 天） |
| `bullCertificate` | 牛熊證：TAIEX 收回價距離（barrierLevel）+ 分批了結 |

### 牛熊證（bullCertificate）portfolio.yaml 格式
```yaml
holdings:
  - code: "04006C"
    name: "臺股指凱基5B牛10"
    type: bullCertificate
    quantity: 160000          # 目前持有張數（確認後自動扣減）
    avgCost: 3.06
    barrierLevel: 29164.16   # 收回價
    strikeLevel: 27600.64     # 履約價
    exerciseRatio: 0.0003
    remainingDays: 200
    stopLoss: 2.75
    stopOut: 2.50
    target: 3.70
    sellTargets:
      - phase: 1
        price: 3.41
        pct: 50
        triggered: false     # 確認後自動改 true
      - phase: 2
        price: 3.55
        pct: 30
        triggered: false
      - phase: 3
        price: 3.70
        pct: 20
        triggered: false
```

### 收回風險計算
```
距收回% = (TAIEX - barrierLevel) / barrierLevel × 100
🟢 >10% 安全 | 🟡 5-10% 警戒 | 🔴 <5% 危險
```

---

## 警示等级

| 符號 | 等級 | 意義 |
|------|------|------|
| 🔴 | 停損/停出 | 現價 <= 停損，應立即執行 |
| 🟡 | 警告 | 接近停損或接近目標 |
| 🟢 | 達成 | 達到目標、Phase 觸發 |
| ⚠️ | Theta | 距到期 ≤60 天，時間價值加速衰減 |
| ℹ️ | 資訊 | 收回風險、下個目標距離 |
| ⏸️ | 等待 | 無特殊警示 |

---

## 資料來源

- **即時報價**：SinoAPI/Shioaji，單一 TCP 連線一次抓完
- **加權指數（TAIEX）**：`api.Contracts.Indexs.TSE['001']` → `api.snapshots([contract])`
- **歷史追蹤**：`~/.hermes/investment-portfolio/history/positions.jsonl`（JSONL，每日追加）

---

## 新功能（v2.0）

### Discord 通知（`--notify`）
- Phase 觸發時自動推送到 `#hermes-analysis`
- 確認賣出後自動推送「📤 確認賣出通知」

### 現金再投入建議
- Phase 賣出後自動計算釋出現金
- 根據 pool 中的 status 推薦「可進場/輕倉/可小倉」標的
- 依 priority 排序顯示 Top 5

### Theta 警示
- warrant / bullCertificate 距到期 ≤60 天自動顯示

### 歷史追蹤（JSONL）
- 每次執行 append 到 `positions.jsonl`
- 欄位：timestamp, date, holdings（含 soldQty/soldPct/remainingQty）, prices, taiex

---

## 維護事項

- `sellTargets` 的 `triggered` 由 `--confirm-sell` 自動更新，勿手動修改
- `quantity` 確認後自動扣減（50% of 80,000 = 40,000 張）
- SinoAPI 為 main thread，TWSE HTTP 為 ThreadPool（避免 9 連線問題）
