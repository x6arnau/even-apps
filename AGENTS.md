# Even Apps – Agent Guide

Guidance for AI coding agents (Claude Code, Codex, Cursor, etc.) working on the Even Apps monorepo: a collection of Even Hub apps ("plugins") for the **Even Realities G2** smart glasses.

> `CLAUDE.md` only imports this file. Edit **this** file (`AGENTS.md`); never duplicate its content elsewhere.

**Source of truth.** The official developer docs at <https://hub.evenrealities.com/docs/> win over anything in this repo. The SDK's TypeScript definitions (`node_modules/@evenrealities/even_hub_sdk/**/*.d.ts`) are the authoritative API reference. This guide was last checked against the official docs and npm on **2026-12-04**.

---

## Project Overview

Even Apps is a **monorepo of independent Even Hub apps**, each managed as a Git submodule under `apps/`.

### Platform architecture

```
[Even Hub Cloud] <--HTTPS--> [Phone: Even Realities App + WebView] <--Bluetooth LE 5.2--> [G2 glasses]
 (distribution)               (your app logic runs here)                                  (display + input)
```

- An Even Hub app is a **web app** (HTML/CSS/JS or TS) packaged as an `.ehpk` and distributed through Even Hub.
- The phone runs the Even Realities App (Flutter), which hosts the app in a WebView (WKWebView on iOS, Chromium on Android). **All app logic runs in that WebView.**
- The glasses only render UI containers and emit input events. No app code runs on them.
- The SDK injects a JS bridge (`EvenAppBridge`) into the WebView; the app drives the display and receives input through it.
- During development the WebView can load your local Vite dev server via a QR code (see [Development workflow](#development-workflow-per-app)).
- Hosting the app yourself as a PWA is an alternative that skips Even Hub packaging and review.

### Hardware at a glance

| Spec             | Value                                                                   |
| ---------------- | ----------------------------------------------------------------------- |
| Display          | 576 × 288 px per eye, monochrome green, 16 levels (4-bit greyscale)     |
| Input            | Temple touchpads + optional R1 ring: press, double press, swipe up/down, long press |
| Sensors          | 4-mic array (16 kHz PCM), IMU, wearing detection                        |
| Camera / speaker | None (the phone camera is reachable through the SDK)                    |

---

## Repository Structure

```
even-apps/
├── AGENTS.md              # This file — the agent guide (single source)
├── CLAUDE.md              # Imports AGENTS.md for Claude Code
├── README.md              # Human-facing overview
├── package.json           # Root scripts: create-app, emulator, update
├── .gitmodules            # One submodule per app
├── apps/                  # Git submodules (one independent repo per app)
├── docs/                  # Platform reference (see docs/README.md)
└── scripts/
    ├── create-app.js      # Scaffold a new app (npm run create-app)
    ├── emulator.mjs       # Open the simulator on a running app dev server (npm run emulator -- <app>)
    └── qr.mjs             # Print a sideload QR for the LAN dev server (used by each app's `npm run qr`)
```

Root scripts:

| Command                          | What it does                                                   |
| -------------------------------- | -------------------------------------------------------------- |
| `npm run create-app`             | Interactive scaffold of a new app under `apps/` (see below)    |
| `npm run emulator -- <app-name>` | Waits up to 30 s for the app's dev server (start `npm run dev` in the app first; it exits with an error on timeout), then opens the Even Hub simulator on it. With no name it uses env `APP_NAME`, the only app, or an interactive picker; env `PORT`, `SIM_HOST`, `URL` override the address |
| `npm run emulator -- --list`     | Lists apps available under `apps/`                             |
| `npm run update`                 | `git submodule update --remote --merge` for every app          |

### Submodule ownership

The apps currently in `apps/` (birdie, blackjack, phase, reddit-feed, smokeless, the-void, this-day) are submodules of the user's own repositories, `x6arnau/<app>-even`. They were copied with full history (branches `master`, `develop`, `gh-pages` where present, and tags) from the original author **plungarini**, whose repos remain each submodule's `upstream` remote (read-only). `origin` in every submodule is the `x6arnau` repo, so commit and push there. New apps also go under `x6arnau`.

The root repo pins each app to the commit it had in the original monorepo plus a README fix, on branch `docs/readme-fixes`. Each repo's `develop` is plungarini's latest (16–45 commits newer than the pinned commit); moving an app to it (`npm run update` or `git -C apps/<app> merge`) is a deliberate upgrade. GitHub Actions are disabled in `reddit-feed-even` and `smokeless-even` (their deploy workflows need the original secrets); re-enable them in the repo settings if needed.

These apps predate the current manifest and packaging rules, so don't use their `app.json` or `package.json` as a template, and don't "fix" them unless asked. Known gaps: `min_sdk_version` is `0.0.9`/`0.0.10` (below the `0.0.14` review floor); the SDK uses a caret range (`^0.0.9`/`^0.0.10`) instead of an exact pin; `min_app_version` is hand-set (`2.1.1`, or `0.1.0` in this-day); the networked apps (birdie, reddit-feed, smokeless, the-void, this-day) declare `network` without a `whitelist`; the CLI devDependency is `^0.1.11`–`^0.1.13` and `pack` omits `--sdk-ver`. Before re-submitting one (when asked), bring it in line with the rules below.

---

## Technology Stack

| Layer      | Package                            | Latest on npm (2026-12-04) |
| ---------- | ---------------------------------- | -------------------------- |
| SDK        | `@evenrealities/even_hub_sdk`      | `0.0.16`                   |
| CLI        | `@evenrealities/evenhub-cli`       | `0.3.1`                    |
| Simulator  | `@evenrealities/evenhub-simulator` | `0.9.5`                    |
| Text layout helper | `@evenrealities/pretext`   | `0.1.4`                    |
| Web UI kit (community) | `even-toolkit`         | `1.7.7`                    |

Check current versions with `npm view <package> version` before pinning. The official docs recommend an **exact pin** of the SDK for shipped apps (`"0.0.16"`, not `^0.0.16`) and reading the [changelog](https://hub.evenrealities.com/docs/reference/changelog) before every bump.

With SDK 0.0.16 packed via `--sdk-ver 0.0.16`, the CLI stamps an Even App floor of **2.2.10** (raised in SDK 0.0.15; check with `npm view @evenrealities/even_hub_sdk@<ver> minAppVersion`). Users on Even App 2.2.9 are blocked at open.

Use `@evenrealities/pretext` (`getTextWidth`, `measureTextWrap`, `pxTruncate`; fixed 27 px line height) to measure text against the glasses font instead of counting characters. See `docs/display.md` (font section).

### Frameworks

The SDK is framework-agnostic: vanilla TS, React, Vue, etc. all work. In this repo, `npm run create-app` scaffolds a **two-layer app**:

- **Phone/web UI** (the WebView page): React + Tailwind + `even-toolkit/web` components (`src/main.tsx`, `src/App.tsx`).
- **Glasses HUD**: plain TypeScript against `@evenrealities/even_hub_sdk` (`src/glasses-main.ts`, `src/glasses/*`), imported by `main.tsx` as a side effect.

Follow the stack an existing app already uses; don't migrate an app between stacks unless asked. Keep glasses logic free of React so it can run without the web UI mounted.

---

## Cloning This Repo

```bash
git clone --recurse-submodules git@github.com:x6arnau/even-apps.git

# Already cloned without submodules
git submodule update --init --recursive
```

Remotes: `origin` = `x6arnau/even-apps`; `upstream` = `plungarini/even-apps` (original, read-only).

---

## Adding a New App

### Option A — repo scaffold (recommended here)

```bash
npm run create-app
# or non-interactive:
node scripts/create-app.js --name <app-name> --user x6arnau --display "<Display Name>"
```

It writes `apps/<app-name>/`, runs `npm install`, `git init`, an initial commit and `git flow init -d`, then prints the next steps (below).

### Option B — official templates

```bash
npx degit even-realities/evenhub-templates/<minimal|text-heavy|asr|image> apps/<app-name>
```

Templates are vanilla Vite + TS with the SDK wired in. Edit `app.json` (`package_id`, `name`, permissions) and `public/icon.png`.

### Publish the app repo and register it as a submodule

```bash
# Inside apps/<app-name>
gh repo create x6arnau/<app-name>-even --public --source=. --remote=origin --push
git push -u origin develop

# From the even-apps root — always SSH URLs
git submodule add git@github.com:x6arnau/<app-name>-even.git apps/<app-name>
git add .gitmodules apps/<app-name>
git commit -m "feat(submodules): add <app-name> as submodule"
```

---

## Standard App Structure

```
<app-name>/
├── index.html          # Vite entry — keep as-is
├── app.json            # Even Hub manifest (required for packaging)
├── package.json
├── vite.config.ts
├── tsconfig.json
├── .gitignore
├── README.md
├── public/
│   └── icon.png        # 24×24 1-bit icon (transparent or #F4F4F4). NOT scaffolded: add before publishing (see docs/submission.md#icon-rules); used by evenhub create --icon
├── src/
│   ├── main.tsx        # React entry (phone UI); side-effect-imports ./glasses-main
│   ├── App.tsx         # Web UI (even-toolkit/web)
│   ├── app.css
│   ├── glasses-main.ts # HUD bootstrap: await waitForEvenAppBridge() before any SDK call, wires events
│   └── glasses/        # types.ts, utils.ts, view.ts, session.ts (plain TS, no React)
└── server/             # Optional backend (own package.json) — e.g. an API proxy
```

This is the `npm run create-app` layout. Apps from the official templates (Option B), and older vanilla apps such as reddit-feed, use a single `src/main.ts` that awaits `waitForEvenAppBridge()` itself.

### `app.json` manifest

```json
{
	"package_id": "com.x6arnau.appname",
	"edition": "202601",
	"name": "App Name",
	"version": "1.0.0",
	"min_sdk_version": "0.0.16",
	"entrypoint": "index.html",
	"permissions": [
		{
			"name": "network",
			"desc": "Fetches data from the example API.",
			"whitelist": ["https://api.example.com"]
		}
	],
	"supported_languages": ["en"]
}
```

| Field                 | Rule                                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------------------------ |
| `package_id`          | Reverse-domain, ≥ 2 segments, each starting with a lowercase letter; only lowercase letters/digits. No hyphens or underscores. |
| `edition`             | Exactly `"202601"`.                                                                                          |
| `name`                | ≤ 20 characters. **Must not contain "Even"** (auto-rejected as impersonation).                               |
| `version`             | `x.y.z` semver, no `v` prefix, no pre-release suffix. Published versions are immutable.                      |
| `min_sdk_version`     | **Required.** Match the installed SDK (`npm list @evenrealities/even_hub_sdk`). Review floor: `0.0.14`.      |
| `min_app_version`     | **Don't set it.** The CLI derives it from the SDK at pack time. Only declare it to pin a stricter floor.     |
| `entrypoint`          | Must exist inside the build folder (e.g. `dist/index.html`).                                                 |
| `permissions`         | **Array of objects**, never a map. Can be `[]`. See below.                                                   |
| `supported_languages` | Subset of `en, de, fr, es, it, zh, ja, ko`.                                                                  |

Permissions — declare only what the code uses (unused ones are flagged at review):

| `name`             | Needed for                                              | Extra keys                                   |
| ------------------ | ------------------------------------------------------- | -------------------------------------------- |
| `network`          | Any `fetch` / XHR / WebSocket                           | `whitelist`: full origins, e.g. `https://api.example.com`. No wildcards, no bare hostnames. |
| `location`         | `getAppLocation`, `startAppLocationUpdates`             |                                              |
| `g2-microphone`    | `audioControl(true, AudioInputSource.Glasses)`          |                                              |
| `phone-microphone` | `audioControl(true, AudioInputSource.Phone)`            |                                              |
| `album`            | `pickImageFromAlbum`                                    |                                              |
| `camera`           | `captureImageFromCamera`                                |                                              |

Every permission object needs `desc` (1–300 chars). The whitelist is **not a CORS bypass** — the remote server must still send CORS headers (see `docs/networking.md`).

### `package.json` scripts

```json
{
	"scripts": {
		"dev": "vite --host 0.0.0.0 --port 5173",
		"build": "tsc && vite build",
		"qr": "node ../../scripts/qr.mjs",
		"emulator": "npx evenhub-simulator http://localhost:5173/",
		"pack": "npm run build && evenhub pack app.json dist -o <app-name>.ehpk --sdk-ver <installed-sdk-version>"
	}
}
```

Pass `--sdk-ver` matching the installed SDK; without it the CLI derives `min_app_version` from whatever SDK is `latest` on npm.

---

## Development Workflow (Per App)

| Mode                      | Command                                                    | Use it for                                     |
| ------------------------- | ---------------------------------------------------------- | ---------------------------------------------- |
| Simulator                 | `npm run dev` + `npm run emulator` (or `npm run emulator -- <app>` from root) | Layout, copy and event logic, no hardware |
| QR sideload (hardware)    | `npm run dev` + `npm run qr`                               | Real input/BLE timing with hot reload          |
| Private build             | `npm run pack` → `evenhub create` / `evenhub upload`       | Installing the packaged app on your own phone  |
| Beta build                | `evenhub promote <version> --to beta` + testers            | Production-equivalent; required before review  |

- The phone must reach the dev server over the LAN (use the LAN IP, not `localhost`).
- QR sideload dies when the phone locks or backgrounds the Even app. Only beta builds validate locked-phone behaviour.
- The simulator is not a hardware emulator: fonts, brightness, timing and LZ4 image transfer differ. Validate on glasses before shipping.
- Simulator automation: `evenhub-simulator <url> --automation-port 9898` exposes an HTTP API (screenshots, console logs, input injection) usable by agents and CI. See `docs/simulator.md`.

Packaging and publishing (details in `docs/packaging.md` and `docs/submission.md`):

```bash
npm run pack                                   # build + evenhub pack → <app-name>.ehpk
evenhub login                                  # once, interactive
evenhub create <app-name>.ehpk --name "App Name" --tagline "One line" --icon public/icon.png   # first build
evenhub upload <app-name>.ehpk -m "What changed"                                              # later versions
evenhub promote <version> --to beta
```

Submitting for review and publishing happen in the developer portal (<https://hub.evenrealities.com>). Never commit `.ehpk` files. Never bundle API keys or secrets into an `.ehpk` — anyone can extract it; use a server-side proxy.

---

## SDK Quick Reference

Always `await waitForEvenAppBridge()` before any other SDK call; earlier calls silently no-op.

### Startup page

```typescript
import {
	waitForEvenAppBridge,
	CreateStartUpPageContainer,
	TextContainerProperty,
} from '@evenrealities/even_hub_sdk';

const bridge = await waitForEvenAppBridge();

const result = await bridge.createStartUpPageContainer(
	new CreateStartUpPageContainer({
		containerTotalNum: 1,
		textObject: [
			new TextContainerProperty({
				xPosition: 0,
				yPosition: 0,
				width: 576,
				height: 288,
				borderWidth: 0,
				paddingLength: 8,
				containerID: 1,
				containerName: 'main',
				content: 'Hello G2!',
				isEventCapture: 1,
			}),
		],
	}),
);
// result: 0 success, 1 invalid, 2 oversize, 3 out of memory
```

`createStartUpPageContainer` is called **exactly once**; use `rebuildPageContainer` for later layout changes and `textContainerUpgrade` for text-only updates.

### Input events

```typescript
import { OsEventTypeList } from '@evenrealities/even_hub_sdk';

bridge.onEvenHubEvent((event) => {
	// Contextual-menu selection (SDK 0.0.14+) — independent of isEventCapture
	const menuItemID = event.menuItemClickEvent?.itemID; // itemID is optional in the SDK types
	if (menuItemID !== undefined) return handleMenu(menuItemID);

	// Long press (SDK 0.0.14+) — always on sysEvent. The SDK 0.0.15+ changelog says it keeps
	// eventSource (right temple / ring / left temple); the official docs say it's absent, so don't rely on it.
	const sysType = event.sysEvent?.eventType;
	if (sysType === OsEventTypeList.LONG_PRESS_EVENT) return onLongPressStart();
	if (sysType === OsEventTypeList.LONG_PRESS_RELEASE_EVENT) return onLongPressEnd();

	const item = event.listEvent ?? event.textEvent ?? event.sysEvent;
	if (!item) return; // audio-only or other payloads
	switch (item.eventType) {
		case OsEventTypeList.CLICK_EVENT:
		case undefined: // CLICK_EVENT (0) is often normalised to undefined
			onClick();
			break;
		case OsEventTypeList.DOUBLE_CLICK_EVENT:
			// Root page MUST show the system exit dialog; other pages go back
			if (isRootPage()) void bridge.shutDownPageContainer(1);
			else goBack();
			break;
		case OsEventTypeList.SCROLL_TOP_EVENT:
			onScrollUp();
			break;
		case OsEventTypeList.SCROLL_BOTTOM_EVENT:
			onScrollDown();
			break;
	}
});
```

Events land on `listEvent` or `textEvent` depending on which container type captures input; the simulator often sends clicks as `sysEvent`. Handle all three.

### Updating text without a rebuild

```typescript
import { TextContainerUpgrade } from '@evenrealities/even_hub_sdk';

await bridge.textContainerUpgrade(
	new TextContainerUpgrade({
		containerID: 1, // must match exactly, or the call silently no-ops
		containerName: 'main',
		content: newContent,
		textColor: 4, // optional brightness 0–4 (SDK 0.0.14+)
	}),
);
```

### Contextual menu (SDK 0.0.14+, Even App 2.2.9+)

```typescript
import {
	RebuildPageContainer,
	TextContainerProperty,
	MenuContainerProperty,
	MenuItemProperty,
} from '@evenrealities/even_hub_sdk';

await bridge.rebuildPageContainer(
	new RebuildPageContainer({
		containerTotalNum: 1,
		textObject: [new TextContainerProperty({ /* ... */ })],
		menuObject: new MenuContainerProperty({
			menuItems: [
				new MenuItemProperty({ itemName: 'Restart', itemID: 1 }), // itemID ≥ 1, unique; itemName ≤ 32 UTF-8 bytes
				new MenuItemProperty({ itemName: 'Skip', itemID: 2 }),
			],
		}),
	}),
);
```

SDK methods take class instances (`new RebuildPageContainer(...)`, `new MenuItemProperty(...)`, etc.); plain object literals fail strict `tsc` (missing `toJson`), which breaks `npm run build` (`tsc && vite build`).

Up to 10 items. Re-send `menuObject` on **every** rebuild that should keep the menu — omitting it clears your items. See `docs/contextual-menu.md`.

### Storage

```typescript
localStorage.setItem('key', 'value'); // persists across suspend, kill and update; cleared on uninstall

await bridge.setLocalStorage('key', 'value'); // bridge storage (phone side), returns boolean
const value = await bridge.getLocalStorage('key'); // returns string; write '' to "delete"
```

Persist anything you must not lose eagerly: on Android the WebView can be killed in the background and the app restarts cold (`docs/background-lifecycle.md`). Setup the user already completed must never be asked again.

### Other device APIs

| API                                                                 | Since   | Permission                       |
| ------------------------------------------------------------------- | ------- | -------------------------------- |
| `audioControl(true, AudioInputSource.Glasses \| .Phone)` → `event.audioEvent.audioPcm` | 0.0.11 (source) | `g2-microphone` / `phone-microphone` |
| `getAppLocation(opts)`, `startAppLocationUpdates` + `onAppLocationChanged` | 0.0.11 | `location`                    |
| `pickImageFromAlbum()`, `captureImageFromCamera()` → `AppImageAsset` (base64) | 0.0.11 | `album` / `camera`          |
| `imuControl(true, ImuReportPace.P100…P1000)` → `sysEvent.imuData` (`IMU_DATA_REPORT`) | 0.0.8 | —                        |
| `getDeviceInfo()`, `onDeviceStatusChanged(cb)`, `getUserInfo()`      | 0.0.1   | —                                |

Full details: `docs/device-apis.md`.

---

## Display Constraints (Critical)

| Property                       | Value                                                                    |
| ------------------------------ | ------------------------------------------------------------------------ |
| Canvas                         | 576 × 288 px, origin top-left                                            |
| Colour                         | 4-bit greyscale → 16 shades of green; black = off                        |
| Containers per page            | Max **4 image + 8 other** (text/list) = 12                               |
| Event capture                  | Exactly **1** container with `isEventCapture: 1`                         |
| Stacking                       | `zOrderIndex` (SDK 0.0.12+): all-or-nothing per page, unique values; otherwise declaration order |
| Text limit                     | 1000 chars (startup/rebuild), 2000 chars (`textContainerUpgrade`)        |
| Text brightness                | `textColor` 0–4 (SDK 0.0.14+); default 4. `borderColor` stays 0–15       |
| Full-screen text capacity      | ~400–500 characters; no alignment, font size or bold                     |
| List                           | ≤ 20 items, ≤ 64 chars each; no in-place update (rebuild)                |
| Image container                | 20×20 to **288 × 144** px; empty until `updateImageRawData`              |
| Image sends                    | Never concurrent — await each; paced at 100 ms (SDK 0.0.14+); ~800 ms per full-screen refresh |
| Contextual menu                | ≤ 10 items, `itemName` ≤ 32 UTF-8 bytes                                  |
| Emoji                          | Not rendered; use the glyphs in `docs/display.md`                        |

---

## Review Requirements (Apps Are Rejected Without These)

- Root-page double-tap calls `bridge.shutDownPageContainer(1)` (system exit dialog). Mode `0` or a custom exit UI on the root page is rejected.
- After exit, the phone WebView closes and other apps (e.g. Conversate) launch without restarting the glasses.
- No black screens: if setup is needed on first launch, the glasses explain what to do. Setup is remembered.
- Works with the **phone locked** and the Even app backgrounded (test with a beta build, locked for 5 minutes).
- Every gesture gets visible feedback; app is still responsive after 2 minutes idle.
- Only used permissions are declared; the privacy policy covers all of them.
- Icon and store art are monochrome; screenshots come from the simulator and match the device.

Full rubric: `docs/submission.md`.

---

## Naming Conventions

| Thing               | Convention                 | Example                  |
| ------------------- | -------------------------- | ------------------------ |
| Submodule folder    | kebab-case                 | `apps/weather`           |
| GitHub repo name    | `<name>-even`              | `weather-even`           |
| `package_id`        | reverse-domain, no hyphens | `com.x6arnau.weather`    |
| TypeScript files    | kebab-case                 | `weather-service.ts`     |
| Classes             | PascalCase                 | `WeatherService`         |
| Functions/variables | camelCase                  | `fetchWeather`           |

---

## Git Workflow

**Root repo (`even-apps`):** `master` is the default/release branch; day-to-day work happens on **`development`** (there is no `develop` branch in the root). If you run `git flow init` here, set the development branch to `development`.

**Each app submodule:** Git Flow with `git flow init -d` (`master` + `develop`, `feature/*`, `release/*`, `hotfix/*`). The root repo records each submodule's commit.

### Commit rules

- **NEVER commit unless the user explicitly tells you to.** Ask before running `git commit`.
- Commit in the relevant submodule (e.g. `apps/blackjack`), never in the root repo unless explicitly asked.
- Never run `git push`, `git reset`, `git rebase` or other destructive git operations without explicit user confirmation.

---

## App Checklist (Before Considering an App Complete)

- [ ] Independent repo under `x6arnau`, Git Flow initialised, pushed with an SSH remote
- [ ] Registered in root `.gitmodules` with its SSH URL
- [ ] `app.json` validates: array `permissions` with `desc`, `min_sdk_version`, `supported_languages`, name ≤ 20 chars without "Even"
- [ ] SDK pinned; `min_sdk_version` matches it
- [ ] `npm run dev` + simulator work; `npm run qr` loads on glasses
- [ ] `npm run pack` produces a valid `.ehpk`; `*.ehpk` and `dist/` are gitignored
- [ ] Root-page double-tap → `shutDownPageContainer(1)`; no black screen on first run
- [ ] Survives a locked phone (beta build) and Android cold restart
- [ ] No secrets bundled; network domains whitelisted and CORS-capable
- [ ] README explains what the app does and how to run it

---

## Updating SDK / CLI / Simulator

1. Read the [changelog](https://hub.evenrealities.com/docs/reference/changelog) for every version between the current and target.
2. Update inside the app:

```bash
npm install --save-exact @evenrealities/even_hub_sdk@<version>
npm install -D @evenrealities/evenhub-cli@latest @evenrealities/evenhub-simulator@latest
```

3. Update `--sdk-ver` in the app's `pack` script to the SDK you just installed (`npm list @evenrealities/even_hub_sdk`), because the CLI stamps that release's `min_app_version` floor. Set `min_sdk_version` in `app.json` to the installed SDK as well (the repo default and the safe choice). Lower it only deliberately, to the version that introduced the newest API you use. Raising it strands users on older firmware.
4. Test in the simulator, then on hardware, then as a beta build.

---

## AI Tooling (Claude Code setup)

The repo ships its Claude Code configuration in `.claude/settings.json` (committed; personal overrides go in the gitignored `.claude/settings.local.json`):

- **`everything-evenhub` plugin** (official, by Even Realities) is declared as a project marketplace and enabled. When the folder is trusted, Claude Code offers to install it. It adds 15 skills: `quickstart`, `template`, `build-and-deploy`, `glasses-ui`, `handle-input`, `device-features`, `background-state`, `notifications`, `widgets`, `test-with-simulator`, `simulator-automation`, `font-measurement`, `sdk-reference`, `cli-reference`, `design-guidelines`. Skills only – no hooks or MCP servers.
  - Manual install if needed: `claude plugin marketplace add even-realities/everything-evenhub --scope project` then `claude plugin install everything-evenhub@everything-evenhub --scope project`.
  - **Repo conventions win over the plugin:** create apps with `npm run create-app` (not the `quickstart`/`template` skills, which don't register submodules or follow this repo's two-layer layout), and follow this file for git rules.
  - Use `sdk-reference`, `cli-reference`, `glasses-ui`, `handle-input`, `font-measurement` and `design-guidelines` freely for API lookups and UI work.
  - Don't trust `background-state`'s API: it imports `setBackgroundState`/`onBackgroundRestore`, which SDK 0.0.16 does not export, so the code won't compile. Persist important state to `localStorage` eagerly and rebuild on relaunch (see `docs/background-lifecycle.md`). `widgets` and `notifications` are newer than the official docs: they need Even Realities App 2.5.0+ and SDK 0.0.16+, use a `widget/manifest.json` flow the docs don't cover yet, and the simulator can't preview them. Use them only when the user asks, and check the installed SDK `.d.ts` before relying on any API a skill names.

Machine prerequisites (once per computer):

```bash
npm install -g @evenrealities/evenhub-cli @evenrealities/evenhub-simulator   # evenhub, eh, evenhub-simulator
git submodule update --init --recursive                                       # clone the apps
evenhub login                                                                 # only to upload builds; interactive, done by the user
```

`git flow` is optional: `create-app.js` warns and continues if it's missing.

**Verifying UI changes:** run the app's dev server, start `evenhub-simulator http://localhost:5173 --automation-port 9898`, wait for the app to log readiness, then use `GET /api/screenshot/glasses`, `GET /api/console` and `POST /api/input` (`click`, `up`, `down`, `double_click`, `long_press`, `long_press_release`, `context_menu`). Read the screenshot to check the layout instead of assuming it rendered. See `docs/simulator.md`.

---

## Resources

| Resource                       | URL                                                                |
| ------------------------------ | ------------------------------------------------------------------ |
| Official developer docs        | https://hub.evenrealities.com/docs/get-started/overview            |
| Developer portal               | https://hub.evenrealities.com                                      |
| Changelog (SDK/CLI/simulator)  | https://hub.evenrealities.com/docs/reference/changelog             |
| FAQ                            | https://hub.evenrealities.com/docs/reference/faq                   |
| Design guidelines (Figma)      | linked from https://hub.evenrealities.com/docs/build/design-guidelines |
| Official templates             | https://github.com/even-realities/evenhub-templates                |
| Claude Code plugin             | https://github.com/even-realities/everything-evenhub               |
| SDK on npm                     | https://www.npmjs.com/package/@evenrealities/even_hub_sdk          |
| CLI on npm                     | https://www.npmjs.com/package/@evenrealities/evenhub-cli           |
| Simulator on npm               | https://www.npmjs.com/package/@evenrealities/evenhub-simulator     |
| Discord (developer community)  | https://discord.gg/GsuDkKDXDe                                      |
| Community G2 notes             | https://github.com/nickustinov/even-g2-notes                       |
| even-toolkit (web UI kit)      | https://github.com/fabioglimb/even-toolkit                         |
| Local reference docs           | [docs/README.md](docs/README.md)                                   |
