# Packaging and deployment

Covers the `app.json` manifest, the Even Hub CLI, `.ehpk` packaging, uploads and beta testing. Review and publishing are in [submission](submission.md).

> **Never bundle secrets or API keys into an `.ehpk`.** Anyone can extract a published package. Put third-party keys behind a server-side proxy you control.

## Even Hub CLI (`@evenrealities/evenhub-cli`)

```bash
npm install -g @evenrealities/evenhub-cli    # or -D per project and use `npx evenhub`
evenhub --version
```

Requires Node.js 20.17+ (Node 20), 22.13+ (Node 22) or 23.5+. Binaries: `evenhub` and the alias `eh`. Version on npm as of 2026-12-04: **0.3.1** (the official docs describe 0.2.0; check `evenhub --help` for anything newer).

| Area | Commands |
|---|---|
| Project | `init` (starter `app.json`), `qr` (sideload QR) – no login needed |
| Account | `login`, `self-check`, `logout` |
| Apps | `create` (app + first build), `update` (listing), `ls` |
| Builds | `pack`, `upload`, `promote`, `delist`, `download`, `rm` |
| Testers | `testers`, `testers add`, `testers rm` |

Every command supports `--json` (one object on stdout) and returns a distinct exit code per failure type – useful for scripts and agents. See the official [CLI scripting guide](https://hub.evenrealities.com/docs/cli/scripting).

## `app.json` manifest

Generate a starter with `evenhub init`, or write it by hand:

```json
{
  "package_id": "com.x6arnau.myapp",
  "edition": "202601",
  "name": "My App",
  "version": "1.0.0",
  "min_sdk_version": "0.0.16",
  "entrypoint": "index.html",
  "permissions": [
    {
      "name": "network",
      "desc": "Fetches data from the example API.",
      "whitelist": ["https://api.example.com"]
    }
  ],
  "supported_languages": ["en"]
}
```

| Field | Required | Rules |
|---|---|---|
| `package_id` | Yes | Reverse-domain, ≥ 2 segments. Each segment starts with a lowercase letter and contains only lowercase letters or digits. No hyphens, underscores or uppercase. Valid: `com.myname.myapp`. Invalid: `My-App`, `com.my-app.v2`, `myapp`, `com.2fast.app` |
| `edition` | Yes | `"202601"` (current edition) |
| `name` | Yes | ≤ 20 characters. Must not contain "Even" (rejected at review) |
| `version` | Yes | `x.y.z` (`"1.0.0"`, not `"1.0"` or `"v1.0.0"`) |
| `min_sdk_version` | Yes | Minimum SDK the app needs, e.g. `"0.0.16"`. Match the installed SDK, or the version that introduced the newest API you use. Bumping it strands users on older firmware |
| `min_app_version` | No | Minimum Even Realities App. **Derived by the CLI at pack time** – only declare it to force a stricter floor |
| `entrypoint` | Yes | HTML entry relative to the build folder (e.g. `index.html`) |
| `permissions` | Yes | **Array** of permission objects (may be `[]`) |
| `supported_languages` | Yes | Subset of `en`, `de`, `fr`, `es`, `it`, `zh`, `ja`, `ko`. At runtime the device locale picks the first match, else the first item |

### Permissions

`permissions` is an array of objects, **not** a key-value map. `"permissions": { "network": ["example.com"] }` fails validation.

| Key | Required | Notes |
|---|---|---|
| `name` | Yes | `network`, `location`, `g2-microphone`, `phone-microphone`, `album`, `camera` |
| `desc` | Yes | Human-readable reason, 1–300 characters (shown to users and reviewers) |
| `whitelist` | `network` only | Full origins, e.g. `https://api.example.com`. No bare hostnames, no wildcards |

Declare only permissions the code actually uses; unused ones are flagged at review. The network whitelist does not bypass CORS – see [networking](networking.md).

## Building and packing

```bash
npm run build
evenhub pack app.json dist -o myapp.ehpk --sdk-ver 0.0.16
```

| Argument / option | Description |
|---|---|
| `app.json` | Manifest path |
| `dist` | Built output folder |
| `-o, --output <file>` | Output file (default `out.ehpk`) |
| `--no-ignore` | Include dotfiles (excluded by default) |
| `-c, --check` | Check `package_id` availability on Even Hub (needs login) |
| `--sdk-ver <version>` | SDK version you built against; the CLI reads its `minAppVersion` from npm and stamps it |
| `--enforce-manual-version` | Stamp `app.json`'s `min_app_version` even below the SDK floor. Local testing only – not submittable |

Recommended app script: `"pack": "npm run build && evenhub pack app.json dist -o <app>.ehpk --sdk-ver <installed-sdk>"`.

### `min_app_version` is derived (CLI 0.1.14+)

The CLI looks up the floor the SDK publishes on npm (SDK 0.0.13+) and stamps it into the `.ehpk` (your source `app.json` is never rewritten). If `app.json` also declares `min_app_version`, the higher value wins (with a warning when yours is lower).

- **Pass `--sdk-ver`.** Without it the CLI uses the SDK currently tagged `latest` on npm, which may be newer than the one you bundled. Check yours with `npm list @evenrealities/even_hub_sdk`.
- Example: SDK 0.0.14 requires Even App 2.2.9 (contextual menu and long press). Users on an older app see an "update the app" prompt when opening the plugin.
- Offline or SDK ≤ 0.0.12: the CLI falls back to a bundled map and warns. Re-pack online before distributing.

### Troubleshooting `evenhub pack`

| Error | Fix |
|---|---|
| `Invalid package id` | Lowercase reverse-domain, ≥ 2 segments, no hyphens/uppercase/leading digits |
| `name: must be 20 characters or fewer` | Shorten the name; longer copy goes in the tagline/description |
| `version: must be in x.y.z format` | Use three-part semver |
| `min_sdk_version: expected string, received undefined` | Add `"min_sdk_version"` matching your installed SDK |
| `SDK version not published on npm` | `--sdk-ver` points at a version that doesn't exist |
| `--enforce-manual-version needs a min_app_version in app.json` | Add `min_app_version` or drop the flag |
| `permissions: each permission must be an object with "name" …` | Use the array-of-objects format |
| `supported_languages: invalid language` | Only `en, de, fr, es, it, zh, ja, ko` |
| `Entrypoint file not found` | Run the build; make sure `dist/<entrypoint>` exists |
| `Project folder not found` | The second argument must be an existing build folder |

## Development workflow

| Mode | How | Covers | Doesn't cover |
|---|---|---|---|
| Simulator | `npm run dev` + `evenhub-simulator http://localhost:5173` | Layout, copy, events | Hardware look, timing, permissions, background |
| QR sideload | `npm run dev` + `npm run qr` (or `evenhub qr --url http://<lan-ip>:5173`) | Real input, BLE timing, device APIs, hot reload | Packaging, permissions prompts, locked phone (the WebView dies on background) |
| Private build | `evenhub create` / `evenhub upload` | The packaged app on your own phone (Me → Apps → Private builds) | Other users |
| Beta build | `evenhub promote <version> --to beta` | Production-equivalent behaviour, locked phone, testers | – (required before review) |

QR sideload needs Developer Mode in the Even Realities App (Scan QR button) and a phone that can reach your computer's LAN IP – not `localhost`/`0.0.0.0`; watch for firewalls and AP isolation. If HMR stalls, re-scan the QR. `evenhub qr` options: `--url`, `--ip`, `--port`, `--path`, `--http`/`--https`, `--external`, `--clear` (the URL parts are cached).

## Uploading and beta testing

```bash
evenhub login                                              # once, interactive (same account as the phone app)
npm run pack
evenhub create myapp.ehpk --name "My App" --tagline "One line about it" --icon icon.png   # first build
# later versions: bump "version" in app.json, then
evenhub upload myapp.ehpk -m "Describe what changed"      # changelog required, ≤ 500 chars
evenhub promote 1.0.1 --to beta
evenhub testers add tester@example.com                     # tester accepts the email → Active
evenhub ls com.x6arnau.myapp                               # CHANNEL should include beta
evenhub testers                                            # tester status should be Active
```

- A beta install needs **both** a build on the beta channel and an **Active** tester membership. Invitations expire after 7 days.
- One beta slot per app: promoting another version replaces it.
- Listing limits: name 1–20, tagline 1–50, description 1–2000 characters.
- `create --icon` needs a 24×24 PNG (see [submission](submission.md#icon-rules)); without it a placeholder is used.
- An existing version can't be uploaded again (exit 4): bump `version`.
- Promotion to public is not possible from the CLI: submit for review in the portal.
- Credentials live in `~/.config/evenhub/` (`%APPDATA%/evenhub/` on Windows). Never commit them.

Practical `.ehpk` size cap: ~10 MB.

## Distribution

Once published, the app appears in the Even Hub catalog. Users install it from the Even Realities App and launch it from the glasses menu or the app's Even Hub tab.
