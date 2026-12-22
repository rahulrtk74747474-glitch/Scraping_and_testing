# XAUUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹97,804.53**
- Cash: **₹97,804.53**
- Total P&L: **₹-2,195.47 (-2.20%)**
- Realized P&L: **₹-2,195.47**
- Unrealized P&L: **₹0.00**
- Closed trades: **36** | Wins: **12** | Losses: **24** | Win rate: **33.33%**
- Max drawdown: **7.09%**
- Latest source close: **3,606.100098 USD**
- USD/INR used this run: **92.7900**
- Last processed candle: `2026-12-22T11:14:59.999000+00:00`

## Position

_Flat. Waiting for the next confirmed bullish order block._

## Latest detected order block

- Signal: **BEARISH_OB**
- Confirmation time: `2026-12-22T10:14:59.999000+00:00`
- Original OB candle open time: `2026-12-22T08:45:00+00:00`
- OB high / avg / low: **3618.300049 / 3615.000000 / 3611.699951**
- Move used by indicator: **0.4285%**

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
