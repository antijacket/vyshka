<p align="center"><img src="discord/vyshka.png" width="96" alt="Vyshka"></p>

<h1 align="center">Vyshka</h1>

<p align="center">A crosshair overlay and a companion app for DayZ. Free.</p>

<p align="center"><a href="https://github.com/antijacket/vyshka/releases/latest/download/Vyshka.exe"><b>⬇ Download Vyshka.exe</b></a> &nbsp;·&nbsp; <a href="#first-run">First run</a> &nbsp;·&nbsp; <a href="https://github.com/antijacket/vyshka/releases">All releases</a></p>

<p align="center"><b>English</b> · <a href="README.ru.md">Русский</a></p>

<p align="center"><img src="docs/servers.png" width="860" alt="Servers"></p>

## What it does

- **A crosshair over any game.** Your own shapes and colours, a preview through a scope, share codes, a hotkey to switch.
- **DayZ servers.** Ping, players, in-game time and nightfall, restarts, queue estimates. One-click join, mods included.
- **Connection.** Ping and packet loss while you play, and whose side a spike is on: yours or the server's. Got kicked? The reason in plain words.
- **Performance.** Pauses Windows services you don't need and cleans the memory cache while DayZ runs; priority and power plan.
- **Files & mods.** Backups of your DayZ settings, graphics profiles, how much space each Workshop mod takes, old log cleanup.
- **Discord.** Friends see your server, map and players online. Nothing to set up.
- **Updates itself.** Every update is signed by the author, so a swapped file is never installed.

The crosshair and panels are drawn on top of the screen, not inside the game. Vyshka never reads the game's memory and loads nothing into it: no injection, no macros.

<table>
<tr><td><img src="docs/crosshair.png" alt="Crosshair"></td><td><img src="docs/connection.png" alt="Connection"></td></tr>
<tr><td><img src="docs/performance.png" alt="Performance"></td><td><img src="docs/mods.png" alt="Files and mods"></td></tr>
</table>

<a id="first-run"></a>
## First run

Vyshka is a new app without a paid Microsoft certificate, so your browser and Windows don't know it yet and show a warning. This happens to almost every small app; it is not a sign of a virus.

**1. The browser says the file isn't commonly downloaded**

- **Chrome:** in the downloads list, click ⋮ next to the file → **Keep**.
- **Edge:** click **…** next to the file → **Keep** → **Show more** → **Keep anyway**.

**2. A blue window: "Windows protected your PC"**

1. Click **More info** (the link under the text).
2. A line "Publisher: Unknown publisher" and a **Run anyway** button appear. Click it.

You only need to do this once. Vyshka runs straight from the downloaded file; to install it (a Start menu shortcut, an entry in Apps for uninstalling, a desktop shortcut if you like), open **Settings → Install and updates → Install Vyshka**.

**3. If your antivirus complains**

Vyshka draws over games and, when you ask it to, installs two helpers (for full-screen games and for Performance). Some antivirus apps are wary of that from an app they haven't seen before. Check the file's SHA-256 (below); if it matches, add the file to the exceptions.

### Check that the file is genuine

The SHA-256 of every `Vyshka.exe` is listed on its release page. In PowerShell:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Vyshka.exe" -Algorithm SHA256
```

The result must match the one on the release page. Updates inside the app are checked automatically against the author's signature (`Vyshka.exe.sig`).

## Requirements

Windows 10 or 11 with .NET Framework 4.8 (already part of Windows). The interface is in English and Russian.

## Uninstall

*Settings → Apps → Vyshka → Uninstall.* Your settings stay in `%APPDATA%\Vyshka`; delete that folder if you don't need them.

---

Vyshka is free. The source code is closed; please don't redistribute modified copies.
