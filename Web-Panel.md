# Web Panel

Served at <http://127.0.0.1:8077/> by default. Vanilla HTML/CSS/JS — no framework, no build step.

The header shows server state, uptime, player count, memory use, CPU, free disk and RCON status, along with Start / Restart / Stop / Kill controls. The disk tile turns amber below 10% free.

> **Kill** sends the equivalent of SIGKILL and **skips the world save**. Use Stop unless the server is genuinely wedged.

## Dashboard

- A **Resources** card at the top, charting CPU, memory, disk and network for the
  last two hours, with the server process and the whole machine plotted
  separately - see [[Resource trends]]
- Live console stream (Server-Sent Events) with the full scrollback pzctl has captured
- A command box that sends to RCON when configured, otherwise to the server's stdin
- Quick-command chips for common commands
- Online player list, with kick and ban buttons on each player - see [[Moderation]]
- A moderation card for unbans and Steam ID / IP bans
- A whitelist card: enforce on/off, and adding or removing whitelisted users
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

Active load order, raw ID lists, and a browser of installed Workshop content.

Also a **Check for mod updates** button, which asks the running server whether its mods need updating. Note that the game has no "up to date" reply, so a clean result means "nothing was flagged" rather than confirmation - see [[Mods]].

## Launcher

Daemon settings: identity, profiles, Java and memory, supervision behaviour, game server updates, logging categories, RCON connection details plus a **test** button, schedule job editors, and backup storage.

This is the UI for `pzctl.json` — see [[Configuration]].

## Backups

Lists existing archives and offers a manual **back up now** action.

Each archive has a **restore** button. Restoring replaces the current world, so it is guarded — see [[Scheduling and Backups]] for exactly what it does and what it refuses to do.

## Logs

The game's own log files, read-only. Distinct from the Dashboard console, which is pzctl's live capture of the server process — this tab shows what the **game** writes to disk.

Pick a file from the dropdown to see the end of it. There is an optional auto-refresh, which only polls while the tab is on screen.

The **diagnose crash** button scans every game log for errors and reports which mod they name, if any - see [[Diagnosing crashes]].

### What you will see

Project Zomboid rotates its logs per session with a timestamp prefix, so filenames look like `25-08-17_12-00-00_DebugLog-server.txt` rather than staying constant. pzctl discovers them by pattern and labels what it recognises:

| Label | Contents |
|---|---|
| `console` | `server-console.txt` — boot output and startup errors |
| `debug` | The session debug log, where Java exceptions and mod crashes land |
| `perks` | Skill level changes, when `PerkLogs` is enabled |
| `client actions` | Player actions, per the `ClientActionLogs` INI option |
| `chat`, `admin`, `users`, `commands`, `items`, `map`, `pvp` | The game's other per-session logs |
| `other` | Anything pzctl does not recognise — a new game version or a mod's log still appears rather than being hidden |

Files are listed newest first.

### Only the end of the file

A long-running server's log can reach hundreds of megabytes, so the tab shows the last portion (256 KB) rather than loading the whole thing. When a file is truncated it says *showing the end only*, and the size shown is the **full** file size.

The newest entries are at the bottom, as in the file itself.

### Changing how much is logged

Two controls, covered in full on [[Logging]]:

- **On this tab**, a *set level* form adjusts logging on the **running** server.
- **On the Launcher tab**, a *Logging* card sets the categories passed at launch. Those need a restart.

### Read-only, and contained

This tab cannot modify anything. It can only read files that appear in its own listing — the game's `Logs/` directory and `server-console.txt`. Other files in your Zomboid folder are neither listed nor readable through it.

## A note on config changes

Both files are written atomically, and only the values you actually changed are rewritten — comments, key order, and settings pzctl does not know about are preserved byte-for-byte.

**Sandbox** changes take effect at server boot, so they need a restart.

**Server INI** has two buttons:

| Button | Effect |
|---|---|
| **Save** | Writes the file. The server picks the values up at its next start. |
| **Save & apply live** | Writes the file, then pushes each changed option to the running server over RCON and reloads the options — no restart, nobody disconnected. |

The file is written first either way and stays the source of truth, so a failed live push still leaves correct values on disk.

### What live apply will not do

pzctl does not keep a list of which options are live-applicable — it sends them and reports what the server replies, because the server is the authority on its own behaviour. So the result message is worth reading rather than assuming success.

Options consumed while the server is starting are refused up front and reported as needing a restart, since pushing them could not work:

- `DefaultPort`, `UDPPort`, `RCONPort`, `RCONPassword`, `UPnP`, `IP` — sockets are bound at startup
- `Mods`, `WorkshopItems`, `Map` — content is loaded at startup

Live apply requires RCON. Without it there would be no reply to report, so it refuses rather than claiming a success it cannot verify. See [[RCON Setup]].
