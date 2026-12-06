# DODEPER WRAPPED 2026 — integration draft

This is a static public demo, not a production deployment. Every profile in wrapped.html is fictional. No production secrets, database access or actual player records belong in this repository.

## Proposed read-only API
GET /api/wrapped/2026/me — authenticate Telegram initData on the server, determine user ID from the verified session, use only that user's data. Never trust a client-supplied user ID. Return a release flag and a stable snapshot timestamp. No global users_db.json load per request.

Example data shape (all illustrative):
```json
{"demo":false,"nick":"player","registered":"2025-08-12T00:00:00+03:00","asOf":"2026-12-31T23:59:59+03:00","year":{"messages":null,"chat":null,"jobs":null,"cryptoTrades":null,"stockTrades":null,"businessActions":null,"itemsBought":null,"referrals":null,"gameResult":null},"snapshot":{"balance":"15847000000000","items":null,"homes":null,"businesses":null}}
```

## Source and coverage
- registration date and current inventory/balance are snapshots, not annual acquisition or activity.
- Annual scope: [2026-01-01 00:00 MSK, 2027-01-01 00:00 MSK), truncated at the official snapshot if earlier. Final snapshot date is not decided.
- In the November RubyHost import branch, legacy /2026 combines casino_stats lifetime totals with _2026 counters. Do not copy its output as the annual API. Verify year counters' start date, persistence and completeness. The tracker itself lacks calendar-year checks.
- Verify message counts by year, avoid duplicate increments, never expose private chat names on public shared cards without consent.
- Crypto and stocks: inspect actual trade records and timestamps; count settled distinct operations only. Never infer activity from portfolio size or current balance. If records do not cover the period, return null or an explicitly qualified coverage range. Do not infer investment profit from turnover. These are in-game assets only.
- Game result: reconcile stake and settlement, refunds and duplicates. Legacy win/loss sums may be gross payouts or include stakes before settlement. Omit result if unreconstructable.
- Work, referrals, inventory acquisitions and business activity: derive from dated records if available; otherwise omit annual claims.
- Money: return exact decimal integer strings; use PostgreSQL numeric with integer scale where required and JS BigInt. Never use float or Number for currency.
- Null means unavailable, not zero. Skip unsupported stories. A verified zero may be displayed as zero when useful.
- Player type thresholds in the demo are illustrative, not production ranking. Tune against validated coverage, use a neutral fallback for sparse data; no spending or wagering incentives.
- All shared cards should be opt-in and allow hiding private balances. Current demo exports fictional data only.

Production integration is intentionally deferred. Existing bot and PostgreSQL migration were not modified.
