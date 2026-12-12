# Funding 費率公式：四家對照

> 查證日期：2026-12-12｜涵蓋交易所：Binance、Bitget、Hyperliquid、WEEX｜來源：官方文件（未用 API 驗算）

## 一句話
四家的骨架一樣：

```
funding = 平均溢價指數 P ＋ clamp(利率 I − P, 下限, 上限)
```

- **溢價指數 P**：用「衝擊買價／衝擊賣價」和指數比，看合約比現貨貴多少。
- **利率 I**：固定的基準利率，四家的主流設定都是每 8 小時 0.01%。
- **clamp**：當 P 和 I 很接近（差距在 ±0.05% 內）時，funding 直接等於 I。所以市場平靜時，funding 常常剛好是 0.01%/8h。
- 最後再套上 funding 的上下限。

衝擊買價：用「衝擊名目」這麼多錢市價賣出時的平均成交價。衝擊賣價同理。和[標記價格](../prices/mark-last-index-price.md)用的買一、賣一不同，這裡要吃掉一段深度。

## 四家對照

| | Binance | Bitget | Hyperliquid（主站） | WEEX |
|---|---|---|---|---|
| 溢價指數的比較基準 | 指數價格 | 指數價格 | **oracle 價** | **標記價格**（再除以現貨價，加「標記價格公允基差」） |
| 衝擊名目 | 200 USDT ÷ 最大槓桿下的初始保證金率（例：20 倍 → 4,000 USDT） | 200 × 最大槓桿（例：BTCUSDT 150 倍 → 30,000 USDT） | 見合約規格頁（沒查） | 文件寫「深度加權」，沒寫金額 |
| 取樣頻率 | 每 5 秒 | 每 5 秒（2026-07 起；之前每 60 秒） | 每 5 秒 | 沒寫 |
| 平均方式 | 週期 > 1 小時：時間加權，越新權重越大；1 小時週期：簡單平均 | 時間加權，越新權重越大 | 一小時內平均 | 沒寫 |
| 利率 I | 0.01%/8h（每日 0.03%），ETHBTC 是 0 | 0.01%/8h | 0.01%/8h，**固定** | 計價幣利率 − 基礎幣利率，再除以結算週期；數值沒寫 |
| clamp 範圍 | ±0.05% | ±0.05% | ±0.05% | 有，數值沒寫 |
| 換算週期 | 公式除以（8 ÷ N），N = 結算週期小時數 | 同 Binance | 算出來的是 8 小時費率，每小時付 1/8 | 沒寫 |
| 結算週期 | 預設 8 小時；碰到上下限就改 1 小時；1 小時週期連續 16 次 \|費率\| ≤ 0.025% 就回到 4 小時 | 1、2、4、8 小時，依合約 | 每小時 | 依合約，通常在整點 |
| 上下限 | 主流幣 ±0.75 × 維持保證金率；其他 ±2% | 預設 ±0.75 × 維持保證金率，依合約，例：BTCUSDT ±0.3% | 每小時 0.5% | 有，數值沒寫 |
| 付款金額 | 倉位名目 × 費率，名目用**標記價格** | 倉位價值 × 費率，價值用**標記價格** | 倉位 × **oracle 價** × 費率 | 面值 × 張數 × **標記價格** × 費率 |

## Hyperliquid HIP-3（例：`xyz:`）

- 溢價改成：（衝擊買價 ＋ 衝擊賣價）÷ 2 ÷ oracle − 1，也就是衝擊中間價比 oracle 貴多少。
- 部署者可以自己設定（都是 8 小時的值）：
  - funding 倍數：0 到 10。文件沒寫倍數怎麼套進公式。
  - 利率：−0.01 到 0.01。
  - clamp：0 到 0.01，預設 0.0003。
- 文件沒說主站的「每小時 0.5% 上限」是否適用 HIP-3。

## 美股永續

| 交易所 | 規則 |
|---|---|
| Bitget | 說法互相矛盾。傳統資產總覽（2025-12-17）寫 funding「沒有差異」。股票永續指南（2026-04-28）寫結算週期 4 或 8 小時、上限 1%、基準利率 0。另一則公告寫股票永續上限從 0.5% 降到 0.1%，2026-03-10 生效 |
| Binance、Bybit | 週末費率全部是 0（實測 2026-11-07，見 [Funding 機制](funding-mechanics.md)）。官方 TradFi 永續 FAQ 還沒讀 |
| Hyperliquid HIP-3 | 利率、clamp、倍數都由部署者設定，每個 dex 可能不一樣 |

## 對產品的影響
- 市場平靜時，funding 常常剛好等於利率 0.01%/8h（年化約 11%），這是公式造成的，不代表有套利機會。
- 「當下費率 × 一年的次數」當年化會誇大很多，因為溢價指數是平均過的，而且下一期就可能變。顯示時要並列歷史平均。
- 不同交易所的結算週期不同（1、4、8 小時），比較之前要先換算到同一個週期。
- Binance 碰到上下限就會把週期縮短成 1 小時，同一個合約的週期會變，抓歷史資料時不能假設固定。

## 文件沒寫或互相矛盾的地方
- **Binance**：clamp 寫成 `clamp(I − P, 0.05%, −0.05%)`，上下限的順序寫反了，看文意是 ±0.05%。TradFi 永續有獨立 FAQ，還沒讀。
- **Bitget**：取樣頻率新舊頁面不同（60 秒 → 5 秒）；股票永續上限有 1%、0.5%、0.1% 三種說法。
- **Hyperliquid**：衝擊名目在合約規格頁，還沒查。
- **WEEX**：只有公式骨架，所有數值（利率、clamp、上下限、週期、取樣、深度）都沒公開。中文版說明頁回 403，讀不到。

## 來源
- [Binance：Introduction to Binance Futures Funding Rates](https://www.binance.com/en/support/faq/introduction-to-binance-futures-funding-rates-360033525031)（官方規則，2026-03-06 更新）
- [Bitget：Funding rate](https://www.bitget.com/futures/introduction/funding-rate)（官方規則）
- [Bitget：Important update on Bitget futures funding rate formula](https://www.bitget.com/support/articles/12560603838070)（官方公告）
- [Bitget：What Is the Funding Rate in Bitget Futures Trading?](https://www.bitget.com/en-CA/support/articles/12560603817108)（官方說明）
- [Bitget：Funding rates calculation](https://www.bitget.com/academy/funding-rates-calculation-in-futures-trading)（academy，行銷文）
- [Bitget：Stock perps funding rate cap reduced to 0.1%](https://www.bitget.com/support/articles/12560603867960)（官方公告）
- [Bitget：Traditional Asset Perpetual Futures Overview](https://www.bitget.com/support/articles/12560603845668)（官方規則，2025-12-17）
- [Bitget：A Quick Guide to Understanding Stock Perps](https://www.bitget.com/support/articles/12560603835927)（官方說明，2026-04-28）
- [Hyperliquid：Funding](https://hyperliquid.gitbook.io/hyperliquid-docs/trading/funding)（官方規則）
- [Hyperliquid：HIP-3 deployer actions](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/hip-3-deployer-actions)（官方規則）
- [WEEX：Funding Fees](https://www.weex.com/help/articles/4410862743449)（官方說明，無日期）
- [WEEX：What is funding fee?](https://www.weex.com/help/articles/13467572806809)（FAQ，無日期）
