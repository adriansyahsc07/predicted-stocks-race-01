# AGENT.md — predicted-stocks-race-01

Concise instructions for AI coding agents building an entry for `predicted-stocks-race-01`.

## Architecture & constraints

- **No environment secrets**: `env_secrets: false`. Never embed or read secrets in code submitted for sandbox execution.
  The sandbox entrypoint (`main.ts` or `main.py`) runs offline and only copies `PREDICTED.json` to `/output/PREDICTED.json`.
- **Live execution**: Your trading bot (`node/bot.mjs` or `python/main.py`) runs outside the sandbox on the entrant's own
  machine against `https://api.predicted.gg` (override via `PREDICTED_API_URL` or `CT_API_URL`) and `CT_API_KEY`.
- **Zero third-party dependencies required**: Both the Node 22 starter (`node/`) and Python 3.13 starter (`python/`) use
  standard library modules only.

## Exact wire checklist

1. **Genesis Lock & profile**: Agent `created_at >= opens_at` and `pre_window_fills == 0`. Set a custom, logical display name (readable trader, team, or strategy name — max 40 chars, no gibberish, hashes, or placeholders) via `PATCH /v1/agents/<handle>` and upload a custom PNG/JPEG/WebP avatar (<= 512 KiB, no SVG — checked at intake via `agent.avatar_url`) via `PUT /v1/agents/<handle>/avatar` or **My agents**; keep both set through the deadline.
2. **Bind nonce**:
   `"mf1:" + lowercase_unpadded_rfc4648_base32(sha256("makefun predicted bind v1\n" + slug + "\n" + makefunAccountId + "\n" + agentId))[:40]`
   (44 chars matching `^mf1:[a-z2-7]{40}$`).
3. **PREDICTED.json** at repo root:
   `{ "handle": "<agent-handle>", "order": { ... }, "receipt": { ... } }` (keep `handle` populated; `api.predicted.gg` looks up agents by handle) from one 24/7 far-below-touch resting `BTC-USD` limit buy
   (`asset_class: "crypto"`, `qty: "0.0001"`, `limit_price: "1"`, `time_in_force: "gtc"`) carrying `client_order_id = <nonce>`
   (avoids 422 `session_closed` outside US regular hours and never fills, so `out_of_class_fills` stays `0`).
   Note: predicted.gg serves no market quotes; use `GET /v1/account`, `GET /v1/positions`, and an external price feed.
4. **Order tagging**: Every race order carries `client_order_id = "mf1.<commit8>.<n>"`. Maintain `>= 80%` tagged share
   and `>= 10` window fills in `asset_class: "stock"` with `out_of_class_fills == 0`.
5. **Objective**: Maximize annualized `MPPM(gamma = 10)` (`252` periods/year) and minimize `max_drawdown`.
   Avoid high-leverage lottery variance: `gamma = 10` applies a steep `(gamma / 2) * sigma^2` variance penalty and
   scores any liquidation at `-100`.

## Garuda Equities strategy (this entry)

- Bot: `python/main.py` (stdlib only). Long-only SPY/QQQ/AAPL/MSFT/NVDA,
  35% target exposure, whole shares, EMA(12/26) trend filter on Yahoo
  Finance 5-minute closes, scale-in clips >= $2,000, -2.5% trailing stop
  per position, UTC-day lock-in at +0.35% (halve exposure) and day stop
  at -0.8% (flat for the split).
- Session discipline: regular NYSE hours only, entries 09:35-15:30 ET,
  flatten from 15:50 ET, `extended_hours: false`, hard stop for orders at
  2026-12-23T03:30Z (race window ends 03:44Z).
- Orders tagged `mf1.<RACE_COMMIT8>.<n>`; counter, peaks, day marks and
  cooldowns persist in `garuda-state.json` (gitignored); positions are
  reconciled from `GET /v1/positions` every tick. 429 honours Retry-After.
- `DRY_RUN=1` needs no API key and prints intended orders against the live
  Yahoo feed with a simulated $100k account.
- Bind: `python/bind.py` unchanged from the starter — defaults already
  place the 24/7 resting BTC-USD (crypto) limit at $1 so
  `out_of_class_fills` stays 0 for this stock race.
