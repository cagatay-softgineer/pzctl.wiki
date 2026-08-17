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

## Updates

pzctl does not currently detect that a Workshop mod has been updated. This matters because Workshop content can desync between host and clients, and the usual fix is restarting the server after an update.

Two approaches are planned: an offline mtime-based indicator ([issue #10](https://github.com/cagatay-softgineer/pzctl/issues/10)) and the game's own `checkModsNeedUpdate` RCON command ([issue #31](https://github.com/cagatay-softgineer/pzctl/issues/31)).

## When a mod breaks your server

Bad Workshop mods are the most common cause of dedicated server crashes. The symptom is usually a crash loop — pzctl restarts, the server dies again, and after `max_restarts` within `restart_window_sec` pzctl gives up and stops trying.

See [[Troubleshooting]].
