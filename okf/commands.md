---
type: Reference
description: Local commands for checking the userscript, with healthy output.
tags: [userscript, commands, verification]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package.json and no test suite.

## Syntax check

```bash
node --check ig-story-viewer.user.js && echo SYNTAX_OK
```

Healthy output (verified 2026-12-07):

```text
SYNTAX_OK
```

`node --check` prints nothing on success. It does not test live behavior.

## Copy check

```bash
diff -q ig-story-viewer.user.js ig-story-viewer-userscript.user.js
```

Healthy output: nothing (files identical, verified 2026-12-07).

## Live check

The `sctl` steps in `AGENTS.md` need a signed-in browser. They were not run here.
