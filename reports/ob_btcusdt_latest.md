# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹77,130.66**
- Cash: **₹0.00**
- Total P&L: **₹-22,869.34 (-22.87%)**
- Realized P&L: **₹-23,968.09**
- Unrealized P&L: **₹1,098.75**
- Closed trades: **56** | Wins: **17** | Losses: **39** | Win rate: **30.36%**
- Max drawdown: **27.92%**
- Latest source close: **45,562.220000 USDT**
- USD/INR used this run: **92.7800**
- Last processed candle: `2026-12-22T15:59:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-21T22:44:59.999000+00:00`
- Entry price: **45,117.410000 USDT**
- Quantity (synthetic units): **0.0182460057**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-22T09:29:59.999000+00:00`
- Original OB candle open time: `2026-12-22T08:00:00+00:00`
- OB high / avg / low: **44957.140000 / 44896.615000 / 44836.090000**
- Move used by indicator: **1.5547%**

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
