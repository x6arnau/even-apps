# Browser UI component library

The companion settings/config page that runs in the WebView (not the glasses display) needs a UI component library. Use **[even-toolkit](https://github.com/fabioglimb/even-toolkit)** – a design system and component library built specifically for Even Realities G2 apps. It includes 55+ React components, 191 pixel-art icons, design tokens, and a glasses SDK bridge.

NPM: <https://www.npmjs.com/package/even-toolkit>
Demo: <https://even-demo.vercel.app>
License: MIT

## Setup

```bash
npm install even-toolkit react react-dom clsx tailwind-merge class-variance-authority react-router
npm install --save-exact @evenrealities/even_hub_sdk@0.0.16
npm install -D tailwindcss @tailwindcss/vite @vitejs/plugin-react
```

The SDK is pinned to an exact version (see "Updating SDK / CLI / Simulator" in `AGENTS.md`) because `--sdk-ver` and `min_sdk_version` must match the installed SDK.

even-toolkit declares `react`, `clsx`, `tailwind-merge`, `class-variance-authority` and `react-router` as *optional* peer dependencies, so npm does not install them for you. Install them yourself:

- `react-dom` is needed to render at all (and `Select` uses `createPortal`).
- `@evenrealities/even_hub_sdk` >=0.0.10 is required by the glasses entry points.
- `react-router` (>=7) is imported by `DrawerShell` and by `even-toolkit/useGlasses`. The `even-toolkit/web` barrel re-exports `DrawerShell`, so install it whenever you import from `even-toolkit/web`. You can only skip it if you use deep imports (e.g. `even-toolkit/web/button`), never import `DrawerShell`, and don't use `useGlasses`.

`scripts/create-app.js` already installs all of these.

The web components are styled entirely with Tailwind utility classes (built with `class-variance-authority` and `tailwind-merge`), so Tailwind v4 is required. Enable the Vite plugin in `vite.config.ts`:

```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
	plugins: [react(), tailwindcss()],
});
```

In your CSS entry, import Tailwind first, then the toolkit CSS. Tailwind does not scan `node_modules` by default, so add an `@source` pointing at the toolkit's built files (the path is relative to the CSS file), and register the toolkit tokens in Tailwind's theme so utilities like `bg-accent`, `bg-surface` and `text-text-dim` are generated:

```css
@import "tailwindcss";
@import "even-toolkit/web/theme-light.css";
@import "even-toolkit/web/typography.css";
@import "even-toolkit/web/utilities.css";

@source "../node_modules/even-toolkit/dist";

@theme inline reference {
  --color-text: var(--color-text);
  --color-text-dim: var(--color-text-dim);
  --color-text-muted: var(--color-text-muted);
  --color-text-highlight: var(--color-text-highlight);
  --color-bg: var(--color-bg);
  --color-surface: var(--color-surface);
  --color-surface-light: var(--color-surface-light);
  --color-surface-lighter: var(--color-surface-lighter);
  --color-border: var(--color-border);
  --color-border-light: var(--color-border-light);
  --color-accent: var(--color-accent);
  --color-accent-alpha: var(--color-accent-alpha);
  --color-accent-warning: var(--color-accent-warning);
  --color-positive: var(--color-positive);
  --color-positive-alpha: var(--color-positive-alpha);
  --color-negative: var(--color-negative);
  --color-negative-alpha: var(--color-negative-alpha);
  --color-overlay: var(--color-overlay);
  --color-input-bg: var(--color-input-bg);
  --font-display: var(--font-display);
  --font-body: var(--font-body);
  --font-mono: var(--font-mono);
}
```

Without the `@source` line and the `@theme` mapping the components render unstyled: a `vite build` with only the four `@import` lines produces no `.inline-flex`, `.bg-accent` or `.bg-surface` rules. With them (verified against even-toolkit 1.7.7, Tailwind 4.3.5, which is what `^4.2.4` from `scripts/create-app.js` resolves to) the built CSS contains those classes. `inline reference` makes the utilities reference the toolkit's own `:root` variables without Tailwind re-emitting them. Note that `scripts/create-app.js` currently writes only the `@import` lines, so add the `@source` and `@theme` blocks to a scaffolded app's `src/app.css` yourself.

A dark theme is also available via `even-toolkit/web/theme-dark.css`.

## Entry points

### Web components

```typescript
import { Button, Card, NavBar, ListItem, Toggle, AppShell } from 'even-toolkit/web';
```

Deep imports exist for most components (e.g. `even-toolkit/web/button`), but not all: `AppShell`, `SideDrawer`/`DrawerTrigger`/`useDrawerHeader`, `DrawerShell`, `MultiSelect`, `SwipeToDelete`, `BottomActionBar` and `PagedCarousel`/`CardCarousel` have no subpath export and must be imported from `even-toolkit/web`.

`AppShell` requires a `header` prop (`header` and `children` are required, `footer` is optional); see [Navigation patterns](#navigation-patterns).

### Icons

```typescript
import { IcChevronBack, IcTrash, IcSettings } from 'even-toolkit/web/icons/svg-icons';
```

The icon registry (`even-toolkit/web/icons`) provides `Icon`, `registerIcon`, `registerIcons`, `registerAllIcons`, and `getIconNames` for name-based icon rendering.

The SVG icon catalog is also exported: `allIcons` (from `even-toolkit/web` or `even-toolkit/web/icons/svg-icons`), and `svgCatalog`, `svgIconNames` and `svgIconCount` (from `even-toolkit/web`).

### Utilities

`cn()` (class-name merge helper built on `clsx` + `tailwind-merge`) is exported from `even-toolkit/web` and `even-toolkit/web/cn`.

### Glasses SDK bridge

```typescript
import { useGlasses } from 'even-toolkit/useGlasses';
import { line, separator } from 'even-toolkit/types';
import { buildActionBar } from 'even-toolkit/action-bar';
```

All glasses entry points:

| Import path | Exports |
|---|---|
| `even-toolkit` | Re-exports everything from types, action-bar, text-utils, timer-display, gestures, text-clean, paginate-text, glass-nav, glass-display-builders, glass-mode, glass-router, glass-screen-router, glass-format, glass-chat-display |
| `even-toolkit/types` | `LineStyle`, `DisplayLine`, `DisplayData`, `GLASSES_TEXT_PREFIX`, `GLASSES_SEPARATOR_WIDTH`, `line()`, `separator()`, `glassHeader()`, `renderTextPageLine()`, `renderTextPageLines()`, `ColumnData`, `SplitLayout`, `SplitData`, `ImageTileData`, `PageMode`, `LaunchSource`, `IMUData`, `GlassActionType`, `GlassAction`, `GlassNavState` |
| `even-toolkit/sdk-wrapper` | `GlassesSdk`, `GlassesPage`, `GlassesTextElement`, `GlassesListElement`, `GlassesLogger` and related element/position types |
| `even-toolkit/bridge` | `EvenHubBridge` class, `ColumnConfig` type |
| `even-toolkit/useGlasses` | `useGlasses<S>()` hook, `UseGlassesConfig<S>` type. Handles the [root-page exit requirement](page-lifecycle.md#submission-requirement-root-page-double-tap-must-invoke-the-exit-dialogue) automatically via `shutdownOnHomeBack` (default `true`, mode `1`), but only on screens whose `getPageMode(screen)` returns `'home'` (the default is `'text'`); see page-lifecycle |
| `even-toolkit/useFlashPhase` | `useFlashPhase(active)` hook |
| `even-toolkit/action-bar` | `buildActionBar()`, `buildStaticActionBar()` |
| `even-toolkit/action-map` | `mapGlassEvent(event)` – maps `EvenHubEvent` to `GlassAction \| null` |
| `even-toolkit/gestures` | `tryConsumeTap()`, `isScrollSuppressed()`, `notifyTextUpdate()`, `isScrollDebounced()`, `shouldIgnoreScroll()`, `armImmediateScroll()` |
| `even-toolkit/keyboard` | `bindKeyboard(dispatch)` – returns cleanup function |
| `even-toolkit/timer-display` | `TimerState`, `renderTimerLines()`, `renderTimerCompact()` |
| `even-toolkit/text-utils` | `truncate()`, `SCROLL_UP`, `SCROLL_DOWN`, `buildHeaderLine()`, `applyScrollIndicators()` |
| `even-toolkit/layout` | `DISPLAY_W` (576), `DISPLAY_H` (288), tile/slot/container constants, `dummySlot()` |
| `even-toolkit/canvas-renderer` | `getCanvas()`, `drawToCanvas()`, `renderToImage()` |
| `even-toolkit/composer` | `composeStartupPage()`, `composeRebuildPage()` |
| `even-toolkit/png-utils` | `encodeTilesBatch()`, `resetTileCache()`, `canvasToPngBytes()` |
| `even-toolkit/keep-alive` | `activateKeepAlive()`, `deactivateKeepAlive()` |
| `even-toolkit/splash` | `createSplash()`, `TILE_PRESETS`, `SplashConfig`, `SplashHandle` |
| `even-toolkit/text-clean` | `cleanForG2()`, `normalizeWhitespace()` |
| `even-toolkit/paginate-text` | `wordWrap()`, `paginateText()`, `pageIndicator()` |
| `even-toolkit/pretext` | `measureGlassText()`, `truncateGlassText()`, `fitsGlassText()`, `getGlassTextInnerWidth()`, `getTextWidth()`, `measureTextWrap()`, `pxTruncate()`, `G2_TEXT_LINE_HEIGHT`, `G2_TEXT_MAX_WIDTH`. Pixel-accurate G2 text measurement via `@evenrealities/pretext` |
| `even-toolkit/box-drawing` | `glassBox()`, `glassRule()`, `glassBoxLine()` |
| `even-toolkit/storage` | `storageGet<T>(key, fallback)`, `storageSet(key, value)` (JSON), `storageGetRaw()`, `storageSetRaw()`, `storageRemove()`. Wraps the bridge's `getLocalStorage`/`setLocalStorage` via `waitForEvenAppBridge()` (no browser `localStorage` mirror) and runs writes one at a time |
| `even-toolkit/glass-nav` | `moveHighlight()`, `clampIndex()`, `wrapIndex()`, `calcMaxScroll()`, `directionDelta()` |
| `even-toolkit/glass-display-builders` | `buildScrollableList()`, `buildScrollableContent()`, `slidingWindowStart()`, `G2_TEXT_LINES`, `HEADER_LINES`, `DEFAULT_CONTENT_SLOTS` |
| `even-toolkit/glass-mode` | `createModeEncoder()` |
| `even-toolkit/glass-router` | `createScreenMapper()`, `createIdExtractor()`, `getHomeTiles()` |
| `even-toolkit/glass-screen-router` | `createGlassScreenRouter()`, `GlassScreen` type |
| `even-toolkit/glass-format` | `progressBar()`, `kvLine()`, `fieldJoin()`, `drillLabel()`, `backLabel()`, glyph constants (`SEP`, `DRILL`, `BACK_CHAR`, `DASH`, `BAR_FILL`, `BAR_EMPTY`) |
| `even-toolkit/glass-chat-display` | `buildChatDisplay()`, `formatChatLine()` |

`even-toolkit/useGlasses` imports `useLocation`/`useNavigate` from `react-router`, so the component using it must be rendered inside a react-router router.

### Speech-to-text

| Import path | Exports |
|---|---|
| `even-toolkit/stt` | `STTEngine`, `createProvider()`, `MicrophoneSource`, `GlassBridgeSource`, audio/VAD helpers |
| `even-toolkit/stt/engine` | `STTEngine` only |
| `even-toolkit/stt/react` | `useSTT()` hook |
| `even-toolkit/stt/audio` | PCM utils only (`uint8ToPcm16()`, `pcm16ToFloat32()`, `float32ToPcm16()`, `float32ToWav()`) |
| `even-toolkit/stt/providers/{soniox,whisper-api,deepgram}` | One subpath per provider |

### CSS

| Import path | Purpose |
|---|---|
| `even-toolkit/web/theme-light.css` | Light theme design tokens |
| `even-toolkit/web/theme-dark.css` | Dark theme design tokens |
| `even-toolkit/web/typography.css` | FK Grotesk Neue text style classes |
| `even-toolkit/web/utilities.css` | Scrollbar-hide, animations |

## Components

### Primitives

`Button`, `Card`, `Badge`, `Input`, `Textarea`, `Select`, `MultiSelect`, `Checkbox`, `RadioGroup`, `Slider`, `InputGroup`, `Skeleton`, `Progress`, `StatusDot`, `Pill`, `Toggle`, `SegmentedControl`, `Table` (with `TableHeader`, `TableBody`, `TableRow`, `TableHead`, `TableCell`), `Kbd`, `Divider`

### Layout

`AppShell`, `Page`, `NavBar`, `NavHeader`, `SideDrawer`, `DrawerTrigger`, `DrawerShell`, `useDrawerHeader` (hook) / `DrawerHeaderContext`, `ScreenHeader`, `SectionHeader`, `SettingsGroup`, `CategoryFilter`, `ListItem` (swipe-to-delete), `SwipeToDelete` (swipe-to-delete wrapper for arbitrary children, new in 1.7.7), `SearchBar`, `Tag`, `TagCarousel`, `TagCard`, `PagedCarousel`, `CardCarousel`, `BottomActionBar`, `SliderIndicator`, `PageIndicator`, `StepIndicator`, `Timeline`, `StatGrid`, `StatusProgress`

`MultiSelect`, `SwipeToDelete`, `SideDrawer`, `DrawerTrigger`, `DrawerShell`, `useDrawerHeader`, `PagedCarousel`, `CardCarousel`, `BottomActionBar` and `AppShell` are exported only from the `even-toolkit/web` barrel, with no per-component subpath.

### Feedback

`TimerRing`, `Dialog`, `ConfirmDialog`, `Toast`, `EmptyState`, `Loading`, `BottomSheet`, `CTAGroup`, `ScrollPicker`, `DatePicker`, `TimePicker`, `SelectionPicker`

### Charts

`Sparkline`, `LineChart`, `BarChart`, `PieChart`, `StatCard` (via recharts)

### Media

`ChatContainer`, `ChatBubble`, `ChatInput`, `ChatThinking`, `ChatCodeBlock`, `ChatDiff`, `ChatToolCall`, `ChatCommand`, `ChatError`, `Calendar`, `FileUpload`, `VoiceInput`, `WaveformVisualizer`, `ImageGrid`, `ImageViewer`, `AudioPlayer`

## Navigation patterns

### DrawerShell (recommended by the toolkit)

Side-drawer navigation with automatic hamburger/back-button handling. `DrawerShell` uses `react-router` (`useLocation`, `useNavigate`) and renders the active route through an `<Outlet>`, so mount it as a layout route inside a react-router router.

```tsx
import { Button, DrawerShell, useDrawerHeader } from 'even-toolkit/web';
import type { SideDrawerItem } from 'even-toolkit/web';

const MENU_ITEMS: SideDrawerItem[] = [{ id: '/', label: 'Home', section: 'App' }];
const BOTTOM_ITEMS: SideDrawerItem[] = [{ id: '/settings', label: 'Settings', section: 'App' }];

function Shell() {
	return (
		<DrawerShell
			items={MENU_ITEMS}
			bottomItems={BOTTOM_ITEMS}
			title="MyApp"
			getPageTitle={(p) => (p === '/' ? 'MyApp' : 'Page')}
			deriveActiveId={(p) => p}
		/>
	);
}

// Nested screens customise the header:
function DetailScreen() {
	useDrawerHeader({ title: 'Detail', backTo: '/', right: <Button size="sm">Save</Button> });
	return <div>...</div>;
}
```

`items`, `getPageTitle` and `deriveActiveId` are required; `bottomItems`, `title`, `footer` and the rest are optional.

### AppShell (simpler layouts)

`AppShell` is a fixed header + scrollable content + optional fixed footer. `header` and `children` are required, `footer` is optional. This is what `scripts/create-app.js` generates:

```tsx
<AppShell header={<ScreenHeader title="My App" />}>...</AppShell>
```

For a tab bar, pass a `NavBar` as the header:

```tsx
<AppShell header={<NavBar items={tabs} activeId={tab} onNavigate={setTab} />}>...</AppShell>
```

## Icons (191)

Pixel-art icons organised into seven categories. Each icon has a PascalCase React component (e.g. `IcEditTrash`, `IcFeatCalendar`, `IcStatusBluetooth`). Eleven convenience aliases are also exported: `IcTrash`, `IcChevronBack`, `IcSettings`, `IcSearch`, `IcPlus`, `IcCross`, `IcEdit`, `IcShare`, `IcCopy`, `IcCheck`, `IcMore`.

| Category | Count |
|---|---|
| Edit & Settings | 32 |
| Features | 40 |
| Guide | 20 |
| Health | 12 |
| Menu | 8 |
| Navigation | 23 |
| Status | 56 |

## Design tokens (CSS custom properties)

Light theme values shown; dark theme defines the same properties with dark-appropriate values.

| Token | Light value | Usage |
|---|---|---|
| `--color-text` | #232323 | Primary text |
| `--color-text-dim` | #7B7B7B | Secondary text |
| `--color-text-muted` | #7B7B7B | Alias for dim |
| `--color-text-highlight` | #FFFFFF | Highlighted text |
| `--color-bg` | #EEEEEE | Page background |
| `--color-surface` | #FFFFFF | Card/container surface |
| `--color-surface-light` | #F6F6F6 | Secondary surface |
| `--color-surface-lighter` | #E4E4E4 | Tertiary surface |
| `--color-border` | #E4E4E4 | Primary border |
| `--color-border-light` | #EEEEEE | Subtle border |
| `--color-accent` | #232323 | Primary accent |
| `--color-accent-alpha` | rgba(35,35,35,0.08) | Accent with alpha |
| `--color-accent-warning` | #FEF991 | Warning accent |
| `--color-positive` | #4BB956 | Success/connected |
| `--color-positive-alpha` | rgba(75,185,86,0.15) | Success with alpha |
| `--color-negative` | #FF453A | Error/warning |
| `--color-negative-alpha` | rgba(255,69,58,0.15) | Error with alpha |
| `--color-overlay` | rgba(0,0,0,0.50) | Modal overlay |
| `--color-input-bg` | rgba(35,35,35,0.08) | Input background |
| `--radius-default` | 6px | Border radius |
| `--spacing-margin` | 12px | Outer margin |
| `--spacing-card-margin` | 16px | Card margin |
| `--spacing-same` | 6px | Same-group spacing |
| `--spacing-cross` | 12px | Cross-group spacing |
| `--spacing-section` | 24px | Section spacing |
| `--font-display` | FK Grotesk Neue, -apple-system, ... | Display/title font |
| `--font-body` | FK Grotesk Neue, -apple-system, ... | Body text font (`.text-medium-body`, `.text-normal-body`) |
| `--font-mono` | SF Mono, Cascadia Code, ... | Monospace font |

## Typography

CSS classes from `typography.css`:

| Class | Size | Weight | Tracking |
|---|---|---|---|
| `.text-vlarge-title` | 24px | 400 | -0.72px |
| `.text-large-title` | 20px | 400 | -0.6px |
| `.text-medium-title` | 17px | 400 | -0.17px |
| `.text-medium-body` | 17px | 300 | -0.17px |
| `.text-normal-title` | 15px | 400 | -0.15px |
| `.text-normal-body` | 15px | 300 | -0.15px |
| `.text-subtitle` | 13px | 400 | -0.13px |
| `.text-detail` | 11px | 400 | -0.11px |
