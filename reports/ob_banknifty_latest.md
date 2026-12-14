# BANKNIFTY 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹99,699.26**
- Cash: **₹0.00**
- Total P&L: **₹-300.74 (-0.30%)**
- Realized P&L: **₹-14.80**
- Unrealized P&L: **₹-285.95**
- Closed trades: **9** | Wins: **2** | Losses: **7** | Win rate: **22.22%**
- Max drawdown: **5.66%**
- Latest source close: **64,241.601562 INR**
- Quote currency: **INR**
- Last processed candle: `2026-12-14T09:59:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-09T06:29:59.999000+00:00`
- Entry price: **64,425.851562 INR**
- Quantity (synthetic units): **1.5519422705**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-14T09:59:59.999000+00:00`
- Original OB candle open time: `2026-12-14T08:30:00+00:00`
- OB high / avg / low: **64163.050781 / 64113.900391 / 64064.750000**
- Move used by indicator: **0.2714%**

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
