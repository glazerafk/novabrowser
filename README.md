<p align="center">
  <img src="docs/cover.png" alt="Nova" width="100%">
</p>

<p align="center">
  <a href="https://github.com/glazerafk/novabrowser/releases/latest"><b>Download for Windows</b></a>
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
- **Together.** Browse the same page with a friend: see each other’s cursor, clicks and typing live. Share a 6-letter code, no account needed. Passwords and card fields are never shared.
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
