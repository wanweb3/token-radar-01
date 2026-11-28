# Token Radar — token-radar-01

A token launch radar: the pre-token protocols in DefiLlama's index, ranked by an implied
value that starts from what the market already pays for the same kind of protocol.

## The model (radar-2)

Every row is scored by one function of the snapshot figures. No protocol name is
special-cased, and no row is hand-picked.

```
implied = round( tvl_usd x categoryMultiple
               x (1 + clamp(change_7d, -50, 150) / 100 x 0.6)
               x (0.7 + min(age_days, 730) / 730 x 0.3)
               x (1 + min(chains - 1, 4) x 0.03) )
```

The **category multiple** is the heart of it: for each category, the median market-cap/TVL
of the live tokens in that category, shrunk toward the global median (0.21) by sample size
(weight n/(n+3)) and clamped to 0.08–0.80. A category needs at least 3 live comparables to
set its own multiple; with fewer, it uses the global median, so one tiny outlier can never
set a category's price. A DEX is priced like the DEXs that already trade; a lending protocol
like the lenders that already trade. The multiple is recomputed from the snapshot on every
run — it is a claim about the data, not a list of names.

The board covers all 40 watchlist protocols and every rankable pre-token protocol below
the $50M floor (226 rows). Live-token protocols are set aside with their market caps shown,
and they are the comparables the model prices the pre-token rows against.

Each row carries a 7-step farm plan with costs and times, derived from the protocol's own
category, chains, TVL and age.

## Run it

Node 22, standard library only:

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

It reads the sealed snapshot, writes `board.json` (the ranked board), `data.js` (the
dashboard's data), copies `dashboard/` and `screenshots/` to the output, and writes
`dossier.json` with the vendored make.fun library.

## The dashboard

`dashboard/` is a static page with no network: `index.html`, `app.css`, `app.js`. It
renders the ranked board, a top-picks strip of the best early finds below the floor, a
search / category / chain filter, a live-token view, and a detail drawer per protocol
with the model's own inputs, its live-token comparables and its farm plan.

## License

MIT. See LICENSE.
