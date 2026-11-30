# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹83,295.26**
- Cash: **₹83,295.26**
- Total P&L: **₹-16,704.74 (-16.70%)**
- Realized P&L: **₹-16,704.74**
- Unrealized P&L: **₹0.00**
- Closed trades: **42** | Wins: **11** | Losses: **31** | Win rate: **26.19%**
- Max drawdown: **21.63%**
- Latest source close: **59,130.030000 USDT**
- USD/INR used this run: **92.2900**
- Last processed candle: `2026-11-30T22:14:59.999000+00:00`

## Position

_Flat. Waiting for the next confirmed bullish order block._

## Latest detected order block

- Signal: **BEARISH_OB**
- Confirmation time: `2026-11-30T20:29:59.999000+00:00`
- Original OB candle open time: `2026-11-30T19:00:00+00:00`
- OB high / avg / low: **58389.140000 / 58339.880000 / 58290.620000**
- Move used by indicator: **0.7481%**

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
