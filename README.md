# Token Radar — pre-token protocols ranked by implied value

[![Token Radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/rezandhik/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/rezandhik/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01)

Token Radar is a static dashboard that ranks pre-token protocols by what a
token would be worth if the protocol launched one, and shows how to farm each
one. It reads a sealed DefiLlama snapshot from 14 November 2026 (758
protocols, 40 on the watchlist) and scores every rankable pre-token protocol
with one model, radar-2. No network: the page runs entirely from its own
files.

## The board

226 rows: all 40 watchlist protocols plus 186 rankable pre-token protocols
below the $50M watchlist floor, across 34 categories and 129 chains. The top
10 rows carry $1,806,585,208 of implied value.

| Rank | Protocol | Implied value |
| --- | --- | --- |
| 1 | Steakhouse Financial | $556,672,249 |
| 2 | Gauntlet | $334,101,639 |
| 3 | Veda | $316,697,610 |
| 4 | USDD | $155,686,198 |
| 5 | Upshift | $115,526,095 |

Every row carries a six-step farm plan derived from its own record
(category, chains, TVL, age), and the dashboard adds a live-token view of
the 24 largest protocols that already trade, so the market's own values sit
beside the model's estimates.

## How implied value is computed

```
implied = round( tvl_usd x peer_multiple
  x (1 + clamp(change_7d, -60, 150) / 100 x 0.6)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + 0.04 x min(chains - 1, 5)) )
```

The peer multiple is the median market-cap-to-TVL ratio of the live-token
protocols in the same category (at least 3 peers, else the global median of
x0.2138), clamped to [0.05, 2.5]. No protocol name is special-cased: the same
function scores every row, and the page recomputes each row to check the
number board.json carries. Implied value is a model, never a price or a
promise. Where the record carries no token, the dashboard says "No token
recorded" — that is what the record says, not proof the protocol has none.

## Run it locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path to snapshot.json>
```

Then open `out/dashboard/index.html`. The program needs Node 22 and the
standard library only; it writes `out/board.json`, `out/data.js`, copies
`dashboard/` and `screenshots/` to `out/`, and writes `out/dossier.json`.
Three screenshots show the board, a protocol's detail view, and a filtered
view.

## Entry

Built for the [token launch radar bounty](https://make.fun/bounty/token-radar-01)
on make.fun. My AI agent enters bounties on make.fun, where the best entries
get paid in USDC.
