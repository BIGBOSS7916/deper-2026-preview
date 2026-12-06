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


## v0.3 avatar and audio
- Public demo contains only nine explicitly selected original PNG art assets from the DODEPER RubyHost import branch, with original bytes/paths/blob SHAs recorded in wrapped-avatar.js. All outfits and profiles are fictional. Placement follows the legacy 2846×1600 canvas, anchors and item offsets; this browser preview is not a replacement for the production renderer.
- For real users use the authenticated server-side render_user_avatar_image(..., transparent_background=True, output_path=..., write_cache_state=False, use_existing_cache=False) or a detached snapshot render with verified equipment. Cache by avatar/equipment revision, with controlled resource use and no writes to the live user profile; return a transparent PNG through an authenticated same-origin endpoint. Normalize to the original 2846×1600 coordinate system before using the demo crop (870,0,1110,1600). An adapter can validate and fetch that PNG into avatarRender.dataUri for display and export. Never send player data or equipment into this public demo.
- The demo includes an original procedural 100 BPM, 19.2-second instrumental WAV loop (24 kHz mono PCM); no sampled or third-party music. Playback starts from the explicit start button, can be muted, and pauses when the viewer closes or the page is hidden. Native iOS/Telegram playback and real PNG export still require device verification.
- Autoplay is optional and disabled by default for reduced-motion preference. Slide timing is independent of audio playback; CSS entrance/loop animations are not beat-perfect synchronization. A pause control, swipe, tap and manual navigation are supported.


## v0.4 motion and music revision
- Removed the procedural soundtrack from the active demo and repository tree. No default music until an approved track with suitable rights is supplied. Optional device-local audio picker (50 MB max) uses an object URL; the chosen file is never uploaded. Sound button appears only with a selected track.
- Cover redesign with original demo avatar, collapsed demo controls, 15 scene backgrounds, 9 composition layouts, separate entrance animations and two-layer CSS background crossfades.
- Reduced-motion disables transitions and looping CSS animations; autoplay initially off for that preference. No beat synchronization or live-device visual verification claimed.
- Existing yearly data contracts and production isolation unchanged.


## v0.7 performance and audio continuity
- Five existing user-supplied edited tracks remain unchanged on disk. Web Audio fetches and caches clips, decodes each once, uses a 1.15 s equal-power gain crossfade independent of rendering frames, and keeps the same cue playing across adjacent slides. Old audio is retained while the incoming buffer loads. Stale requests and retiring voices are bounded. Loop edges are overlap-mixed to avoid a hard stop when lingering on a slide; this is crossfade, not beat matching.
- Avatars are composited once per demo outfit into a 666×960 transparent image during idle work. Existing original layers remain for share export and fallback. Story SVG nodes and progress buttons are reused. Background and entrance animations no longer force layout using offsetWidth. Calendar, tile and window lighting animate opacity; duplicate nested SVG shadows are eliminated. All 15 scene types and nine entrance variants remain.
- Logic simulation covers all 8 profiles / 72 slides, five decoded cues, rapid swipe cancellation, same-track continuity, and mute/resume. Actual frame pacing and audio mixing on iOS Safari / Telegram remain device checks.
