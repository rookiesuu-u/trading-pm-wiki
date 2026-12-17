# YES／NO 與完整份額｜一份抵押品支持兩個方向

> 查證 2026-12-17 ｜ 公開文件研究，未實盤下單。試算與驗收條件為教學示例。

假設同一市場的 YES 和 NO 最終合計兌付 1。持有一對完整份額，就能在任何允許的結果下合計取得 1，前提是兩份對應相同事件、規則和抵押品。

| 結局 | 10 YES | 10 NO | 合計 |
|---|---:|---:|---:|
| YES 勝 | 10 | 0 | 10 |
| NO 勝 | 0 | 10 | 10 |
| 假設按 0.5／0.5 分配 | 5 | 5 | 10 |

Polymarket 文件允許部分二元市場按比例結算，Negative Risk 市場另有規則。介面要從合約取得結果向量，避免只存布林值。

## 三種資料模型

- Polymarket 用 pUSD 拆出兩側持倉，整對可合併。
- Kalshi 訂單簿 API 提供兩側買價，另一側賣價可用互補關係推得。不能據此推論使用者有鏈上鑄造操作。
- Hyperliquid 各方向有獨立代幣，可由 outcomeMeta 找到。串關還要另外查應用的持倉 ID。

## 常見產品錯誤

甲奪冠的 NO 包含所有非甲奪冠結果。若還有丙參賽，它與乙奪冠的 YES 不等價。另一個常見誤會是兩邊即時買入成本必須相加等於 1。若 YES 最佳買賣價為 0.58／0.62，對應 NO 為 0.38／0.42，立即買齊要 1.04。多出的 0.04 來自跨價差成交。

下一步看[完整份額的帳本變化](mint-merge-redeem.md)。

## 來源

- [Polymarket 持倉與代幣](https://docs.polymarket.com/concepts/positions-tokens.md)
- [Kalshi 訂單簿 API](https://docs.kalshi.com/api-reference/market/get-market-orderbook.md)
- [Hyperliquid 資產識別](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/asset-ids)

[回預測市場目錄](README.md)
