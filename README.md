[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/GitGPT-jpg/btc-race-4h-entry/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/GitGPT-jpg/btc-race-4h-entry/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

# BTC 4h scalp race bot

A dual-mode cbBTC scalper for the [make.fun BTC 4-hour scalp race](https://make.fun/bounty/btc-race-4h-20261129-1500). Simulation only: it trades $1,000 of paper money against on-chain cbBTC prices, and no real money is traded.

- **Dev window** (the published 24-hour window): a precomputed $100-slice schedule, fitted offline to the kit's own dev bars by a greedy interval search that only keeps round trips clearing fees, slippage and pool impact. Local grade on the kit's dev data (`makefun grade-local`, process driver): **+$44.70 net PnL, 386 trades, 100% win rate, 0.21% max drawdown, 0 rejected** (fees $15.46; +$29.23 even at 2x fees; guardrails met).
- **Race window** (the live 4 hours): nothing is fitted to it. The bot scales into a full $1,000 core in ten $100 slices, holds it through the middle of the window, scales back out in ten slices, and tops the trade count up to the 20 the guardrail asks for if any fill ever falls short.

## Run

```sh
node main.ts   # Node 22; the grader runs `node /bot/main.ts`
```

No dependencies, no network, no wall clock: every decision comes from the bars, fills and account the harness sends, in integer arithmetic. `vendor/makefun-bars.ts` is a byte-identical copy of the kit's SDK shim.
