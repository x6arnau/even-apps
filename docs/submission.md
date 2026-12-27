# Submission and review

How a build moves from upload to the public store, and what Even Hub reviewers check. Manifest and CLI details are in [packaging](packaging.md).

Checked 2026-12-27 against [app submission](https://hub.evenrealities.com/docs/ship/app-submission), [CLI app commands](https://hub.evenrealities.com/docs/cli/apps) and the [developer terms](https://support.evenrealities.com/hc/en-us/articles/15606676690703-Even-Hub-Developer-Platform-Terms-of-Service). Check current fields and upload limits in the signed-in portal before submitting.

## Build states

Each build in the portal's **Builds** tab has a tag; clicking the tag changes its state.

| Tag | Who can install it |
|---|---|
| Private | You (Even Realities App → Me → Apps → Private builds) |
| Beta | Every **Active** tester of the app. One beta slot per app |
| Public | Everyone, from the store, once published |

| Transition | Portal | CLI |
|---|---|---|
| Upload a new build → Private | Upload `.ehpk` | `evenhub create` (first) / `evenhub upload` |
| Private → Beta | Tag → Beta → Promote to Beta | `evenhub promote <version> --to beta` |
| Private/Beta → In Review | Tag → Public → Submit → Confirm | Portal only |
| Cancel a review | Build detail → Cancel review | Portal only |
| Beta/Public → Private | Tag → Private → Delist | `evenhub delist --from beta\|public` |

Submit is disabled until the store listing is complete: developer information, product screenshots, permission information and the app icon.

Review outcome: **Approved** → **Published** (by Even Realities), or **Rejected** with reviewer notes. Decisions are emailed from `noreply@evenrealities.com` (the email only links to the portal; read the decision there).

## Fix-forward versioning

A published version is permanent: you can't edit its manifest, replace its `.ehpk` or roll back. Ship a higher version instead (`0.1.0` → `0.1.1`). A rejected build is also fixed by submitting a higher version.

## Review rubric

### Manifest

- `package_id`: reverse-domain, lowercase, no hyphens/underscores, ≥ 2 segments, each starting with a letter.
- `edition` is `"202601"`; `version` is plain `x.y.z`.
- `name` ≤ 20 characters and **must not contain "Even" in any letter case** (e.g. "EvenDoc Reader", "Even Bible"; auto-rejected as first-party impersonation unless the app is officially affiliated with written approval).
- Set `min_sdk_version` to the exact SDK in the build. Check the portal for any minimum enforced at submission.
- `entrypoint` exists in the build.
- `permissions` is an array of `{ name, desc }` (+ `whitelist` for network) and **every permission is used in code** (`location` ↔ location APIs, `album` ↔ `pickImageFromAlbum`, `camera` ↔ `captureImageFromCamera`, `g2-microphone` / `phone-microphone` ↔ `audioControl` source).
- New versions include a non-empty changelog.

### Store listing and assets

- Icon legible (no noisy scribbles); foreground and background both supplied.
- Icon and background image are **monochrome/greyscale** – colour assets are rejected.
- Keep both store artwork layers nonempty. Use transparency around the foreground. Confirm layer dimensions and crop in the portal.
- Export representative G2 screenshots from the [simulator](simulator.md). The repository keeps original 576 × 288 RGBA captures with brightness in alpha. Keep phone previews separate.
- For games with simulated wagering, disclose virtual chips and any monetisation accurately. Confirm eligibility and classification with review before release.
- Display name matches `app.json` `name` and what the glasses show.
- No impersonation, unauthorised logos or keyword stuffing.

### Privacy

- Make the policy available before use. Identify the developer and contact route. Cover data categories, purpose, legal basis, recipients, storage, retention, user rights and deletion. Check each permission, even for an app that operates offline. Confirm the basis and disclosures with the publisher for each target market.
- Any backend domains are documented and traceable to the developer.

### First run (no black screens)

- If setup is needed (city, API key, name…), the glasses explain what to do on first launch.
- Completed setup is remembered and never asked again.
- CORS is correct on every API the app calls (see [networking](networking.md)).

### Locked phone

Reviewers install the build as a beta tester and test with the phone locked and the Even app in the background (see [background lifecycle](background-lifecycle.md)):

- The app renders in reasonable time when launched from the glasses.
- The core flow works with glasses/ring input alone; every gesture has visible feedback.
- Long-running tasks keep running; the app is responsive after 2 minutes idle.
- Unlock → other phone app → re-lock doesn't affect the session.

### Exit and lifecycle

- **Root-page double-tap calls `bridge.shutDownPageContainer(1)`** (system exit dialog). Mode `0`, a custom exit dialog, or doing nothing are rejected. (A root double-tap that opens an in-app menu whose "Exit" item calls `shutDownPageContainer(1)` is accepted.)
- After exit the phone-side WebView closes too.
- Other apps (e.g. Conversate) launch afterwards without restarting the glasses.

### Content

- No medical diagnosis, financial advice or emergency routing.
- No offensive, explicit or hateful content.

## Icon rules

The store icon is drawn in the portal's 24×24 editor or uploaded with `evenhub create/update --icon`:

| Property | Requirement |
|---|---|
| File | PNG, ≤ 1 MB, exactly 24×24 px |
| Colour | Every pixel fully transparent or opaque `#F4F4F4` (1-bit, no anti-aliasing) |
| Structure | Lit pixels form complete 2×2 blocks – the thinnest stroke is 2 px (effective 12×12 detail) |

Design big with flat filled shapes and thick strokes, then downscale, threshold and clean up by hand. Templates expect the icon at `public/icon.png`.

## Release notes

Written per `supported_languages` locale when submitting: 1–3 lines, user-facing changes (not code changes). The first version describes what the app does; hotfixes name the symptom fixed.

## Pre-submission checklist

1. `evenhub pack app.json dist -o myapp.ehpk --sdk-ver 0.0.16 -c` – use your installed SDK version. Confirm the ID in the portal and inspect the packaged manifest.
2. Install as a **beta** build, lock the phone 5 minutes – the app stays alive and responsive.
3. Root-page double-tap shows the system exit dialog and the WebView closes.
4. Conversate (or another first-party app) starts without restarting the glasses.
5. The privacy policy covers every permission in `app.json`.
