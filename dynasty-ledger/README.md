# Dynasty Ledger

A tracker for EA Sports College Football 27 that fills itself in. Play, and your Road to Glory and Dynasty careers (stats, schedules, records, awards, recruiting, history) update on their own in a local web page.

- **Automatic from your saves.** Road to Glory and offline Dynasty saves import as soon as the game writes them. Only copies are read; your saves are never changed.
- **Online Dynasty, free.** Press F12 in the game on a final score or the Top 25. Windows' built-in text recognition reads the screenshot. Anything uncertain waits for a one-click fix.
- **Look back on all of it.** A trophy case, a recap of every season, head-to-head records against every opponent, career highs, team stats for each game, school logos, and a dark mode.
- **Everything stays on your PC.** It runs on your machine and only answers at http://127.0.0.1:5427. No account, and nothing is uploaded. (School logos are fetched once from ESPN's public logo server; switch that off in Settings to stay fully offline.)

Windows only. Not affiliated with EA Sports or the NCAA.

## Install

1. Install Node.js 22.18 or newer if you don't have it: `winget install OpenJS.NodeJS.LTS`, then open a new PowerShell window.
2. Copy the install command from the newest `dynasty-ledger-v…` release on the [Releases page](https://github.com/jjackb14/releasr/releases) and paste it into PowerShell. It looks like:

   ```powershell
   irm https://github.com/jjackb14/releasr/releases/download/dynasty-ledger-v0.1.0/install.ps1 | iex
   ```

It downloads the release, checks its checksum, installs it to `%LOCALAPPDATA%\DynastyLedger\app`, starts it hidden at every login, and opens http://127.0.0.1:5427.

**Update:** run a newer release's install command. Your data is kept.

**Remove:** `& "$env:LOCALAPPDATA\DynastyLedger\app\scripts\uninstall.ps1"` (add `-RemoveData` to delete your tracked history too).

## Setup

Your saves folder is found automatically (`Documents\EA SPORTS College Football 27\saves`, including OneDrive). For an online dynasty, open Settings, tick "Read my CFB 27 screenshots", and enter your school and season.

## Files

Each release has `dynasty-ledger-vX.Y.Z.zip`, `install.ps1`, and `THIRD-PARTY-NOTICES`, each with a `.sha256`. Your data lives in `%LOCALAPPDATA%\DynastyLedger` (`ledger.db`, `config.json`, `ledger.log`).
