# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹77,045.12**
- Cash: **₹0.00**
- Total P&L: **₹-22,954.88 (-22.95%)**
- Realized P&L: **₹-20,517.25**
- Unrealized P&L: **₹-2,437.63**
- Closed trades: **55** | Wins: **17** | Losses: **38** | Win rate: **30.91%**
- Max drawdown: **26.52%**
- Latest source close: **45,407.510000 USDT**
- USD/INR used this run: **92.4100**
- Last processed candle: `2026-12-21T09:44:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-20T19:44:59.999000+00:00`
- Entry price: **46,902.530000 USDT**
- Quantity (synthetic units): **0.0183610906**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-20T19:44:59.999000+00:00`
- Original OB candle open time: `2026-12-20T18:15:00+00:00`
- OB high / avg / low: **46795.930000 / 46763.020000 / 46730.110000**
- Move used by indicator: **0.3369%**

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
