# NIFTY 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹103,162.33**
- Cash: **₹0.00**
- Total P&L: **₹3,162.33 (3.16%)**
- Realized P&L: **₹3,276.26**
- Unrealized P&L: **₹-113.93**
- Closed trades: **15** | Wins: **5** | Losses: **10** | Win rate: **33.33%**
- Max drawdown: **6.37%**
- Latest source close: **25,353.599609 INR**
- Quote currency: **INR**
- Last processed candle: `2026-12-23T06:44:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-22T08:59:59.999000+00:00`
- Entry price: **25,381.599609 INR**
- Quantity (synthetic units): **4.0689420515**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-22T08:59:59.999000+00:00`
- Original OB candle open time: `2026-12-22T07:30:00+00:00`
- OB high / avg / low: **25283.000000 / 25273.025391 / 25263.050781**
- Move used by indicator: **0.4474%**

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

- Source: **yahoo / ^NSEI**.
- Note: NIFTY 50 index candles from Yahoo Finance. Paper units are synthetic index units, not exchange-tradable shares.

_Paper trading/research only; no real order is sent._
