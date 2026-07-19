# AGENTS.md

## Project Overview

Flyff Universe Launcher - Electron desktop wrapper for the MMORPG Flyff Universe (`universe.flyff.com`). Single-package project (not a monorepo).

## Commands

```bash
npm start              # Run in dev mode
npm run dist:win       # Build Windows distributable
npm run dist:linux     # Build Linux distributable
npm run dist:mac       # Build macOS distributable
```

Deploy commands (publishes to GitHub releases):
```bash
npm run deploy:win
npm run deploy:linux
npm run deploy:mac
```

**No test, lint, typecheck, or formatter commands exist.**

## Architecture

- `src/main.js` - Electron main process (window management, auto-updater, IPC, tray)
- `src/preload.js` - Exposes `window.helper.launch()` and `window.helper.hide()` to renderer
- `src/index.html` - Launcher UI with webview for Flyff news
- `src/assets/` - CSS and images

## Gotchas

- **`electron-builder.yml` is gitignored** - Build config not in repo. Run `npm run pack` to generate it or create manually.
- **`package-lock.json` is gitignored** - Dependency resolution not deterministic.
- **No `.env.example`** - Create `.env` with `TOKEN=<github-pat>` for auto-update feature.
- **Electron 19 is EOL** - Security implications if shipping to users.
- **`nodeIntegration: true`** - Intentional for IPC, not a security oversight.
- **Auto-updater** - Checks every 30 min in production; uses GitHub releases API.
- **Game window behavior** - Escape key blocked; close shows confirmation dialog.
- **Platform-specific icons** - Linux uses `.png`, Windows uses `.ico`, macOS uses `.icns`

## Setup

```bash
npm install    # postinstall runs install-app-deps automatically
npm start
```

Requires: Node.js 16+, `.env` file with `TOKEN` for auto-updates.
