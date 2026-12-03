[![token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/c/token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/wvvvv520-bot/makefun-token-radar/rank.svg)](https://make.fun/c/token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/wvvvv520-bot/makefun-token-radar/reward.svg)](https://make.fun/c/token-radar-01)

# Token Radar

The best token launch radar: a board of pre-token protocols ranked by implied value, with a farm plan for each one.

## What it is

Every protocol in the sealed DefiLlama snapshot that records no token is scored by one function of the snapshot's own figures — TVL, seven-day growth, how long it has run with no token, and how many chains it reaches — and ranked by the implied value that function gives. The board covers all 40 protocols on the snapshot's watchlist plus every eligible pre-token protocol below the $50M floor (178 rows). Protocols whose token already trades are set aside in a separate Live view with their market caps, never mixed into the ranking. Wrapped, staked and bridged products of tokens that already trade are left out entirely: they are not tokens waiting to launch.

## The model (radar-2)

```
implied = round( tvl_usd x 0.30
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.50)
  x (0.60 + min(age_days, 1095) / 1095 x 0.40)
  x (1 + 0.05 x min(chains - 1, 6)) )
```

No protocol name is special-cased. The dashboard states the formula, recomputes each row from the snapshot figures, and ships a model sandbox that re-ranks the board live when you move a constant.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path to snapshot.json>
```

Node 22.18 or later, standard library only, no install. The program reads the snapshot, writes `board.json`, `data.js`, copies `dashboard/` and `screenshots/` to the output directory, and writes `dossier.json` with the vendored make.fun library. It runs twice and writes the same bytes both times.

## The dashboard

`dashboard/` is a static page with no network: a sortable, filterable board (search, category, chain, minimum TVL, watchlist-only), a detail view for every protocol with its model breakdown, farm plan and peers in its category, and the model sandbox. Open `dashboard/index.html` beside `data.js` in a browser.

## License

MIT. See [LICENSE](LICENSE).
