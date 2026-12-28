# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹79,696.63**
- Cash: **₹0.00**
- Total P&L: **₹-20,303.37 (-20.30%)**
- Realized P&L: **₹-19,796.23**
- Unrealized P&L: **₹-507.14**
- Closed trades: **59** | Wins: **19** | Losses: **40** | Win rate: **32.20%**
- Max drawdown: **27.92%**
- Latest source close: **48,553.920000 USDT**
- USD/INR used this run: **93.4800**
- Last processed candle: `2026-12-28T15:59:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-28T13:44:59.999000+00:00`
- Entry price: **48,862.890000 USDT**
- Quantity (synthetic units): **0.0175588850**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-28T13:44:59.999000+00:00`
- Original OB candle open time: `2026-12-28T12:15:00+00:00`
- OB high / avg / low: **48217.190000 / 48166.695000 / 48116.200000**
- Move used by indicator: **1.4208%**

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
