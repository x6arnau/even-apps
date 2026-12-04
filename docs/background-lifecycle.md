# Background lifecycle

The app is a WebView inside the Even Realities App. When the phone locks or the Even app goes to the background, iOS and Android behave differently.

| Platform | Engine | When backgrounded |
|---|---|---|
| iOS | WKWebView | Keeps running; in-memory state survives |
| Android | Chromium WebView | Keeps running until memory pressure; then the process is reclaimed and in-memory state is lost |

**Design for the Android case: assume the app can start cold at any time.**

## What survives

| Resource | On background / lock | What to do |
|---|---|---|
| `localStorage` | Survives (persisted to disk) | Store anything you must not lose, eagerly |
| In-memory JS state | iOS: survives. Android: may be lost | Rebuild it from storage on launch |
| Open WebSocket | iOS: usually holds. Android: usually dropped | Handle `close`; reconnect on resume |
| `audioControl(true, …)` capture | Stops if suspended | Re-enable on foreground with the same `AudioInputSource` |
| `startAppLocationUpdates(...)` | Stops if suspended | Re-arm on foreground; show the last cached fix meanwhile |
| Network requests | Stall while suspended | Retry on resume |

## Testing it

- **QR sideload can't test this**: the dev WebView dies as soon as the phone backgrounds and usually shows a blank screen on resume.
- Use a **beta build** (see [packaging](packaging.md#uploading-and-beta-testing)): install it, lock the phone for 5 minutes, then use the app from the glasses. Reviewers run exactly this check.
- **Build against SDK 0.0.16 or later.** The SDK has handled WebView background keep-alive since 0.0.10, which includes wrapping `setTimeout`/`setInterval`. 0.0.16 fixes timer callbacks that could run more than once. On 0.0.x a caret range does not go past the patch version, so `^0.0.10` installs exactly 0.0.10. Run `npm install --save-exact @evenrealities/even_hub_sdk@0.0.16` before the locked-phone timer check, then keep `min_sdk_version` and `--sdk-ver` in line with the installed SDK (see [packaging](packaging.md#min_app_version-is-derived-cli-0114)). SDK 0.0.16 needs Even App 2.2.10+. For an optional keep-alive helper, see `even-toolkit/keep-alive` in [browser UI](browser-ui.md). The existing apps in `apps/` still pin 0.0.9/0.0.10. Don't bump them unless asked.

What reviewers expect with the phone locked and the Even app backgrounded:

- The app launched from the glasses renders in reasonable time – no infinite spinner, no black screen.
- The core flow works end-to-end with glasses/ring input only, with visible feedback for every gesture.
- Long-running single tasks (e.g. a timer) keep running and finish correctly.
- After 2 minutes idle the app is still responsive.
- Unlocking, using another phone app and re-locking doesn't affect the glasses session.

See [submission](submission.md) for the full review rubric.
