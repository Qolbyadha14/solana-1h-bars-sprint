# Solana 1H Bars Sprint — cash-first dip buyer

[![make.fun competition](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397.svg)](https://make.fun/c/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![rank](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/Qolbyadha14/solana-1h-bars-sprint/rank.svg)](https://make.fun/c/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![reward](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/Qolbyadha14/solana-1h-bars-sprint/reward.svg)](https://make.fun/c/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)

Entry for the [Solana 1H Bars Sprint: Free 72h Net PnL Challenge](https://make.fun/c/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
on make.fun: a deterministic Python bot for the `agent-fun/bars-replay/v1`
hourly-bars harness, ranked by net PnL over a 72-hour forward window
against a fully invested buy-and-hold baseline.

## Strategy in one paragraph

Most capital stays in cash. A 6% equal-weight core is bought on the first
tradable bar; a dip sleeve buys symbols down at least 3.5% over 8 bars
toward a 25% weight (deepest first, at most four) and sells into the
bounce (+5% take-profit, 2.5% trailing stop armed at +2%, −5.5% hard
stop, 36-bar max hold, 6-bar cooldown); a breadth-gated trend sleeve
rotates into the three strongest names only when the median symbol is up
more than 4% over 24 bars, as melt-up insurance. A small deterministic
pulse guarantees the ≥8-trade guardrail in a flat tape. See
[STRATEGY.md](STRATEGY.md) for the research behind the parameters.

## Layout

- `main.py` — the bot (stdlib only, deterministic, no network/random/clock)
- `vendor/makefun_bars.py` — the kit's bars-replay SDK, vendored byte-for-byte
- `STRATEGY.md` — design and parameter research notes
- `LICENSE` — MIT
