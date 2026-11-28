# Test plan — visual checks of the chart tools

Goal: a screenshot of each tool working, so anyone can check by eye that the result looks right.

## How every snapshot is taken
1. Open the chart for the stock and timeframe.
2. Start from a clean chart (no drawings).
3. Press **Alt+R** (reset view) so every test uses the same standard window for that timeframe.
4. Click the tool's button and wait for it to finish.
5. Take a full-window screenshot (1600×900 browser window) and save it as
   `YYYY-MM-DD/NN-<tool>-<STOCK>-<timeframe>-<view>.jpg`.
6. Note in that day's `REVIEW.md`: stock, timeframe, what was drawn, and anything that looks wrong.

## What reviewers check
| # | Tool | Look for |
|---|---|---|
| 1 | **Levels** | Lines sit on clear turning points (tops above the price, bottoms below). No two lines crowd each other. No big obvious turning point left without a line. |
| 2 | **Trend** | The swing path follows the visible hills and valleys. The up / down / sideways label matches what the chart shows. |
| 3 | **Strong** | Lines sit where the price turned many times over the chosen period. The strongest line is drawn thickest. |
| 4 | **Technical Signals** | The state marker (Ready / Wait for break / Wait for level / No trend) matches the chart. The active level is blue. |
| 5 | **Forecast** | The paths start from the levels on the chart, including ones drawn by hand. |
| 6 | **Backtest** | The results box and trade list appear. Clicking a trade shows it on the chart. |
| 7 | **Backtest v2** | Each of the 5 steps draws on the chart in order. The totals match the trade list. |
| 8 | **Right-click → Clear all drawings** | Asks first, removes everything, and Ctrl+Z brings it back. |

## Stocks and timeframes
Start with one stock per tool on **1h**, then repeat on **1D** and **1W**. Suggested stocks: 360ONE, HDFCBANK,
TCS, RELIANCE, NIFTY, GOLD.

## Verdict per snapshot
- ✅ **OK**: looks right.
- ⚠️ **Check**: works, but something looks questionable (say what).
- ❌ **Wrong**: broken or clearly incorrect.
