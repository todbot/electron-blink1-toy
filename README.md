# electron-blink1-toy

[![macOS Build][macos-badge]][macos-url]
[![Windows Build][windows-badge]][windows-url]
[![Linux Build][linux-badge]][linux-url]
[![GitHub release][release-badge]][release-url]
[![npm version][npm-badge]][npm-url]
[![License][license-badge]](./LICENSE)

A simple Electron app to experiment with `node-blink1` & `node-hid`.

Assumes you have blink(1) device plugged in before running app.

To use:
```
npm install
npm run dev
```

To build the application:
```
npm run build
```

To clean generated files:
```
npm run clean
```

<img src="./screenshot.png" width=700 />

#### Note:
On certain OS + Electron version combinations, `node-hid` will need to be
recompiled for Electron, so you will need C compiler installed.  
This is not normally needed for Mac & Windows.

For more details on what you need, see:
* https://github.com/node-hid/node-hid#compiling-from-source

#### macOS Code Signing & Notarization

To build for macOS with code signing and notarization, set these environment variables:

```bash
export CSC_NAME="Your Name (TEAM_ID)"
export APPLE_ID="your@email.com"
export APPLE_APP_SPECIFIC_PASSWORD="xxxx-xxxx-xxxx-xxxx"
export APPLE_TEAM_ID="TEAM_ID"
```

Then run:
```
npm run build
```

- `APPLE_APP_SPECIFIC_PASSWORD` must be an [App-Specific Password](https://support.apple.com/en-us/102431) (not your Apple ID password)
- `APPLE_TEAM_ID` is your Apple Developer Team ID

[macos-badge]: https://github.com/todbot/electron-blink1-toy/actions/workflows/macos.yml/badge.svg
[macos-url]: https://github.com/todbot/electron-blink1-toy/actions/workflows/macos.yml
[windows-badge]: https://github.com/todbot/electron-blink1-toy/actions/workflows/windows.yml/badge.svg
[windows-url]: https://github.com/todbot/electron-blink1-toy/actions/workflows/windows.yml
[linux-badge]: https://github.com/todbot/electron-blink1-toy/actions/workflows/linux.yml/badge.svg
[linux-url]: https://github.com/todbot/electron-blink1-toy/actions/workflows/linux.yml
[release-badge]: https://img.shields.io/github/v/release/todbot/electron-blink1-toy
[release-url]: https://github.com/todbot/electron-blink1-toy/releases/latest
[npm-badge]: https://img.shields.io/npm/v/electron-blink1-toy
[npm-url]: https://www.npmjs.com/package/electron-blink1-toy
[license-badge]: https://img.shields.io/github/license/todbot/electron-blink1-toy
