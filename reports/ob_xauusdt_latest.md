# XAUUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹97,840.05**
- Cash: **₹97,840.05**
- Total P&L: **₹-2,159.95 (-2.16%)**
- Realized P&L: **₹-2,159.95**
- Unrealized P&L: **₹0.00**
- Closed trades: **33** | Wins: **11** | Losses: **22** | Win rate: **33.33%**
- Max drawdown: **7.09%**
- Latest source close: **3,744.600098 USD**
- USD/INR used this run: **92.6570**
- Last processed candle: `2026-12-10T18:44:59.999000+00:00`

## Position

_Flat. Waiting for the next confirmed bullish order block._

## Latest detected order block

- Signal: **BEARISH_OB**
- Confirmation time: `2026-12-10T17:29:59.999000+00:00`
- Original OB candle open time: `2026-12-10T16:00:00+00:00`
- OB high / avg / low: **3778.800049 / 3768.099976 / 3757.399902**
- Move used by indicator: **0.9142%**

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

- Source: **yahoo / GC=F**.
- Note: COMEX Gold futures (Yahoo GC=F) 15-minute candles are used as a gold-price proxy for XAUUSDT because Binance's public Options API exposes the live XAUUSDT underlying index but not historical underlying-index OHLC klines. USD values are converted to INR for paper reporting.

_Paper trading/research only; no real order is sent._
