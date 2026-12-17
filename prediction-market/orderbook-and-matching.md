# 訂單簿與互補撮合｜為什麼兩個買方也能成交？

> 查證 2026-12-17 ｜ 公開文件研究，未實盤下單。試算與驗收條件為教學示例。

一人願意付 0.60 買 20 YES，另一人願意付 0.40 買 12 NO。在支援以完整份額配對的模型中，前者出 7.20，後者出 4.80，剛好支持 12 對。各拿到 12 份所選方向，第一人還有 8 份未成交。實際價格改善、優先權與剩單處理需查場館規則。

## 用 Kalshi 的雙邊買價重建深度

假設 API 回傳下列 NO 買單。YES 賣價等於 1 減 NO 買價，數量不變。

| NO 買價 | 數量 | 對應 YES 賣價 |
|---:|---:|---:|
| 0.40 | 12 | 0.60 |
| 0.38 | 8 | 0.62 |

立即買 20 YES 共付 7.20 + 4.96 = 12.16，均價 0.608。限價 0.61 則只能立即成交 12 份。不要將原始 NO 買盤與推導出的 YES 賣盤加總計算流動性。

## 行情頁與確認頁為什麼價格不同？

Polymarket 文件採最佳買賣價中點，價差超過 0.10 時改顯示最後成交價。例如買一 0.40、賣一 0.56，上一筆 0.47，卡片可顯示 47%，立即買入卻要從 0.56 開始。確認頁應顯示數量加權均價、最差成交價與剩單安排。

**邊界測試**　Kalshi 端點可對不存在的市場回傳空陣列。先核對市場狀態和代碼，再區分無掛單、已關閉、資料失效。串關詢價另查 RFQ 狀態，單腿有深度也不保證組合有報價。

## 來源

- [Kalshi 訂單簿 API](https://docs.kalshi.com/api-reference/market/get-market-orderbook.md)
- [Polymarket 報價](https://docs.polymarket.com/concepts/prices-orderbook.md)
- [Polymarket 持倉與代幣](https://docs.polymarket.com/concepts/positions-tokens.md)
- [Polymarket](https://docs.polymarket.com/trading/combos/overview.md)

[回預測市場目錄](README.md)
