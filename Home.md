# pzctl

Supervisor daemon and web control panel for a Project Zomboid dedicated server.

Pure Python 3.11+ standard library — no dependencies, no build step, no framework.

## What it does

- **Supervises** the server process, streaming its console to the panel and to disk
- **Auto-restarts** on unexpected exit, with escalating backoff and crash-loop detection
- **Edits** `servertest.ini` and `SandboxVars.lua` without destroying comments or key order
- **Manages** Workshop mods and their load order
- **Schedules** restarts (with in-game countdown warnings) and backups
- **Bridges** RCON, falling back to the server's stdin when RCON is not configured

## Pages

| Page | Contents |
|---|---|
| [[Installation]] | Getting pzctl into your server directory and running it |
| [[Configuration]] | Every `pzctl.json` key explained |
| [[Web Panel]] | What each tab does |
| [[RCON Setup]] | Enabling RCON and why it matters |
| [[Scheduling and Backups]] | Timed restarts, warnings, and backup retention |
| [[Mods]] | Workshop scanning and load order |
| [[Security]] | Token auth, binding, and exposing the panel safely |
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
