# v14.2 — Local Edition

**Release date:** 2026-12-01

This release ships a **new local edition of the app (`index.html`)** built from the current v14.1 cloud worker — with **no login page**, **all data saved in localStorage**, and two long-requested UI features: **coin logos** and the **Watchlist row layout fix**. The cloud worker is updated to v14.1 in the same release.

## Local edition (index.html)

### No login, everything local
- The login screen is removed; the app boots straight into the dashboard.
- A local backend intercepts every `/api/` request the frontend makes and serves it from `localStorage` (key `tv_local_db_v1`) — trades, strategies, setups, watchlists, prop firms, custom fields, review notes, settings, share links, alerts, accounts.
- Same routes, same JSON shapes, same validation rules and the same 48-hour trade lock as the cloud worker — the unmodified app code runs identically in both editions.
- Cloud-compatible **backup/restore** (version-4 JSON): move data freely between the local file and the deployed worker.

### 🪙 Coin logos (Watchlist + Log Trades)
- Every pair in the Watchlist list and every trade card in the Trade Log now shows a round coin logo next to the symbol.
- Provider chain: **CoinGecko top-500 (default, keyless)** → **CoinMarketCap** or **LiveCoinWatch** (used first when their API keys are set in Settings → Integrations; CMC logos from `s2.coinmarketcap.com`, LCW brand colors for monograms).
- Logos are cached in localStorage for a week; forex/metals/indices get tidy colored monogram badges; broken images auto-fallback to monograms, so rows never look broken.

### Watchlist layout fix
- The pair list at the bottom of the Watchlist tab used to leave a large empty zone on the right side of each row (a legacy `display:flex` rule outranked the grid layout).
- Rows now use a real grid — drag handle · logo+symbol · live price (right-aligned) · actions — spanning the full width of the Watchlist panel (the old 680px cap left a blank strip beside the list), and the live price column loads automatically and on every list switch.

### Keyless market data
- Crypto prices straight from Binance (fallbacks: OKX, Bybit); FX rates from open-er-api — no API keys needed for live quotes.
- **Discover scan** and **Sync CMC top-100** work without any key via Binance 24h ticker fallback; with a LiveCoinWatch / CMC key set, the original providers are used.
- `/api/test/twelvedata` and `/api/test/openmarket` tests run against the local keyless providers.

### Other local touches
- Version pill reads `v14.2 · local` with an "OFFLINE · localStorage" badge in the About tab.
- Logout explains that local data always stays in this browser instead of locking you out.
- Image uploads are stored as data URLs in a separate localStorage store (~1 MB each cap).
- Telegram/SMS/webhook integrations gracefully report that they need the hosted worker.

## Cloud edition (worker.js)

- Updated to the current **v14.1** worker (alert engine, LCW discover, CMC top-100 sync, share links, telegram bot, security hardening).

## Files

| File | Size |
|---|---|
| `index.html` | 724 KB — local edition, no login, localStorage, coin logos |
| `worker.js` | 1,019 KB — cloud edition (v14.1) |

## Verified end-to-end (headless browser)

- Boot with no login screen; localStorage DB auto-seeded (Main account + Forex/Crypto Major lists)
- Trade logging via the form → persisted across reloads; trade card shows the coin logo
- Watchlist logos for crypto (real images) and FX (monograms); live prices auto-load
- List switching, reorder, discover scan, backup export (v4 format with the logged trade)

---

**Live demo:** https://azadigh.github.io/TradeValut/
