# 標記價格、最新價格、指數價格

> 查證日期：2026-12-11｜涵蓋交易所：Binance、Bitget、Hyperliquid、WEEX｜來源：官方文件（未用 API 驗算）

## 一句話
- **最新價格（last price）**：自家合約最近一筆成交價。
- **指數價格（index / oracle）**：多家外部現貨價的加權平均或中位數。
- **標記價格（mark price）**：指數 ＋ 基差修正，通常是幾個候選價格取中位數。

強平和未實現損益都用標記價格，所以自家盤口被插針一下，不會直接觸發強平。

## 最新價格

四家的定義都一樣。Hyperliquid 沒有單獨寫定義，最新成交價只在標記價格公式裡當一個輸入。

## 標記價格

| | Binance | Bitget | Hyperliquid（主站） | WEEX |
|---|---|---|---|---|
| 算法 | 三個價格取中位數 | 三個價格取中位數 | 三個價格取中位數 | **沒有公開公式** |
| 第 ① 個 | 指數 ×（1 ＋ 最近 funding × 距下次結算時間 ÷ 結算週期） | 最新價格 | oracle ＋（HL 盤口中間價 − oracle）的 EMA | — |
| 第 ② 個 | 指數 ＋ 基差的 30 秒移動平均 | 指數 ×（1 ＋ funding × 剩餘時間 ÷ 週期） | 中位數（best bid, best ask, 最新成交） | — |
| 第 ③ 個 | 合約價格（頁面沒有單獨定義，看上下文應該是最新價格） | 指數 ＋ 基差的 30 秒移動平均 | Binance、OKX、Bybit、Gate、MEXC 永續中間價的加權中位數，權重 3:2:2:1:1 | — |
| 基差 | 每秒取（買一 ＋ 賣一）÷ 2 − 指數，30 筆平均 | 同左 | — | — |
| 更新頻率 | 文件沒寫 | 200ms | 跟著 oracle，約 3 秒 | — |
| 其他限制 | TradFi 永續的基差用 60 秒平均 | 最新價格會限制在其他交易所加權價 ± 門檻內；行情劇烈時可能改窗口或直接用最新價格 | 只剩兩個輸入時，加入 30 秒 EMA | — |

WEEX 使用條款把標記價格定義成期貨的「公允市場價值」，算法寫在《合約交易規則》裡，但條款沒有附連結，也找不到這份規則。

## 指數價格

| | 來源 | 偏離太多的交易所怎麼處理 |
|---|---|---|
| Binance | 多家現貨價格的加權平均 | 偏離中位數超過 3% 的，價格壓回中位數的 ±3%（BTC、ETH 等是 ±1%）；5 分鐘沒更新的權重歸零 |
| Bitget | 最多 6 家現貨的加權平均，200ms 更新 | 偏離中位數超過 5% 就排除，回到 2% 以內才放回來；15 分鐘沒更新就暫時移除；名單變動會讓指數跳超過 0.1% 時做平滑 |
| Hyperliquid | oracle：各 validator 每 3 秒算一次 CEX 現貨的加權中位數，再對所有 validator 的結果取質押加權中位數 | 主要流動性只在單一交易所的幣另有排除規則 |
| WEEX | 正式文件沒有定義 | — |

## 各價格的用途

| 用途 | Binance | Bitget | Hyperliquid | WEEX |
|---|---|---|---|---|
| 強平 | 標記 | 標記 | 標記 | 標記 |
| 未實現損益 | 標記 | 標記 | 標記 | 標記 |
| 已實現損益 | 實際成交價 | 最新價格 | 文件沒寫 | 文件沒寫 |
| 止盈止損觸發 | 文件沒寫 | 文件沒寫 | 標記 | 可選標記或最新價格 |
| Funding | 文件沒寫 | 標記 | **oracle** | 用標記價格算倉位價值 |

## 美股永續與休市

