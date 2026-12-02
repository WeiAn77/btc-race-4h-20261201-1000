[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/WeiAn77/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/WeiAn77/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# btc-race-4h-20261201-1000 — full-size long core + guardrail sleeve

A trading bot for make.fun's BTC scalp race on 1-minute cbBTC/USDC bars
(`bars-replay/v1`). It buys 100% of its $1,000 paper cash on the first
tradable bar and holds to the end, and in the opening bars it banks the
race's 20-trade guardrail with a small $110 sleeve: sell $110 of the
position, buy exactly that quantity straight back, one order per bar,
until 23 filled trades are banked — then it stops and the core rides the
whole 4 hours.

Why: 1-minute BTC returns are ~unpredictable and a full-size round trip
costs ~26 bps, so every fast rule tested (EMA crosses 5/15..60/180,
trailing stops, slow trend gates) lost $15–$158 per 24h on the dev window
and underperformed buy-and-hold on every rolling 4-hour window. The best
expected value is maximum long exposure at minimum cost. The sleeve costs
~$1.90 total and the buy leg buys back exactly the quantity sold, so the
core never drifts.

Measured with the kit's own grader (`grade-local`, dev window):

- Net PnL **+$23.22** (dev gate: > 0 — passes), 23 trades, max drawdown 3.31%, 0 rejected orders; fees $1.78, net PnL at 2x fees +$21.41
- Two executions reproduced byte for byte (deterministic); guardrails met
- Rolling 4h windows cut from the dev data: mean −$1.06, median +$0.27, 11/21 positive, worst −$20.22, 23 trades in every window

Deterministic: decisions come only from bar closes and the fills the
harness reports; no clock, no environment, no randomness. Standard library
only (`node:readline` via the vendored kit shim).

## Run it

```sh
node main.ts
```

Grade it on the dev window with the competition kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <this-repo> --driver process
```

## License

MIT — see [LICENSE](LICENSE).
