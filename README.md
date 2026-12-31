# 17745 — 解密开盘区间突破（ORB）日内交易策略：官方代碼複本

來源：https://www.mql5.com/zh/articles/17745 （作者 Zhuo Kai Chen，2025-12-12）
抽取方式：文章 HTML 的 `<pre class="code">` 區塊 + 官方附件 `ORB.zip`（7,277 bytes）。

## 檔案對照

| 文章附件 | 本目錄檔名 | 行數 | 策略 |
|---|---|---|---|
| ORB1.mq5 | `ea_17745_orb_classic.mq5` | 130 | 策略一：開盤K線方向（經典 ORB） |
| ORB2.mq5 | `ea_17745_vwap.mq5` | 202 | 策略二：VWAP 趨勢跟隨 |
| ORB3.mq5 | `ea_17745_noise_breakout.mq5` | 317 | 策略三：康克瑞圖姆通道突破（噪音區間） |

官方原始附件：`original/ORB/ORB1.mq5`、`ORB2.mq5`、`ORB3.mq5`
（ORB3 是 UTF-16 編碼，讀取時要 decode `utf-16`）

## 一致性核對

三份代碼都已與官方附件的原始檔逐行比對（正規化空白後）：**0 行差異**。
即 HTML 代碼區塊 = 附件原始檔，內容未經改動。

## 各份 EA 的關鍵參數（代碼原值）

### ORB1（//USTEC-M5）
- startHour 18 / startMinute 35；endHour 23 / endMinute 55
- risk 2.0、slp 0.01（止損 1%）、MaPeriods 350、Magic 0
- 新 bar 時於 startHour:startMinute（恰好等於）評估：`lastClose<lastOpen && lastClose<ma[0]` 賣；`lastClose>lastOpen && lastClose>ma[0]` 買
- 止損：買 ask*(1-slp)、賣 bid*(1+slp)；倉口平倉於 endHour:endMinute

### ORB2（//USTEC-M15）
- endMinute 45；risk 2.0、slp 0.008（0.8%）、MaPeriods 300
- `MarketOpened()` = currentHour>=startHour && currentMinute>=startMinute（非精確相等）
- `getVWAP(getSessionStartIndex())`，session 起點為 `dt.min == startMinute-5`
- 持倉時：買單 lastClose<vwap 或 賣單 lastClose>vwap → 平倉；否則 NotInPosition=false
- 無持倉且 lastClose<vwap && <ma[0] → 賣；相反 → 買

### ORB3（//USTEC-M1）
- risk 4.0、slp 0.01（1%）、maPeriod 400
- 通道：取今日 9:30 開盤價 open_930_today × (1±sigma)；sigma = 過去 14 日 `MathAbs(close_HHMM/open_930-1)` 的平均（HHMM 為當前 bar 的時分）
- `getSessionStartIndex()` 用 `dt.min == 30`（與 ORB2 的 `startMinute-5` 不同，屬原文寫法）
- 無持倉且 lastOpen>lower && lastClose<lower && lastClose<ma[0] → 賣；反之買
- VWAP 作追蹤式平倉：與 ORB2 相同的條件

## 共同結構
`#include <Trade/Trade.mqh>`、`CTrade trade`、`barsTotal` 新 bar 觸發、`OnInit` 設 magic + `iMA(...,MODE_SMA,PRICE_CLOSE)`、`MarketOpen(s)/MarketClosed()` 用 `TimeTradeServer()`、`executeBuy/Sell`、`calclots()` 依 risk% 與止損點距算 lot。

## 未驗證
- 未經 MetaEditor 編譯（pod 無 MetaEditor）、未回測。
- 文章內文自述的回測數字（勝率 42%、盈虧比 1.23/1.26/1.3、夏普 2.81/3.57/5.9 等）為作者自述，未獨立驗證。