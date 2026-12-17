# 串關競品比較｜Polymarket、Kalshi、HIP-4 與 Totalis

> 查證 2026-12-17 ｜ 公開文件研究，未實盤下單。試算與驗收條件為教學示例。

使用者選了「甲隊贏、乙隊贏」，按確認後究竟持有什麼？先找整張串關的持倉 ID，再查每一腿的規則。兩張獨立單可以只贏一張，標準全中串關只要錯一腿就可能歸零。

## 從建立到退出

| 問題 | Polymarket 國際版 | Kalshi | Hyperliquid 生態的 Totalis |
|---|---|---|---|
| 選什麼 | 至少兩個支援 Combo 的市場結果 | Builder 當下開放的事件，可跨類別 | 2–5 個結果 |
| 持有什麼 | 整組 YES／NO，Combo ID 與單腿 CLOB token 分開 | 組合有獨立市場與訂單簿，使用者持有一個部位 | 單腿在 HyperCore 交易，組合雙方資金鎖入 HyperEVM 金庫 |
| 誰報價 | 做市商競價，可能有最後確認 Last Look | RFQ 詢價，無人回覆就沒有可成交價 | 做市商競爭，介面顯示扣除已知費用後的 To win |
| 怎麼退出 | 相容部位可透過 Collateral Return 釋放部分 pUSD，可能留下剩餘部位 | 整張重新詢價，不能單賣一腿 | 整張請做市商收購，無保證報價 |
| 例外要查什麼 | 抵押品返還後還持有哪些風險？一般現金退出條件需另查 | 標準版、Forgive 和非 0/1 結果各依條款 | Hyperliquid 決定各腿結果，金庫執行兌付。取消腿算法未在引用頁確認 |

**HIP-4 是底層市場，Totalis 是本次比較的應用。** Hyperliquid 文件說明可從 outcomeMeta 找到各方向的代幣。Totalis 在其上增加串關詢價、金庫和統一 Cash 餘額。上表的腿數、報價與提前退出只適用於該應用。Polymarket 一欄採國際站開發文件，未混用美國站規則。

## 拿同一張三腿票做客服演練

假設三腿最終為贏、輸、贏，每份面額 1。Kalshi 標準版付 0，標示 Forgive 1 pick 的版本付 1。若再錯一腿，兩版都付 0。若第二腿結算為 0.5，先讀該組合條款，不能當作猜錯或自動刪腿。球員沒上場也不代表整張退款。

另一位使用者只想拿回本金。Kalshi 和 Totalis 需要有人願意買下組合，報價可能低於成本。Polymarket 的 Collateral Return 則要找能抵消的持倉，執行前應預覽返還金額與殘餘部位。兩種操作應有不同按鈕和收據。

## 競品走查清單

1. 固定相同賽事、方向、規則、時間和投入金額，記下是否允許同場串關。各家可選清單會變，不能從首頁推定。
2. 記錄試算、可執行報價、截止時間、費用和最終回報。比較相同本金下的淨利，避免把含本金的兌付當成獲利。
3. 第一腿已結束時再查退出。把沒有報價、暫停交易、已判負分開記錄。
4. 重播取消、改判、延賽，核對每腿證據、合約版本和最終入帳。

接著看[聯合機率試算](combo-pricing.md)與[詢價驗收表](combo-execution.md)。

## 來源

- [Polymarket](https://docs.polymarket.com/trading/combos/overview.md)
- [Polymarket 抵押品返還](https://docs.polymarket.com/trading/combos/collateral-return)
- [Kalshi Combos](https://help.kalshi.com/en/articles/13823820-combos)
- [Kalshi RFQ](https://docs.kalshi.com/getting_started/rfqs.md)
- [Hyperliquid 資產識別](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/asset-ids)
- [Totalis 產品頁與 FAQ（業者自述）](https://www.totalis.trade/)

[回預測市場目錄](README.md)
