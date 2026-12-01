<div align="center">

# 📊 TradeVault

### Your Trading Edge, Quantified

**A professional trading journal with P&L tracking, strategy analytics, equity curve, calendar heatmap, TradingView chart integration, and prop firm challenge tracking.**

[![Live Demo](https://img.shields.io/badge/Live-GitHub_Pages-10B981?logo=githubpages&logoColor=white)](https://azadigh.github.io/TradeValut/)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)](https://workers.cloudflare.com/)
[![D1 Database](https://img.shields.io/badge/D1-Database-0052CC?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/d1/)
[![Release](https://img.shields.io/badge/Release-v14.2-blue.svg)](https://github.com/azadigh/TradeValut/releases)
<br>
**[فارسی](README_FA.md) | [English](README.md)**
</div>

---

Available in two editions:

- **Cloud** (`worker.js` — v14.1) — Cloudflare Worker + D1 + KV, password login, multi-device sync, Telegram/SMS alert engine
- **Local** (`index.html` — v14.2) — single HTML file, **no login page**, **everything saved in localStorage**, coin logos in the Watchlist & Trade Log, keyless live market data

**Try the local edition right now (no download, no signup):**
👉 **https://azadigh.github.io/TradeValut/** — served straight from this repository via GitHub Pages. All data stays in *your* browser's localStorage.

---

## Table of Contents

- [What's New in v14.2 (Local Edition)](#whats-new-in-v142-local-edition)
- [Features](#features)
- [Quick Start](#quick-start)
- [Two Editions](#two-editions)
- [Architecture](#architecture)
- [Data Model](#data-model)
- [API Reference](#api-reference)
- [Security](#security)
- [Backup & Restore](#backup--restore)
- [Files](#files)

---

## What's New in v14.2 (Local Edition)

A fully local, login-free build of the app, generated from the v14.1 cloud worker:

- **No login page** — the app boots straight into the dashboard. `checkAuth()` is answered by a local session, so the login screen never appears.
- **100% localStorage persistence** — every `/api/` call the frontend makes is intercepted by an on-page local backend and served from `localStorage` (key `tv_local_db_v1`): trades, strategies, setups/opportunities, watchlists, prop firms, custom fields, review notes, settings, share links and alerts.
- **🪙 Coin logos in the Watchlist and Trade Log tabs** — every pair gets a round coin logo next to its symbol:
  - Default (keyless): **CoinGecko** top-500 market data, cached in localStorage for a week.
  - Optional: paste your **CoinMarketCap** or **LiveCoinWatch** API key in Settings → Integrations and those providers are used first (logos from `s2.coinmarketcap.com`, brand colors from LCW).
  - Anything without a logo (forex pairs, metals, indices) gets a tidy colored monogram badge, so rows stay visually consistent. Broken images auto-fallback to monograms.
- **Watchlist layout fix** — the pair list at the bottom of the Watchlist tab used to leave a large dead zone on the right side of every row (a legacy `display:flex` rule outranked the grid layout). Rows now use a real grid (drag handle · logo + symbol · live price · actions) that spans the full width of the panel, with the price column aligned to the row's right edge — no more blank strip beside the list.
- **Live prices, keyless** — crypto prices come straight from Binance (with OKX/Bybit fallbacks) and FX rates from open-er-api; the watchlist price column loads automatically and on every list switch.
- **Discover & CMC top-100 sync work without any API key** — the LiveCoinWatch Discover tab and the "Sync CMC top-100" button fall back to Binance 24h ticker data when no key is set. With a key set, the original LCW/CMC data is used.
- **Cloud-compatible backups** — Backup/Restore uses the same version-4 JSON format as the cloud edition, so you can move data freely between `index.html` and the deployed worker.
- **Local-mode UI touches** — the About pill reads `v14.2 · local`, logout explains that local data is always in this browser, and the login screen is removed from the DOM (the boot code that references it still runs safely).

See the [v14.2 release notes](https://github.com/azadigh/TradeValut/releases/tag/v14.2) for the full changelog.

---

## Features

### Trade Journal
- Log trades with symbol, direction (long/short), entry, exit, SL, TP, size
- Auto-calculate P&L and R-multiple based on instrument type (forex, crypto, metals, indices)
- Coin logo next to every logged pair in the trade log
- Entry time & session picker (defaults to current time, auto-detects session)
- Partial profits tracking (TP1, TP2, TP3 with hit checkboxes)
- MAE/MFE (Maximum Adverse/Favorable Excursion)
- Trade rating (1-5 stars)
- Tags system (add custom tags, filter by tag)
- Custom fields (define your own fields per account)
- Up to 4 images per trade, each with a note (TradingView snapshots, MQL5 charts, or any URL)
- 48-hour trade lock (enforced in the cloud edition on the server; preserved in the local backend)

### Analytics
- Equity curve (SVG, green above starting balance, red below)
- Calendar heatmap (daily P&L visualization)
- Win rate, profit factor, Sharpe ratio, expectancy, payoff ratio
- Max drawdown calculation
- Consecutive win/loss streaks
- Monthly P&L bar chart
- Weekday performance analysis
- Symbol breakdown table
- Best/worst trade tracking

### Prop Firm Tracker
- Track FTMO, FundedNext, and other prop firm challenges
- 1-step, 2-step, and funded account types
- Daily loss limit and overall loss limit tracking
- Step target progress bar
- Auto-detect step 1 pass
- MT5-style report modal: equity curve, 12 stat cards, account status, monthly & weekday charts, symbol breakdown, trade history

### Strategy Management
- Create strategies with checklist, notes, and video URL
- Link trades to strategies via dropdown
- Strategy analytics (win rate, P&L per strategy)

### Opportunities (Setups / Alerts)
- Log potential trade setups with symbol, note, price level, and chart images
- Long/short/watch tags, rating stars, taken/missed/avoided outcomes
- Price refresh + local alert sweep engine (alert history stored locally)

### Watchlist
- Multiple named lists (auto-seeded with Forex Major + Crypto Major)
- Add/remove symbols, drag-and-drop reorder, move up/down
- 🪙 Coin logos for every pair
- Live price column (keyless: Binance/OKX/Bybit for crypto, open-er-api for FX)
- Quick-add by category presets
- Discover tab: LiveCoinWatch scan when a key is set, keyless Binance fallback otherwise

### Chart Integration
- TradingView Advanced Chart widget (15m default interval)
- RSI study included
- Watchlist sidebar synced with your watchlist
- Symbol auto-resolution (OANDA, BINANCE, TVC, INDEX prefixes)
- Dark/light theme synced

### Economic Calendar
- Weekly economic calendar with impact filters and countdown (cloud: server-side proxy; local: direct CSV fetch with cache fallback)

### Review Notes
- Weekly and monthly auto-summary cards
- Editable reflection notes per period
- Persists per account

### Backup & Restore
- Full backup (all accounts, all data) to JSON file
- Restore from JSON (wipes current data, inserts backup)
- Cross-edition compatible — same version-4 format in both editions
- IDs preserved across backup/restore cycles

---

## Quick Start

### Option 1: Local Edition (zero setup)

1. Open **https://azadigh.github.io/TradeValut/** in any modern browser — or download `index.html` from the [latest release](https://github.com/azadigh/TradeValut/releases) and open the file directly.
2. Start logging trades — all data saves to browser `localStorage`.

No backend, no login, no signup. Optional: add your CMC / LiveCoinWatch / TwelveData API keys in Settings → Integrations for richer logo & price data.

### Option 2: Cloud Edition (multi-device)

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com) → Workers & Pages
2. Create a new Worker
3. Paste the contents of `worker.js`
4. Add environment variables (see [Deploy Guide](DEPLOY-GUIDE.md))
5. Create D1 database and KV namespace
6. Save and Deploy
7. Open your Worker URL, enter your password

See [DEPLOY_GUIDE.md](DEPLOY-GUIDE.md) for detailed instructions.

---

## Two Editions

| Feature | Cloud Edition | Local Edition |
|---|---|---|
| File | `worker.js` (v14.1, ~1.0 MB) | `index.html` (v14.2, ~724 KB) |
| Backend | Cloudflare Worker + D1 + KV | Browser localStorage |
| Auth | Password (KV sessions) | **None — no login page** |
| Multi-device | Yes | No |
| Offline | No (needs network) | Data always local; market data needs network |
| Coin logos | Not included | ✅ CoinGecko (default) / CMC / LiveCoinWatch |
| Live quotes | OpenMarket / TwelveData (keys) | Binance/OKX/Bybit + open-er-api (keyless) |
| Telegram / SMS alerts | Yes (with keys) | No (needs the cloud worker) |
| Storage limit | D1 free tier (5M reads/day) | ~5-10 MB localStorage |
| Backup format | Cloud JSON (v4) | Same cloud JSON (v4) |

### Migration between editions

**Local → Cloud:**
1. Local app → Backup → downloads JSON
2. Deploy cloud edition
3. Cloud app → Backup → Restore → pick the file

**Cloud → Local:**
1. Cloud app → Backup → downloads JSON
2. Local app → Backup → Restore → pick the file

Both editions auto-detect the backup format and convert if needed.

---

## Architecture

### Cloud Edition

```
┌─────────────────────────────────────────┐
│           Cloudflare Worker              │
│  ┌─────────────────────────────────┐    │
│  │     Worker Script (JS/ESM)       │    │
│  │  - API routes (/api/*)           │    │
│  │  - Auth (password + KV session)  │    │
│  │  - D1 queries (parameterized)    │    │
│  │  - HTML served from base64       │    │
│  │  - Alert engine (TG/SMS/webhook) │    │
│  └──────────┬──────────┬───────────┘    │
│             │          │                 │
│        ┌────▼────┐ ┌───▼────┐           │
│        │ D1 (DB) │ │ KV     │           │
│        │ SQLite  │ │Session │           │
│        └─────────┘ └────────┘           │
└─────────────────────────────────────────┘
```

### Local Edition

```
┌─────────────────────────────────────────┐
│            Browser (index.html)          │
│  ┌─────────────────────────────────┐    │
│  │  Original app HTML/JS, unchanged │    │
│  │  + fetch() interceptor for /api/*│   │
│  │    → LocalBackend router          │    │
│  │    → localStorage (tv_local_db_v1)│    │
│  │  + coin-logo decorator (Watchlist │    │
│  │    & Trade Log) + layout fixes    │    │
│  │  + keyless market data            │    │
│  │    (Binance / OKX / Bybit / FX)   │    │
│  └──────────┬───────────────────────┘    │
│             │                             │
│        ┌────▼────┐                       │
│        │localStorage│                     │
│        │(tv_* keys)│                      │
│        └───────────┘                     │
└─────────────────────────────────────────┘
```

The local backend mirrors the cloud worker's API contract (same routes, same JSON shapes, same validation and 48h trade lock), so the unmodified app code runs identically in both editions.

---

## Data Model

### Tables

| Table | Purpose | Key Columns |
|---|---|---|
| `accounts` | Trading accounts | id, name, created |
| `trades` | Trade journal entries | id, account_id, symbol, direction, entry, exit, sl, tp, size, pnl, r_multiple, status, mae, mfe, mtf4h (analytics), notes, lessons, emotion, entry_pic (JSON image array), rating, tags (JSON), custom (JSON), session, propfirm_id, tp1/2/3, tp1/2/3_hit, timestamp, date, time, fx_rate_used |
| `strategies` | Trading strategies | id, account_id, name, checklist, notes, video, created |
| `setups` | Opportunities / price alerts | id, account_id, symbol, note, pic_url, tag, price, market, images (JSON), last_price, notify_state, cooldown_until, timestamp, date, archived |
| `custom_fields` | User-defined fields | id, account_id, name (UNIQUE per account) |
| `watchlist_lists` / `watchlist_items` | Named watchlists & their symbols | id, account_id, name, sort_order / list_id, symbol, sort_order, source |
| `review_notes` | Weekly/monthly notes | label, notes, image_url, updated (UNIQUE account+label) |
| `prop_firms` | Prop firm challenges | id, account_id, name, type, balance, target, target2, max_daily, max_overall, time_limit, start_date, current_step, step1_passed, step1_pnl, profit_split, withdrawals |
| `user_settings` | Per-account settings | account_id, key, value (UNIQUE account+key) |
| `alerts` | Alert engine history | id, account_id, alert_id, title, symbol, price, direction, message, source, ts |
| `share_tokens` | Public read-only journal links | id, account_id, token, name, created, last_used, expires_at |

The local edition stores the same rows in `localStorage` (snake_case, like the D1 schema) and maps them to the app's camelCase JSON on read — which is why backups are interchangeable between editions.

---

## API Reference

All endpoints require `Authorization: Bearer <token>` (except `/api/auth/login`).
Account-scoped endpoints accept an `X-Account-Id` header.
The local edition implements the same contract against `localStorage`.

### Core

| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/login` | Login with password → token + accountId |
| POST | `/api/auth/logout` | Invalidate session |
| GET | `/api/auth/me` | Check session |
| GET/POST | `/api/accounts` | List / create accounts |
| DELETE | `/api/accounts/:id?mode=reassign&target=:id` | Delete account (reassign or hard) |
| GET/POST | `/api/trades` | List (limit/offset) / create trades |
| PUT/DELETE | `/api/trades/:id` | Update / delete trade (48h lock) |
| GET/POST/PUT/DELETE | `/api/strategies(/:id)` | Strategy CRUD |
| GET/POST/PUT/DELETE | `/api/setups(/:id)` | Opportunity CRUD |
| POST | `/api/setups/:id/archive` | Archive / unarchive |
| POST | `/api/setups/refresh-prices` | Refresh live prices for setups |
| GET/POST/DELETE | `/api/custom-fields(/:name)` | Custom field names |
| GET/POST | `/api/watchlist/lists` | List / create watchlists |
| PUT/DELETE | `/api/watchlist/lists/:id` | Rename / delete list |
| POST | `/api/watchlist/lists/:id/items` | Add symbol to list |
| DELETE | `/api/watchlist/lists/:id/items/:symbol` | Remove symbol |
| POST | `/api/watchlist/lists/:id/reorder` | Reorder symbols |
| GET/POST/PUT/DELETE | `/api/propfirms(/:id)` | Prop firm CRUD |
| GET/POST | `/api/settings` | Settings (secrets masked on GET) |
| GET/POST | `/api/review-notes` | Review notes |
| GET/POST/DELETE | `/api/share-links(/:id)` | Read-only share links |
| GET/DELETE | `/api/alerts` | Alert history |
| POST | `/api/run-alerts` | Run the alert engine |
| GET | `/api/backup` | Full backup (version-4 JSON) |
| POST | `/api/restore` | Restore from backup |
| POST | `/api/danger/wipe` | Wipe selected tables |

### Market data & integrations

| Method | Path | Description |
|---|---|---|
| GET | `/api/fx-rates` | FX rates (cloud: TwelveData; local: open-er-api) |
| POST | `/api/price` | Symbol price lookup (crypto / fx / metal) |
| GET | `/api/calendar` | Economic calendar proxy |
| POST | `/api/upload-image` | Image upload (cloud: imgbb; local: data URL in localStorage) |
| POST | `/api/lcw/discover` | LiveCoinWatch discover scan (local: keyless Binance fallback) |
| POST | `/api/cmc/sync-top100` | Sync Crypto Major list from CMC (local: keyless Binance fallback) |
| POST | `/api/test/{cmc,lcw,openmarket,twelvedata,sms}` | Integration key tests |
| POST | `/api/telegram/{setup,status,menu}` + `/api/webhook-*` | Telegram bot & webhook config (cloud only) |

---

## Security

- **Auth:** Password-based with KV session tokens (30-day TTL, auto-refreshed) — cloud edition only; the local edition has no login and no server
- **Rate limiting:** login, restore, wipe, price and scan endpoints are rate-limited (KV-based)
- **SQL injection:** All queries use parameterized bindings; symbols sanitized
- **IDOR protection:** every UPDATE/DELETE is scoped by `account_id`
- **48h trade lock:** trades older than 48 hours cannot be edited or deleted (enforced in both editions)
- **XSS:** all user input escaped before rendering
- **Local secrets:** CMC/LCW/other API keys set in the local edition are stored only in your own browser's localStorage; GET `/api/settings` returns them masked (`••••` + last 4)

---

## Backup & Restore

1. Click **Backup** — a JSON file with all data downloads
2. Click **Restore** — pick a backup JSON, confirm; current data is replaced
3. Backups are interchangeable between the cloud and local editions (version-4 format)

---

## Files

| File | Description |
|---|---|
| `index.html` | **Local edition (v14.2)** — standalone HTML, no login, localStorage, coin logos (~724 KB) |
| `worker.js` | Cloud edition (v14.1) — single Cloudflare Worker file (~1.0 MB) |
| `sample-backup-large.json` | Large sample backup (2 accounts, 1,000 trades) |
| `DEPLOY-GUIDE.md` | Step-by-step cloud deployment guide |
| `README_FA.md` | Persian/Farsi documentation |
| `RELEASE_NOTES.md` | Notes for the current release |

---

## Tech Stack

- **Backend (cloud):** Cloudflare Workers (ESM), D1 (SQLite), KV (sessions)
- **Backend (local):** vanilla JS fetch-interception layer over localStorage — no framework, no build step
- **Frontend:** Vanilla HTML/CSS/JS (no framework, no build step)
- **Market data:** Binance / OKX / Bybit REST (crypto), open-er-api (FX), CoinGecko (logos), TwelveData / OpenMarket / LiveCoinWatch / CoinMarketCap (optional, with keys)
- **Charts:** TradingView Advanced Chart widget, inline SVG for equity curves
- **Testing:** the v3–v5 suites ran 74,000+ assertions across both editions; the v14.2 local backend was verified end-to-end in a headless browser (boot, login-free start, trade logging, localStorage persistence, watchlist CRUD, live quotes, discover scan, backup export)

---

## 💛 Donate / Support

If TradeVault helps your trading, consider supporting development.

### 💎 Crypto Wallets

| Currency | Address |
|----------|---------|
| **BTC** | `bc1q580tzk2h9277mk6waepl4unuvpdwlzlj9cvx6c` |
| **ETH** | `0x59947E23B37778722efC7afF7D5f19D71B4FE703` |
| **USDT (TRC20)** | `TRBMdyWNfDja5NMcKQQTK5nFRjjV5tRDXE` |
| **USDT (BEP20)** | `0x59947E23B37778722efC7afF7D5f19D71B4FE703` |
| **SOL** | `7CUoigTM2nfzFXchzmwWZ53xgdKMS29HzUQqwpj8vNBg` |

---

## License

Personal use. See Cloudflare Workers and D1 terms of service for platform usage.
