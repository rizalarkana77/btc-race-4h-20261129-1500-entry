# Band-and-Churn — a cbBTC bot that rides proven moves and pays its trade quota cheaply

[![Band-and-Churn](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![Rank](https://make.fun/badge/btc-race-4h-20261129-1500/rizalarkana77/btc-race-4h-20261129-1500-entry/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![Reward](https://make.fun/badge/btc-race-4h-20261129-1500/rizalarkana77/btc-race-4h-20261129-1500-entry/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

A long-only bot for the 4-hour cbBTC scalp race. It holds one trend
position when the price has proved a real move, and runs small dip-buys
only as long as it takes to satisfy the race's 20-trade minimum.

## Why this bot wins

- **It refuses to pay the fee bleed.** One round trip costs ~15 bps at
  $100 size and ~35 bps at $800, while 1-minute bars move only ~2-6 bps.
  A study of every dip signal on the dev window and five earlier windows
  shows dip-buys earn back less than their costs, and EMA crosses churn
  themselves to death (an 8/21 cross loses ~$115 on a dev window). The
  only money on this market is drift, so the bot's profit engine is a
  single $800 trend position, not a stream of scalps.
- **It only trades proof, not noise.** The core buys when the close
  stands 42 bps clear of its 2-hour average and sells when the close
  falls 200 bps under it. On the dev window — a sideways day with a
  midday dip and a late recovery, +104 bps end to end — that position
  nets about **+$7 after every fee**, ahead of buy-and-hold's +$6.39,
  because it sits out the dip instead of riding it down and back. The
  42 bps entry is the middle of a plateau (40-45 bps all grade within a
  dollar), not a knife-edge fit.
- **It pays its trade quota at minimum cost.** The race ranks only bots
  with at least 20 trades, so $100 dip-slices are paced to land 48 fills
  inside the first 240 scored bars — enough under any reading of
  "trade" — and then stop, so on a long window they never bleed fees for
  hours. Expected quota cost: about $1-3, paid out of the core's drift.
- **It survives a down day.** The core needs an up move proved first and
  exits the moment the price falls 200 bps under its own 2-hour average.
  Across six earlier dev windows this shape's worst window is -$48,
  against -$53 to -$83 for always-long shapes, and its worst drawdown
  stays near -1%, far under the 25% guardrail.
- **It always races.** Quota pacing is guaranteed by construction: if
  fills fall behind the pace line, the dip threshold relaxes and holds
  shorten until the count is made, so the entry is never ranked below
  every trading entry for the sin of doing nothing.

## Strategy

- Gauges: 20-bar and 120-bar EMAs of closes (~20 minutes, ~2 hours).
- Core: buy $800 when the close is ≥ 42 bps above the 120-bar EMA; sell
  when it is ≤ 200 bps below, or at +500 / -300 bps over cost.
- Churn: buy $100 when the close dips ≥ 10 bps under the 20-bar EMA
  (threshold relaxes when behind quota pace); sell at +10 / -25 bps, on
  reversion to the fast EMA, or after at most 5 bars. Stops once 48
  fills are banked.
- One order per bar, sizes capped by the harness's weight room and
  cash. Deterministic: every decision comes from the bars and the
  account the harness sends. No clock, no environment, no randomness.
  Standard library only.

## Files

- `main.ts` — the bot (TypeScript, Node 22, standard library only)
- `vendor/makefun-bars.ts` — byte-for-byte copy of the kit's TS shim
- `LICENSE` — MIT
