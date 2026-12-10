---
type: Playbook
description: Local commands for checking the userscript.
tags: [commands, verification]
generated: {by: claude-code, at: 2026-12-07}
sources: [reddit-mass-delete.user.js]
verified: 2026-12-10
---

# Commands

There is no package.json, build or test runner.

## Syntax check

```bash
node --check reddit-mass-delete.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07.

## Live check

Needs a signed-in Reddit tab and an installed script. See the sctl steps in `AGENTS.md`. A healthy small run logs `FINISHED — 3/3 removed`. Not run here; it deletes real content.
