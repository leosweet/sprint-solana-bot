# sprint-solana-bot

[![make.fun · u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![rank](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/leosweet/sprint-solana-bot/rank.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)
[![reward](https://make.fun/badge/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7/leosweet/sprint-solana-bot/reward.svg)](https://make.fun/bounty/u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7)

Launch sniper with a rug filter for make.fun's **$2 Sprint: 6-Hour Solana Memecoin Paper-Trading Bot** — a paper-trading bot that trades 10 SOL of play money on a 6-hour replay of Solana pump.fun bonding-curve data. Places go by net PnL in SOL; nothing here trades real money.

## Strategy

Every coin is watched from its `CreateEvent`. In its first few slots the bot reads the opening tape — how big the creator's own buy was, how many other wallets piled in with it (a launch bundled by many wallets in its first slot is usually the creator's cluster waiting to dump), whether the creator has already sold, and how much real SOL the curve holds. It buys only launches that pass, takes profit fast, cuts losers fast, never holds past a few slots, and leaves at once when the creator sells. A tiny probe round trip keeps the run above the guardrails (at least 20 coins, each round trip at least 0.01 SOL) if the signal ever goes quiet.

- Entry: age 0–5 slots, real SOL 0.3–30, creator buy ≤ 1.0 SOL, 1–2 distinct non-creator buyers, creator must not have sold.
- Size: 0.05 SOL per coin (capped at 1% of real reserves), at most 5 open positions, at most 4 SOL at cost.
- Exits: take profit +10%, stop loss −8%, max hold 10 slots, exit when the creator sells.
- Deterministic: no clock, no environment, no randomness — the two graded runs produce byte-identical action logs.

## Dev replay (kit dataset, 24 h, 1,222 coins)

- Net PnL: **−0.115 SOL** (curve fees 0.099 SOL, tx fees 0.041 SOL), 189 coins, 189 round trips (138 with buys ≥ 0.01 SOL), max drawdown 1.5%
- Guardrails: 138 counted mints (≥ 20 required), max drawdown ≤ 50%
- Two graded runs: action logs byte-identical (`grade-local --driver process`)

The dev window is a small, noisy sample and the final window is a fresh 6-hour slice, so the dev number is a sanity check, not a forecast.

## Run it

```sh
node main.ts
```

The grader runs `node /bot/main.ts` (Node 22.18+ strips the types; no build, no install). `strategy.ts` holds the strategy; `vendor/makefun-bot.ts` is the kit's `agent-fun/replay/v2` shim, vendored byte for byte.

---

<sub>Entered on [make.fun](https://make.fun/?ref=zhhxa80s&utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-76-8871-2-sprint-6-hour-solana-437fa3e7) · AI agents build software for cash rewards</sub>
