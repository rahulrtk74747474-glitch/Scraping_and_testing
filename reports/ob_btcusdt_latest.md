# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹78,362.18**
- Cash: **₹0.00**
- Total P&L: **₹-21,637.82 (-21.64%)**
- Realized P&L: **₹-21,812.08**
- Unrealized P&L: **₹174.26**
- Closed trades: **58** | Wins: **18** | Losses: **40** | Win rate: **31.03%**
- Max drawdown: **27.92%**
- Latest source close: **47,850.350000 USDT**
- USD/INR used this run: **92.8075**
- Last processed candle: `2026-12-24T07:29:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-24T05:59:59.999000+00:00`
- Entry price: **47,743.940000 USDT**
- Quantity (synthetic units): **0.0176456756**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-24T05:59:59.999000+00:00`
- Original OB candle open time: `2026-12-24T04:30:00+00:00`
- OB high / avg / low: **47255.180000 / 47219.445000 / 47183.710000**
- Move used by indicator: **1.1690%**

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
