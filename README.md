# Token Radar

Build the best token launch radar (make.fun bounty token-radar-01).

The program reads the sealed DefiLlama snapshot, ranks every pre-token
protocol that passes the watchlist exclusion rule by an implied value, and
writes a static dashboard with a farm plan for each protocol.

## Model (radar-2)

implied = round(tvl_usd x 0.30 x growth x maturity x breadth), where growth
follows the seven-day TVL change clamped to -50..150 per cent with weight
0.70, maturity follows age with no token up to 3 years, and breadth adds
0.03 per extra chain up to 4. No protocol name is special-cased.

Rankable means the protocol records no token and passes the watchlist
exclusion rule: no Bridge, Canonical Bridge, Liquid Staking, Liquid
Restaking, Restaked BTC or CEX category, no wrapped, staked or staking word
in the name, no exchange name at the start, and no version marker at the
end. That keeps wrapped and staked products of tokens that already trade
out of a ranking about launches still to come.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

Node 22.18 or later, standard library only. The dashboard renders with no
network. Screenshots are taken in a headless browser at 1440x900: the
board, a protocol detail view, and a filtered view.

## Files

- `main.ts`: reads the snapshot, writes board.json, data.js, dashboard/,
  screenshots/ and dossier.json
- `lib/model.ts`: the radar-2 model, farm plans, and board validation
- `vendor/makefun-board.ts`: the kit's dossier library, copied byte for byte
- `dashboard/`: index.html, app.css, app.js (static page, no network)
- `screenshots/`: 1-board.png, 2-detail.png, 3-filtered.png

Implied value is the entry's own claim, never a price and never a
prediction that a token will launch. A protocol on this board records no
token in the snapshot; that is a record, not proof it has none.
