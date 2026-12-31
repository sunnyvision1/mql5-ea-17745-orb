# QC 報告 — 17745 三份 EA 原文複製

判決：**FAIL**（唯一 BLOCKER = 編譯未驗；代碼與原文 0 差異，無「複製引入」的錯）

日期：2026-12-30（UTC）｜來源文章：https://www.mql5.com/zh/articles/17745

## 1. 代碼目標核對 — PASS
- 正規化空白後，三份 vs 官方附件 original/ORB/ORB1-3.mq5 → norm_equal True（4164 / 6499 / 11140 chars）。
- 本地檔有 NBSP 縮排 + LF（656 / 1002 / 1562 個 NBSP）；原文為 CRLF 無 NBSP。NBSP 只在縮排 / 註解尾，token 內 0 處 → 不影響編譯。
- QC 期間未改動任何檔案。

## 2. UAT — FAIL（未驗）
pod 內無 MT5 / MetaEditor / wine，無法真編譯或回測。只做分鐘集合模擬：
- ORB1 `==` 精確相等 → 每日只有 18:35 該分鐘成立；平倉只在 23:55。
- ORB2/3 `>=` → 19:00 / 19:34 / 20:00 判 opened=False（每小時 00–34 分 miss）。

## 3. Bug 檢查 — 全部為原文本身瑕疵
| 嚴重度 | 位置 | 問題 |
|---|---|---|
| major | ORB1 L75-76 / L90 | 精確分鐘相等，需該分鐘有 tick 才觸發/平倉 |
| major | ORB2 L84-85 / ORB3 L88-89 | `hour>= && minute>=` → 每月 00–34 分判未開市 |
| major | ORB1 L46 / ORB2 L47 / ORB3 L48 | `CopyBuffer` 未檢查 → `ma[0]` out-of-range |
| major | ORB1 L121-131 / ORB2 L193-203 / ORB3 L308-318 | `calclots`：ticksize=0 → inf；moneyperlotstep=0 → lots=VOLUME_MAX |
| major | ORB2 L159 / ORB3 L162, L248, L297 | `ObjectCreate` 每 bar 新 object、無 `ObjectDelete` → 累積 |
| minor | ORB3 L183 vs ORB2 L180 | `dt.min==30` vs `startMinute-5`（原文寫法不同） |
| minor | ORB3 L203 | `iBarShift(..., true)` exact → 無 09:30 bar 當日不落單 |
| minor | 平倉 loop | `PositionGetTicket(i)` + `PositionGetSymbol(i)` 同 index（無錯配），但平倉後 index 位移可跳過下一個 → 漏平；`PositionGetSymbol` deprecated |
| minor | ORB1 L26 / ORB2 L26 / ORB3 L27 | `iMA(_Symbol, PERIOD_CURRENT, ...)` 掛錯 TF 行為變 |
| minor | ORB1 L33 / ORB2 L33 / ORB3 L34 | `OnDeinit` 無 `IndicatorRelease` |
| minor | ORB2 L158 / ORB3 L161 | VWAP objName 用 `TIME_MINUTES`，跨日可能同名（待確認） |
| minor | 全部 | `TimeTradeServer()` 重複呼叫；`long sumV = 0.0;`（double→long 可能 warning，未編譯證實） |

## Blocker
1. **編譯未驗**（無 MetaEditor / wine）— 需有人用 MT5 MetaEditor compile 三份並貼結果。
2. 若是實盤用途（會偏離「原文一致」）：補 CopyBuffer check、calclots 除零、ObjectFind/ObjectDelete、`hour*60+minute` 比較、ORB1 區間判斷。

## 未驗
真編譯、真回測、`CTrade::Sell/Buy` 參數位置、`TimeToString(TIME_MINUTES)` 實際輸出、ORB2 M15 下 `dt.min==30` 對應哪根 bar。