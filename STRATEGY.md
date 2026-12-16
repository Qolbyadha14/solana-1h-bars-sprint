# Strategy notes

## Problem shape

72 forward hourly bars, 7 Solana symbols, long only, 10,000 USDC,
1-bar latency, 10 bps fee + 5 bps slippage + pool impact, max 25%
weight per symbol. Guardrails: at least 8 trades, max drawdown ≤ 25%.
A prize requires net PnL above the house buy-and-hold baseline
(fully invested, equal weight) on the same window. The final window
starts cold — no warmup history — so long-lookback signals only switch
on partway through.

## Research

Parameters were swept on the kit's 136-bar dev window (all symbols down
3–14%; buy-and-hold ≈ −$845), on every rolling 72-bar sub-window reset
cold (mimicking the final), and on a synthetic inverted tape
(melt-up regime), with approximate fills at next-bar open and 15 bps
cost per side:

- A large core hurts: 12% → 6% improved dev and rolling mean; 0%
  core risks the trade-count guardrail and misses melt-ups entirely.
- Dip lookback 8 bars beats 12/18/24; a −3.5% trigger and 25% target
  weight sit on a plateau (neighbours within ~10%).
- The trend sleeve costs money in a falling tape but is the only
  melt-up insurance; a loose breadth trigger (median +2%) was
  disastrous, +4%/24h is the plateau. It stays, gated hard.
- Take-profit +5%, trailing 2.5% armed at +2%, hard stop −5.5%,
  36-bar max hold, 6-bar cooldown: all plateau points.

Chosen point, protocol-level replay (fills at next open with fee,
slippage and constant-product impact): dev 136h PnL +$169.47,
30 trades, max drawdown 4.77% (buy-and-hold ≈ −$850.56); rolling
72h ×65 mean +$64.69, median −$4.07, min −$96.64, max +$517.06,
beats buy-and-hold 47/65, min 11 trades/window, worst drawdown 4.77%.
Two runs byte-identical.

## Risk posture

Cash-first by design: worst rolling drawdown under 5%, far inside the
25% guardrail, and the cash bias is what beats buy-and-hold in falling
or flat tapes. The known weakness is a violent melt-up, where a fully
invested book is hard to beat long-only with a 25% per-symbol cap; the
core plus trend sleeve mitigate but do not eliminate that.
