# UI libraries for Even Hub

Pick the surface first. The phone renders HTML and CSS. G2 glasses display SDK text, lists and images on a 576 × 288 canvas. A button on the glasses needs a gesture handler, a selected state and visible feedback. A React button can dispatch the same command from the phone.

## What to use

| Project | Surface and best use | Example | License and evidence |
|---|---|---|---|
| [g2-kit](https://github.com/RAZKOM/g2-kit) · [gallery](https://razkom.github.io/g2-kit/) | Drawn HUD elements, grayscale framebuffers, sprites, charts and controls | Twenty One uses Canvas 2D for bright-on-dark waveguide-tuned cards, native text for instant controls, and `g2-kit/core` as its headless Node fallback renderer. The stock `Card` displays data. | MIT. Version 0.5.1 requires Node 20+ and the Even SDK ≥0.0.15. Tested with SDK 0.0.16 and simulator 0.9.5 in Twenty One. |
| [even-toolkit](https://github.com/fabioglimb/even-toolkit) · [demo](https://even-demo.vercel.app) | React companion UI, theme tokens, icons and optional glasses utilities | Import the phone theme in CSS. See [browser setup](browser-ui.md) for Tailwind scanning and component imports. | MIT. Twenty One uses 1.7.7. npm lists 1.8.0. Check peers before upgrading. |
| [Glyph](https://github.com/gabrielevierti/glyph) | TypeScript screen framework with scheduling for the HUD | Consider the stock edition when starting a multi-screen plugin without an existing renderer. Keep one owner of display writes. | Stock edition MIT. `@gabrielevierti/glyph` 0.3.0 declares SDK ≥0.0.13. The separate GPL-3.0-or-later CFW entry targets modified firmware outside this workflow. |
| [evenhub-app-ui](https://github.com/JustinasLa/evenhub-app-ui) | Design instructions and icon references for the phone | Compare settings spacing, labels and icon proportions with the [official guidelines](https://hub.evenrealities.com/docs/build/design-guidelines). | Skill text and scripts MIT. Even Realities retains rights to the design guidelines and icon art. Check asset rights separately. |
| [g2-ui-builder](https://github.com/y-migita/g2-ui-builder) | Browser layout editor for the HUD | Try container positions and event capture in the editor, export JSON, then construct SDK class instances in the app. | MIT per README, including the bundled HackerNoon pixel icons with their attribution. Check the exported geometry on the target SDK. |

Checked 2026-12-27 against project READMEs, package metadata and the Twenty One lockfile. Glyph, the design instructions and the layout editor were reviewed from source only. Keep applicable copyright and license notices when shipping dependencies or artwork. Community packages have independent release cycles.

## A small HUD component

This draws a selected control using `g2-kit/core`. The app supplies the input and sends the PNG through its existing serial queue.

```ts
import { Framebuffer, drawText, font8x12, roundRect } from 'g2-kit/core'

const bar = new Framebuffer(144, 44)
roundRect(bar, 2, 3, 140, 38, 18, { fill: 15 })
drawText(bar, 'Stand', 72, 16, { font: font8x12, align: 'center', level: 0 })
// bar.data contains one brightness level per pixel, from 0 to 15.
```

See [Twenty One's table](../apps/blackjack-game/src/glasses/views/table.ts) for per-tile image caching, instant native text controls, and a headless fallback. In the [official templates](https://github.com/even-realities/evenhub-templates), the image example shows the basic bridge contract.

## Integration checklist

1. Check `npm view <package> version peerDependencies engines license`, the lockfile and the [SDK changelog](https://hub.evenrealities.com/docs/reference/changelog). Install only in the target app.
2. Keep the glasses path independent of React. Share domain state across surfaces and mask hidden data before rendering. Give exactly one container event capture.
3. Measure native text with `@evenrealities/pretext` and raster text with its own font. Exercise long labels in every locale. Test both a full hand and an empty first screen.
4. Redraw only changed tiles. Respect the [display limits](display.md) and coalesce obsolete frames. Confirm the selected action matches what the user sees, even during rapid swipes.
5. Inspect [simulator captures](simulator.md) with alpha preserved. Check brightness, responsiveness and recovery again on hardware. Record what you actually tested.
