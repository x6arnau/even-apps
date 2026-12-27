# Even Realities G2 – development reference

> **Sources:** a summary of the official [Even Hub developer docs](https://hub.evenrealities.com/docs/get-started/overview) plus community findings and notes from building the apps in this repo. When anything here disagrees with the official docs or with the SDK's `.d.ts` files, those win. Last checked against the official docs on **2026-12-27** (SDK 0.0.16, CLI 0.3.2 on npm, simulator 0.9.5).

The G2 are smart glasses with dual micro-LED displays (one per lens), a four-mic array, temple touchpads and no camera or speaker. The optional R1 ring adds the same touch gestures. They pair with the phone over Bluetooth LE 5.2.

## Reference docs

**Verification scope.** The checkout of Twenty One uses CLI 0.3.1, SDK 0.0.16, simulator 0.9.5, pretext 0.1.4 and even-toolkit 1.7.7. See [npm metadata](https://www.npmjs.com/package/@evenrealities/evenhub-cli) for published versions and `npm list --depth=0` for installed versions. The [official changelog](https://hub.evenrealities.com/docs/reference/changelog) may lag npm. Hardware and beta checks are tracked separately from documentation reviews.

**Build**

- [Architecture](architecture.md): connection model, SDK bridge, SDK initialisation, hardware specs
- [Display and UI](display.md): canvas, containers, stacking (`zOrderIndex`), text brightness (`textColor`), lists, images, font and glyph tables
- [Input events](input-events.md): event types, routing, long press, quirks
- [Contextual menu](contextual-menu.md): custom items in the glasses menu (SDK 0.0.14+)
- [Page lifecycle](page-lifecycle.md): create, rebuild, text upgrade, image update, shutdown, `callEvenApp`
- [Device APIs](device-apis.md): audio, location, photos, IMU, device and user info, storage
- [Networking](networking.md): `app.json` whitelist and CORS
- [Background lifecycle](background-lifecycle.md): iOS vs Android suspension, what survives
- [Error codes](error-codes.md): result codes and SDK validation errors
- [UI patterns](ui-patterns.md): rounded controls, selection highlights, progress bars, image-based apps, page flipping
- [UI libraries](ui-libraries.md) for HUD graphics, phone components and layout prototyping
- [Browser UI](browser-ui.md): even-toolkit design system for the phone-side WebView page
- [Widgets and notifications](packaging.md#widgets-and-notifications) for dashboard integration

**Test and ship**

- [Simulator](simulator.md): official simulator, automation API, caveats, `npm run emulator`
- [Packaging](packaging.md): `app.json` manifest, CLI commands, `.ehpk`, uploads and beta testers
- [Submission](submission.md): build states, review rubric, icon rules, release notes

## Example apps

| App | Description | Notes |
|-----|-------------|-------|
| [evenhub-templates](https://github.com/even-realities/evenhub-templates) | Official starters: `minimal`, `text-heavy`, `asr`, `image` | Reference examples. Use the repo scaffold for new submodules. |
| [demo](https://github.com/nickustinov/demo-app-g2) | SDK feature showcase: all container types, max containers (4 img + 8 other), Unicode glyphs, events inspector | Community |
| [chess](https://github.com/dmyster145/EvenChess) | Full app with tests, linting, modular architecture | Complex reference |
| [reddit](https://github.com/fuutott/rdt-even-g2-rddit-client) | `app.json` packaging, API proxy, evenhub-cli integration | Packaging reference (older manifest format) |
| [weather](https://github.com/nickustinov/weather-even-g2) | Settings UI with even-toolkit | Simple reference |
| [tesla](https://github.com/nickustinov/tesla-even-g2) | Tesla vehicle status and controls | Image-based rendering, backend server |
| [paddle](https://github.com/nickustinov/paddle-even-g2) | Pong game | Canvas-rendered game, image container |
| [snake](https://github.com/nickustinov/snake-even-g2) | Snake game | Canvas-rendered game, image container |
| [flappy-g2](https://github.com/200even/flappy-g2) | Flappy Bird clone | Tap-to-flap game, image container |

Community examples may predate SDK 0.0.12+ features and the current `app.json` format.
