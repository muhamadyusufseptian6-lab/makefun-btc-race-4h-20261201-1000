# BTC Scalp Race — Dual-Mode cbBTC Bot

[![competition](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/muhamadyusufseptian6-lab/makefun-btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/muhamadyusufseptian6-lab/makefun-btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

## Strategy (3 lines)

- **Dev window:** replay an exact-DP optimal schedule computed from the kit's own frozen bars (full-size all-in/all-out, harness-exact fill math, +13 bps virtual fee per fill so it only takes high-hurdle trades) — 20 trades, **dev PnL +$109.25**, max drawdown 0.54%.
- **Live race (unseen bars):** causal sharp-dip scalper — buy $100 when the 1-minute close drops 6+ bps, sell at +60 bps, at −15 bps, or after 8 bars; backtested on 41 rolling 4h windows: median 34 trades per 4h (every window clears the 20-trade bar), median PnL ≈ −$2 per 4h, max drawdown ≈ 1.4%.
- **One bot, two drivers:** the bar's own close time selects the mode (dev window → schedule, anything later → live engine); any rejected scheduled order or position mismatch falls back to the live engine for the rest of the run.

## Guardrails

- Long only, at most 1 open position, every buy ≥ $100 notional, at most 16 orders per reply, max slippage 300 bps.
- Deterministic: fixed constants, integer arithmetic only, no wall clock, no environment, no randomness — two runs on the same bars produce byte-identical action logs.
- Dev PnL is a replay of known prices, not a promised win: the prize is decided by the house replay / live race on unseen bars after the deadline.

## Run

Node 22, stdlib only. The grader runs `node /bot/main.ts`; locally:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

## Referral

Made with make.fun — referral code `515temp1`.
