> Maintained in [chirag127/reddit-mass-delete-userscript](https://github.com/chirag127/reddit-mass-delete-userscript). [Install](https://raw.githubusercontent.com/chirag127/reddit-mass-delete-userscript/main/reddit-mass-delete.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# Reddit: Mass Delete

Finds your own comments and posts inside a subreddit and date range, shows a dry-run plan, then deletes them — or overwrites the text first — through Reddit's `/api/delete`.

> Part of the [userscripts collection](https://github.com/chirag127/userscripts). Source of truth is this repository, chirag127/reddit-mass-delete-userscript.

## ✨ What it does

- 📚 Pages `/user/<you>/comments.json` and `/submitted.json`, filters by **subreddit** and **date range** locally.
- 🧾 Queue table with type, subreddit, date and text snippet; per-row checkboxes plus all/none.
- 🧪 **Dry run first**, then one `confirm()`.
- 🧽 **Delete** or **overwrite-then-delete** (comments get the configured text, default `[removed]`, before delete; posts are deleted directly).
- 🔁 **Per-request retry** on HTTP 429/5xx: 3 attempts total (2 retries), back-off about 3 s then 6 s plus up to 1.5 s jitter, with a timestamped log. After the last failed attempt it waits once more (about 12 s) and returns status 429 even if the real error was a 5xx.
- ⚡ 3 concurrent workers, 150–400 ms jitter, pause/stop, progress bar.
- 🖤 Draggable, resizable, collapsible dashboard with persisted settings.

## 📦 Install

Read the [userscript install guide](https://github.com/chirag127/userscript-install-guide) once, then:

**[Install reddit-mass-delete.user.js](https://raw.githubusercontent.com/chirag127/reddit-mass-delete-userscript/main/reddit-mass-delete.user.js)**

## 🕹️ Usage

1. Open reddit.com signed in. The panel opens bottom-right on every page load; `Alt+R` (or `Alt+Shift+R`) toggles it; `Escape` hides it and shows a small chip. The key listener runs in capture phase, so `Escape` anywhere on Reddit (outside text fields) also hides the panel.
2. Fill **Subreddit** (blank = all), **From**/**To**, **Kind**, **Mode** and **Cap**, then **Save**.
3. **Analyse** to build the queue. **Dry run** to read the plan.
4. **Run**, then confirm. Pause and Stop stay live.

## ⚠️ Limits

- **Known exception:** the panel shows on page load, not only on explicit user action. This breaks the collection rule against unsolicited panels and is not yet fixed in code.

- Reddit listings stop at roughly **1000 items per listing**. Each listing also stops after `MAX_PAGES = 12` pages. Narrow the date range for full history. The log warns only when the combined, filtered result has 1000 or more items. With a subreddit or date filter, a listing can stop at 12 pages with far fewer matches and no warning. With Kind=both, the warning can appear even when neither listing was cut short.
- Overwrite only touches **comments** in the current code (guard `row.type === "comment" && row.self`; comments have no `is_self`, so `self` is always true for them). Posts are deleted directly.
- Deletes cannot be undone. Deleted items are gone from the profile but may remain in Reddit's backend. The cap only limits blast radius.
- The listing is `.json` on `www.reddit.com`; `old.reddit.com` is matched too, but the modhash source differs. Reload if the log says "no modhash".
- Edited-then-deleted comments can still be recovered by third-party archives. Overwriting is best-effort, not a guarantee.

## 🚨 Risk note

Destructive: this deletes **your real content**. Always dry-run first and start with a small cap (10–25). Overwrite-then-delete doubles the request count and therefore the rate-limit pressure.

## Test

```bash
node --check reddit-mass-delete.user.js
```

This checks syntax only. There is no package.json and no automated test suite. Live checks need a signed-in Reddit tab (see `AGENTS.md`).

## Configuration

Settings persist in GM storage under `rdmd.sub`, `rdmd.from`, `rdmd.to`, `rdmd.kind`, `rdmd.mode`, `rdmd.text` and `rdmd.cap` (default 100). Constants in the script: `PAGE = 100`, `CONCURRENCY = 3`, `MAX_PAGES = 12`.

## Project layout

| File | Purpose |
|------|---------|
| `reddit-mass-delete.user.js` | The script. Edit this. |
| `reddit-mass-delete-userscript.user.js` | Byte-identical copy of the script. [GUESS] kept for old install links. |
| `AGENTS.md` | Agent and maintainer rules. |
| `okf/` | Knowledge bundle. |

## 🧠 Docs

See the [migration documentation](https://github.com/chirag127/userscripts/blob/main/docs/migration.md) for source provenance, installation migration, and verification commands.

## 📄 License

[MIT](LICENSE) © 2026 chirag127
