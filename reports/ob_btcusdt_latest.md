# BTCUSDT 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹77,951.72**
- Cash: **₹0.00**
- Total P&L: **₹-22,048.28 (-22.05%)**
- Realized P&L: **₹-21,938.80**
- Unrealized P&L: **₹-109.48**
- Closed trades: **61** | Wins: **19** | Losses: **42** | Win rate: **31.15%**
- Max drawdown: **27.92%**
- Latest source close: **49,320.220000 USDT**
- USD/INR used this run: **93.6800**
- Last processed candle: `2027-01-01T07:29:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2027-01-01T06:59:59.999000+00:00`
- Entry price: **49,389.490000 USDT**
- Quantity (synthetic units): **0.0168715046**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2027-01-01T06:59:59.999000+00:00`
- Original OB candle open time: `2027-01-01T05:30:00+00:00`
- OB high / avg / low: **49144.810000 / 49138.595000 / 49132.380000**
- Move used by indicator: **0.5207%**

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
