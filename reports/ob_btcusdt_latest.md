# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹82,343.38**
- Cash: **₹0.00**
- Total P&L: **₹-17,656.62 (-17.66%)**
- Realized P&L: **₹-16,038.52**
- Unrealized P&L: **₹-1,618.10**
- Closed trades: **53** | Wins: **17** | Losses: **36** | Win rate: **32.08%**
- Max drawdown: **24.88%**
- Latest source close: **45,246.190000 USDT**
- USD/INR used this run: **92.2800**
- Last processed candle: `2026-12-18T01:59:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-17T17:14:59.999000+00:00`
- Entry price: **46,133.810000 USDT**
- Quantity (synthetic units): **0.0197214610**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-17T17:14:59.999000+00:00`
- Original OB candle open time: `2026-12-17T15:45:00+00:00`
- OB high / avg / low: **45537.920000 / 45485.240000 / 45432.560000**
- Move used by indicator: **1.3119%**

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
