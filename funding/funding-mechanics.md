# Funding 機制

> 查證日期：2026-11-07 ～ 2026-11-17（實測）｜涵蓋：Hyperliquid、Lighter、Binance、Bybit、MEXC、Gate、Ondo Perps、Arcus

## 一句話
永續合約沒有到期日，靠多空雙方定期互付 funding，把合約價格拉回指數附近。**正費率＝多頭付空頭**。

## 結算頻率（實測）

2026-11-14 10:19 到 11-17 11:08 UTC（72 小時 49 分）期間實際查到的結算筆數：

| 交易所 | 筆數 | 推算的週期 |
|---|---:|---|
| Hyperliquid、Lighter、Ondo | 73 | 1 小時 |
| Binance | 9（MINIMAX 是 18） | 8 小時（MINIMAX 是 4 小時） |
| Bybit、MEXC、Gate | 9 | 8 小時 |

同一家交易所的週期可能因合約不同而不一樣，要逐個合約查，不要假設全站一致。

## 誰付誰：正負號慣例

大多數 API 的 `fundingRate` 都是「正＝多付空」，但有例外，對帳前一定要看 [各交易所 funding API](exchange-funding-apis.md)。例如 Lighter 的 `rate` 不帶正負號，方向要看 `direction`。

## 名目怎麼算
- Hyperliquid：用 **oracle 價**把倉位數量換成名目，不是標記價格（官方文件，見 [標記價格](../prices/mark-last-index-price.md)）。
- WEEX：倉位價值 = 面值 × 張數 × 最新標記價格（官方說明）。
- Bitget：標記價格用在 funding 結算（官方說明）。

## 美股永續休市時

| 交易所 | 實測或文件 |
|---|---|
| Binance、Bybit 股票永續 | 週末費率全部是 0，等於暫停計息（實測 2026-11-07） |
| Arcus | 美股休市時段，費率固定為基準利率（官方 API 說明） |
| Binance | 除息日會在正常結算後約 1 秒加開一筆 funding，空方付多方。按小時去重會漏掉這筆（實測 2026-11-14） |

## 為什麼「當下費率年化」會誤導
- 2026-11-07 的掃描器實測：當前費率和 7 日平均可以差一百倍（例：NBIS 跨所當前年化 101%，7 日均 0.71%）。
- VOOI 模擬跑：14 筆的實際 funding 平均 $2.76，只有進場時預估平均 $8.15 的 34%，14 筆全部低於預估（見 [實驗紀錄](../experiments/2026-11-vooi-paper-run.md)）。

## 還沒查的
- 各家 funding 費率公式已整理在 [Funding 費率公式](funding-rate-formulas.md)。
- WEEX、Bitget 的結算頻率實測。
