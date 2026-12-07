---
type: Architecture
description: Structure and data flow of reddit-mass-delete.user.js.
tags: [userscript, reddit, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `reddit-mass-delete.user.js`. No dependencies. Grants `GM_getValue` and `GM_setValue`. Matches `www.reddit.com` and `old.reddit.com`.

## Flow

1. `me()` finds the user from `/api/me.json`, with a DOM link fallback.
2. `listing()` pages `/user/<name>/comments.json` or `submitted.json`, 100 per page, up to `MAX_PAGES = 12`.
3. `inRange()` filters by date. Subreddit filter is applied locally.
4. `paint()` renders the queue table with checkboxes.
5. `dryRun()` logs the plan. `start()` asks `confirm()`, then runs 3 workers.
6. Each worker optionally calls `/api/editusertext` (comments only), then `/api/delete`.
7. `apiRetry()` retries 429 and 5xx three times with 3 s, 6 s, 12 s plus up to 1.5 s jitter.
8. Workers sleep 150 to 400 ms between items.

## UI

- `build()` makes the panel `#rdmd-panel` and chip `#rdmd-chip`.
- `drag()`, `collapse()` and CSS `resize: both` handle layout.
- A `MutationObserver` and an 800 ms `routeTick()` re-attach the panel after SPA navigation.
- Keys: `Escape` hides, `Alt+R` toggles. `isTyping()` blocks both in inputs.

## Modhash

`modhash()` tries `/api/me.json` data, `window.reddit.modhash`, `window.___r.config.modhash`, then `input[name="uh"]`. The value is sent as `uh` in the JSON body.
