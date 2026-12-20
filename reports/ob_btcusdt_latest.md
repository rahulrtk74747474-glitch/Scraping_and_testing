# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹79,564.54**
- Cash: **₹0.00**
- Total P&L: **₹-20,435.46 (-20.44%)**
- Realized P&L: **₹-19,101.10**
- Unrealized P&L: **₹-1,334.36**
- Closed trades: **54** | Wins: **17** | Losses: **37** | Win rate: **31.48%**
- Max drawdown: **24.88%**
- Latest source close: **46,348.870000 USDT**
- USD/INR used this run: **92.2950**
- Last processed candle: `2026-12-20T05:29:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-19T01:44:59.999000+00:00`
- Entry price: **47,126.180000 USDT**
- Quantity (synthetic units): **0.0185995405**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-19T19:44:59.999000+00:00`
- Original OB candle open time: `2026-12-19T18:15:00+00:00`
- OB high / avg / low: **46738.160000 / 46712.220000 / 46686.280000**
- Move used by indicator: **0.7109%**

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
