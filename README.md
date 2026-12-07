[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/galih90/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/galih90/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# Token Radar — pre-token protocols ranked by implied value

Entry for the make.fun bounty `token-radar-01`
(https://make.fun/bounty/token-radar-01).

A radar for token launches: it reads the sealed DefiLlama snapshot of every
tracked protocol, finds the ones that record no token yet, ranks them by an
implied value, and shows a reader how to farm each one — in a dashboard you
can sort, filter and open per protocol.

## The model (radar-2)

Implied value follows only from the snapshot's own figures:

```
implied = round( tvl × peer_multiple × growth × maturity × breadth )
```

- **peer multiple** — the median market-cap-per-TVL of the live-token
  protocols in the same category (global median when a category has no live
  peer), clamped to [0.15, 1.20]. A token is worth what the market already
  pays for the same kind of protocol.
- **growth** — `1 + clamp(change_7d, -60, 120) / 100 × 0.5`
- **maturity** — `0.6 + min(age_days, 1095) / 1095 × 0.4`; how long the
  protocol has run with no token (unknown age: 365 days).
- **breadth** — `1 + 0.04 × min(chains − 1, 5)`; multi-chain reach.

No protocol name is ever special-cased: one function scores every row.

## The board

- **226 rows**: all 40 watchlist protocols (TVL ≥ $50M, no token on record)
  plus 186 rankable pre-token protocols below the floor, by TVL.
- **24 live-token protocols** set aside and shown at their market cap —
  never mixed into the ranking. Their median mcap/TVL by category is what
  calibrates the board.
- Every row carries a **6-step farm plan** (action, cost, time) derived from
  the protocol's category, chains, TVL and age.

## The dashboard

Static page, no framework, no network — `dashboard/` reads the `data.js`
the program writes:

- ranked board with sortable columns and implied-value bars
- top-3 spotlight, search, category / chain / min-TVL filters, watchlist-only
  toggle, pre-token vs live-token tabs
- detail view per protocol: model breakdown (the page recomputes the row and
  checks it against `board.json`) plus its farm plan
- model sandbox: drag the growth-weight and peer-multiple sliders and the
  whole board re-scores live from the same formula
- peer-multiple table by category, and a method note on what the radar does
  and does not claim

## Run it

Node 22 or later, standard library only:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

This writes `out/board.json`, `out/data.js`, `out/dashboard/`,
`out/screenshots/` and `out/dossier.json`. The program runs twice with
byte-identical output.

## Layout

- `main.ts` — entrypoint: reads the snapshot, writes the board, data,
  dashboard, screenshots and dossier
- `lib/model.ts` — the radar-2 model, farm plans, snapshot parsing, board
  validation
- `dashboard/` — `index.html`, `app.css`, `app.js` (static, offline)
- `screenshots/` — board, protocol detail, filtered view
- `vendor/makefun-board.ts` — make.fun's dossier library (vendored from the kit)
