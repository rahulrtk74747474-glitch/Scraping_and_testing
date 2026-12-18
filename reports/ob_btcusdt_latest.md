# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹80,898.90**
- Cash: **₹80,898.90**
- Total P&L: **₹-19,101.10 (-19.10%)**
- Realized P&L: **₹-19,101.10**
- Unrealized P&L: **₹0.00**
- Closed trades: **54** | Wins: **17** | Losses: **37** | Win rate: **31.48%**
- Max drawdown: **24.88%**
- Latest source close: **45,737.340000 USDT**
- USD/INR used this run: **92.2950**
- Last processed candle: `2026-12-18T23:14:59.999000+00:00`

## Position

_Flat. Waiting for the next confirmed bullish order block._

## Latest detected order block

- Signal: **BEARISH_OB**
- Confirmation time: `2026-12-18T13:29:59.999000+00:00`
- Original OB candle open time: `2026-12-18T12:00:00+00:00`
- OB high / avg / low: **44592.760000 / 44563.740000 / 44534.720000**
- Move used by indicator: **1.2852%**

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
