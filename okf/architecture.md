---
type: Architecture
description: Structure and data flow of the single-file Instagram story viewer userscript.
tags: [userscript, instagram, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One IIFE in `ig-story-viewer.user.js`. No dependencies. `@grant none`, `@run-at document-idle`, matches `https://www.instagram.com/*`.

## Flow

1. `resolve(username)` calls `/api/v1/users/web_profile_info/` to get the user pk.
2. `fetchStories(userId)` calls `/api/v1/feed/reels_media/?reel_ids=<pk>`. It falls back to `/api/v1/feed/reels_tray/`.
3. `open(username)` stores the user and items in `state`, then `buildTray()` draws thumbnails.
4. `show(i)` renders one item in the overlay (`#igsv-overlay`). `close()` hides it.
5. `download(i)` and `downloadAll()` use `save(url, name)`: blob fetch first, new tab fallback.
6. `markSeen(item)` posts to `/api/v1/media/seen/` only when the checkbox is on.

## Helpers

- `api(path, opts)` adds `x-ig-app-id`, `x-csrftoken` (from cookie) and `x-requested-with`.
- `h(tag, attrs, ...kids)` builds DOM nodes.
- `isTyping()` blocks global keys while an input has focus.
- `routeTick()` builds the panel if missing and pre-fills the username from profile or `/stories/` URLs.
- `drag()` and `collapse()` handle the panel header.

## UI ids

`#igsv-panel`, `#igsv-chip`, `#igsv-overlay`, `#igsv-user`, `#igsv-log`, `.igsv-thumb`.
