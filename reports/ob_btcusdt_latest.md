# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹78,319.95**
- Cash: **₹0.00**
- Total P&L: **₹-21,680.05 (-21.68%)**
- Realized P&L: **₹-20,753.53**
- Unrealized P&L: **₹-926.51**
- Closed trades: **60** | Wins: **19** | Losses: **41** | Win rate: **31.67%**
- Max drawdown: **27.92%**
- Latest source close: **50,861.090000 USDT**
- USD/INR used this run: **93.8400**
- Last processed candle: `2026-12-31T03:29:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-31T01:29:59.999000+00:00`
- Entry price: **51,462.770000 USDT**
- Quantity (synthetic units): **0.0164096292**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-31T01:29:59.999000+00:00`
- Original OB candle open time: `2026-12-31T00:00:00+00:00`
- OB high / avg / low: **49999.990000 / 49982.620000 / 49965.250000**
- Move used by indicator: **2.9817%**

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
