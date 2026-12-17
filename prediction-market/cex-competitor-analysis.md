# 五家 CEX 怎麼接預測市場？帳戶、撮合與結算分工

> 查證 2026-12-17 ｜ 公開文件研究，未實盤下單。試算與驗收條件為教學示例。

比較時先問三件事。資金從哪個帳戶扣？成交回報由誰產生？發生改判時哪個系統有權更新結果？點平台名稱可查官方說明。

| 交易入口 | 官方文件確認的產品路徑 | PM 應追問的例外 |
|---|---|---|
| [Binance Prediction](https://www.binance.com/my-MM/support/faq/detail/cfdb4d8b27b545119e66f68c54ef04ec) | Binance Wallet 聚合第三方市場，主要供應方為 BNB Smart Chain 的 Predict.fun，使用 USDT 和 Prediction Account | 已轉出但預測帳戶未到帳，哪個流水能追蹤？ |
| [OKX Event Contracts](https://www.okx.com/en-us/help/event-contracts-faq) | 事件合約以 USDT 計，市價單有最差價格保護。部位不參與強平，全倉風險仍可使未成交單被撤 | 撤單後如何通知、釋放多少凍結資金？ |
| [Bybit Prediction](https://www.bybit.com/en/help-center/article/FAQ-Bybit-Prediction) | Bybit Alpha 使用 UTA 的 USDC，Polymarket 提供建市、撮合和結算 | 賽前可能限買保留賣出。市場重結算時費用是否退還？ |
| [Coinbase](https://help.coinbase.com/en/coinbase/trading-and-funding/prediction-markets/intro) | Kalshi 營運市場並依合約指定來源判定。限美國居民，另排除內華達州 | 外部已結算、本地尚未入帳時，使用者看到什麼？ |
| [Crypto.com Predict Pro](https://help.crypto.com/en/articles/17213297-overview) | 透過 CDNA 提供事件合約，目前需符合美國用戶與 FCM 帳戶資格 | 如何分開處理註冊、開戶完成、商品可交易三種權限？ |

**供應商有 Combo，不代表每個接入端也提供 Combo。** 上表文件能確認預測市場入口，未據此認定這五個入口都支援串關，也未驗證台灣帳戶資格。比較串關時應另測選腿、報價、成交和提前退出。

## 如果自家 CEX 要接入

先挑一個商品走完正常與失敗路徑。記錄內部 market_id 與外部市場、方向、條款版本的對照，再串起本地凍結、外部成交、持倉同步及入帳流水。

| 事件 | 應保留的處置能力 |
|---|---|
| 供應商停止回報 | 暫停新增訂單，保留狀態查詢；從最後確認序號補資料 |
| 用戶資格改變 | 將新增、減倉、領款分開判斷，依適用條款執行 |
| 結果被更正 | 用外部結果版本找受影響的本地持倉和所有相關串關 |
| 兩端餘額不同 | 分別比對可用、預留、已成交未同步、結算待入帳 |

延伸閱讀：[三種串關產品比較](combo-comparison.md)。以下兩份為上游平台的串關說明。

## 來源

- [Polymarket](https://docs.polymarket.com/trading/combos/overview.md)
- [Kalshi Combos](https://help.kalshi.com/en/articles/13823820-combos)

[回預測市場目錄](README.md)
