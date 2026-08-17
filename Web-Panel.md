# Web Panel

Served at <http://127.0.0.1:8077/> by default. Vanilla HTML/CSS/JS — no framework, no build step.

The header shows server state, uptime, player count, memory use and RCON status, along with Start / Restart / Stop / Kill controls.

> **Kill** sends the equivalent of SIGKILL and **skips the world save**. Use Stop unless the server is genuinely wedged.

## Dashboard

- Live console stream (Server-Sent Events) with the full scrollback pzctl has captured
- A command box that sends to RCON when configured, otherwise to the server's stdin
- Quick-command chips for common commands
- Online player list
- Upcoming scheduled jobs
- Key filesystem paths

## Server INI

Edits `servertest.ini`.

Options are annotated from the game's own translation files (`media/lua/shared/Translate/EN/UI.json`), read at request time rather than copied into pzctl — so labels track your installed game version.

- Real option names rather than raw keys, with the raw key still shown so you can match it against a wiki or guide
- The game's own descriptions, where they exist
- Options grouped into categories (Population, Loot, Vehicles, Safehouses, RCON, …) with jump-to chips
- Search that matches description text as well as names
- A "modified only" filter

Anything the game has no metadata for — including keys added by mods or a future update — still renders with a prettified name and lands in an "Other" group rather than disappearing.

## Sandbox

Edits `servertest_SandboxVars.lua`, annotated from `Sandbox.json` the same way.

Additionally:

- **Dropdowns instead of magic numbers.** Enum vars render as pickers, so `Zombies = 4` reads as "4 — Normal".
- **Comparison against the shipped Apocalypse preset.** Fields show the preset value, mark themselves when they differ, and offer a one-click reset.
- **Scale hints** on numeric fields ("1.0 = unchanged", "in in-game hours"), derived from the key name so they never contradict the game's own description.

## Mods

See [[Mods]].

## Launcher

Daemon settings: identity, Java and memory, supervision behaviour, RCON connection details plus a **test** button, schedule job editors, and backup storage.

This is the UI for `pzctl.json` — see [[Configuration]].

## Backups

Lists existing archives and offers a manual **back up now** action.

Each archive has a **restore** button. Restoring replaces the current world, so it is guarded — see [[Scheduling and Backups]] for exactly what it does and what it refuses to do.

## A note on config changes

Changes to the INI and SandboxVars take effect **at server boot**, so they need a restart. Both files are written atomically, and only the values you actually changed are rewritten — comments, key order, and settings pzctl does not know about are preserved byte-for-byte.
