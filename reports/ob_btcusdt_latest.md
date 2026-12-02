# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹83,380.08**
- Cash: **₹0.00**
- Total P&L: **₹-16,619.92 (-16.62%)**
- Realized P&L: **₹-16,580.85**
- Unrealized P&L: **₹-39.06**
- Closed trades: **43** | Wins: **12** | Losses: **31** | Win rate: **27.91%**
- Max drawdown: **21.63%**
- Latest source close: **60,215.900000 USDT**
- USD/INR used this run: **93.1600**
- Last processed candle: `2026-12-02T08:44:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-02T04:44:59.999000+00:00`
- Entry price: **60,244.110000 USDT**
- Quantity (synthetic units): **0.0148635192**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-02T04:44:59.999000+00:00`
- Original OB candle open time: `2026-12-02T03:15:00+00:00`
- OB high / avg / low: **59783.820000 / 59714.910000 / 59646.000000**
- Move used by indicator: **0.8302%**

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
