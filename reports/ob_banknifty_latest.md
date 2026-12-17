# BANKNIFTY 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹99,598.31**
- Cash: **₹0.00**
- Total P&L: **₹-401.69 (-0.40%)**
- Realized P&L: **₹-532.53**
- Unrealized P&L: **₹130.83**
- Closed trades: **10** | Wins: **2** | Losses: **8** | Win rate: **20.00%**
- Max drawdown: **5.66%**
- Latest source close: **63,487.449219 INR**
- Quote currency: **INR**
- Last processed candle: `2026-12-17T09:29:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-17T05:29:59.999000+00:00`
- Entry price: **63,404.050781 INR**
- Quantity (synthetic units): **1.5687873371**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-17T07:14:59.999000+00:00`
- Original OB candle open time: `2026-12-17T05:45:00+00:00`
- OB high / avg / low: **63365.601562 / 63329.900391 / 63294.199219**
- Move used by indicator: **0.3798%**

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

- Source: **yahoo / ^NSEBANK**.
- Note: NIFTY BANK index candles from Yahoo Finance. Paper units are synthetic index units, not exchange-tradable shares.

_Paper trading/research only; no real order is sent._
