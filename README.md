# Solana Narrative Radar

Which Solana story is actually gaining money today — AI, DePIN, memecoins, RWA,
payments or liquid staking? Solana Narrative Radar turns CoinGecko category and
Solana-ecosystem market data into one shareable daily brief: narrative rotation,
ecosystem breadth, volume heat, top movers, and an auto-written 60-second recap
you can copy as an X thread, newsletter opener, or video script.

Built for the CoinGecko **Long Tail** hackathon (Analytics, Data & Media track),
December 2026. One static HTML file, no backend, no build step.

![At a glance](screenshots/1-glance.png)
![Narrative rotation](screenshots/2-rotation.png)
![Ecosystem movers](screenshots/3-movers.png)

## Run it

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` in a browser. Live data loads immediately; if the
free-tier rate limit hits, the last good snapshot is shown from local cache and
labelled as cached.

Optional higher limits: get a free CoinGecko Demo API key and set it in your
browser console — it stays in your browser and is only sent to CoinGecko:

```js
localStorage.cgKey = 'your-demo-key'
```

See `.env.example`. Never commit a real key.

## How CoinGecko API is used

CoinGecko data is the product, not decoration:

- `GET /coins/markets?category=solana-ecosystem&price_change_percentage=24h,7d`
  — top 50 Solana-ecosystem coins: SOL price, ecosystem breadth (% green),
  median volume/market-cap "heat", top gainers/losers (stablecoins excluded).
- `GET /coins/categories` — narrative rotation across Solana memecoins, DePIN,
  AI, RWA, payments, liquid staking, gaming, oracles and DeFi, ranked by 24h
  category market-cap change.
- **Anomaly guard:** category moves beyond ±25% in 24h are flagged and excluded
  from the headline. (On 14 Dec 2026 the RWA category printed −43% — exactly
  the kind of broken print that must never become a published "insight".)
- The recap generator writes its thread only from these live numbers.

Data attribution: "Data by CoinGecko API" in the app footer, per the CoinGecko
attribution guide.

## How Solana is used

- The entire dataset is the **Solana ecosystem** (CoinGecko's
  `solana-ecosystem` category) plus Solana-native narratives (Solana memecoins,
  DePIN, liquid staking).
- **Connect Solana wallet** button: connects an injected Phantom/Solflare
  wallet and reads the SOL balance from the public Solana mainnet RPC
  (`getBalance`). Read-only — no signing, no transaction, no funds move.

## Why it's useful next week

Creators and analysts covering Solana rewrite the same "what moved today" post
every morning. This gives them the rotation story (which narrative gained
market share), the breadth check (is green broad or selective?), and a
copy-ready recap in under a minute — with a guard against publishing a data
glitch as alpha.

## Demo

`demo.mp4` (60 seconds, captioned slides from live data) is in this repo.
