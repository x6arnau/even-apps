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

This repo is a fork of [plungarini/even-apps](https://github.com/plungarini/even-apps) (remote `upstream`). The existing apps in `apps/` still point to plungarini's repositories.

## Prerequisites

```bash
npm install -g @evenrealities/evenhub-cli @evenrealities/evenhub-simulator
```

Node.js 20.17+ (Node 20), 22.13+ (Node 22) or 23.5+.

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
npm run emulator   # Even Hub simulator (or from the root: npm run emulator -- <app-name>)
npm run qr         # QR code to load the app on the glasses
npm run pack       # Build and package as .ehpk
```

Upload, beta testing and submission: see [docs/packaging.md](./docs/packaging.md) and [docs/submission.md](./docs/submission.md).

## Resources

- [Even Hub developer docs](https://hub.evenrealities.com/docs/get-started/overview) (official source of truth)
- [Even Hub developer portal](https://hub.evenrealities.com)
- [Official templates](https://github.com/even-realities/evenhub-templates)
- [everything-evenhub Claude Code plugin](https://github.com/even-realities/everything-evenhub)
- [Even Hub Discord](https://discord.gg/GsuDkKDXDe)
- [Community G2 notes](https://github.com/nickustinov/even-g2-notes)
