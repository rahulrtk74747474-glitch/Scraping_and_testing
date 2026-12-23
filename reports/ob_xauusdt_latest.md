# XAUUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹97,481.40**
- Cash: **₹97,481.40**
- Total P&L: **₹-2,518.60 (-2.52%)**
- Realized P&L: **₹-2,518.60**
- Unrealized P&L: **₹0.00**
- Closed trades: **37** | Wins: **12** | Losses: **25** | Win rate: **32.43%**
- Max drawdown: **7.09%**
- Latest source close: **3,620.000000 USD**
- USD/INR used this run: **92.8450**
- Last processed candle: `2026-12-23T10:44:59.999000+00:00`

## Position

_Flat. Waiting for the next confirmed bullish order block._

## Latest detected order block

- Signal: **BEARISH_OB**
- Confirmation time: `2026-12-23T03:59:59.999000+00:00`
- Original OB candle open time: `2026-12-23T02:30:00+00:00`
- OB high / avg / low: **3626.800049 / 3623.800049 / 3620.800049**
- Move used by indicator: **0.3699%**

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
