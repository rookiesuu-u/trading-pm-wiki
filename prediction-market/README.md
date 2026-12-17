# 預測市場產品經理手冊

> 查證 2026-12-17 ｜ 13 篇筆記，按官方文件與產品頁整理。數字案例供規格討論，未實盤下單。

**先看串關**　從一張三腿票出發，依序問「持有什麼、怎麼報價、何時算成交」。再讀第 3 節的結算，檢查錯一腿、取消和改判。

**從基礎讀起**　先讀第 2 節，試著用 40 pUSD 拆出兩側持倉，再賣掉其中 15 份。能說清楚剩下的曝險後，回來比較各家的串關。

## 1　Combo 串關

- [串關競品比較｜Polymarket、Kalshi、HIP-4 與 Totalis](combo-comparison.md)
- [串關定價｜同場相關性、互斥事件與 Forgive](combo-pricing.md)
- [串關詢價與驗收｜從按下確認到資金入帳](combo-execution.md)

## 2　單腿市場與交易

- [預測市場入門｜把事件寫成可驗收的合約](prediction-market-basics.md)
- [YES／NO 與完整份額｜一份抵押品支持兩個方向](yes-no-token-mechanics.md)
- [Split、Merge、Redeem｜逐筆核對 pUSD 與持倉](mint-merge-redeem.md)
- [訂單簿與互補撮合｜為什麼兩個買方也能成交？](orderbook-and-matching.md)

## 3　結果判定與資金

- [Oracle 與結果判定｜爭議、缺值與改判](oracle-and-resolution.md)
- [結算與對帳｜把每一腿的結果變成可用餘額](settlement-mechanism.md)

## 4　CEX 整合、做市與營運

- [五家 CEX 怎麼接預測市場？帳戶、撮合與結算分工](cex-competitor-analysis.md)
- [做市與流動性｜單腿有深度，為什麼串關沒人報價？](liquidity-and-market-making.md)
- [預測市場風控｜從上架、賽中封盤到異常結算](risk-management.md)
- [費用與收入｜從報價算到單筆淨利](fee-and-revenue-model.md)

## 一份 PRD 交給工程前，能回答這五題嗎？

1. 同一事件改變時間窗口、資料來源或是否含延長賽，還能共用市場識別嗎？
2. 使用者看到的是機率估計、可成交價，還是扣完費用的預計兌付？
3. 已按下確認但做市商尚未回覆，資金和持倉各顯示什麼？
4. 一腿取消時，依哪份條款算錢？受影響的組合怎麼找全？
5. 使用者提前賣出、改判或重複收到回報後，帳本能否逐筆還原？

[回交易產品經理 Wiki](../README.md)
