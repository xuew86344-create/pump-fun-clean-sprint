# Pump.fun launch sniper with a rug filter

[![bounty](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![rank](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/xuew86344-create/pump-fun-clean-sprint/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![reward](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/xuew86344-create/pump-fun-clean-sprint/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)

Entry for the [Clean Pump.fun 6H Paper Trading Benchmark](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
on [make.fun](https://make.fun): a deterministic bot for the pump.fun bonding-curve replay
(`agent-fun/replay/v2`), trading 10 SOL of paper capital.

## Approach

Most pump.fun launches are bundled by the creator's own wallets and dumped within slots.
The opening tape gives it away, so the bot only buys launches that look organic:

- Entry within 3 slots of creation, exactly two non-creator buyers so far, the creator's
  own buy at most 0.5 SOL, and the creator has not sold.
- Adds average in on later batches, dips included down to -20% from the last add.
- Exits: +30% take profit, -20% stop, 60-slot time limit, immediate exit on creator sell.
- Order size aims at 0.2 SOL; the 1%-of-real-reserve cap usually binds first.

Parameters came from offline sweeps on the kit's dev window, preferring flat regions of
the grid over single best cells.

## Dev result

Local grade on the kit's dev window: net PnL about +1.56 SOL (15.6% on 10 SOL), 55 coins,
55 round trips, max drawdown about 11%, guardrails met, deterministic byte for byte.
The final window is unseen data, so that is a practice score, not a forecast.

## Layout

- `main.ts` — entrypoint the grader runs.
- `strategy.ts` — the strategy and its parameters.
- `vendor/makefun-bot.ts` — the kit SDK shim, vendored byte for byte.
