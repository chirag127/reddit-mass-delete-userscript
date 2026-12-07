---
type: Architecture
description: Structure and data flow of reddit-mass-delete.user.js.
tags: [userscript, reddit, architecture]
generated: {by: claude-code, at: 2026-12-07}
sources: [reddit-mass-delete.user.js]
verified: 2026-12-07
---

# Architecture

One IIFE in `reddit-mass-delete.user.js`. No dependencies. Grants `GM_getValue` and `GM_setValue`. Matches `www.reddit.com` and `old.reddit.com`.

## Flow

1. `me()` finds the user from `/api/me.json`, with a DOM link fallback.
2. `listing()` pages `/user/<name>/comments.json` or `submitted.json`, 100 per page, up to `MAX_PAGES = 12`.
3. `inRange()` filters by date. Subreddit filter is applied locally.
4. `paint()` renders the queue table with checkboxes.
5. `dryRun()` logs the plan. `start()` asks `confirm()`, then runs 3 workers.
6. Each worker optionally calls `/api/editusertext` (comments only: `row.type === "comment" && row.self`; `self` is `d.is_self !== false`, always true for comments), then `/api/delete`.
7. `apiRetry()` makes 3 attempts in total (2 retries) on 429 and 5xx, sleeping about 3 s, 6 s, then a useless final 12 s after the last failure (each plus up to 1.5 s jitter). On exhaustion it returns a hard-coded `status: 429`, even for 5xx.
8. Workers sleep 150 to 400 ms between items.

## UI

- `build()` makes the panel `#rdmd-panel` and chip `#rdmd-chip`.
- `drag()`, `collapse()` and CSS `resize: both` handle layout.
- A `MutationObserver` and an 800 ms `routeTick()` re-attach the panel after SPA navigation.
- Keys: `Escape` hides, `Alt+R` or `Alt+Shift+R` toggles. `isTyping()` blocks them in inputs. The listener is registered in capture phase, so `Escape` anywhere on Reddit also hides the panel.
- The panel is built and visible at boot (`build()` in `boot()`), an exception to the collection rule against unsolicited panels.

## Modhash

`modhash()` first reuses `state.uh`, cached by `me()` from `/api/me.json` during Analyse, then tries `window.reddit.modhash`, `window.___r.config.modhash`, then `input[name="uh"]`. The value is sent as `uh` in the JSON body.
