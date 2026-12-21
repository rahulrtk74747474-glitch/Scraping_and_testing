# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹76,031.91**
- Cash: **₹76,031.91**
- Total P&L: **₹-23,968.09 (-23.97%)**
- Realized P&L: **₹-23,968.09**
- Unrealized P&L: **₹0.00**
- Closed trades: **56** | Wins: **17** | Losses: **39** | Win rate: **30.36%**
- Max drawdown: **27.48%**
- Latest source close: **44,750.710000 USDT**
- USD/INR used this run: **92.3600**
- Last processed candle: `2026-12-21T19:29:59.999000+00:00`

## Position

_Flat. Waiting for the next confirmed bullish order block._

## Latest detected order block

- Signal: **BEARISH_OB**
- Confirmation time: `2026-12-21T18:14:59.999000+00:00`
- Original OB candle open time: `2026-12-21T16:45:00+00:00`
- OB high / avg / low: **45480.000000 / 45356.495000 / 45232.990000**
- Move used by indicator: **0.8963%**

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
