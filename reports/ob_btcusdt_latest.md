# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹84,502.62**
- Cash: **₹0.00**
- Total P&L: **₹-15,497.38 (-15.50%)**
- Realized P&L: **₹-16,285.83**
- Unrealized P&L: **₹788.46**
- Closed trades: **48** | Wins: **14** | Losses: **34** | Win rate: **29.17%**
- Max drawdown: **24.88%**
- Latest source close: **47,794.490000 USDT**
- USD/INR used this run: **92.5250**
- Last processed candle: `2026-12-08T11:14:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-08T05:14:59.999000+00:00`
- Entry price: **47,348.540000 USDT**
- Quantity (synthetic units): **0.0191087934**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-08T05:14:59.999000+00:00`
- Original OB candle open time: `2026-12-08T03:45:00+00:00`
- OB high / avg / low: **47085.200000 / 47047.150000 / 47009.100000**
- Move used by indicator: **0.6110%**

## Rules mirrored from the supplied Pine indicator

- Timeframe: **15 minutes**.
- Relevant periods: **5**.
- Minimum percent move threshold: **0.00%**.
- Use whole wick range: **No**.
- Bullish OB: last down candle before the required sequence of up candles.
- Bearish OB: last up candle before the required sequence of down candles.
- Buy only when the bullish OB is confirmed; use the full available paper account.
- Sell the entire long position when a bearish OB is confirmed.
- No short position is opened while flat.
- Signals are executed at the confirmation candle close, not backdated to the visually offset OB candle.
- Fee assumption: **0.0000% per side**; slippage: **0**.

## Data source

- Source: **binance_spot / BTCUSDT**.
- Note: BTCUSDT 15-minute spot candles from Binance public market data. USDT values are converted to INR using the latest USD/INR rate for paper-account reporting.

_Paper trading/research only; no real order is sent._