| | 規則 |
|---|---|
| Bitget 傳統資產永續 | 指數分兩種模式。開盤用外部價格；休市（週末、假日、每日維護）改成內部模式，用自家盤口的 EMA 推進，τ 預設 1200 秒，指數被限制在最後一次外部收盤價的 ±10% 以內。超過一半的指數來源停更 30 分鐘就切換到內部模式。標記價格限制在指數的 ±3%，TSLA、AAPL 等股票是 ±5% |
| Binance TradFi 永續 | 基差改用 60 秒移動平均 |
| Hyperliquid HIP-3（例：`xyz:`） | oracle 和標記價格的輸入由部署者推送，大約每 3 秒一次。最終標記價格 = 部署者推送的價格和本地價格（bid、ask、最新成交的中位數）一起取中位數。每次變動限制在前一次標記價格的 1% 以內；超過 10 秒沒更新，就退回只用本地價格；所有價格限制在當天開盤值的 10 倍以內 |

休市期間指數來源停住，標記價格主要靠自家盤口。實測支持這點：2026-11-17 的 VOOI scanner 回應裡，Hyperliquid 有 74 腿的 `price` 落在 bid/ask 外面，在裡面或等於 bid、ask、中間價的只有 48 腿（見 [VOOI 模擬跑](../experiments/2026-11-vooi-paper-run.md)）。不過 VOOI 的 `price` 是不是標記價格，還沒查證。

## 文件沒寫或互相矛盾的地方
- **Binance**：舊版 FAQ 的基差窗口寫 2.5 或 5 分鐘，現行版（2026-12-04 更新）寫 30 秒。第 ③ 個「合約價格」沒有單獨定義。
- **Bitget**：舊文章寫 5 分鐘窗口、每秒更新，新文章（2026-10-02）寫 30 秒窗口、200ms 更新。傳統資產頁對休市時的標記價格前後說法不一致：一處寫照一般公式，FAQ 寫改用 EWMA 平滑。
- **Hyperliquid**：Oracle 頁和 Robust price indices 頁列的交易所名單不一樣。
- **WEEX**：沒有公開標記價格和指數價格的公式。

## 對產品的影響
- 用戶看到的「強平價」和 K 線上的最新價格不同，畫面要標清楚觸發價是哪一種。
- 止盈止損可選觸發價時，預設值會影響被插針掃到的機率。
- 美股永續休市時，標記價格接近「自家盤口說了算」，週末強平風險和開盤缺口要另外提示。
- Hyperliquid 的 funding 用 oracle 算名目，不是標記價格，對帳時別用錯。

## 來源
- [Binance：What Are Mark Price and Price Index in USDⓈ-Margined Futures?](https://www.binance.com/en/support/faq/what-are-mark-price-and-price-index-in-usd%E2%93%A2-margined-futures-360033525071)（官方規則，2026-12-04 更新）
- [Binance：Last Price vs Mark Price](https://www.binance.com/en/blog/futures/what-is-the-difference-between-a-futures-contracts-last-price-and-mark-price-5704082076024731087)（blog，2025-08-21）
- [Bitget：What is Mark Price in Future Trading?](https://www.bitget.com/support/articles/12560603824106)（官方規則，2026-10-02）
- [Bitget：Index Price, Mark Price, and Last Price](https://www.bitget.com/support/articles/12560603823264)（官方規則，2025-05-27）
- [Bitget：Traditional Asset Perpetual Futures Overview](https://www.bitget.com/support/articles/12560603845668)（官方規則，2025-12-17）
- [Hyperliquid：Robust price indices](https://hyperliquid.gitbook.io/hyperliquid-docs/trading/robust-price-indices)（官方規則）
- [Hyperliquid：Oracle](https://hyperliquid.gitbook.io/hyperliquid-docs/hypercore/oracle)（官方規則）
- [Hyperliquid：HIP-3](https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips/hip-3-builder-deployed-perpetuals)、[HIP-3 deployer actions](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/hip-3-deployer-actions)（官方規則）
- [WEEX：Futures Trading Terms of Use](https://www.weex.com/help/articles/48842594089625)（官方條款，2025-06-30）
- [WEEX：Funding Fees](https://www.weex.com/help/articles/4410862743449)、[標記價格／最新價格觸發](https://www.weex.com/help/articles/4413165132953)（官方說明）
