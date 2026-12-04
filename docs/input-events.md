# Input events

## Input sources

| Source | Gestures / data |
|---|---|
| G2 temple touchpads | Press, double press, swipe up, swipe down, long press and release |
| R1 ring (optional) | Same gestures; events carry a different `eventSource`, so glasses and ring input can be routed separately |
| IMU | Head orientation / motion samples (see [device APIs](device-apis.md#imu-sdk-008)) |

## Event types (`OsEventTypeList`)

| Event | Value | Meaning |
|---|---|---|
| `CLICK_EVENT` | 0 | Single press (temple or ring) |
| `SCROLL_TOP_EVENT` | 1 | Swipe up / internal scroll reached the top boundary |
| `SCROLL_BOTTOM_EVENT` | 2 | Swipe down / internal scroll reached the bottom boundary |
| `DOUBLE_CLICK_EVENT` | 3 | Double press (temple or ring) |
| `FOREGROUND_ENTER_EVENT` | 4 | App (or an OS overlay such as the contextual menu) comes to the foreground |
| `FOREGROUND_EXIT_EVENT` | 5 | App goes to the background, or an OS overlay closed |
| `ABNORMAL_EXIT_EVENT` | 6 | Unexpected disconnect |
| `LONG_PRESS_EVENT` | 9 | Long press started (SDK 0.0.14+, Even App 2.2.9+) |
| `LONG_PRESS_RELEASE_EVENT` | 10 | That long press was released (SDK 0.0.14+, Even App 2.2.9+) |
| `IMU_DATA_REPORT` | – | IMU sample on `sysEvent.imuData` (after `imuControl(true, …)`) |

SDK 0.0.8+ also reports the launch source (glasses menu vs. phone app menu). Check the SDK's `.d.ts` for the exact field.

## Event delivery

Everything arrives through a single subscription, `bridge.onEvenHubEvent(callback)`. The callback receives an `EvenHubEvent` with one of these populated:

```typescript
type EvenHubEvent = {
  listEvent?: List_ItemEvent              // list container has capture
  textEvent?: Text_ItemEvent              // text container has capture
  sysEvent?: Sys_ItemEvent                // system events, long press, IMU
  audioEvent?: AudioEventPayload          // microphone PCM
  menuItemClickEvent?: MenuItemClickEvent // contextual menu selection (SDK 0.0.14+)
  jsonData?: Record<string, any>          // raw payload for debugging
}
```

**`List_ItemEvent`:** `containerID`, `containerName`, `currentSelectItemName`, `currentSelectItemIndex` (0-based), `eventType`.

**`Text_ItemEvent`:** `containerID`, `containerName`, `eventType`.

**`Sys_ItemEvent`:** `eventType`, `eventSource`, `imuData`.

**`MenuItemClickEvent`:** `itemID` (the ID you declared in `menuObject`).

### Routing

| Capture container | Gestures arrive as |
|---|---|
| Text container | `event.textEvent` |
| List container | `event.listEvent` |

Two things bypass that table and arrive whichever container is capturing:

- **Contextual-menu selections** → `event.menuItemClickEvent`. See [contextual menu](contextual-menu.md).
- **Long press** (`LONG_PRESS_EVENT` / `LONG_PRESS_RELEASE_EVENT`) → always `event.sysEvent`, without `eventSource`.

## Long press

A long press reaches the app as a pair: one event when the press starts, one when the finger lifts.

```typescript
let pressStartedAt = 0

bridge.onEvenHubEvent((event) => {
  const type = event.sysEvent?.eventType
  if (type === OsEventTypeList.LONG_PRESS_EVENT) pressStartedAt = Date.now()
  if (type === OsEventTypeList.LONG_PRESS_RELEASE_EVENT) onHold(Date.now() - pressStartedAt)
})
```

- Rebuilding the page mid-press still delivers the release event.
- **Tap followed by a long press opens the OS contextual menu**, so whether a press reaches your app depends on which layer owns it. Treat long press as a shortcut, never the only way to reach a feature.
- Simulator 0.9.0+ can simulate it (hold the control or use its keyboard shortcut); 0.9.1+ exposes it on the automation API.

## Event quirks (critical for real-world apps)

1. **`CLICK_EVENT = 0` becomes `undefined`:** the SDK's `fromJson` normalises `0` to `undefined` in many cases. Always check `eventType === OsEventTypeList.CLICK_EVENT || eventType === undefined` – but only on a `listEvent`/`textEvent`/`sysEvent`, not on audio-only payloads.

2. **Missing `currentSelectItemIndex`:** the simulator (and sometimes real hardware) omits `currentSelectItemIndex` for the first list item (index 0). Fall back to tracking `selectedIndex` in your app state.

3. **List capture takes over scrolling:** with a list capturing, the firmware moves the selection highlight itself and only boundary events reach you as `listEvent`. With text capturing, the firmware scrolls overflowing text and boundary events come as `textEvent`.

4. **Simulator vs real device:** the simulator sends `sysEvent` for button clicks, while real hardware sends `textEvent` or `listEvent` depending on the active container. Handle all three sources.

5. **Swipe throttling:** scroll events can fire rapidly. Use a cooldown (e.g. 300 ms) to prevent duplicate actions.

6. **Foreground events also fire for the contextual menu:** opening the menu sends `FOREGROUND_ENTER_EVENT`, closing it sends `FOREGROUND_EXIT_EVENT`, while your page stays mounted. Don't tear down state on `FOREGROUND_EXIT_EVENT` without checking.

7. **Root-page double-tap must exit:** Even Hub review rejects apps whose root page does not call `shutDownPageContainer(1)` on `DOUBLE_CLICK_EVENT`. Non-root screens should treat double-tap as "go back". See [page lifecycle](page-lifecycle.md#submission-requirement-root-page-double-tap-must-invoke-the-exit-dialogue).
