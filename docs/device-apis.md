# Device APIs

Every API below needs `await waitForEvenAppBridge()` first. Permissions refer to the `permissions` array in `app.json` (see [packaging](packaging.md#permissions)). Declare only what you use – unused permissions are flagged at review.

## Audio

```typescript
import { AudioInputSource, AudioSpeakerRole } from '@evenrealities/even_hub_sdk'

await bridge.audioControl(true, AudioInputSource.Glasses) // start – G2 four-mic array (default)
await bridge.audioControl(true, AudioInputSource.Phone)   // start – phone microphone (SDK 0.0.11+)
await bridge.audioControl(false)                          // stop

bridge.onEvenHubEvent((event) => {
  const audio = event.audioEvent
  if (!audio) return
  // audio.audioPcm: Uint8Array – PCM S16LE, 16 kHz, mono
  // audio.source: AudioInputSource.Glasses | AudioInputSource.Phone
  // audio.direction: number | null – raw signed int16 glasses direction tag; SDK does not convert unit/range (SDK 0.0.14+)
  // audio.speakerRole: AudioSpeakerRole.Self | .Other | .Unknown – app-side estimate (SDK 0.0.14+)
  if (audio.speakerRole === AudioSpeakerRole.Self) { /* user's own speech */ }
})
```

| Source | Permission | Notes |
|---|---|---|
| `AudioInputSource.Glasses` | `g2-microphone` | Default. Requires `createStartUpPageContainer` to have run first |
| `AudioInputSource.Phone` | `phone-microphone` | No startup-page requirement |

- Format on both sources: PCM signed 16-bit little-endian, 16 kHz, mono (32 000 bytes per second). The simulator emits 100 ms (3 200 bytes) per event.
- SDK 0.0.14+ adds `direction` (raw signed int16 glasses direction tag; the SDK does not convert its unit or range) and `speakerRole` (`AudioSpeakerRole.Self` / `Other` / `Unknown`, an app-side estimate, not a firmware identity) to audio events. Phone capture and older host apps report `direction: null` and `speakerRole: unknown`.
- Capture stops if the WebView is suspended. Re-enable it on foreground with the same source.
- Capture only runs while `audioControl(true)` is active and the user granted the permission.

## Location (SDK 0.0.11+)

Permission: `location`. Reads the phone's location services.

```typescript
import { AppLocationAccuracy } from '@evenrealities/even_hub_sdk'

// One-shot – returns null on timeout, denied permission or invalid fix
const fix = await bridge.getAppLocation({ accuracy: AppLocationAccuracy.High, timeoutMs: 5000 })
if (fix) console.log(fix.latitude, fix.longitude)

// Continuous
await bridge.startAppLocationUpdates({
  accuracy: AppLocationAccuracy.Medium,
  intervalMs: 1000,
  distanceFilter: 5, // metres; smaller moves are not pushed
})
const unsubscribe = bridge.onAppLocationChanged((loc) => console.log(loc.latitude, loc.longitude, loc.speed))

await bridge.stopAppLocationUpdates()
unsubscribe()
```

- Accuracy: `Low` (city, cheapest), `Medium` (block, default choice), `High` (best fix, most battery).
- `AppLocation`: `latitude`, `longitude`, and optional `accuracy` (m), `altitude` (m), `speed` (m/s), `heading` (degrees), `timestamp` (ms).
- The update stream stops if the WebView is suspended. Re-arm it on foreground.

## Photos (SDK 0.0.11+)

```typescript
const fromAlbum = await bridge.pickImageFromAlbum()      // permission: album
const fromCamera = await bridge.captureImageFromCamera() // permission: camera (phone camera)
```

- Both return one `AppImageAsset` or `null` (cancelled or denied). The album picker is single-select.
- `AppImageAsset`: `path` (opaque host path), `name`, `mimeType`, `size` (bytes), `base64`.
- Full-resolution photos are several MB of base64. Downscale before sending to an image container.

## IMU (SDK 0.0.8+)

```typescript
import { ImuReportPace, OsEventTypeList } from '@evenrealities/even_hub_sdk'

await bridge.imuControl(true, ImuReportPace.P500)

const unsubscribe = bridge.onEvenHubEvent((event) => {
  const sys = event.sysEvent
  if (sys?.eventType !== OsEventTypeList.IMU_DATA_REPORT || !sys.imuData) return
  const { x, y, z } = sys.imuData
})

await bridge.imuControl(false)
unsubscribe()
```

- `ImuReportPace.P100` … `P1000` (steps of 100) are protocol pacing codes, not Hz.
- Samples stream continuously until `imuControl(false)`. Units are not documented yet.

## Device info

```typescript
const device = await bridge.getDeviceInfo() // Promise<DeviceInfo | null>
if (!device) return // null when no device info is available
// device.model – DeviceModel.G1 | DeviceModel.G2 | DeviceModel.Ring1
// device.sn – serial number (string)
// device.status.connectType – DeviceConnectType (none/connecting/connected/disconnected/connectionFailed)
// device.status.batteryLevel?: number – 0-100 (optional)
// device.status.isWearing?: boolean (optional)
// device.status.isCharging?: boolean (optional)
// device.status.isInCase?: boolean (optional)
```

Real-time monitoring via `bridge.onDeviceStatusChanged(callback)`. Returns an unsubscribe function. The simulator does not emit status events (device and user profiles are hardcoded).

**`DeviceInfo.updateStatus(status)`** – Updates the device's status in-place, but only when `status.sn === device.sn` (the serial numbers must match; mismatched updates are silently ignored).

Helper methods on `DeviceInfo`: `isGlasses()`, `isRing()`.
Helper methods on `DeviceStatus`: `isConnected()`, `isConnecting()`, `isDisconnected()`, `isConnectionFailed()`, `isNone()`.

Serialisation helpers on all models: `toJson()`, `fromJson(json)` (static), `createDefault()` (static, on `UserInfo` and `DeviceStatus`).

## User info

```typescript
const user = await bridge.getUserInfo()
// user.uid – number
// user.name – string
// user.avatar – string (URL)
// user.country – string
```

## Storage

Checked 2026-12-27 against [Device APIs](https://hub.evenrealities.com/docs/build/device-apis) and SDK 0.0.16. Browser storage follows the WebView origin. Development URLs can have different data from packaged builds. Test each installation and see [background behaviour](background-lifecycle.md).

| Storage | Persistence | Use for |
|---|---|---|
| Browser `localStorage` | Survives suspension, kill and app update; cleared on uninstall (official FAQ) | Settings, completed setup, anything you must not lose |
| `bridge.setLocalStorage` / `bridge.getLocalStorage` | Stored on the phone side by the Even app | Same, through the bridge (async) |
| IndexedDB / OPFS | Persistent, quotas not documented | Larger data, best effort |

> Older notes in this repo (and some community apps) claimed browser `localStorage` is wiped on restart and that bridge storage is the only safe option. The official docs now state the opposite. If you rely on `localStorage`, verify it on hardware with a beta build; apps already using bridge storage can keep it.

```typescript
await bridge.setLocalStorage('key', 'value') // returns boolean
const value = await bridge.getLocalStorage('key') // returns string
```

There is no `removeLocalStorage` method. To delete a key, write an empty string and treat empty strings as "not present" when reading.

### Pattern: in-memory cache over bridge storage

Pre-load keys into a `Map`, read synchronously, await writes and surface failures to the caller. Serialize writes when order matters.

```typescript
const cache = new Map<string, string>()

async function initStorage(bridge: EvenAppBridge, keys: string[]): Promise<void> {
  await Promise.all(keys.map(async (key) => {
    const value = await bridge.getLocalStorage(key)
    if (value) cache.set(key, value)
  }))
}

function getItem(key: string): string | null {
  return cache.get(key) ?? null
}

async function setItem(bridge: EvenAppBridge, key: string, value: string): Promise<void> {
  if (!await bridge.setLocalStorage(key, value)) throw new Error('Storage write failed')
  cache.set(key, value)
}
```

## What the SDK does NOT expose

- No direct Bluetooth access
- No arbitrary pixel drawing – limited to list/text/image containers
- No audio output (no speaker), no haptics
- No text alignment, font size, weight or family control
- No background colour or fill on containers
- No per-item styling in lists
- No programmatic scroll position control
- No animations or transitions (simulate them by sequencing updates; ~800 ms per full-screen image)
- No glasses camera (the phone camera is available via `captureImageFromCamera`)
- No guaranteed background WebView networking. The host can poll for [widget notifications](packaging.md#widgets-and-notifications).
- Image containers are greyscale only (4-bit, 16 levels)

For deeper hardware access (enterprise/government deployments) Even Realities works with partners directly: software@evenrealities.com.
