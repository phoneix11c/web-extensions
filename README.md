# Web Extensions

A monorepo for my browser extensions. Each extension supports **Chrome** (and other Chromium browsers such as Edge and Brave) and **Firefox** from a single codebase, using Manifest V3.

## Install on Firefox

All three extensions are published on Firefox Add-ons. Open a link in Firefox and click **Add to Firefox**:

| Extension | Install |
|---|---|
| **Popup Shield** | [addons.mozilla.org/firefox/addon/popup-shield](https://addons.mozilla.org/en-US/firefox/addon/popup-shield/) |
| **NoTrace** | [addons.mozilla.org/firefox/addon/no-trace](https://addons.mozilla.org/en-US/firefox/addon/no-trace/) |
| **YTtuner** | [addons.mozilla.org/firefox/addon/yttuner](https://addons.mozilla.org/en-US/firefox/addon/yttuner/) |

## Install on Chrome, Edge and Brave

The Chrome builds aren't on the Chrome Web Store yet, so you install them by hand from a zip. It takes about a minute, and you don't need to unzip anything:

1. Open the [latest release](https://github.com/phoneix11c/web-extensions/releases/latest) and download the zip for the extension you want:
   - `popup-shield-chrome-<version>.zip`
   - `no-trace-chrome-<version>.zip`
   - `yt-tuner-chrome-<version>.zip`
2. Open `chrome://extensions` (`edge://extensions` in Edge, `brave://extensions` in Brave) and turn on **Developer mode** in the top right.
3. **Drag the zip onto the extensions page** (or onto the window) and confirm. The extension is added right away.
4. Optional: click the puzzle-piece icon in the toolbar and pin the extension.

**Updating:** download the new zip and drag it onto `chrome://extensions` again. If Chrome adds a second card instead of replacing the old one, remove the old card.

**Notes**
- Chrome may show a "Disable developer mode extensions" prompt when you restart the browser. Choose to keep them.
- Chrome refuses to install `.crx` files from outside the Web Store, which is why the zip with Developer mode is the way.
- If dragging doesn't work in your browser, unzip the file into a folder you'll keep, click **Load unpacked** and select that folder (the one containing `manifest.json`). Don't delete or move the folder afterwards.
- Popup Shield needs Chrome 121 or newer. NoTrace and YTtuner need Chrome 111 or newer.

To build from source instead, see [Getting started](#getting-started) below.

## Extensions

| Extension | What it does | Chrome | Firefox |
|---|---|:-:|:-:|
| [**Popup Shield**](popup-shield/) | Popup blocker. Stops popups, pop-unders and surprise new tabs, with a per-site allowlist, blocked-popup history and strict mode. No network requests, no tracking. | ✓ | ✓ |
| [**NoTrace**](no-trace/) | Blocks trackers, browser fingerprinting and third-party cookies. Global settings plus per-website overrides. | ✓ | ✓ |
| [**YTtuner**](yt-tuner/) | Restores dislike counts, sets videos per row and font size, hides Shorts, and blocks ads. | ✓ | ✓ |

See each extension's README for features, install steps and how it works.

## Repository layout

```
web-extensions/
├── popup-shield/      Popup Shield (src/, manifests/, tools/, tests)
├── yt-tuner/          YTtuner (src/, chrome/, firefox/, tools/)
├── no-trace/          NoTrace (src/, chrome/, firefox/, tools/), same layout as YTtuner
├── package.json       root scripts that build everything
└── .gitignore
```

Each extension is self-contained, with its own `package.json`, build scripts and version. The two follow slightly different conventions, which is why they keep separate READMEs:

| | Popup Shield | YTtuner |
|---|---|---|
| Shared code | `src/` | `src/` |
| Per-browser files | `manifests/chrome.json`, `manifests/firefox.json` | `chrome/`, `firefox/` (manifest) |
| Build script | `tools/build.js` | `tools/build.mjs` |
| Signing key (git-ignored) | `keys/popup-shield-chrome.pem` | `tools/keys/chrome-key.pem` |
| Tests | unit and end-to-end (`npm test`, `npm run e2e:*`) | none yet |

## Getting started

Requires [Node.js](https://nodejs.org) 22 or newer. There are no npm dependencies to install.

From the repo root:

```
npm run build                    # build every extension
npm run build:popup-shield
npm run build:yt-tuner
npm test                         # Popup Shield unit tests
```

Or run any script inside an extension's folder, for example `cd popup-shield && npm run e2e:firefox`.

Each build writes to that extension's `build/` folder:

```
build/
├── unpacked/chrome/     Load unpacked in chrome://extensions
├── unpacked/firefox/    Load Temporary Add-on in about:debugging
├── *.zip                Store uploads (Chrome Web Store, addons.mozilla.org)
├── *.crx                Signed Chrome package
└── *.xpi                Firefox package (unsigned)
```

### Loading a build

- **Chrome / Edge / Brave:** open `chrome://extensions`, enable **Developer mode**, choose **Load unpacked** and select `build/unpacked/chrome/`. Chrome mostly refuses `.crx` files from outside the Web Store, so this is the reliable route.
- **Firefox:** open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on…** and select `build/unpacked/firefox/manifest.json`. This lasts until Firefox restarts. For a permanent install the `.xpi` must be signed by Mozilla (free, can be unlisted). Popup Shield has an `npm run sign:firefox` script for this.

## Adding a new extension

1. Create a new folder at the repo root, for example `my-extension/`.
2. Give it its own `package.json` (with a `version`), a shared `src/`, per-browser manifests and a build script. Copying either existing extension is a good starting point.
3. Add `build:my-extension` to the root [package.json](package.json) and include it in `build`.
4. Add a row to the table above and write a README in its folder.

## Secrets

Chrome `.crx` signing keys (`*.pem`) fix each extension's ID. They are git-ignored at the root and in each extension. Back them up somewhere safe and never commit them. If a key is lost, the extension gets a new ID and won't update over existing installs.

## License

Popup Shield is released under the [MIT License](popup-shield/LICENSE). YTtuner does not have a license file yet.
