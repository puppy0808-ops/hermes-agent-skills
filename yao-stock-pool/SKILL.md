---
name: yao-stock-pool
description: Yao 台股追蹤標的池系統。管理主線池、次線池、防禦池、事件池，支援查詢與動態更新，並與進化引擎、因子分數系統深度整合。
version: 2.0.0
author: Yao
trigger:
  - "技術分析"
  - "技術面"
  - "技術指標"
  - "技術"
  - "個股"
  - "觀察名單"
  - "stock"
  - "標的"
  - "走勢"
  - "K線"
  - "均線"
  - "主線池"
  - "防禦池"
  - "持股"
  - "選股"
  - "排名"
  - "評分"
---

# Yao 台股追蹤標的池 — v2.0

## 系統架構

```
~/.hermes/investment-pool/stock-pool.yaml   ← 股票池本體（YAML）
~/.hermes/investment-engine/data/
  ├── stock_scores/latest/pool_report.json  ← 因子分數（Quality/Value/Momentum/CapitalFlow/Macro/Sentiment）
  ├── factor_scores/                        ← 每日因子原始資料
  ├── evolution_state.json                  ← GA 進化權重
  └── regime_status.json                   ← 市場 Regime
~/.hermes/investment-engine/scripts/
  ├── stock_pool_updater.py                 ← 每日 16:35 自動更新股票池
  └── evolution_engine.py                   ← 每週 GA 進化
```

## 因子評分公式

```
Factor Score = Quality×25% + Value×25% + Momentum×15% + CapitalFlow×15% + Macro×10% + Sentiment×10%
```

Regime multiplier：disinflationary_growth → ×1.1，risk_off → ×0.6，overheating_reflation → ×0.9

## 查詢指令與輸出格式

### 1. 看觀察池（所有標的）
```
輸出：觀察池完整列表，含代號、名稱、進場評分、法人維度、動能維度、技術維度、基本面、進場邏輯、適合工具、更新日期
格式：[代號] 名稱 | 評分 | 法人/動能/技術 | 基本面 | 進場邏輯 | 工具
```

### 2. 查單一標的（如 `查 2330`）
```
輸出：
  - 基本面：PE、PB、DY、本益比區間
  - 技術面：RSI、VR、均線位置
  - 法人動態：近5日主力買賣超
  - 評分：Quality/Value/Momentum/CapitalFlow/Macro/Sentiment 各維度分數
  - 進化評估：GA 權重調整方向（from evolution_state）
  - 進場邏輯：原始因子分數與進場時機描述
```

### 3. 看評分排名（`排名` / `评分排序`）
```
輸出：觀察池所有標的按進場評分排序，顯示評分、動能、法人流向
```

### 4. 看市場 Regime（`Regime` / `市場狀態`）
```
輸出：現階段 VIX、DXY、Regime 名稱、Factor Multiplier、適用策略方向
```

### 5. 看進化狀態（`進化` / `GA狀態`）
```
輸出：Generation、Best Fitness、當前權重（Quality/Value/Momentum/CapitalFlow/Macro/Sentiment）
```

### 6. 動態加入標的（`把 XXX 加入防禦池`）
```
行為：讀取 stock-pool.yaml → 在對應池中新增一筆 → 寫回 yaml
必要欄位：代號、名稱、進場評分、進場邏輯、適合工具、更新日期
```

### 7. 更新信心等級（`更新 2330 信心`）
```
行為：重新抓取該檔最新因子分數 → 與池中現有評分比對 → 若差異 >10% 则更新 yaml
```

### 8. 執行股票池更新（`更新股票池`）
```
行為：執行 /home/ubuntu/.hermes/investment-engine/scripts/stock_pool_updater.py
檢查：今日是否為股票池更新日（每日 16:35）
```

## 資料格式（stock-pool.yaml）

```yaml
觀察池:
  - 代號: '2618'
    名稱: 長榮航
    進場評分: 62.5        # Factor Score（原始）
    法人維度: 11/20       # 法人資金維度
    動能維度: 10/20       # 動能維度
    技術維度: RSI=0 VR=0.63
    基本面: PE=6.64 PB=1.4 DY=5.71
    進場邏輯: 因子=62 t86(n=5,f=+10M)  # 進場日期與邏輯
    適合工具: 現股為主
    更新日期: '2026-05-15'
核心倉: []    # 實倉（目前皆空，由 Shadow Portfolio 模擬）
主題倉: []    # 主題型倉位（目前皆空）
```

## 當前股票池（2026-05-15 更新）

| 代號 | 名稱 | 評分 | 基本面 | 技術面 | 進場邏輯 |
|------|------|------|--------|--------|----------|
| 2618 | 長榮航 | 62.5 | PE=6.64 DY=5.71 | VR=0.63 | 因子=62 t86(n=5,f=+10M) |
| 2615 | 萬海 | 62.5 | PE=6.67 DY=4.01 | VR=0.59 | 因子=62 t86(n=5,f=+3M) |
| 5871 | 中租-KY | 60.8 | PE=10.11 DY=5.56 | VR=1.44 | 因子=61 t86(n=5,f=+4M) |
| 6153 | 嘉澤 | 60.0 | PE=N/A PB=1.33 | VR=1.74 | 因子=60 t86(n=5,f=+1M) |
| 2882 | 國泰金 | 59.2 | PE=11.6 PB=1.34 DY=4.56 | VR=2.04 | 因子=59 t86(n=5,f=+22M) |
| 2609 | 陽明 | 58.3 | PE=15.78 DY=4.12 | VR=0.84 | 因子=58 t86(n=5,f=+5M) |
| 2748 | KY好吃的 | 待補 | | | |

## 適合工具對照表

| 評分區間 | 適合工具 | 說明 |
|---------|----------|------|
| 70+ | 權證 / 牛熊證 | 高評分、高動能，短線催化劑明確 |
| 60-69 | 現股為主 | 中等評分，趨勢確立後可分批進場 |
| 50-59 | 現股 + 防守 | 低評分，做定存概念，願意赔時間 |
| <50 | 觀望 | 不進場，或嚴设止损 |

## 與其他 Skills 的協作

- **yao-advisory-report**：顧問報告引用股票池評分作為配置依據
- **yao-trigger-system**：根據股票池信心等級變化（>30%改變）決定是否升級報告等級
- **yao-investment-system**：Shadow Portfolio 根據股票池進行動態調整

## 維護規則

- 觀察池：每月技術面+資金面複查一次
- 次線池：每季更新
- 防禦池：每季更新
- 事件池：動態新增，事件結束後移除
- 評分更新：股票池每日 16:35 自動更新（`stock_pool_updater.py`）
- 進化引擎：每週五 18:00 執行一次（`evolution_engine.py`）

## 限制與注意事項

1. **Factor Score 落後 1 天**：因子分數基於前一日收盤資料，盤中及時分數不含在內
2. **核心倉/主題倉皆空**：目前實倉為 0，全部在 Shadow Portfolio 中模擬
3. **PE=N/A 的處理**：嘉澤等高成長股 PE 為 N/A，以 PB 替代估值
4. **YAML 更新需注意**：使用 `patch` tool 改動 stock-pool.yaml，避免直接完整寫入覆蓋