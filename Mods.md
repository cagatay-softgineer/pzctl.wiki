# Mods

The **Mods** tab manages Workshop mods and their load order.

## How it works

pzctl scans `steamapps\workshop\content\108600` for what is **actually installed** on disk, reading each mod's `mod.info`. It makes no network calls — no Steam API, no Workshop metadata fetch. This keeps pzctl dependency-free and functional offline, at the cost of not knowing a mod's Workshop title, thumbnail, or update status.

The tab shows:

- The active load-order list, reorderable with the arrows
- Raw ID textareas for `Mods` and `WorkshopItems`
- A searchable browser of installed Workshop content

Saving keeps `Mods` and `WorkshopItems` in sync when you add or remove a mod.

## The two lists are not the same thing

This is the most common source of confusion:

| INI key | Contents | Order matters? |
|---|---|---|
| `WorkshopItems` | Numeric Workshop **IDs** to download | No |
| `Mods` | Logical **mod IDs** to load | **Yes** |
| `Map` | Map folders, in priority order | **Yes** |

They are not one-to-one — a single Workshop item can contain several mods, and the IDs in each list look completely different.

## Load order

Load order is top-to-bottom in the `Mods` list. The conventional ordering is:

1. Libraries and frameworks
2. Content mods
3. Patches and overrides

A mod that depends on a library must load **after** it. Get this wrong and the server typically throws null errors at startup rather than telling you which mod is unhappy.

Separate IDs with **semicolons**, not commas — a comma is a common and confusing mistake.

## Map mods

Map mods need their folder listed in `Map` as well as the mod being present in `Mods`. A `Map` entry whose mod is missing or misordered is a documented cause of startup failures. Linting for this is [issue #11](https://github.com/cagatay-softgineer/pzctl/issues/11).

## Checking for mod updates

The **Check for mod updates** button on the Mods tab asks the server itself, using its `checkModsNeedUpdate` command.

This matters because Workshop content desyncs between host and clients when a mod updates, and the fix is restarting the server so it picks up the new version.

The server must be running.

### The answer does not come back immediately

The command does not reply with a result. It replies:

> Checking started. The answer will be written in the log file and in the chat

The real answer appears in the server's log a little later. pzctl sends the command and then watches the logs for it, which is why the button sits on "asking the server..." for a few seconds rather than answering at once.

### Reading the result

| What you see | What it means |
|---|---|
| **mods need updating** | The server said so. Restart it to pick up the new versions. |
| **no update announced** | The server did not report a problem within the check window. |

That second row is worded carefully, and the wording is the point.

**Project Zomboid has no "mods are up to date" message.** The command only ever announces a problem. So "no update announced" means exactly that — no warning arrived. It is *not* confirmation that your mods are current, because the same silence would result from a check that failed, a log pzctl could not read, or an answer that took longer than the window.

pzctl will not tell you your mods are up to date, because the server never tells pzctl that. Treat a clean result as "nothing was flagged", not as an all-clear.

### If RCON is not configured

This check needs the server running and reachable. An offline indicator based on comparing Workshop folder timestamps is planned for the case where RCON is unavailable or the server is stopped — [issue #10](https://github.com/cagatay-softgineer/pzctl/issues/10).

## When a mod breaks your server

Bad Workshop mods are the most common cause of dedicated server crashes. The symptom is usually a crash loop — pzctl restarts, the server dies again, and after `max_restarts` within `restart_window_sec` pzctl gives up and stops trying.

See [[Troubleshooting]].
