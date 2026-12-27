# Architecture

Checked 2026-12-27 against [Architecture](https://hub.evenrealities.com/docs/get-started/architecture) and SDK 0.0.16.

## Overview

The G2 are smart glasses with dual micro-LED displays (one per lens), a four-mic array, temple touchpads, an IMU and wearing detection. No camera, no speaker. The optional R1 ring is a second touch input with the same gestures. The glasses pair with the phone over Bluetooth LE 5.2.

## Connection model

```
[Even Hub Cloud] <--HTTPS--> [Phone: Even Realities App + WebView] <--Bluetooth--> [G2 glasses]
 (distribution & hosting)     (your app logic runs here)                            (display + input)
```

- **Your app** is a web app (HTML, CSS, JS/TS) packaged as an `.ehpk` and published through Even Hub. Users install it from the Even Hub catalog in the Even Realities App.
- **The phone** runs the Even Realities App (Flutter), which hosts your app in a WebView: WKWebView on iOS, Chromium on Android. Your app logic runs inside that WebView, on the phone.
- **The glasses** render the UI containers your app sends and emit input events (presses, swipes, long presses). Apart from native scroll handling in text and list containers, no app logic runs on them.

During development the WebView can load your local dev server instead of a packaged build (QR sideload, see [packaging](packaging.md#development-workflow)).

A hosted URL can be loaded by QR inside the Even Realities App. A regular browser can preview the companion UI but lacks the native G2 bridge. Test installed builds for [locked-phone operation](background-lifecycle.md).

### The SDK bridge

The SDK injects a JS bridge (`EvenAppBridge`) into the WebView. Your code calls it to drive the display and receives input through it. The bridge uses `flutter_inappwebview` native message passing, not HTTP.

- **Web → glasses:** `bridge.callEvenApp(method, params)` (and the typed wrappers) → WebView bridge → Even Realities App → Bluetooth → glasses.
- **Glasses → web:** Bluetooth → Even Realities App → `window._listenEvenAppMessage(...)` → your `onEvenHubEvent` callback.

### Implications for app design

- Your app can call your own backend for API keys, heavy computation or third-party APIs. **Never bundle secrets into the `.ehpk`**: anyone can extract a published package. Put keys behind a server-side proxy.
- Network requests must pass both the `app.json` whitelist and normal browser CORS. See [networking](networking.md).
- The WebView is a normal browser environment (fetch, WebSocket, `localStorage`, IndexedDB). On Android it can be suspended or killed in the background. See [background lifecycle](background-lifecycle.md).

## SDK initialisation

```typescript
import { waitForEvenAppBridge, EvenAppBridge } from '@evenrealities/even_hub_sdk'

// Recommended: resolves when the bridge is ready
const bridge = await waitForEvenAppBridge()

// Synchronous singleton – only after the bridge is already initialised
const sameBridge = EvenAppBridge.getInstance()
```

Always await `waitForEvenAppBridge()` before any other SDK call. Calls made before the bridge is ready silently do nothing ("works in the simulator, blank on glasses" is usually this).

Initialise on page load without waiting for user interaction: the phone is often in a pocket while the glasses are in use, so a manual "Connect" button is poor UX.

## Development flow

1. Build a web app (any framework) that imports `@evenrealities/even_hub_sdk`.
2. Preview in the simulator: `evenhub-simulator http://localhost:5173`.
3. Preview on the glasses: `evenhub qr --url http://<lan-ip>:5173`.
4. Package and test: `evenhub pack` → `evenhub create` / `evenhub upload` → beta.
5. Submit and publish from the developer portal.

## G2 hardware

| Spec | Value |
|---|---|
| Display | Dual micro-LED, 576 × 288 px per eye, synced over a physical FPC |
| Colour | Monochrome green, 4-bit (16 levels). White = brightest green, black = off |
| Connectivity | Bluetooth LE 5.2 |
| Audio input | Four-mic array, single 16 kHz PCM stream |
| Touch | Temple touchpads: press, double press, swipe up/down, long press and release |
| R1 ring (optional) | Same gestures as the temples |
| Sensors | IMU (accelerometer/gyroscope), wearing detection |
| Camera / speaker | None. The phone camera is reachable through the SDK |
| Haptics | None |
