# 交易產品經理 Wiki

給交易產品經理用的筆記：交易所機制怎麼運作、API 怎麼查、實驗跑出什麼結果。

每一篇都附官方來源和查證日期。交易所的規則會改，所以引用前先看查證日期，太舊就重查。

## 目錄

### 價格機制
- [標記價格、最新價格、指數價格](prices/mark-last-index-price.md)：Binance、Bitget、Hyperliquid、WEEX 對照，含美股永續休市規則

### 基礎概念
- [EMA（指數移動平均）](concepts/ema.md)：時間常數怎麼讀、交易所文件裡的 EMA 參數

### Funding
- [Funding 機制](funding/funding-mechanics.md)：誰付誰、結算頻率、美股永續休市怎麼算
- [Funding 費率公式](funding/funding-rate-formulas.md)：Binance、Bitget、Hyperliquid、WEEX 的溢價指數、利率、上下限對照
- [跨所套利數學與報酬清單](funding/arbitrage-math.md)：淨利潤公式、結算週期、報酬要考量的全部項目
- [費率慣性與進出場窗口](funding/funding-persistence.md)：HL 8 個幣自相關實測、回本時間、進出場規則
- [各交易所 funding API](funding/exchange-funding-apis.md)：端點、欄位正負號、單位、踩過的坑

### 風控
- [保證金與強平價](risk/margin-and-liquidation-price.md)：維持保證金分級、強平價通式（用 Binance 範例驗算）、全倉逐倉差別、12 題自我測驗

### 預測市場
- [預測市場產品經理手冊](prediction-market/)｜五家 CEX、交易機制、做市、結算與風控
- [Combo 串關競品比較](prediction-market/combo-comparison.md)｜Polymarket、Kalshi 與 Hyperliquid HIP-4 生態的 Totalis

### Case Study
- [WEEX EVAAUSDT 插針到 18.0840](Case-Study/weex-evaa-price-spike.md)｜怎麼查真實成交、止損與強平，怎麼設計價格保護

### 美股
- [公司行動：拆股、合股、增發、配股](us-stocks/corporate-actions.md)：哪些事件要調整倉位、Bitget 拆股實際流程、盤前股票股數調整、鏈上代幣的乘數做法

### 實驗紀錄
- [2026-12 GMX／GRVT MON 累計 funding 對帳](experiments/2026-12-gmx-grvt-mon-check.md)：網站 +178% 是一邊沒倉位時的費率，拿不到
- [2026-11 VOOI 套利交易台模擬跑](experiments/2026-11-vooi-paper-run.md)：照 VOOI 預估做 3 天，實際淨收益中位數 −$4.70

### 其他
- [名詞表](glossary.md)
- [寫作規則](CONTRIBUTING.md)
- 模板：[主題頁](templates/topic.md)、[實驗紀錄](templates/experiment.md)
