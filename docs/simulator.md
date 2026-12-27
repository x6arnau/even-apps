# Simulator

The official Even Hub Simulator (`@evenrealities/evenhub-simulator`, 0.9.5 on npm as of 2026-12-27) previews glasses layouts and exercises app logic on your computer. It runs on macOS, Linux and Windows.

It is **not a hardware emulator**: fonts, greyscale/brightness levels, list scroll positioning, BLE timing and abnormal-condition handling differ from the glasses. Use it for layout, copy and event logic; confirm anything visual or timing-sensitive on real hardware.

## Install and run

```bash
npm install -g @evenrealities/evenhub-simulator   # or per app as a devDependency
evenhub-simulator --version

# Terminal 1 – the app's dev server
npm run dev
# Terminal 2 – simulator pointed at it
evenhub-simulator http://localhost:5173
```

In this repo:

| Command | Where | What it does |
|---|---|---|
| `npm run emulator` | inside `apps/<app>` | `npx evenhub-simulator http://localhost:5173/` |
| `npm run emulator -- [app]` | repo root | Polls the app's dev server (default `http://127.0.0.1:5173/`) for up to 30 s, then opens the simulator. It does not start the dev server: run `npm run dev` first, or it exits with "Timed out waiting for …". With no app name it uses env `APP_NAME`, else the only app, else an interactive picker. `--list` lists apps; env `APP_NAME`, `PORT`, `SIM_HOST`, `URL`. Warns to start a backend yourself only if the app has `server/package.json` (no current app does; birdie, reddit-feed, routex and this-day start theirs from `npm run dev`) |

Both `npm run emulator` forms run `npx evenhub-simulator` inside the app folder, so they use the simulator version pinned in that app's devDependencies, not a global install (the global binary is only used when the app's dependencies are not installed). Routex and Twenty One resolve 0.9.5. Six inherited apps declare `^0.7.2`/`^0.7.3`, and reddit-feed pins `^0.6.2`; those ranges can never resolve to 0.8 or 0.9, so `npm update` won't move them. With those pins you don't get `zOrderIndex` stacking (0.8.0+), `textColor` levels, the contextual menu or long press (0.9.0+), or the `long_press`/`long_press_release`/`context_menu` automation actions (0.9.0/0.9.1+); reddit-feed also lacks the automation API itself (0.7.1+). To get these features, run `npm install -D @evenrealities/evenhub-simulator@^0.9.5` inside the app (this changes the submodule; don't do it unasked), or run the global binary directly: `evenhub-simulator http://localhost:5173/`. Apps created with `scripts/create-app.js` already pin `^0.9.5`.

## Options

| Option | Description |
|---|---|
| `-c, --config <path>` | Config file (`--print-config-path` shows the default location) |
| `-g, --glow` / `--no-glow` | Glow effect on the glasses display |
| `-b, --bounce <type>` | Bounce animation: `default` or `spring` |
| `--automation-port <port>` | Start the HTTP automation API (see below) |
| `--list-audio-input-devices`, `--aid <device>`, `--no-aid` | Choose the audio input device |
| `--completions <shell>` | Shell completions (bash, elvish, fish, powershell, zsh) |

## Debugging

- `RUST_LOG=debug evenhub-simulator <url>` logs every call the simulator receives from your app. A call missing from this log never crossed the bridge.
- Right-click the simulator's webview → **Inspect Element** for the web inspector (console, DOM, network, breakpoints).
- The screenshot button saves an RGBA PNG of the glasses display to the current directory. Use these for store screenshots (reviewers require screenshots that match the device).

## What it simulates

- Inputs in the window: up, down, click, double click, long press (hold the control or use its keyboard shortcut).
- Text brightness (`textColor` 0–4, 0.9.0+), `zOrderIndex` stacking (0.8.0+), the contextual menu (0.9.0+), long press (0.9.0+).
- Audio events: 16 kHz S16LE PCM, 100 ms (3 200 bytes) per event.

## Caveats

- Display rendering is not pixel-perfect (font, greyscale, brightness levels are not photometrically matched).
- Does not decompress LZ4 image payloads (SDK 0.0.12+): validate image transfer on hardware.
- Image processing is faster than hardware and doesn't enforce on-device size limits.
- No device/user status events (profiles are hardcoded); `eventSource` is fixed.
- Clicks arrive as `sysEvent`, while hardware sends `textEvent`/`listEvent`.
- A rebuild under an open contextual menu doesn't dismiss the overlay (hardware may differ).
- No permissions, no background lifecycle: it cannot replace beta testing.

The simulator previews the plugin. Use the Even Realities App for [Widget preview](https://hub.evenrealities.com/docs/build/widgets) and an installed build for notifications.

## Automation API (0.7.1+)

```bash
evenhub-simulator http://localhost:5173 --automation-port 9898
curl http://127.0.0.1:9898/api/ping   # → pong
```

| Endpoint | Purpose |
|---|---|
| `GET /api/ping` | Health check |
| `GET /api/screenshot/glasses` | 576×288 **RGBA** PNG of the framebuffer. Lit pixel = alpha > 0 (RGB is always pure green); brightness levels are alpha values |
| `GET /api/screenshot/webview` | PNG of the phone-side webview |
| `GET /api/console[?since_id=N]` | `{ entries, total }`: console output, uncaught errors, unhandled rejections, failed fetches |
| `DELETE /api/console` | Clear the buffer (read boot logs first – they're emitted once) |
| `POST /api/input` | `{"action": "up" \| "down" \| "click" \| "double_click" \| "long_press" \| "long_press_release" \| "context_menu"}` |

Preserve the original RGBA bytes for transparent documentation images. RGB-only viewers can show a solid green rectangle. For inspection, composite a separate preview over black. See [simulator screenshots](https://hub.evenrealities.com/docs/test/simulator).

Tips for scripts and agents:

- Input is silently dropped until the first event-capturing container exists. Wait for a readiness log line (≥ ~4 s after launch) instead of sleeping blindly.
- `context_menu` toggles the menu; then `up`/`down` move focus and `click` fires `menuItemClickEvent`.
- Always send `long_press` and `long_press_release` as a pair.
- Assert on the framebuffer (lit-pixel counts) rather than on timing.
- `POST /api/input` accepts only the seven actions above; anything else returns HTTP 400 with the accepted list in the body.
- Poll the console incrementally with `?since_id=<highest id seen>`, and keep glasses screenshots in RGBA (converting to RGB merges background and lit pixels, since both are pure green).
- There is no shutdown endpoint: kill the simulator process yourself when done (in CI, run it under a child-process supervisor and SIGTERM it from your `afterAll` hook).

Typical check loop: boot → wait for ready → screenshot + console → input → screenshot + console → assert. Good pre-submission checks: no console errors at boot, something is lit on the first screen, root double-tap shows the system exit dialog.

## even-dev (community, optional)

[even-dev](https://github.com/BxNxM/even-dev) is a community environment that discovers apps, installs dependencies and launches the simulator. It supports a `vite-plugin.ts` in the app root (used by some community apps for Tailwind or path aliases). It is not needed in this repo: each app runs standalone with `npm run dev`.

```bash
git clone https://github.com/BxNxM/even-dev.git
cd even-dev && npm install
APP_PATH=../even-apps/apps/<app-name> ./start-even.sh
```
