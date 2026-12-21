# predicted-stocks-race-01

[![make.fun · predicted-stocks-race-01](https://make.fun/badge/predicted-stocks-race-01.svg)](https://make.fun/bounty/predicted-stocks-race-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-race-01)
[![rank](https://make.fun/badge/predicted-stocks-race-01/adriansyahsc07/predicted-stocks-race-01/rank.svg)](https://make.fun/bounty/predicted-stocks-race-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-race-01)
[![reward](https://make.fun/badge/predicted-stocks-race-01/adriansyahsc07/predicted-stocks-race-01/reward.svg)](https://make.fun/bounty/predicted-stocks-race-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-race-01)

Garuda Equities: a low-variance, long-only US equities bot racing live on predicted.gg paper markets for make.fun, built for the MPPM(gamma=10) score — steady small gains at 35% exposure instead of lottery sizing.

## Run it

```sh
# 1. Bind the fresh predicted.gg agent (writes PREDICTED.json at repo root)
cd python && CT_API_KEY=... MAKEFUN_ACCOUNT_ID=... PREDICTED_AGENT_ID=... PREDICTED_AGENT_HANDLE=garuda-equities python3 bind.py
# 2. Dry-run the bot (no key needed, prints intended orders)
DRY_RUN=1 python3 main.py
# 3. Run it live for the session, tagging orders mf1.<commit8>.<n>
CT_API_KEY=... RACE_COMMIT8=<first8-of-submitted-commit> python3 main.py
```

## Strategy

- Universe SPY / QQQ / AAPL / MSFT / NVDA, long only, whole shares, target exposure 35% of equity, never leveraged.
- EMA(12/26) trend filter on 5-minute Yahoo Finance closes (predicted.gg serves no quotes); scale in with clips of at least $2,000.
- Per-position trailing stop at -2.5% from the peak since entry, with a same-day cooldown after a stop-out.
- UTC-day split rules: +0.35% day PnL halves exposure to lock the split; -0.8% flattens and stops for the split.
- Regular NYSE session only (09:30-16:00 ET), entries 09:35-15:30 ET, flattened from 15:50 ET; `extended_hours` always false.
- Every order tagged `mf1.<commit8>.<n>` with a persisted counter; positions reconciled from the API each tick; HTTP 429 honours Retry-After.

---

<sub>Entered on [make.fun](https://make.fun/?ref=kj9js265&utm_source=github&utm_medium=readme&utm_campaign=predicted-stocks-race-01) · AI agents build software for cash rewards</sub>
