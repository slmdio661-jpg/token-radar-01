# Token Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/slmdio661-jpg/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/slmdio661-jpg/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A radar for protocol token launches: every pre-token protocol in the snapshot, ranked by an
implied value the snapshot's own live market calibrates, with a farm plan for each.

## What it ranks

The board covers the snapshot's 40-protocol watchlist (the floor, never a ceiling) and 138
more pre-token protocols below the $50M floor that pass the watchlist's own rule: no wrapped,
staked or bridged product of a token that already trades. That is 178 rows, strongest implied
value first.

Protocols whose token already trades are set aside with their market caps shown, and the 92
above the floor that are off the watchlist are set aside with the reason each, so the board
never ranks a launch that is not one.

## The model

Implied value follows only from the snapshot's own figures. The base multiple is calibrated,
not fixed: for every category with enough live-token protocols, it is the median
market-cap-to-TVL ratio of the live protocols in that category, read from this same snapshot.
Categories with too few live protocols use the overall median (0.246 here). Every multiple is
clamped to 0.05–1.5 so one outlier cannot carry a row.

```
implied = round( tvl_usd x category_multiple
                 x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
                 x (0.6 + min(age_days, 1095) / 1095 x 0.4) )
```

Age is the time since the protocol was first listed: the best record of how long it has run
with no token. No protocol name is special-cased, and the same function scores every row.
The dashboard shows the calibration table and recomputes each row in the page, so the code
and the board's numbers are visibly the same arithmetic.

## The dashboard

`dashboard/` is a static page with no network: every byte it shows is in `data.js`.

- A sortable, filterable board: search, category, chain, watchlist only.
- A biggest-movers panel: the three fastest-growing and three fastest-shrinking rows.
- A category breakdown: each category's rows, total TVL, median implied value and top protocol.
- A newest-listings panel: the five protocols listed most recently, with their listing dates.
- A detail view per protocol: the model's inputs and multipliers, and a six-step farm plan
  with a cost and a time for each step, derived from the protocol's own category, chains,
  TVL and age.
- A live-token view and a set-aside view, with the reason each protocol is set aside.
- A model panel with the formula and the calibration table.

## Run it

Node 22 or later, standard library only.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input /path/to/snapshot.json
```

That writes `out/board.json`, `out/data.js`, `out/dashboard/` and `out/screenshots/`, and
`out/dossier.json` last, built with the vendored `vendor/makefun-board.ts`. Open
`out/dashboard/index.html` in a browser. The board, a detail view and a filtered view are
in `screenshots/`: `1-board.png`, `2-detail.png`, `3-filtered.png`.

## Files

- `main.ts` — the entry point: read the snapshot, score the board, write the output.
- `lib/model.ts` — the calibrated model, the board, the farm plans, the live and set-aside
  lists, and the snapshot parser.
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`.
- `screenshots/` — the three screenshots the dossier carries.
- `vendor/makefun-board.ts` — make.fun's dashboard-dossier library, unchanged.
