# Privacy

[Русская версия](PRIVACY.ru.md)

**Short version:** Vyshka has no account, no analytics and no tracking. It never sends anything about you or your PC to the author. Everything it stores stays on your computer.

## What stays on your computer

Settings, crosshairs, favourite servers, play time statistics, notes and backups are kept in `%APPDATA%\Vyshka`. The map windows keep their own browser data in `%LOCALAPPDATA%\Vyshka`. Nothing of this is uploaded anywhere. Delete the folders and it is gone.

Vyshka reads DayZ's own files (settings, logs, crash reports, Workshop mods) to show them to you. It never reads the game's memory and loads nothing into the game.

## Where Vyshka connects, and why

Every request is a plain web or game query. Each one carries the usual technical details any program sends (your IP address, and the user agent `Vyshka/<version>`) and nothing else.

| Where | When | Why |
|---|---|---|
| `github.com`, `api.github.com` | at start and every 6 hours | check for a new version and download it (with its signature) |
| `dayzsalauncher.com` | when you open or refresh Servers | the list of DayZ servers and a server's details |
| DayZ servers themselves | when you look at a server or play | ping, players and mods, the same query the game launcher sends |
| `api.steampowered.com` | shortly after start and every 6 hours; on Files & mods | DayZ news; whether your Workshop mods have updates |
| `1.1.1.1`, `8.8.8.8` | only while the Connection test runs | a ping to tell your connection's lag from the server's |
| `izurvive.com`, `dayz.xam.nu` | only when you open the map | the map site, in an Edge window like a normal visit |
| Discord on your PC | while DayZ runs, if Discord is open | your game status, through Discord's local connection |
| Your Discord webhook | only if you add one | the messages you set up, to your own channel |

The Discord status shows the server, the map, the player count and the in-game time. Your friends' Discord apps load the small Vyshka picture in it from GitHub and Discord. In streamer mode the server name is hidden.

## Reporting a bug

"Report a bug" opens a form on GitHub in your browser, with the Vyshka version and Windows version filled in. After a crash it can add the error text, with your Windows user name taken out of any paths. Nothing is sent until you read the form and press Submit yourself.

## Questions

Open an [issue](https://github.com/antijacket/vyshka/issues/new/choose).
