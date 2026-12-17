<div align="center">

<img src="docs/logo.png" width="112" alt="Vyshka logo">

# Vyshka

**A crosshair overlay and companion app for DayZ**

Servers, connection, performance and your Discord status in one calm window.<br>
Free for Windows 10 and 11.

[![Latest release](https://img.shields.io/github/v/release/antijacket/vyshka?style=flat-square&label=version&color=F09A45)](https://github.com/antijacket/vyshka/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/antijacket/vyshka/total?style=flat-square&color=2B2B2E)](https://github.com/antijacket/vyshka/releases)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-2B2B2E?style=flat-square)
![Free](https://img.shields.io/badge/price-free-2B2B2E?style=flat-square)
![English and Russian](https://img.shields.io/badge/language-EN%20%7C%20RU-2B2B2E?style=flat-square)

<a href="https://github.com/antijacket/vyshka/releases/latest/download/Vyshka.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-Vyshka.exe-F09A45?style=for-the-badge&logo=windows&logoColor=white" alt="Download Vyshka.exe" height="44"></a>

[First run](#first-run) · [Features](#features) · [FAQ](#faq) · [Guides](https://github.com/antijacket/vyshka/wiki) · [Support the project](#support) · [Русский](README.ru.md)

<br>

<img src="docs/home.png" width="900" alt="Vyshka home screen">

</div>

<a id="features"></a>
## Features

<table>
<tr>
<td width="50%"><img src="docs/servers.png" alt="Servers"></td>
<td>

### Servers in one table
Your launcher favourites and a search with filters: map, players, in-game time and how long until night, the next restart, queue estimates. One click joins the server and connects its mods.

</td>
</tr>
<tr>
<td>

### Connection you can read
Ping and packet loss while you play, and whose side a spike is on: yours or the server's. Got kicked? Vyshka reads the DayZ log and tells you why in plain words.

</td>
<td width="50%"><img src="docs/connection.png" alt="Connection"></td>
</tr>
<tr>
<td width="50%"><img src="docs/crosshair.png" alt="Crosshair"></td>
<td>

### A crosshair over any game
Your own shapes and colours, a preview through a scope, share codes, and a hotkey to show, hide or switch it. It can pick a crosshair per game and hide while you aim.

</td>
</tr>
<tr>
<td>

### In game
The iZurvive map and a cheat sheet over the game, a corner overlay with the server clock and ping, timers, and a warning before nightfall.

</td>
<td width="50%"><img src="docs/ingame.png" alt="In game"></td>
</tr>
<tr>
<td width="50%"><img src="docs/performance.png" alt="Performance"></td>
<td>

### Performance
While DayZ runs, Vyshka can pause Windows services you don't need and clean the memory cache, then puts everything back when you quit.

</td>
</tr>
<tr>
<td>

### Files & mods
Backups and profiles of your DayZ settings, how much space each Workshop mod takes, broken mod checks and old log cleanup.

</td>
<td width="50%"><img src="docs/mods.png" alt="Files and mods"></td>
</tr>
<tr>
<td width="50%"><img src="docs/discord.png" alt="Discord and streaming"></td>
<td>

### Discord & streaming
Friends see your server, map and players online, with nothing to set up. Streamer mode hides server names and join codes on screen.

</td>
</tr>
<tr>
<td>

### Statistics
How much you play, on which servers and at what time of day, plus optional daily and weekly limits and break reminders.

</td>
<td width="50%"><img src="docs/stats.png" alt="Statistics"></td>
</tr>
</table>

> [!NOTE]
> The crosshair and panels are separate windows drawn on top of the screen, not inside the game. Vyshka never reads the game's memory, loads nothing into it and sends no input.

<a id="first-run"></a>
## First run

1. [Download `Vyshka.exe`](https://github.com/antijacket/vyshka/releases/latest/download/Vyshka.exe) and run it.
2. A short welcome guide opens. Leave **Install Vyshka** on at its last step: Vyshka copies itself to your programs folder, adds Start menu and desktop shortcuts and an entry in Apps for uninstalling. You can delete the downloaded file afterwards.
3. Vyshka keeps itself up to date. Every update is signed by the author, and a file without a valid signature is never installed.

<details>
<summary><b>The browser or Windows shows a warning</b></summary>

<br>

Vyshka is a new app without a paid Microsoft certificate, so your browser and Windows don't know it yet. This happens to almost every small app; it is not a sign of a virus. You only need to do this once.

**The browser says the file isn't commonly downloaded**

- **Chrome:** in the downloads list, click ⋮ next to the file → **Keep**.
- **Edge:** click **…** next to the file → **Keep** → **Show more** → **Keep anyway**.

**A blue window: "Windows protected your PC"**

1. Click **More info** (the link under the text).
2. A line "Publisher: Unknown publisher" and a **Run anyway** button appear. Click it.

**Your antivirus complains**

Vyshka draws over games and, when you ask it to, installs two helpers (for full-screen games and for Performance). Some antivirus apps are wary of that from an app they haven't seen before. Check the file's SHA-256 (below); if it matches, add the file to the exceptions.

</details>

<details>
<summary><b>Check that the file is genuine</b></summary>

<br>

The SHA-256 of every `Vyshka.exe` is listed on its release page. In PowerShell:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Vyshka.exe" -Algorithm SHA256
```

The result must match the one on the release page. Updates inside the app are checked automatically against the author's signature (`Vyshka.exe.sig`).

</details>

<a id="faq"></a>
## FAQ

<details>
<summary><b>Can I get banned for it?</b></summary>

<br>

Vyshka is built not to touch the game: it never reads the game's memory, loads nothing into the game process and never presses keys for you. The crosshair is an ordinary window on top of the screen. That said, no anti-cheat vendor or game developer has approved Vyshka, and nobody can promise what an anti-cheat decides about a third-party tool, so you use it at your own risk.

</details>

<details>
<summary><b>Does it collect any data?</b></summary>

<br>

No. There is no account, no analytics and no tracking, and nothing about you is sent to the author. Your settings stay in `%APPDATA%\Vyshka`. The full list of where Vyshka connects and why is in [PRIVACY.md](PRIVACY.md).

</details>

<details>
<summary><b>Why is the source code closed?</b></summary>

<br>

To keep people from republishing it under another name. Vyshka is still free, and updates are signed, so you always know the file comes from the author.

</details>

<details>
<summary><b>Does it work with games other than DayZ?</b></summary>

<br>

The crosshair, the sensitivity converter and timers work with any game. Servers, connection, mods, sound hotkeys, statistics and the Discord status are made for DayZ.

</details>

<a id="support"></a>
## Support the project

Vyshka is free and will stay free. It is made by one person in their spare time. If it makes your evenings in Chernarus a little better and you'd like to say thanks, you can buy the author a coffee: it gives time for new features and fixes. Every cup is appreciated, and so is a star on this page or telling a friend.

<a href="https://ko-fi.com/antijacket"><img src="https://img.shields.io/badge/Support%20Vyshka-on%20Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support Vyshka on Ko-fi" height="40"></a>

## Feedback

Found a bug or have an idea? In Vyshka press **Settings → Install and updates → Report a bug**, or [open an issue](https://github.com/antijacket/vyshka/issues/new/choose). Questions and ideas are welcome in [Discussions](https://github.com/antijacket/vyshka/discussions), and step-by-step guides live in the [Wiki](https://github.com/antijacket/vyshka/wiki). English and Russian are both fine.

## Requirements and uninstalling

Windows 10 or 11 with .NET Framework 4.8, which is already part of Windows. To uninstall: *Windows Settings → Apps → Vyshka → Uninstall*. Your settings stay in `%APPDATA%\Vyshka`; delete that folder if you don't need them.

---

<div align="center">
<sub>Vyshka is free; the source code is closed. <a href="LICENSE.md">Terms of use</a> · <a href="PRIVACY.md">Privacy</a><br>
Not affiliated with Bohemia Interactive. DayZ is a trademark of Bohemia Interactive.</sub>
</div>
