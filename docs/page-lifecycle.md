# Page lifecycle

Checked 2026-12-27 against [Page Lifecycle](https://hub.evenrealities.com/docs/build/page-lifecycle) and SDK 0.0.16. Check [return codes](error-codes.md) before caching a render. Serialize image updates and discard queued frames for replaced layouts.

## `createStartUpPageContainer`

Must be called **exactly once** at app startup. Establishes the initial page layout. Returns `StartUpPageCreateResult` (0=success, 1=invalid, 2=oversize, 3=outOfMemory).

```typescript
const result = await bridge.createStartUpPageContainer(
  new CreateStartUpPageContainer({
    containerTotalNum: 2,
    textObject: [textContainer],
    listObject: [listContainer],
  })
)
```

**Fields:** `containerTotalNum`, `listObject?`, `textObject?`, `imageObject?`, `menuObject?` (SDK 0.0.14+, see [contextual menu](contextual-menu.md))

The SDK validates the page before calling the host: `zOrderIndex` rules, `textColor` range (0–4), and contextual-menu items (count, ID, UTF-8 name length). A violation logs an `EvenHubPageContainerValidationErrorCode` and the call returns `invalid` (1) without touching the glasses (`rebuildPageContainer` returns `false`). The SDK does not check container-count limits; see [error codes](error-codes.md) for the full list.

## `rebuildPageContainer`

Replaces the entire page. Can change container count, types, and layout. This is the primary way to navigate between screens.

```typescript
await bridge.rebuildPageContainer(
  new RebuildPageContainer({
    containerTotalNum: 1,
    textObject: [newTextContainer],
  })
)
```

**Behaviour:** Full redraw – all containers are destroyed and recreated. Any internal scroll position or list selection state is lost. On real hardware this causes a brief flicker. Use it only when the layout changes (containers added/removed, text ↔ list); use `textContainerUpgrade` for text changes.

**Fields:** Same as `createStartUpPageContainer`. **`menuObject` is replaced wholesale:** a rebuild without it clears your contextual-menu items, so pass it again on every rebuild that should keep the menu.

Returns `boolean`.

## `textContainerUpgrade`

Updates text in an existing container without rebuilding the whole page. Faster and flicker-free (on real hardware).

```typescript
await bridge.textContainerUpgrade(new TextContainerUpgrade({
  containerID: 1,
  containerName: 'main-text',
  content: 'New content',
}))
```

**Fields:** `containerID`, `containerName`, `content`, `contentOffset?`, `contentLength?` (partial replacement), `textColor?` (brightness 0–4, SDK 0.0.14+). `containerID` and `containerName` must match exactly – a mismatch silently does nothing. Returns `boolean`.

## `updateImageRawData`

Updates image data for an existing image container. Must be called after page creation – image containers are empty placeholders until this is called.

```typescript
// Send as PNG byte array
const pngBytes = Array.from(new Uint8Array(await pngBlob.arrayBuffer()));
await bridge.updateImageRawData(new ImageRawDataUpdate({
  containerID: 3,
  containerName: 'logo',
  imageData: pngBytes,
}))

// Or send as base64 PNG string
const base64 = canvas.toDataURL('image/png').replace(/^data:image\/png;base64,/, '');
await bridge.updateImageRawData(new ImageRawDataUpdate({
  containerID: 3,
  containerName: 'logo',
  imageData: base64,
}))
```

Returns `ImageRawDataUpdateResult` (success/imageException/imageSizeInvalid/imageToGray4Failed/sendFailed). Do not send concurrent image updates – wait for one to complete before starting the next. Since SDK 0.0.14 each call holds the image path for 100 ms; payloads are LZ4-compressed in transit since SDK 0.0.12.

## `shutDownPageContainer`

Exits the app.

```typescript
await bridge.shutDownPageContainer(0) // 0 = immediate exit
await bridge.shutDownPageContainer(1) // 1 = show exit confirmation to user
```

### Submission requirement: root-page double-tap must invoke the exit dialogue

The Even Hub review team **rejects** any app whose root (home) page does not call `shutDownPageContainer(1)` on a double-tap (`DOUBLE_CLICK_EVENT`). Reviewer message:

> Please ensure double tapping at the root page on OS can invoke exit dialogue (shutDownContainer(1)).

Non-root screens should treat double-tap as "go back" (the usual convention). On the root page specifically, double-tap must instead ask the host to show its exit confirmation. Use `exitMode: 1` so the user gets the host's native confirmation dialog – do not use `0` from the root page (that bypasses the dialogue and fails the same check), and do not replace it with a custom in-app exit dialog. Mode `0` is only acceptable on internal pages where the user already confirmed.

An acceptable variant: root double-tap opens an in-app menu whose "Exit" item then calls `shutDownPageContainer(1)`. After the user confirms, the phone-side WebView must close too, and other apps must launch without restarting the glasses. Don't add an exit item to the [contextual menu](contextual-menu.md) – the system already provides "Close".

**Minimal example** – dispatcher branches on the current screen:

```typescript
import { OsEventTypeList, type EvenHubEvent } from '@evenrealities/even_hub_sdk'

// Same helper the scaffold generates in src/glasses-main.ts
function resolveEventType(event: EvenHubEvent) {
  const item = event.textEvent ?? event.listEvent ?? event.sysEvent
  // Audio-only and menu payloads carry no gesture; don't treat them as clicks.
  return item ? item.eventType : ('none' as const)
}

function onEvent(event: EvenHubEvent) {
  // events can arrive on textEvent, listEvent or sysEvent; see input-events.md
  const type = resolveEventType(event)

  if (type === OsEventTypeList.DOUBLE_CLICK_EVENT) {
    if (state.screen === 'main-menu') {
      // Root page: hand control back to the host for the exit dialogue.
      void bridge.shutDownPageContainer(1)
      return
    }
    // Any other screen: pop one level.
    void goBack()
    return
  }
  // ...other event types
}
```

If you build on top of `even-toolkit`'s `useGlasses()` hook, this is handled for you, but only on screens where your `getPageMode(screen)` returns `'home'`. The default is `'text'`, so declare your root screen as `'home'`. On those screens `GO_BACK` is routed to `showShutdownContainer(shutdownMode)` (`shutdownMode` defaults to `1`; set `shutdownOnHomeBack: false` to turn this off). You need to make the call yourself if you dispatch events manually, or if your root screen is not in `'home'` mode.

## `callEvenApp` (generic escape hatch)

Low-level method for calling any native Even App function by name. All the typed methods (`getDeviceInfo`, `createStartUpPageContainer`, etc.) are wrappers around this.

```typescript
import { EvenAppMethod } from '@evenrealities/even_hub_sdk'

// Using the enum
const user = await bridge.callEvenApp(EvenAppMethod.GetUserInfo)

// Using a raw string (for undocumented or future methods)
const result = await bridge.callEvenApp('someNativeMethod', { param: 'value' })
```

**`EvenAppMethod` enum:**

| Enum value | Native method string |
|---|---|
| `GetUserInfo` | `'getUserInfo'` |
| `GetGlassesInfo` | `'getGlassesInfo'` |
| `SetLocalStorage` | `'setLocalStorage'` |
| `GetLocalStorage` | `'getLocalStorage'` |
| `GetAppLocation` | `'getAppLocation'` |
| `StartAppLocationUpdates` | `'startAppLocationUpdates'` |
| `StopAppLocationUpdates` | `'stopAppLocationUpdates'` |
| `PickImageFromAlbum` | `'pickImageFromAlbum'` |
| `CaptureImageFromCamera` | `'captureImageFromCamera'` |
| `CreateStartUpPageContainer` | `'createStartUpPageContainer'` |
| `RebuildPageContainer` | `'rebuildPageContainer'` |
| `UpdateImageRawData` | `'updateImageRawData'` |
| `TextContainerUpgrade` | `'textContainerUpgrade'` |
| `AudioControl` | `'audioControl'` |
| `ImuControl` | `'imuControl'` |
| `ShutDownPageContainer` | `'shutDownPageContainer'` |

Note: `GetGlassesInfo` is the underlying native method name; the SDK's public `getDeviceInfo()` wraps it.

Complete as of SDK 0.0.16 (IMU control added in 0.0.8; location, album picker and camera capture in 0.0.11). The contextual menu has no `EvenAppMethod` of its own: it is sent as `menuObject` on `createStartUpPageContainer` / `rebuildPageContainer`, and leaving it out on rebuild clears the custom menu. Prefer the typed bridge methods (`getAppLocation()`, `pickImageFromAlbum()`, `captureImageFromCamera()`, `imuControl()`, …) over `callEvenApp` with raw strings.
