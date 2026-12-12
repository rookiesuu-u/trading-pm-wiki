# 各交易所 funding API

> 實測日期：2026-10-30 ～ 2026-11-17｜都是公開端點，不需要認證

用之前先看各家使用條款，有些平台禁止腳本抓取。

## Hyperliquid
- 歷史：`POST https://api.hyperliquid.xyz/info`，body `{"type":"fundingHistory","coin":...,"startTime":...,"endTime":...}`。一次最多 500 筆，要翻頁。`fundingRate` 正＝多付空，每小時一筆。
- 主列表沒有的幣，可能在 HIP-3 dex：先用 `perpDexs` 列出 dex，查 `metaAndAssetCtxs`、`clearinghouseState` 時要帶 `dex`，幣名寫成 `xyz:NCLD` 這種格式。
- 帳戶：`cumFunding` 正值＝已付出；`userFunding` 的 `usdc` 正值＝收到。
- HIP-3 的 xyz dex 在 `growthMode: enabled` 時，手續費是 0.009%／0.003%。

## Lighter
- 歷史：`GET https://mainnet.zklighter.elliot.ai/api/v1/fundings?market_id=&resolution=1h&start_timestamp=&end_timestamp=&count_back=`
  - `rate` **不帶正負號**，單位是「每小時百分比」，要除以 100。
  - `direction: long`＝多方付錢，`short`＝空方付錢。已用帳戶的 `total_funding_paid_out` 對過。
  - 可能回傳早於 `start_timestamp` 的資料，要自己過濾。
- 當前：`/api/v1/funding-rates` 的 `rate` 是小數，而且是 **8 小時**的量（0.0012%/h 對應 9.6e-05）。
- TradFi 市場的 `base_interest_rate` 是 0.0032（外匯是 0），加密是 0.0100，可以用來區分。
- K 線是 `/api/v1/candles`（不是 candlesticks），部分市場早期沒有資料。

## Binance
- 歷史：`GET https://fapi.binance.com/fapi/v1/fundingRate?symbol=&startTime=&endTime=&limit=1000`
- 股票永續：`exchangeInfo` 的 `contractType=TRADIFI_PERPETUAL`，`underlyingType` 分 EQUITY、KR_EQUITY 等。
- 除息日會加開一筆結算，見 [Funding 機制](funding-mechanics.md)。

## Bybit
- 歷史：`GET https://api.bybit.com/v5/market/funding/history?category=linear&symbol=&startTime=&endTime=&limit=200`
  - **`startTime` 和 `endTime` 要一起帶**，只帶一個會回「Time Is Invalid」。
- 股票永續：instruments 的 `symbolType` 是 stock 或 ETF，另有 `marketRegion`、`underlyingTicker`。

## MEXC
- 歷史：`GET https://contract.mexc.com/api/v1/contract/funding_rate/history?symbol=&page_num=&page_size=100`。沒有時間參數，要從最新一頁往回翻。
- 費率：`contract/detail` 的 `takerFeeRate`（2026-11-17 實查 SOFTBANKSTOCK、FUTUSTOCK 都是 0.0002）。

## Gate
- 歷史：`GET https://api.gateio.ws/api/v4/futures/usdt/funding_rate?contract=&from=&to=&limit=1000`，時間用秒。
- 費率：`futures/usdt/contracts/{contract}` 的 `taker_fee_rate`（2026-11-17 實查 FUTUON_USDT 是 0.00075）。

## Ondo Perps
- 市場：`https://api.ondoperps.xyz/v1/markets`（有 tags、費率、交易時段）
- 當前：`/v1/perps/funding_rates?market=NVDA-USD.P`，每小時、小數
- 歷史：`/v1/perps/funding_rate_history?market=&startTime=&endTime=`，用 `pageInfo.nextCursor` 翻頁
- 沒有公開的歷史 K 線。`api.gm.ondo.finance` 回 403。

## Arcus（Robinhood Chain 上的 DEX）
- 市場：`https://api.arcus.xyz/v1/markets`
- funding：`/v1/fundingRates?market=&from=&to=`，時間單位是**微秒**，每小時一筆
- K 線：`/v1/candles`，要帶 `timeframe` 和 `to`
- 最佳報價：`/v1/bbo/{market}`
- 費率：加密基準 0.01%/8h、美股類 SOFR+0.5%；taker 美股類 2.25 bps、加密 4.5 bps

## GMX v2（Arbitrum）
- 當下：`GET https://arbitrum-api.gmxinfra.io/markets/info`。`fundingRateLong/Short`、`borrowingRateLong/Short`、`netRateLong/Short` 是年化、精度 1e30，**正值＝付錢**；`netRate = funding + borrowing`。
- 歷史：squid GraphQL `https://gmx.squids.live/gmx-synthetics-arbitrum:prod/api/graphql`
  - `fundingRateSnapshots(where:{marketAddress_eq:...})`：每小時一筆，`fundingFactorPerSecondLong/Short` 精度 1e30，**正值＝收錢**（跟上面相反）
  - `borrowingRateSnapshots(where:{address_eq:...})`：取 `entityType` 為 Market 的那筆
  - `positionChanges(where:{market_eq:...})`：開平倉紀錄，可以推多空未平倉量
- funding 由多空未平倉量比例決定，一邊沒倉位時費率會失真，見 [MON 對帳](../experiments/2026-12-gmx-grvt-mon-check.md)。

## GRVT
- 歷史：`POST https://market-data.grvt.io/full/v1/funding`，body `{"instrument":"MON_USDT_Perp","limit":1000}`
  - `funding_rate` 單位是**每個結算週期的 %**（MON 是每 4 小時，看 `funding_interval_hours`）
  - `funding_time` 是**奈秒**

## 查不到的
- Polymarket 永續：2026-11-17 官方文件 docs.polymarket.com 出現 TLS 憑證錯誤，讀不到 funding 歷史端點。
