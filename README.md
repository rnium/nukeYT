# NukeYT

A Firefox extension that can block YouTube Shorts, watch-page recommendations, or nuke YouTube entirely — with a PIN-protected popup UI so the settings can't be casually undone.

## Features

- **Nuke YouTube** — replaces the entire YouTube page with a clean "YouTube is Nuked" screen
- **Nuke Shorts** — hides all Shorts thumbnails, shelf sections, sidebar links, and redirects away from `/shorts/` URLs
- **Nuke Recommendations** — hides the watch-page sidebar, end-screen suggestions, and autoplay overlays
- **Popup UI** — click the extension icon to toggle each feature on or off
- **PIN protection** — turning a feature *off* requires a 6-digit PIN; turning it back *on* is always free
- **Change PIN** — update your PIN at any time from the popup (requires the current PIN first)
- **Forgot PIN** — start a 1-hour reset from the PIN screen; your blocks stay on until the PIN is cleared
- **Live updates** — changes in the popup take effect on any open YouTube tab instantly, no refresh needed

## Install (Firefox 140+)

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…**.
3. Select `manifest.json` in this folder.

Temporary add-ons are removed when Firefox restarts. For a permanent install, sign the extension through [addons.mozilla.org](https://addons.mozilla.org/developers/) (an unlisted listing is enough).

If the extension does nothing on YouTube, check `about:addons` → NukeYT → **Permissions** and make sure access to `www.youtube.com` is allowed.

## How to Use

### Toggles

Open the popup by clicking the extension icon in the toolbar. Three toggle switches are shown:

| Toggle | What it does |
|---|---|
| Nuke YouTube | Replaces YouTube entirely with a "nuked" page |
| Nuke Shorts | Hides Shorts thumbnails, shelves, nav links, `/shorts/` redirects |
| Nuke Recommendations | Hides watch-page sidebar, end-screen cards, autoplay overlays |

Nuke Shorts and Nuke Recommendations are **on by default**. Nuke YouTube is **off by default**.

### PIN setup

Turning a toggle **off** for the first time will prompt you to create a 6-digit PIN before the change is applied. After a PIN is set:

- **Turning off** any feature → enter your PIN on the numpad
- **Turning on** any feature → no PIN needed
- **Changing your PIN** → click *Change PIN*, verify your current PIN, then enter and confirm the new one
- **Forgot your PIN** → click *Forgot PIN?* on the PIN screen and start the 1-hour reset. Your blocks stay on while it runs; when it ends the PIN is removed and you can set a new one. Entering the correct PIN or clicking *Cancel reset* stops it.

The PIN is never stored in plain text — it is hashed with **SHA-256** (Web Crypto API) before being saved to `chrome.storage.local`.

## File Structure

```
nukeshorts/
├── manifest.json      # Extension manifest (MV3, Gecko settings)
├── content.js         # Injected into YouTube; manages blocking CSS + DOM enforcement
├── popup.html         # Popup UI markup
├── popup.css          # Popup styles (shadcn-style dark, black & white)
├── popup.js           # Popup logic: toggles, PIN state machine, storage sync
└── icon*.png          # Extension icons (16, 32, 48, 128 px)
```

## Technical Notes

- **Dynamic CSS injection** — `content.js` creates a `<style>` element synchronously at `document_start` and updates its content based on stored settings. This means blocking is active before any page content paints, with no flash of unblocked content.
- **Nuke YouTube overlay** — when enabled, a full-page overlay replaces all YouTube content with a clean "YouTube is Nuked" message.
- **SPA navigation** — a `MutationObserver` watches for DOM changes and re-enforces rules after YouTube's client-side navigation.
- **Periodic sweep** — a `setInterval` runs every 1.5 s as a safety net for lazily-loaded content.
- **Storage** — settings (`ytBlocked`, `shortsBlocked`, `recsBlocked`, `pinHash`, `pinResetAt`) are persisted in `chrome.storage.local`. The content script listens via `chrome.storage.onChanged` for instant cross-tab updates.
- **Permissions used** — `storage`, `host_permissions: https://www.youtube.com/*`
- **Firefox specifics** — the manifest declares a Gecko add-on ID, a minimum Firefox version of 140, and that no user data is collected. Firefox supports the `chrome.*` callback APIs, so the scripts match the Chrome build.

## Caveats

YouTube periodically changes its internal component names. If blocking stops working, the CSS selectors and custom-element names in `content.js` may need updating.