# Game data

pzctl reads the installed game's own files to build searchable catalogs of **items** and **skills**. Nothing is baked into pzctl, so what you see matches the build you have — including anything mods add.

These back the [[Game master]] tools - the item search and the skill picker. They are also readable directly:

| Endpoint | Returns |
|---|---|
| `GET /api/game/items` | Items, with `search`, `limit` and `offset` |
| `GET /api/game/perks` | Skills, with their internal ids |

## Skills: the id is not the name

This is the reason a picker exists at all. The identifier a command needs is often **not** the name shown in game:

| Internal id | Shown as |
|---|---|
| `Blunt` | Long Blunt |
| `SmallBlunt` | Short Blunt |
| `SmallBlade` | Short Blade |
| `Sprinting` | Running |
| `Doctor` | First Aid |
| `Woodwork` | Carpentry |

Type "Running" where `Sprinting` is expected and the command fails quietly. The catalog reads both from the game's own translations, so pzctl always sends the identifier the server wants.

Two oddities worth knowing, both real in Build 42:

- **`Woodwork` and `Carpentry` both exist**, both labelled "Carpentry" — the legacy id alongside the current one.
- **`PlantScavenging` does not exist.** It was replaced by `Foraging`. Guides written for Build 41 still name it.

## Items

Items are read from the game's script files and named from its translations. On a Build 42 install that is around **5000 items**.

Search matches both the display name and the id, so "firefighter" and `Base.Axe` both find the Firefighter Axe.

A modded item with no translation falls back to the name in its own script, so it still appears with something readable rather than a bare id.

## There are no item icons

pzctl cannot show you item pictures, and this is not a limitation that can be worked around.

**A dedicated server does not ship any.** There is no textures directory, no item PNGs, and no packed texture archives. The scripts name an icon for each item, but the images those names point at are simply not installed — a headless server never draws anything, so it has no use for them.

Showing icons would mean requiring you to install the full game alongside your server and point pzctl at it. That is a much worse setup story for a picture next to a name, so pzctl does without.

## Speed

Reading around a thousand script files takes roughly ten seconds. pzctl does it once and caches the result, so searches after that are instant.

The cache watches the modification times under the scripts folder. **Install or update a mod and the catalog rebuilds itself** on the next search — you do not need to restart pzctl or clear anything.

## If the catalogs are empty

You will see a message about the game scripts not being found, naming the path it looked in.

That means pzctl is not sitting inside your Project Zomboid server directory. It reads the game's files from its own location on disk, so it has to live there. See [[Installation]].
