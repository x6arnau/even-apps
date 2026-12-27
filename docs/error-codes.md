# Error codes

Checked 2026-12-27 against `@evenrealities/even_hub_sdk/dist/index.d.ts` 0.0.16. See [page lifecycle](page-lifecycle.md) for call order. Check numeric startup results explicitly because `0` means success.

## Page creation (`StartUpPageCreateResult`)

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Invalid container configuration |
| 2 | Oversize – data too large for BLE transfer |
| 3 | Out of memory on glasses |

## SDK-side validation (`EvenHubPageContainerValidationErrorCode`)

The SDK validates pages before calling the host. On a violation it logs the code below, `createStartUpPageContainer` returns `1` (invalid) and `rebuildPageContainer` / `textContainerUpgrade` return `false`. Nothing reaches the glasses.

| Code | Cause |
|---|---|
| `INVALID_TEXT_BRIGHTNESS` | `textColor` outside 0–4 (SDK 0.0.14+) |
| `TOO_MANY_MENU_ITEMS` | More than 10 items in `menuObject.menuItems` |
| `INVALID_MENU_ITEM_ID` | `itemID` is 0, negative, non-integer or outside uint32 |
| `DUPLICATE_MENU_ITEM_ID` | The same `itemID` used twice |
| `INVALID_MENU_ITEM_NAME` | `itemName` longer than 32 UTF-8 bytes |
| `MISSING_Z_ORDER_INDEX` | `zOrderIndex` set on some but not all list/text/image containers of the page. Omitting it on every container is still valid (SDK 0.0.12+) |
| `INVALID_Z_ORDER_INDEX` | `zOrderIndex` is not a finite number (SDK 0.0.12+) |
| `DUPLICATE_Z_ORDER_INDEX` | Two containers on the same page share a `zOrderIndex` (SDK 0.0.12+) |

These are the only SDK-side validation codes. The SDK does not check container-count limits (`containerTotalNum`, max text/image containers); staying within them is up to your app.

## Page rebuild

Returns `boolean`. The SDK has `APP_REQUEST_REBUILD_PAGE_SUCCESS` and `APP_REQUEST_REBUILD_PAGE_FAILD` (sic) error codes internally.

## Text upgrade

Returns `boolean`. Internal codes: `APP_REQUEST_UPGRADE_TEXT_DATA_SUCCESS` / `APP_REQUEST_UPGRADE_TEXT_DATA_FAILED`.

## Image update (`ImageRawDataUpdateResult`)

| Code | Meaning |
|---|---|
| success | OK |
| imageException | Image processing error |
| imageSizeInvalid | Image dimensions don't match the container or are out of range. May also mean greyscale conversion failed (see note) |
| imageToGray4Failed | Greyscale conversion failed |
| sendFailed | BLE send failed |

The host reports size-invalid and greyscale-conversion failure with the same integer code (2). The SDK maps that code to `imageSizeInvalid` (see `ImageRawDataUpdateResult.fromInt` in the SDK types), so treat `imageSizeInvalid` as either cause. `imageToGray4Failed` only appears if the host sends that enum name as a string.

## Shutdown

Returns `boolean`. Internal codes: `APP_REQUEST_UPGRADE_SHUTDOWN_SUCCESS` / `APP_REQUEST_UPGRADE_SHUTDOWN_FAILED`.

## Packaging errors

`evenhub pack` validation errors (invalid `package_id`, name too long, missing `min_sdk_version`, permissions as a map…) are listed with fixes in [packaging](packaging.md#troubleshooting-evenhub-pack). CLI exit codes are documented in the official [CLI scripting guide](https://hub.evenrealities.com/docs/cli/scripting).

## SDK JSON compatibility

The SDK handles multiple key naming conventions from the host:
- camelCase: `containerID`
- PascalCase: `ContainerID`
- Proto-style: `Container_ID`

All are accepted via `pickLoose()` which normalises keys by removing underscores and lowercasing. You only need to use camelCase in your code – the SDK handles the rest.

Event data is also accepted in multiple shapes:
- `data: { type: 'listEvent', jsonData: {...} }`
- `data: { type: 'list_event', data: {...} }`
- `data: [ 'list_event', {...} ]` (array format)
- `data: { type: 'audioEvent', jsonData: { audioPcm: [...] } }`
