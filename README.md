> Maintained in [chirag127/ig-story-viewer-userscript](https://github.com/chirag127/ig-story-viewer-userscript). [Install](https://raw.githubusercontent.com/chirag127/ig-story-viewer-userscript/main/ig-story-viewer.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# Instagram: Story Viewer

Watch **any public profile's story without following it**. A single-file userscript that resolves the account through Instagram's own web API, pulls the active reel, and plays it in a tray with keyboard navigation and one-click downloads.

> Part of the [userscripts collection](https://github.com/chirag127?tab=repositories&q=userscript). Maintained in the central userscripts repository.

## ✨ What it does

- 🔎 **Username → user id** via `/api/v1/users/web_profile_info/` — no DOM hunting.
- 🎞️ **Reel by API** via `/api/v1/feed/reels_media/?reel_ids=…`; falls back to the reel tray.
- 🖼️ **Tray of items** with timestamps, image and video badges.
- ⌨️ **Keyboard nav**: `←`/`J` previous, `→`/`K`/`Space` next, `D` download, `Esc` close.
- ⬇️ **Per-item and download-all**, blob-first with a new-tab fallback.
- 👁️ Optional best-effort **mark-as-seen**.
- 🖤 Draggable, collapsible dashboard; opens itself on `/stories/<user>/…` URLs.

## 📦 Install

Read the [userscript install guide](https://github.com/chirag127/userscript-install-guide) once, then:

**[Install ig-story-viewer.user.js](https://raw.githubusercontent.com/chirag127/ig-story-viewer-userscript/main/ig-story-viewer.user.js)**

You must be signed in to Instagram in the same browser — the story endpoints are session-bound even for public accounts.

## 🕹️ Usage

1. Open any Instagram page. The panel is bottom-right; `Alt+Shift+S` toggles it.
2. Type `@username` and press **Load** (a profile or `/stories/` URL pre-fills the field).
3. Press **Play**, or click a tray thumbnail.
4. Navigate with the arrow keys; `D` saves the current item; **Download all** walks the reel.

## Configuration

There is no settings page and nothing is stored (`@grant none`). The only option is the **mark seen** checkbox in the panel. It is off by default and resets on page reload.

## Test

```bash
node --check ig-story-viewer.user.js
```

This checks syntax only. Live behavior needs a signed-in Instagram session (see `AGENTS.md`).

## Project layout

| File | Purpose |
|------|---------|
| `ig-story-viewer.user.js` | The userscript. Edit this one. |
| `ig-story-viewer-userscript.user.js` | Byte-identical copy of the script. [GUESS] kept for the repo-named install path. |
| `AGENTS.md` | Agent rules and endpoint notes. |
| `okf/` | OKF knowledge bundle. |

## ⚠️ Limits

- **Public accounts only.** Private accounts need an approved follow, and Instagram may still return an empty reel.
- Stories expire after 24 h; a profile with no active story returns nothing.
- Videos are MP4 with separate audio-less and audio tracks in some cases; the script saves the first `video_versions` entry, which is the playable one.
- Item order is the server order (oldest → newest); it is not sorted.
- Blob downloads depend on CDN CORS; when blocked the file opens in a tab.

## 🚨 Risk note

Read-only against stories. The optional **mark seen** ping writes a view to your account — turn it off if you want to stay invisible. No follows are created.

## 🧠 Docs

See the [migration documentation](../../docs/migration.md) for source provenance, installation migration, and verification commands.

## 📄 License

[MIT](LICENSE) © 2026 chirag127
