# NIFTY 15m SMC Major-Swing Paper Trader — Latest

- Starting demo money: **₹100,000.00**
- Current equity: **₹103,179.77**
- Cash: **₹27,299.65**
- Total P&L: **₹3,179.77 (3.18%)**
- Realized / unrealized: **₹3,363.16 / ₹-183.39**
- Max drawdown: **2.88%**
- Last processed candle: **2026-12-28T07:44:59.999000+00:00**
- Next same-side size: **12.500000% of current cash unless a SELL reverses first**

## Position

- LONG qty: **2.9979403724** | cost basis: **₹76,063.51**

## Latest confirmed major swing

- **BUY** confirmed 2026-12-28T07:14:59.999000+00:00; pivot candle 2026-12-28T04:30:00+00:00; pivot 25,163.550781 INR

## Updated sizing rules

- **SELL → BUY:** first BUY buys back the **same quantity as the immediately preceding executed SELL** (limited by available cash).
- If another BUY follows without an intervening SELL: buy **50% of current cash**.
- Next consecutive BUY: buy **12.5% of current cash**; then **6.25%, 3.125%, ...** on further BUY signals.
- **BUY → SELL:** first SELL sells the **same quantity as the immediately preceding executed BUY** (limited by current holding).
- If another SELL follows without an intervening BUY: sell **50% of the current position**.
- Next consecutive SELL: sell **12.5% of the current position**; then **6.25%, 3.125%, ...** on further SELL signals.
- The restore trade is based on **quantity**, not the old rupee value, so it reverses the actual units previously traded.
- BUY = confirmed pivot low; SELL = confirmed pivot high.
- Execute at confirmation-candle close, never on the older back-plotted pivot candle.
- No historical trade replay on initialization.
- Data: **yahoo / ^NSEI**.
- Note: NIFTY 50 index candles from Yahoo Finance. Paper units are synthetic index units.

_Paper trading only; no real orders._
