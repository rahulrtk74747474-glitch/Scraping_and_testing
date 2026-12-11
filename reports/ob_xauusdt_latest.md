# XAUUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹98,259.45**
- Cash: **₹0.00**
- Total P&L: **₹-1,740.55 (-1.74%)**
- Realized P&L: **₹-2,159.95**
- Unrealized P&L: **₹419.40**
- Closed trades: **33** | Wins: **11** | Losses: **22** | Win rate: **33.33%**
- Max drawdown: **7.09%**
- Latest source close: **3,748.600098 USD**
- USD/INR used this run: **92.4800**
- Last processed candle: `2026-12-11T09:29:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-11T08:14:59.999000+00:00`
- Entry price: **3,732.600098 USD**
- Quantity (synthetic units): **0.2834375470**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-11T08:14:59.999000+00:00`
- Original OB candle open time: `2026-12-11T06:45:00+00:00`
- OB high / avg / low: **3687.399902 / 3685.250000 / 3683.100098**
- Move used by indicator: **1.2890%**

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
