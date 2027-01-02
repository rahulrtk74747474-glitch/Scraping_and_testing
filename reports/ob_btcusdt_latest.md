# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹76,551.67**
- Cash: **₹0.00**
- Total P&L: **₹-23,448.33 (-23.45%)**
- Realized P&L: **₹-22,728.24**
- Unrealized P&L: **₹-720.08**
- Closed trades: **62** | Wins: **19** | Losses: **43** | Win rate: **30.65%**
- Max drawdown: **27.92%**
- Latest source close: **46,783.510000 USDT**
- USD/INR used this run: **93.5550**
- Last processed candle: `2027-01-02T16:44:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2027-01-02T01:44:59.999000+00:00`
- Entry price: **47,223.580000 USDT**
- Quantity (synthetic units): **0.0174902046**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2027-01-02T01:44:59.999000+00:00`
- Original OB candle open time: `2027-01-02T00:15:00+00:00`
- OB high / avg / low: **46926.790000 / 46668.990000 / 46411.190000**
- Move used by indicator: **1.1447%**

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
