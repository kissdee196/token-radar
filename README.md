# Token Launch Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/kissdee196/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/kissdee196/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Find the 40 token-less DeFi protocols most likely to launch a valuable token next — ranked by implied post-launch value, with a concrete farming plan for each one.

Built for the [make.fun bounty "Build the best token launch radar"](https://make.fun/bounty/token-radar-01) ($1,325).

## What it does

- Reads a DefiLlama snapshot of **758 protocols** and flags the **40 token-less protocols** on the watchlist.
- Ranks all 178 scored protocols by **implied post-launch market cap**, derived from the snapshot numbers — nothing is hardcoded.
- Ships a web dashboard with a leaderboard, per-protocol detail, filtering, and a 7-step farming plan (with cost and time estimates) for every row.
- Fully deterministic: same snapshot in, same ranking out.

## The value model

```
implied value = round(TVL × M × C × G × T)
```

- **M = 0.2227** — median market-cap / TVL ratio across 128 already-tokened protocols in the snapshot.
- **C** — category factor (0.50–2.00) by protocol category.
- **G** — growth tilt from recent TVL momentum.
- **T** — time maturity factor.

Validated on two hold-out sets (median absolute percentage error 96.4% / 88.1%).

Top of the board: **Steakhouse Financial — $484.3M implied value**.

## Run it

```bash
# needs bun or node with ts support
bun main.ts
```

Outputs the ranked board (178 rows: 40 watchlist + 138 below the floor) and the data the dashboard reads.

## Dashboard

Open `dashboard/index.html` — leaderboard, protocol detail view, and filters. Screenshots in `screenshots/`.

## Layout

- `main.ts` — entry point: loads the snapshot, scores, ranks, writes output
- `lib/model.ts` — the implied-value model and validation
- `vendor/makefun-board.ts` — board kit (original, unmodified)
- `dashboard/` — leaderboard web app (`index.html`, `app.js`, `app.css`)
- `screenshots/` — board, detail, and filtered views

## License

MIT — see `LICENSE`.

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards
