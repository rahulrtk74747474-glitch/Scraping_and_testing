# NIFTY 15m Order-Block Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹105,783.44**
- Cash: **₹0.00**
- Total P&L: **₹5,783.44 (5.78%)**
- Realized P&L: **₹5,949.06**
- Unrealized P&L: **₹-165.62**
- Closed trades: **12** | Wins: **5** | Losses: **7** | Win rate: **41.67%**
- Max drawdown: **6.37%**
- Latest source close: **25,899.150391 INR**
- Quote currency: **INR**
- Last processed candle: `2026-12-09T07:44:59.999000+00:00`

## Position

- Status: **LONG / fully invested**
- Entry time: `2026-12-08T03:59:59.999000+00:00`
- Entry price: **25,939.699219 INR**
- Quantity (synthetic units): **4.0844365810**

## Latest detected order block

- Signal: **BULLISH_OB**
- Confirmation time: `2026-12-08T03:59:59.999000+00:00`
- Original OB candle open time: `2026-12-07T08:45:00+00:00`
- OB high / avg / low: **25753.000000 / 25743.200195 / 25733.400391**
- Move used by indicator: **0.7635%**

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
