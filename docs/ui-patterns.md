# UI patterns from real apps

## Low-latency hybrid HUD (native text controls + raster art)

On G2 hardware, `textContainerUpgrade` takes ~60 ms whereas `updateImageRawData` takes ~300–370 ms per tile. [Twenty One](../apps/blackjack-game/) keeps interactive controls (action bar, stake carousel and bet counters) in native text containers measured with `@evenrealities/pretext`, padding unselected labels with matching space widths so words stay stationary as `▶ ... ◀` moves — every swipe sends a single text upgrade and zero images. Image containers are reserved for compact bright-on-dark card tiles (pure black interiors avoid green optical bloom on G2 waveguides), cached independently with `level: 1` PNG encoding and queued behind text updates. Handle swipes through one full-screen native capture container and confirm taps against the revision painted on the glasses to avoid applying delayed taps to a new turn.

Checked in simulator 0.9.5 on 2026-12-27 with SDK 0.0.16. See [UI libraries](ui-libraries.md) for the drawing API.

## Buttons with a text cursor

Since there are no button widgets, apps simulate interactive items by appending action labels to text content and tracking a cursor position with `>` prefix:

```
> Return
  Delete note
```

Scroll moves the `>` between items. Click triggers the selected action. Updated via `textContainerUpgrade` to avoid full page flicker.

## Selection highlight with text borders

Without lists, selection can be shown by toggling `borderWidth` (0 = unselected, 1–3 = selected) on individual text containers, each representing a "row".

## Multi-slot text layout

Multiple text containers act as rows (e.g. 3 containers at `height: 96` each = 288px total). Each container shows one "item" with its own border state. This simulates a list without the native list widget's scroll-takeover.

## Progress bars with Unicode

Text containers can display Unicode progress bars:
```typescript
const filled = '━'.repeat(n)
const empty = '─'.repeat(total - n)
const bar = filled + empty
```

## Event capture for image-based apps

When your primary display is an image (Canvas-rendered UI, games, etc.), you need a separate container with `isEventCapture: 1` to receive input events since image containers don't have this property.

**Use a text container, not a list.** A hidden 1×1 list with 1 item does NOT generate scroll events – there's nothing to scroll, so `SCROLL_TOP_EVENT` and `SCROLL_BOTTOM_EVENT` never fire. Only click/double-click events come through.

Place a full-screen text container (content: `' '`) **behind** the image. The text container receives all event types including scroll. The image container renders on top – either give it a higher `zOrderIndex` (SDK 0.0.12+, then every container on the page needs one) or declare it after the text container – so the text is invisible behind it:

```typescript
const page = new CreateStartUpPageContainer({
  containerTotalNum: 2,
  textObject: [
    new TextContainerProperty({
      containerID: 1,
      containerName: 'evt',
      content: ' ',
      xPosition: 0,
      yPosition: 0,
      width: 576,
      height: 288,
      isEventCapture: 1,
      paddingLength: 0,
    }),
  ],
  imageObject: [
    new ImageContainerProperty({
      containerID: 2,
      containerName: 'screen',
      xPosition: 188,
      yPosition: 94,
      width: 200,
      height: 100,
    }),
  ],
})
```

Note: a single image container can be up to 288×144 px. To cover the full 576×288 canvas, tile multiple image containers (e.g. a 2×2 grid of 288×144). Use a text container with `isEventCapture: 1` behind them for input.

This gives you click, double-click, scroll-top and scroll-bottom events while the image is visible. Listen for `textEvent` and handle `sysEvent` input as well. See [event routing](input-events.md).

## Dimmed secondary text

Use `textColor` (SDK 0.0.14+, levels 0–4) to separate headings from secondary information, e.g. `4` for the main line and `2` for "Updated 3 min ago". Check legibility on hardware – the simulator's levels are not photometrically accurate.

## Shortcuts in the contextual menu

Actions that the current screen can't reach (Restart, Skip, Mute) can go in the OS contextual menu instead of taking screen space. Label them as verbs, not state. See [contextual menu](contextual-menu.md).

## Page flipping for long text

Although text containers scroll internally for overflow content, many apps choose to pre-paginate text into ~400–500 char pages at word boundaries. This gives better UX: controlled page breaks, progress indicators, and avoidance of the 1000-char `rebuildPageContainer` content limit. Track `pageIndex`, rebuild page on `SCROLL_BOTTOM_EVENT`/`SCROLL_TOP_EVENT`. Show page indicator in header or footer container.
