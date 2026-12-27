# even-apps

A monorepo of Even Hub apps for the [Even Realities G2](https://www.evenrealities.com) smart glasses.

Each app in `apps/` is an independent Git repository managed as a submodule. Apps are web apps (TypeScript + Vite) that run in the Even Realities phone app's WebView and drive the glasses through the Even Hub SDK.

## Structure

```
even-apps/
├── apps/          # Git submodule apps (one per Even Hub app)
├── docs/          # Platform reference: display, input, device APIs, packaging, review…
├── scripts/
│   ├── create-app.js   # Scaffold a new app (npm run create-app)
│   ├── emulator.mjs    # Run an app in the simulator (npm run emulator -- <app>)
│   └── qr.mjs          # QR code to load the dev server on the glasses
├── AGENTS.md      # Guide for AI coding agents (CLAUDE.md imports it)
└── README.md      # This file
```

## Cloning

```bash
# Clone with all submodule apps
git clone --recurse-submodules git@github.com:x6arnau/even-apps.git

# Already cloned? Init submodules
git submodule update --init --recursive
```

The original seven apps came from [plungarini/even-apps](https://github.com/plungarini/even-apps). [Submodule URLs](.gitmodules) point to x6arnau repositories. Routex and Twenty One were added separately. The root pins a commit for each app. Check `git submodule status` before updating.

## Apps

| App | Purpose |
| --- | --- |
| [Birdie](apps/birdie/) | Identify birds from sound |
| [Blackjack](apps/blackjack/) | Strategy and counting trainer |
| [Twenty One](apps/blackjack-game/) | Play blackjack on G2 with virtual chips and optional touch controls |
| [Phase](apps/phase/) | Biorhythm display for entertainment |
| [Reddit Feed](apps/reddit-feed/) | Browse feeds and comments |
| [Routex](apps/routex/) | Walking and metro navigation in Barcelona |
| [Smokeless](apps/smokeless/) | Log cigarettes and track patterns |
| [The Void](apps/the-void/) | Counter based on global mortality estimates |
| [This Day](apps/this-day/) | Daily historical events |

[Platform documentation](docs/README.md) · [UI libraries for G2 and mobile](docs/ui-libraries.md) · [Release checklist](docs/submission.md)

Inventory checked on 2026-12-27 against `.gitmodules`, app manifests, READMEs and scripts. Local submodule work may be ahead of the pinned versions.

## Prerequisites

```bash
npm install -g @evenrealities/evenhub-cli @evenrealities/evenhub-simulator
```

Use Node 22.13+ on the 22.x line or a supported newer LTS. Check the app’s engine requirements too. The [CLI](docs/packaging.md) and [Vite](https://vite.dev/guide/) have different minimum versions.

### Claude Code

`.claude/settings.json` enables the official [everything-evenhub](https://github.com/even-realities/everything-evenhub) plugin (Even G2 skills for the SDK, CLI, simulator and design). Open the repo in Claude Code and accept the plugin install prompt. Agent instructions live in [AGENTS.md](./AGENTS.md).

## Adding a New App

```bash
npm run create-app
```

See [AGENTS.md](./AGENTS.md#adding-a-new-app) for publishing the app repo and registering it as a submodule.

## Development

Each app is developed independently:

```bash
cd apps/<app-name>
npm install
npm run dev        # Vite dev server on port 5173
npm run emulator   # Even Hub simulator (needs npm run dev running)
npm run qr         # QR code to load the app on the glasses
npm run pack       # Build and package as .ehpk
```

In apps with a `server/` folder (birdie, routex, reddit-feed, this-day), `npm run dev` also prints the QR code and starts the wrangler backend on port 3001, so you don't need a separate `npm run qr`.

### Running an app in the simulator

Use two terminals. First start the app's dev server:

```bash
cd apps/<app-name>
npm run dev
```

Then open the simulator from the repo root, passing the app name after `--`:

```bash
npm run emulator -- <app-name>   # e.g. npm run emulator -- blackjack-game
npm run emulator -- --list       # list the available apps
```

It polls `http://127.0.0.1:5173/` for up to 30 s and exits with "Timed out waiting for …" if the dev server doesn't answer, so start `npm run dev` first. Then it opens the simulator window. With no app name it uses the `APP_NAME` environment variable, or asks you to pick from a numbered list (if only one app exists it uses that one). `PORT` (default 5173), `SIM_HOST` (default 127.0.0.1) and `URL` (full URL) override the address. It warns you to start a backend yourself only when the app has a `server/package.json`. No current app has one: birdie, routex, reddit-feed and this-day keep their backend in `server/` without its own `package.json`, and their `npm run dev` already starts it on port 3001. See [docs/simulator.md](./docs/simulator.md) for options and the automation API.

The root launcher runs `npx evenhub-simulator` in the selected app. Install dependencies there first. Routex and Twenty One target 0.9.5. The seven older apps declare 0.6.x or 0.7.x ranges. Run `npm list @evenrealities/evenhub-simulator` in the app before using newer automation or input features.

Upload, beta testing and submission: see [docs/packaging.md](./docs/packaging.md) and [docs/submission.md](./docs/submission.md).

## Resources

- [Even Hub developer docs](https://hub.evenrealities.com/docs/get-started/overview) (official source of truth)
- [Even Hub developer portal](https://hub.evenrealities.com)
- [Official templates](https://github.com/even-realities/evenhub-templates)
- [everything-evenhub Claude Code plugin](https://github.com/even-realities/everything-evenhub)
- [Even Hub Discord](https://discord.gg/GsuDkKDXDe)
- [Community G2 notes](https://github.com/nickustinov/even-g2-notes)
