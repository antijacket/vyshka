<div align="center">

<img src="docs/logo.png" width="112" alt="Vyshka logo">

# Vyshka

**A companion app for DayZ: its own in-game map, a crosshair overlay and everything around the game**

A map over the game, servers, connection, performance, mods and your Discord status in one calm window.<br>
Free for Windows 10 and 11.

[![Latest release](https://img.shields.io/github/v/release/antijacket/vyshka?style=flat-square&label=version&color=F09A45)](https://github.com/antijacket/vyshka/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/antijacket/vyshka/total?style=flat-square&color=2B2B2E)](https://github.com/antijacket/vyshka/releases)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-2B2B2E?style=flat-square)
![Free](https://img.shields.io/badge/price-free-2B2B2E?style=flat-square)
![English and Russian](https://img.shields.io/badge/language-EN%20%7C%20RU-2B2B2E?style=flat-square)

<a href="https://github.com/antijacket/vyshka/releases/latest/download/Vyshka.exe"><img src="https://img.shields.io/badge/Download%20for%20Windows-Vyshka.exe-F09A45?style=for-the-badge&logo=windows&logoColor=white" alt="Download Vyshka.exe" height="44"></a>

[The map](#map) · [Features](#features) · [First run](#first-run) · [FAQ](#faq) · [Guides](https://github.com/antijacket/vyshka/wiki) · [Support the project](#support) · [Русский](README.ru.md)

<br>

<img src="docs/home.png" width="900" alt="Vyshka home screen">

</div>

## What is Vyshka?

Vyshka is a small Windows app you keep open next to DayZ. It does the things you would otherwise do in five different places: it shows a full DayZ map over the game on a hotkey, finds a server and joins it with the right mods, tells you whether a lag spike is yours or the server's, explains why you got kicked, keeps your DayZ settings safe, and shows a crosshair if you want one. Everything is in English and Russian, and nothing has to be set up before it works.

<a id="map"></a>
## The map, right over the game

<div align="center">
<img src="docs/map.png" width="900" alt="Vyshka's DayZ map with a hover card">
</div>

<br>

Press a hotkey in DayZ and a full map opens on top of the game. The game is not minimized and keeps running; press the key again or Esc and you're back in it.

- **Built from your own game.** The satellite image, the buildings and the loot come from the DayZ files on your PC, so the map matches your game version and works without internet. No browser, no ads, no account.
- **Chernarus, Livonia and Sakhal.** Vyshka opens the map of the server you're playing on by itself. Nasdara (Badlands) isn't there yet; it's coming in one of the next updates.
- **Loot you can read.** Every building is marked by its loot: civilian, farms, industrial, military, hunting, police, fire stations, medical, and buildings in toxic zones. Bigger marks mean more loot.
- **Events and vehicles.** Heli crash sites, convoys, police cars, other events, vehicle spawns, car wrecks and boats.
- **Everything else you look for.** Wolves, bears, deer and boars, livestock, water (wells, pumps, springs), fuel pumps, toxic zones and the ones that come and go, spawn points, infected areas, planks, landmarks and fruit trees.
- **Hover to see it.** A card shows the object's own 3D model from the game, a view from above, what loot it has and its coordinates.
- **Seasonal by itself.** Christmas trees and Santa's sleigh show only from December 15 to January 15, Halloween infected from October 20 to November 10.
- **Your own marks and a ruler.** Right-click to put a mark, measure a distance, turn on the grid, or type a place name to jump to it.
- **Smooth.** It moves and zooms smoothly, like a map in a browser, with no flicker. When DayZ runs windowed or borderless, it is even faster.
- **Outside the game too.** The same map opens in its own window from the In game page.

<a id="features"></a>
## Features

<table>
<tr>
<td width="50%"><img src="docs/servers.png" alt="Servers"></td>
<td>

### Servers in one table
- Your DayZ launcher favourites and a search with filters: map, first or third person, mods, ping and free slots.
- In-game time and how long until night, the next restart, how many players are in the queue.
- A day's player graph and the hours when the server is usually full.
- **Play** starts DayZ straight on the server and connects its mods; Vyshka can also put in the graphics profile you picked for that server.

</td>
</tr>
<tr>
<td>

### Connection you can read
- Ping and packet loss to the server and to the internet while you play, so you can see whose side a spike is on: yours or the server's.
- **Why you got kicked:** Vyshka reads the DayZ log and names the reason in plain words: a restart, a BattlEye kick, a lost connection.
- **Why the game crashed:** it reads the crash report and tells you where it happened (graphics driver, an overlay, the game itself), how much memory was free and which mods were loaded, and what to try. A summary of crashes over the last 30 days is below.

</td>
<td width="50%"><img src="docs/connection.png" alt="Connection"></td>
</tr>
<tr>
<td width="50%"><img src="docs/crosshair.png" alt="Crosshair"></td>
<td>

### A crosshair over any game
- Dots, crosses, circles and T shapes in any colour, with an outline; a gallery of ready ones.
- A preview over snow, forest, night and sky, so it stays visible everywhere.
- Share a crosshair as a short code, pick one per game, and switch or hide it on a hotkey.
- It can hide while you aim down sights or in the inventory, widen while you fire, and change colour on light backgrounds.
- Sits on the same pixel as DayZ's own crosshair.

</td>
</tr>
<tr>
<td>

### In game
- **The map** (see above) and a **cheat sheet** on diseases, food, crafting and ammo, both over the game on a hotkey.
- **A corner overlay:** server time, ping, players, FPS, the next restart and your timers.
- **Timers** for in-game chores (crops growing, a car being repaired) that you start from the game; a signal when they end.
- **A warning before nightfall** and a hotkey for night brightness.

</td>
<td width="50%"><img src="docs/ingame.png" alt="In game"></td>
</tr>
<tr>
<td width="50%"><img src="docs/performance.png" alt="Performance"></td>
<td>

### Performance
While DayZ runs, Vyshka can:
- pause Windows services you don't need in a match (search indexing, Windows Update, update sharing, SysMain);
- clean the memory cache by a rule you pick, so the game doesn't stutter when memory runs low;
- give DayZ high priority and switch to the High performance power plan.

When you quit, everything goes back as it was. Extra DayZ launch options live here too.

</td>
</tr>
<tr>
<td>

### Files & mods
- Backups of your DayZ settings before a patch, and graphics profiles: Max FPS, Balance and Quality, or your own; fine-tune view distance, scene and terrain detail and shadows beyond the game menu.
- How much space each Workshop mod takes and which ones none of your servers need.
- An integrity check that finds half-downloaded and damaged mods and unsigned files (the reason servers kick you).
- Old logs and crash dumps: see their size and clean them by hand or weekly.

</td>
<td width="50%"><img src="docs/mods.png" alt="Files and mods"></td>
</tr>
<tr>
<td width="50%"><img src="docs/discord.png" alt="Discord and streaming"></td>
<td>

### Discord & streaming
- Your friends see "Playing DayZ", the server, the map and the players online, with nothing to set up.
- Messages to your own Discord channel through a webhook: you joined a server, a slot opened up, the server is nearly empty.
- **Streamer mode** hides server names, IP addresses and join codes everywhere on screen.

</td>
</tr>
<tr>
<td>

### Statistics
- How much you play: by day, by server, your longest sessions and the time of day you play most.
- DayZ news and patches from Steam, with new ones marked.
- Optional daily and weekly limits and break reminders. Vyshka only reminds; it never closes the game.

</td>
<td width="50%"><img src="docs/stats.png" alt="Statistics"></td>
</tr>
</table>

### And a few more things
- **Sound:** DayZ volume on hotkeys (for example "Car" at 30%), quieter while the game is in the background, quiet hours. Discord and music are left alone.
- **Mouse:** convert your sensitivity from another game so aiming feels the same, or measure a game that has no known formula.
- **Notifications:** restarts, a free slot on a full server, updates and breaks, shown where you want them: everywhere, only in game or only in Vyshka.
- **Your way:** dark or light theme, an accent colour, window scale, a simple or advanced mode, every hotkey in one list with clashes marked, and a backup file for all your settings.

> [!NOTE]
> The map, the crosshair and the panels are separate windows drawn on top of the screen, not inside the game. Vyshka never reads the game's memory, loads nothing into it and sends no input.

<a id="first-run"></a>
## First run

1. [Download `Vyshka.exe`](https://github.com/antijacket/vyshka/releases/latest/download/Vyshka.exe) and run it.
2. A short welcome guide opens. Leave **Install Vyshka** on at its last step: Vyshka copies itself to your programs folder, adds Start menu and desktop shortcuts and an entry in Apps for uninstalling. You can delete the downloaded file afterwards.
3. In DayZ, press the map hotkey (you'll find it on the **In game** page) to open the map over the game.
4. Vyshka keeps itself up to date. Every update is signed by the author, and a file without a valid signature is never installed.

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

Vyshka is built not to touch the game: it never reads the game's memory, loads nothing into the game process and never presses keys for you. The map and the crosshair are ordinary windows on top of the screen, and the map only reads the game's files on disk, the same files the game ships with. That said, no anti-cheat vendor or game developer has approved Vyshka, and nobody can promise what an anti-cheat decides about a third-party tool, so you use it at your own risk.

</details>

<details>
<summary><b>Where does the map come from?</b></summary>

<br>

From your own DayZ installation: the satellite image, the buildings, the loot tables, the events and the 3D models are read from the game's files on your PC and drawn by Vyshka. That's why it works offline and follows game updates. A few spots that the game files don't list openly (for example some safe spawn points) were checked against the community map at dayz.xam.nu, and their cards say so.

</details>

<details>
<summary><b>Which DayZ display mode works best with the map?</b></summary>

<br>

Borderless: in DayZ's video settings pick windowed mode at your screen's resolution. Then the map takes the mouse and keyboard fully while it's open and moves faster. In exclusive full screen Windows lets Vyshka draw over the game only through a small helper, which Vyshka offers to install once (it asks for administrator rights). The map hotkey is on the **In game** page.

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

The crosshair, the sensitivity converter and timers work with any game. The map, servers, connection, mods, sound hotkeys, statistics and the Discord status are made for DayZ.

</details>

<a id="support"></a>
## Support the project

Vyshka is free and will stay free. It is made by one person in their spare time. If it makes your evenings in Chernarus a little better and you'd like to say thanks, you can buy the author a coffee: it gives time for new features and fixes. Every cup is appreciated, and so is a star on this page or telling a friend.

<a href="https://ko-fi.com/antijacket"><img src="https://img.shields.io/badge/Support%20Vyshka-on%20Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support Vyshka on Ko-fi" height="40"></a>

## Feedback

> [!TIP]
> **Your feedback is very welcome.** Vyshka is young, and the quickest way to make it better is to hear from the people who play with it. If something breaks, looks wrong on the map, doesn't match your game, or you just miss a feature, please tell me: every report is read, and most fixes land in the next update.
>
> And sorry in advance if something doesn't work as it should. I make Vyshka alone, purely out of enthusiasm, in my spare time, so I can't test every PC, server and mod. Your reports are what fill that gap. Thank you for your patience.

Found a bug or have an idea? In Vyshka press **Settings → Install and updates → Report a bug**, or [open an issue](https://github.com/antijacket/vyshka/issues/new/choose). Questions and ideas are welcome in [Discussions](https://github.com/antijacket/vyshka/discussions), and step-by-step guides live in the [Wiki](https://github.com/antijacket/vyshka/wiki). English and Russian are both fine.

## Requirements and uninstalling

Windows 10 or 11 with .NET Framework 4.8, which is already part of Windows. The map needs DayZ installed through Steam. To uninstall: *Windows Settings → Apps → Vyshka → Uninstall*. Your settings stay in `%APPDATA%\Vyshka`; delete that folder if you don't need them.

---

<div align="center">
<sub>Vyshka is free; the source code is closed. <a href="LICENSE.md">Terms of use</a> · <a href="PRIVACY.md">Privacy</a><br>
Not affiliated with Bohemia Interactive. DayZ is a trademark of Bohemia Interactive.</sub>
</div>
