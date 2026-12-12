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
| HIP-3 | Hyperliquid 上由第三方部署的永續市場，oracle 和標記價格由部署者推送 | [價格](prices/mark-last-index-price.md) |
| 深度衝擊（depth impact） | 用某個名目下單時，成交均價偏離最佳價的比例 | [VOOI 實驗](experiments/2026-11-vooi-paper-run.md) |
| 淨年化 | 扣掉手續費、滑價、價格損益後，以占用資金為分母換算的年化 | [VOOI 實驗](experiments/2026-11-vooi-paper-run.md) |
