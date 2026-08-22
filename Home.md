# pzctl

Supervisor daemon and web control panel for a Project Zomboid dedicated server.

Pure Python 3.11+ standard library — no dependencies, no build step, no framework.

## What it does

- **Supervises** the server process, streaming its console to the panel and to disk
- **Auto-restarts** on unexpected exit, with escalating backoff and crash-loop detection
- **Edits** `servertest.ini` and `SandboxVars.lua` without destroying comments or key order
- **Applies** many server settings to a running server, without a restart
- **Manages** Workshop mods and their load order, and asks the server whether they need updating
- **Schedules** restarts (with in-game countdown warnings) and backups
- **Restores** a world from any backup, with the current one saved first
- **Shows** the game's own log files, and names the mod they blame for a crash
- **Moderates** players - kick, ban, whitelist and in-game roles, with every action logged
- **Gives items and grants XP**, searching ids read from the game rather than typed by hand
- **Updates itself** - checks for a newer release on request and installs it
- **Updates the game server** through SteamCMD, with a backup taken first
- **Keeps multiple worlds** as named profiles you can switch between
- **Bridges** RCON, falling back to the server's stdin when RCON is not configured

## Pages

| Page | Contents |
|---|---|
| [[Installation]] | Getting pzctl into your server directory and running it |
| [[Docker]] | Running pzctl and the server in a container |
| [[Updating]] | Updating pzctl, and updating the game server via SteamCMD |
| [[Configuration]] | Every `pzctl.json` key explained |
| [[Web Panel]] | What each tab does |
| [[Moderation]] | Kicking, banning, the whitelist and in-game roles |
| [[RCON Setup]] | Enabling RCON and why it matters |
| [[Scheduling and Backups]] | Timed restarts, warnings, and backup retention |
| [[Mods]] | Workshop scanning and load order |
| [[Profiles]] | Keeping a test world beside your live one |
| [[Game data]] | Item and skill catalogs read from the game |
| [[Game master]] | Spawning vehicles, giving items, granting XP |
| [[Resource trends]] | CPU, memory, disk and network graphs |
| [[Security]] | Token auth, binding, and exposing the panel safely |
| [[Diagnosing crashes]] | Finding the mod that broke the server |
| [[Logging]] | Controlling how much the server logs |
| [[Troubleshooting]] | Common failures and what causes them |
| [[Roadmap]] | Planned features and how work is sequenced |

## Design constraints

These are deliberate and apply to any contribution:

- **Standard library only.** No new dependencies without prior discussion (see `CONTRIBUTING.md`).
- **Config edits preserve the file.** Only changed value spans are rewritten; comments, key order, and unknown keys survive byte-for-byte.
- **Game metadata is read, not copied.** Option labels and descriptions come from the installed game's own translation files at request time, so they track your game version rather than going stale.
- **Single admin.** One bearer token, no user accounts or roles.

## Scope

This repository ships the control layer only — not the game server. You need an existing Project Zomboid Dedicated Server install to point it at.

## License

pzctl is released under the [GNU General Public License v3.0](https://github.com/cagatay-softgineer/pzctl/blob/master/LICENSE).

You may use, modify and redistribute it, including commercially. If you distribute it — modified or not — you must do so under the same license and make the source available.

Two things this does **not** cover:

- **Project Zomboid itself.** The game and its dedicated server are not part of this project and carry their own terms. pzctl only reads the game's files and talks to its server.
- **Running a modified pzctl as a service.** GPL-3.0 obligations attach to *distribution*, not to hosting. Someone who modifies pzctl and runs it for others without distributing the code is not required to publish their changes.
