> ⚠️ **AI TEST PROJECT**
>
> Nova is an experimental project created for AI testing purposes. Some features may be incomplete, unstable, or not work as expected. This project is primarily intended for testing and experimentation.

<p align="center">
  <img src="docs/cover.png" alt="Nova" width="100%">
</p>

<p align="center">
  <a href="https://github.com/glazerafk/novabrowser/releases/latest"><b>Download for Windows</b></a>
  &nbsp;·&nbsp; <a href="https://glazerafk.github.io/novabrowser/">Website</a>
  &nbsp;·&nbsp; English · Português · Español
</p>

---

<p align="center">
  <img src="docs/home.png" alt="Nova home page" width="100%">
</p>

## Why Nova

- **Fast.** Chromium engine with GPU acceleration, QUIC and parallel downloads. Idle tabs are unloaded from memory.
- **Private.** Built-in ad and tracker blocking, secure DNS (Quad9) and no Google services.
- **Yours.** Light or dark theme, accent color, tabs on top or on the side, and a home page with your own shortcuts and background.
- **Nova Search.** Nova’s own search page: instant answers (calculator, unit and currency conversion, weather, world clock, password generator), a Wikipedia knowledge panel and results from the independent web. Plus `!bangs` like `!yt`, `!w` and `!gh` with any engine.
- **Command palette.** Press `Ctrl` `K` to jump to any tab, bookmark, history entry or browser action.
- **Together.** Browse the same page with a friend: see each other’s cursor, clicks and typing live. Share a 6-letter code; the host approves who joins and controls navigation. Passwords, cards and sign-in forms are never shared.
- **Rooms (Party Browser).** Make your Together session public, or private with a password, and it shows up in the Rooms list for anyone using Nova. Passwords are checked with a challenge and never sent over the network.
- **Little things.** Picture-in-picture for any video, one-click tab mute, page screenshots, and optional dark mode for every website.
- **Always up to date.** Updates itself in the background, and you can roll back to any previous version in one click.

<p align="center">
  <img src="docs/settings.png" alt="Settings" width="49%">
  <img src="docs/light-theme.png" alt="Light theme with vertical tabs" width="49%">
</p>

## Install

1. Download the latest `Nova-Setup-x.y.z.exe` from [Releases](https://github.com/glazerafk/novabrowser/releases/latest).
2. Run the installer. If Windows shows “Windows protected your PC”, click **More info → Run anyway** (the installer isn’t code-signed yet).

## Shortcuts

| | |
|---|---|
| Command palette | `Ctrl` `K` |
| New tab | `Ctrl` `T` |
| Reopen closed tab | `Ctrl` `Shift` `T` |
| Vertical tabs | `Ctrl` `B` |
| Settings | `Ctrl` `,` |
| Private window | `Ctrl` `Shift` `N` |

## Development

```powershell
npm install
npm start          # run Nova
npm run dist       # build the installer into dist/
.\publish.ps1      # publish the package.json version to Releases
```
