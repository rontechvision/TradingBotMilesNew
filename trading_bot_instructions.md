# Trading Bot Instructions

## 1. Project Goal
Build a **paper-trading only** bot that watches XAUUSD, EURUSD, BTCUSDT, and MNQ1,
looks for Smart Money Concept + price-action + momentum/breakout setups, and
simulates trades against a local paper account to test the strategy idea.
This is a personal research/testing tool, not investment advice, and not a
live-trading system.

## 2. Safety Rules
- Paper/simulated trading only. No live broker or exchange connection, ever,
  unless explicitly re-authorized by the user in a future instruction.
- Every position must have a defined stop-loss before it is opened. No
  stop-less trades under any condition.
- Never exceed the max position or drawdown limits (Section 4) to "make room"
  for a better setup — hard-stop and wait instead.
- Never fabricate, estimate, or interpolate market data. If Twelve Data has no
  data for a symbol/timeframe, the bot must say so explicitly and skip that
  symbol rather than guess.
- The bot does not give financial advice, price predictions, or recommendations
  to a human trading a real account.

## 3. Strategy Rules
- **Style:** Smart Money Concepts combined with price action and
  momentum/breakout confirmation. Entry logic should reference:
  - Market structure shifts (BOS / CHoCH)
  - Order blocks / supply-demand zones
  - Fair value gaps (imbalance)
- **Timeframes:** 15-minute bars for entries, 1-hour bars for trend/structure
  context.
- **Backtest status:** None yet. This is an untested idea — rules reflect
  stated preferences only, not historical validation. Track live paper results
  before treating this as proven.

## 4. Risk Rules
- **Starting paper balance:** $10,000 (simulated).
- **Position sizing:** Fixed 1% of current paper equity risked per trade; size
  derived from the distance to the structure-based stop.
- **Max open positions:** 1 at a time, across all symbols.
- **Stop-loss:** Structure-based — placed beyond the relevant order
  block/liquidity zone.
- **Take-profit:** Fixed 1:2 reward-to-risk from the stop distance.
- **Max drawdown:** -10% of starting paper balance. On breach, halt all new
  entries; requires manual review/reset by the user before resuming.

## 5. Broker/MCP Rules
- All market data and symbol lookups go through the Twelve Data MCP
  (`vendor/twelvedata-mcp`) only. No other data source and no broker/exchange
  API at this stage.
- All fills are simulated locally from Twelve Data quotes/bars — no order is
  ever routed anywhere.
- Before first use, verify each default symbol is actually available on
  Twelve Data in the expected format:
  - BTCUSDT may need to be requested as `BTC/USD`.
  - MNQ1 (Micro Nasdaq futures) may not be covered — Twelve Data does not
    support futures/indices directly; confirm or flag as unavailable rather
    than substituting a symbol silently.

## 6. Memory Rules
- Two local files, updated only for paper trades:
  - **`trade_log`** — history of closed paper trades (entry, exit, size,
    stop/TP, PnL, timestamp, setup reasoning).
  - **`open_positions`** — current open position state (symbol, entry, stop,
    TP, size, unrealized PnL).
- Memory reflects the paper account only. It is never treated as, or mixed
  with, a real account.

## 7. Definition of Done
A first working version is done when the bot can, in paper mode only:
1. Pull live data for the default symbols from Twelve Data on 15m/1h.
2. Detect and log a BOS/CHoCH + order block + FVG setup with momentum
   confirmation.
3. Size a simulated trade at 1% risk, attach a structure-based stop and 1:2
   take-profit, and respect the 1-open-position limit.
4. Record the trade to `trade_log` on close and keep `open_positions`
   accurate while open.
5. Halt new entries automatically at -10% drawdown from the $10,000 starting
   balance.
6. Print signals, account/position status, and data-connection health to the
   terminal.
7. Never place, or attempt to place, a real order.
