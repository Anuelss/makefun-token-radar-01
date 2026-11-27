# Token Radar — make.fun bounty `token-radar-01`

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Anuelss/makefun-token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Anuelss/makefun-token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)


A token launch radar: 198 pre-token protocols ranked by an implied value derived only from the
sealed DefiLlama snapshot (`/input/snapshot.json`). Model `radar-2`:

- **Category multiple** — the median market-cap / TVL ratio of the snapshot's live-token protocols
  in the same category (≥3 of them), else the global median; clamped to [0.05, 1.50].
- **Growth** — `1 + clamp(change_7d, -60, 120) / 100 × 0.5`.
- **Maturity** — `0.6 + min(age_days, 1095) / 1095 × 0.4` (unknown age: 365 days).
- **Breadth** — `1 + 0.02 × min(chains − 1, 10)`.

`implied = round(tvl × category_multiple × growth × maturity × breadth)`.

Rankable means pre-token under the house's own watchlist rule: wrapped, staked and bridged
products of a token that already trades (WBTC, USDT0, …) are never ranked, however large their TVL.
The board holds all 40 watchlist protocols plus 158 early pre-token protocols below the floor.
Each row carries a 6-step farm plan with cost and time, derived from the protocol's category,
chains, TVL and age.

## Run locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path-to>/snapshot.json
```

Node 22.18+ (or 24), standard library only, no network. Output: `board.json`, `data.js`,
`dashboard/`, `screenshots/`, `dossier.json`. Two runs are byte-identical.

## Screenshots

Taken with headless Chrome at 1280×900 from `out/dashboard/index.html`:
`1-board.png` (board), `2-detail.png` (`#p=steakhouse-financial`), `3-filtered.png`
(`#category=Lending`).

## Layout

- `main.ts` — entrypoint: read snapshot, score, write outputs, build dossier.
- `lib/model.ts` — the radar-2 model, farm plans, board validation.
- `vendor/makefun-board.ts` — make.fun's dossier library (vendored from the kit, unchanged).
- `dashboard/` — the offline page: `index.html`, `app.css`, `app.js` (sortable/filterable board,
  detail dialog, live-token view, model sandbox that recomputes implied values live).
- `screenshots/` — the three screenshots above.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>

