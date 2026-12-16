# XAUUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹98,314.52**
- Cash: **₹0.00**
- Total P&L: **₹-1,685.48 (-1.69%)**
- Realized P&L: **₹-2,041.20**
- Unrealized P&L: **₹355.72**
- Closed trades: **34** | Wins: **12** | Losses: **22** | Win rate: **35.29%**
- Max drawdown: **7.09%**
- Latest source close: **3,705.100098 USD**
- USD/INR used this run: **92.0700**
- Last processed candle: `2026-12-16T03:44:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-14T18:44:59.999000+00:00`
- Entry price: **3,693.600098 USD**
- Quantity (synthetic units): **0.2882037188**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-15T17:59:59.999000+00:00`
- Original OB candle open time: `2026-12-15T16:30:00+00:00`
- OB high / avg / low: **3718.699951 / 3715.799927 / 3712.899902**
- Move used by indicator: **0.6728%**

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
