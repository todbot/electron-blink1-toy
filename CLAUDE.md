# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Commands

```sh
npm install        # also fetches the Electron binary (prepare)
npm run dev        # vite dev server + app with devtools
npm run pack       # bundle only, to dist/ and dist-electron/
npm run build:dir  # unpacked app in release/
npm run build      # signed zips in release/ (see README.md)
```

For an unsigned local build add `-- -c.mac.identity=null`.
There are no tests or linter. Verify changes by running the app,
ideally with a blink(1) plugged in.

## Architecture

Electron app that sets the color of a blink(1) USB LED.
Built with vite + vite-plugin-electron, packaged with electron-builder.

- `electron/main.js` — main process. The only place `node-blink1` is
  loaded. Serves `blink1:*` IPC handlers.
- `electron/preload.js` — exposes `window.electronAPI` via
  `contextBridge`
- `src/` — React + react-bootstrap UI. Context isolated, no Node.js
  access. Has a CSP in `index.html`.

## Gotchas

- Electron >= 45 has no postinstall download, hence the
  `prepare: install-electron` script (not `postinstall`, which
  would also run, and fail, for anyone installing the npm package).
- Only `node-blink1` belongs in `dependencies`. Everything the UI uses
  is bundled by vite and stays in `devDependencies`, otherwise
  electron-builder ships it twice.
- `node-hid` ships N-API prebuilds, so `npmRebuild` is `false`.
  Keep it off: the rebuild runs node-gyp, which breaks with the
  `tar` 8 override on a machine without cached Electron headers (CI).
- Tod's npm config has `min-release-age=15`, so "latest" means the
  newest version at least 15 days old. Don't work around it.
- `overrides` in `package.json` pin patched `tar` and `minimatch` for
  Dependabot. Don't override `glob`: `@electron/asar` needs the glob 7
  callback API. That one `glob` alert gets dismissed as tolerable risk.
- Notarization runs from `scripts/notarize.js` and is skipped when
  the `APPLE_*` env vars are unset. CI builds are in
  `.github/workflows/`.

## Releasing

- Default branch is `main`. Tags have no `v` (`0.9.0`), release titles
  are `electron-blink1-toy X.Y.Z`.
- Publishing a GitHub release runs the three build workflows, which
  sign (mac: notarize too) and `gh release upload` their zips to it.
- Each workflow can also be run by hand with `sign` and
  `upload_to_release` inputs. Push and PR builds are unsigned.
