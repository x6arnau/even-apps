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

This repo is a fork of [plungarini/even-apps](https://github.com/plungarini/even-apps) (remote `upstream`). The apps in `apps/` are in your own repos (`x6arnau/<app>-even`), copied with their history from plungarini's originals (remote `upstream` in each app).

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
npm run emulator   # Even Hub simulator (needs npm run dev running)
npm run qr         # QR code to load the app on the glasses
npm run pack       # Build and package as .ehpk
```

In apps with a `server/` folder (birdie, reddit-feed, this-day), `npm run dev` also prints the QR code and starts the wrangler backend on port 3001, so you don't need a separate `npm run qr`.

### Running an app in the simulator

Use two terminals. First start the app's dev server:

```bash
cd apps/<app-name>
npm run dev
```

Then open the simulator from the repo root, passing the app name after `--`:

```bash
npm run emulator -- <app-name>   # e.g. npm run emulator -- blackjack
npm run emulator -- --list       # list the available apps
```

It polls `http://127.0.0.1:5173/` for up to 30 s and exits with "Timed out waiting for …" if the dev server doesn't answer, so start `npm run dev` first. Then it opens the simulator window. With no app name it uses the `APP_NAME` environment variable, or asks you to pick from a numbered list (if only one app exists it uses that one). `PORT` (default 5173), `SIM_HOST` (default 127.0.0.1) and `URL` (full URL) override the address. It warns you to start a backend yourself only when the app has a `server/package.json`. No current app has one: birdie, reddit-feed and this-day keep their backend in `server/` without its own `package.json`, and their `npm run dev` already starts it on port 3001. See [docs/simulator.md](./docs/simulator.md) for options and the automation API.

Both forms of `npm run emulator` run `npx evenhub-simulator` inside the app folder, so they use the simulator version in that app's devDependencies, not the global install. The existing apps pin `^0.6.2` or `^0.7.x`, and those ranges never resolve to 0.9. The global install is only used when the app's dependencies are not installed. To get 0.9.x features such as the contextual menu and long press, update the app with `npm i -D @evenrealities/evenhub-simulator@latest`, or run the global binary directly: `evenhub-simulator http://localhost:5173/`.

Upload, beta testing and submission: see [docs/packaging.md](./docs/packaging.md) and [docs/submission.md](./docs/submission.md).

## Resources

- [Even Hub developer docs](https://hub.evenrealities.com/docs/get-started/overview) (official source of truth)
- [Even Hub developer portal](https://hub.evenrealities.com)
- [Official templates](https://github.com/even-realities/evenhub-templates)
- [everything-evenhub Claude Code plugin](https://github.com/even-realities/everything-evenhub)
- [Even Hub Discord](https://discord.gg/GsuDkKDXDe)
- [Community G2 notes](https://github.com/nickustinov/even-g2-notes)
