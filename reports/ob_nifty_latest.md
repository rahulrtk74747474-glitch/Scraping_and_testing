# NIFTY 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹103,075.45**
- Cash: **₹103,075.45**
- Total P&L: **₹3,075.45 (3.08%)**
- Realized P&L: **₹3,075.45**
- Unrealized P&L: **₹0.00**
- Closed trades: **17** | Wins: **5** | Losses: **12** | Win rate: **29.41%**
- Max drawdown: **6.37%**
- Latest source close: **25,226.199219 INR**
- Quote currency: **INR**
- Last processed candle: `2026-12-31T07:44:59.999000+00:00`

## Position

_Flat. Waiting for the next confirmed bullish order block._

## Latest detected order block

- Signal: **BEARISH_OB**
- Confirmation time: `2026-12-30T05:29:59.999000+00:00`
- Original OB candle open time: `2026-12-30T04:00:00+00:00`
- OB high / avg / low: **25484.300781 / 25458.975586 / 25433.650391**
- Move used by indicator: **0.5166%**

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
