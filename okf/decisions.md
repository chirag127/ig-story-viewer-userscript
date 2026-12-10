---
type: Reference
description: Design decisions evident in the ig-story-viewer code and AGENTS.md.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- API first. The script uses Instagram web API endpoints, not DOM scraping.
- `@grant none`. Nothing is persisted; mark seen resets on reload.
- Empty `reels_media` is a normal result (private, expired, or region).
- Blob download first, `window.open` fallback, since CDN CORS is not assured.
- Mark seen is opt-in, so viewing stays invisible by default.
- Keys never fire while typing (`isTyping()`).
- One script file only: `ig-story-viewer.user.js`. It is the `@downloadURL` and `@updateURL` target and the catalog install link. The byte-identical copy `ig-story-viewer-userscript.user.js` was removed on 2026-12-10.
