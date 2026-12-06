# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹84,982.92**
- Cash: **₹0.00**
- Total P&L: **₹-15,017.08 (-15.02%)**
- Realized P&L: **₹-21,236.14**
- Unrealized P&L: **₹6,219.05**
- Closed trades: **46** | Wins: **12** | Losses: **34** | Win rate: **26.09%**
- Max drawdown: **24.88%**
- Latest source close: **46,782.010000 USDT**
- USD/INR used this run: **92.9600**
- Last processed candle: `2026-12-06T20:14:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-06T00:44:59.999000+00:00`
- Entry price: **43,358.500000 USDT**
- Quantity (synthetic units): **0.0195414437**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-06T20:14:59.999000+00:00`
- Original OB candle open time: `2026-12-06T18:45:00+00:00`
- OB high / avg / low: **46140.010000 / 46039.270000 / 45938.530000**
- Move used by indicator: **1.5406%**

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
