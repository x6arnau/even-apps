# Contextual menu

Checked 2026-12-27 against [Contextual Menu](https://hub.evenrealities.com/docs/build/contextual-menu) and SDK 0.0.16. Check the installed SDK in each submodule. The version below refers to new scaffolded projects.

Requires **SDK 0.0.14+** and **Even App 2.2.9+**. Older hosts may ignore the menu. The CLI uses the selected SDK's host requirement when packing. SDK 0.0.14 requires 2.2.9. SDK 0.0.15 and 0.0.16 require 2.2.10.

The glasses OS raises a contextual menu when the user taps and then long-presses. An app can add its own **action items** to it. The user picks one, the app receives one event, and the menu closes.

## Layout

The OS owns the menu frame; your items sit between system items you can't touch:

| Slot | Owner |
|---|---|
| Display off (top) | System |
| Brightness (global; your app is never notified) | System |
| **Your items (up to 10)** | Your app |
| Close *[app name]* (bottom) | System |

Don't count rows or rely on positions: the system items can change between firmware releases.

## Declaring a menu

Attach `menuObject` to `createStartUpPageContainer` or `rebuildPageContainer`. The OS keeps it and renders it without waking your WebView.

```typescript
import {
  CreateStartUpPageContainer,
  TextContainerProperty,
  MenuContainerProperty,
  MenuItemProperty,
} from '@evenrealities/even_hub_sdk'

await bridge.createStartUpPageContainer(
  new CreateStartUpPageContainer({
    containerTotalNum: 1,
    textObject: [
      new TextContainerProperty({
        xPosition: 0, yPosition: 0, width: 576, height: 288,
        containerID: 1, containerName: 'main',
        content: 'Timer running',
        isEventCapture: 1,
      }),
    ],
    menuObject: new MenuContainerProperty({
      menuItems: [
        new MenuItemProperty({ itemName: 'Restart', itemID: 1 }),
        new MenuItemProperty({ itemName: 'Recenter', itemID: 2 }),
      ],
    }),
  }),
)
```

The SDK's TypeScript signatures take class instances (`CreateStartUpPageContainer`, `RebuildPageContainer`, `MenuContainerProperty`, `MenuItemProperty`, …). The official docs show plain object literals, but those fail strict `tsc` (missing `toJson`), and apps here build with `tsc && vite build`. Wrap every nested object with `new …`. The same applies to `rebuildPageContainer(new RebuildPageContainer({ …, menuObject: new MenuContainerProperty({ … }) }))`.

| Field | Rules |
|---|---|
| `itemName` | Required. ≤ **32 UTF-8 bytes** (≈ 10 CJK characters). One line, no wrapping – keep it under ~16 ASCII characters |
| `itemID` | Required. Non-zero uint32, unique in the menu (start at 1) |

There is no ordering field: items render in array order.

## Handling a selection

```typescript
const handlers: Record<number, () => void> = {
  1: () => restartTimer(),
  2: () => recenterView(),
}

bridge.onEvenHubEvent((event) => {
  const itemID = event.menuItemClickEvent?.itemID
  if (itemID !== undefined) handlers[itemID]?.()
})
```

`menuItemClickEvent` does not depend on `isEventCapture`; it arrives whichever container is capturing.

## Foreground events

The menu is an overlay. Opening it sends `FOREGROUND_ENTER_EVENT` (4) and closing it sends `FOREGROUND_EXIT_EVENT` (5); a selection produces `FOREGROUND_ENTER_EVENT → menuItemClickEvent → FOREGROUND_EXIT_EVENT`. Your page stays mounted the whole time, so don't stop timers or clear state on `FOREGROUND_EXIT_EVENT` without telling "overlay closed" apart from "user left".

## Updating and clearing

- Items are fire-and-forget: the label never changes by itself. To show a new state, rebuild the page with a new `menuObject`. Prefer verb labels (Restart, Skip, Mute) over state labels (Quality: high).
- `menuObject` is replaced wholesale. **A rebuild without `menuObject` clears your items** (system items stay). Pass it on every rebuild that should keep the menu.

## Validation

Checked by the SDK before anything is sent; on failure `createStartUpPageContainer` returns `invalid` and `rebuildPageContainer` returns `false`:

| Code | Cause |
|---|---|
| `TOO_MANY_MENU_ITEMS` | More than 10 items |
| `INVALID_MENU_ITEM_ID` | `itemID` is 0, negative, non-integer or outside uint32 |
| `DUPLICATE_MENU_ITEM_ID` | Repeated `itemID` |
| `INVALID_MENU_ITEM_NAME` | `itemName` over 32 UTF-8 bytes |

## Design notes

- 10 is a ceiling, not a target; past 5–6 items the menu is slower than on-screen controls.
- Use it for what the current screen can't reach, not to duplicate its controls.
- Don't add an exit item: "Close" is a system slot, and the root-page double-tap → `shutDownPageContainer(1)` rule still applies.
- Long press also opens this menu (after a tap), so never make long press the only path to a feature.

## Testing

Simulator 0.9.0+ draws and navigates the menu. With the automation API: `POST /api/input {"action":"context_menu"}` toggles it, `up`/`down` move focus, `click` fires `menuItemClickEvent`. Two simulator gotchas for scripts: `context_menu` toggles, so a blind second send closes the menu instead of reopening it (track the state or check the framebuffer between sends). And a `rebuildPageContainer` underneath an open menu does not dismiss it – the overlay stays up and can still show the old items, so close and reopen the menu before asserting on a new `menuObject`. The simulator can't show which system items a given firmware adds – check on hardware.
