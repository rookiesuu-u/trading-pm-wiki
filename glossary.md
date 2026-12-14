# 名詞表

| 名詞 | 意思 | 詳見 |
|---|---|---|
| 最新價格（last price） | 自家合約最近一筆成交價 | [價格](prices/mark-last-index-price.md) |
| 指數價格（index price） | 多家外部現貨價的加權平均或中位數 | [價格](prices/mark-last-index-price.md) |
| Oracle 價（Hyperliquid） | validator 發布的現貨指數，用來算 funding | [價格](prices/mark-last-index-price.md) |
| 標記價格（mark price） | 指數 ＋ 基差修正，用於強平和未實現損益 | [價格](prices/mark-last-index-price.md) |
| EMA（指數移動平均） | 越新的數字權重越大的平均，用來濾掉短暫插針 | [EMA](concepts/ema.md) |
| 基差（basis） | 合約價格 − 指數價格 | [價格](prices/mark-last-index-price.md) |
| Funding | 永續合約多空雙方定期互付的費用，正＝多付空 | [Funding](funding/funding-mechanics.md) |
| 溢價指數（premium index） | 用衝擊買賣價和指數比，合約比現貨貴多少；funding 的主要輸入 | [Funding 公式](funding/funding-rate-formulas.md) |
| 衝擊買價／賣價（impact bid/ask） | 用固定金額市價成交的平均價，要吃掉一段深度 | [Funding 公式](funding/funding-rate-formulas.md) |
| HIP-3 | Hyperliquid 上由第三方部署的永續市場，oracle 和標記價格由部署者推送 | [價格](prices/mark-last-index-price.md) |
| 自相關（費率慣性） | 費率和它 N 小時後的自己有多像；HL 實測相隔 1h 約 0.8、7 天約 0 | [費率慣性](funding/funding-persistence.md) |
| 回本時間 | 來回成本 ÷ 每小時淨費率差 | [費率慣性](funding/funding-persistence.md) |
| 池子型平台 | 沒有訂單簿、按多空未平倉量比例分配費率的平台（例：GMX）；一邊沒倉位時費率會失真 | [MON 對帳](experiments/2026-12-gmx-grvt-mon-check.md) |
| 深度衝擊（depth impact） | 用某個名目下單時，成交均價偏離最佳價的比例 | [VOOI 實驗](experiments/2026-11-vooi-paper-run.md) |
| 淨年化 | 扣掉手續費、滑價、價格損益後，以占用資金為分母換算的年化 | [VOOI 實驗](experiments/2026-11-vooi-paper-run.md) |
| 初始保證金 | 名目 ÷ 槓桿，開倉時要拿出來的錢 | [保證金與強平價](risk/margin-and-liquidation-price.md) |
| 維持保證金 | 名目 × 維持保證金率 − 速算扣除額；淨值低於它就強平 | [保證金與強平價](risk/margin-and-liquidation-price.md) |
| 速算扣除額（maintenance amount／cum／deduction） | 累進分級下，讓維持保證金能用一條公式算的固定扣除數 | [保證金與強平價](risk/margin-and-liquidation-price.md) |
| 全倉／逐倉（cross／isolated） | 全倉：整個帳戶共用保證金；逐倉：每個倉位只用撥給它的保證金 | [保證金與強平價](risk/margin-and-liquidation-price.md) |
| 強平價（liquidation price） | 淨值剛好等於維持保證金時的標記價格；介面顯示的是預估 | [保證金與強平價](risk/margin-and-liquidation-price.md) |
| 公司行動（corporate action） | 拆股、合股、送股、配股、股利等會改變每股定義或價值的事件 | [公司行動](us-stocks/corporate-actions.md) |
| 調整係數 | 公司行動後倉位數量要乘的比例；均價除以同一個數，名目價值不變 | [公司行動](us-stocks/corporate-actions.md) |
| TERP（除權後理論價） | 配股後的理論股價 ＝（舊股市值 ＋ 認購金額）÷ 新總股數 | [公司行動](us-stocks/corporate-actions.md) |
