# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/yogigill31/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/yogigill31/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token launch radar: every pre-token protocol in the DefiLlama snapshot, ranked by implied value, with a farm plan for each. The watchlist is the floor — every protocol with at least $50M of TVL and no token on record — and the early radar adds the 160 pre-token protocols below that floor, by TVL. Implied value is one function of TVL, seven-day growth, age with no token, and chain breadth; the dashboard recomputes every row it shows, so the page and the board always agree.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <kit>/input/snapshot.json
```

`main.ts` (Node 22, standard library only) reads the sealed snapshot, writes the ranked board to `out/board.json`, the dashboard's data to `out/data.js`, copies `dashboard/` and `screenshots/` to `out/`, and writes `out/dossier.json` with the vendored make.fun library. Open `out/dashboard/index.html` in a browser — the page is static and makes no network calls.

## Model

`implied = round(tvl_usd x 0.20 x (1 + clamp(change_7d, -60, 120) / 100 x 0.5) x (0.6 + min(age_days, 1095) / 1095 x 0.4) x (1 + min(chains - 1, 5) x 0.04))`

Age is the time since the protocol was first listed; an unlisted age uses 365 days. Chain breadth rewards protocols live on more chains, where a launch reaches more wallets. See `lib/model.ts` for the whole model and the farm-plan derivation.

---

<sub>Entered on [make.fun](https://make.fun/?ref=7ch7x9gh&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
