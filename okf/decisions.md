---
type: Reference
description: Design decisions visible in the reddit-mass-delete code.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- API only. No DOM clicking. Calls go through `fetch` with `credentials: "include"`.
- Dry run before run. Button order is Analyse, Dry run, Run.
- Every run is sliced to the cap (default 100). Never all by default.
- Overwrite applies to comments only (`row.type === "comment"`). A failed edit is logged and the delete still runs.
- `MAX_PAGES = 12` matches Reddit's roughly 1000-item listing limit. Narrow dates instead of raising it.
- Three concurrent workers with jitter keep rate-limit pressure low.
- Settings only in GM storage. No other persistence.
