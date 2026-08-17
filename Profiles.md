# Profiles

A profile is one server: its own settings, its own world. Keeping a test profile beside your live one lets you try mod changes without touching the world people play on.

The **Profiles** card on the Launcher tab lists them, switches between them, and creates new ones.

## What a profile is

Project Zomboid ties everything to the server name. A profile called `testworld` means:

```
Zomboid/Server/testworld.ini
Zomboid/Server/testworld_SandboxVars.lua
Zomboid/Server/testworld_spawnpoints.lua
Zomboid/Server/testworld_spawnregions.lua
Zomboid/Saves/Multiplayer/testworld/
```

## Switching is safe

Switching **moves nothing**. pzctl derives every one of those paths from the profile name, so changing profile is a single settings change — your files stay exactly where they are, under both names.

The server has to be stopped first, since it is running the current world.

Once switched, the Server INI tab, the Sandbox tab, backups and everything else all follow the new profile automatically.

## Creating one

Type a name and press **Create**.

- **start fresh** — nothing is written. The server generates default settings and a new world the first time it starts with that profile.
- **copy `<name>`** — duplicates that profile's settings files under the new name.

Copying takes the **settings only, not the world**. The new profile starts with an empty map. Duplicating a save can mean copying gigabytes, which is not something that should happen from a button press without warning.

## Switching to a name that does not exist

That is how you make a new profile, and it is fine — but it is also what a typo looks like.

If you switch to a profile with no config, pzctl says so:

> `<name>` has no config yet — the server will generate a fresh world and default settings the first time it starts

If you expected an existing world and see that message, **check the spelling before starting the server**. Starting it will create a genuinely new, empty world under the misspelled name. Your original is untouched and still there under its correct name — switch back to it.

## Renaming and deleting are not offered

Deliberately.

**Renaming** a profile means renaming all four config files plus the save folder, as one unit. Miss any of them and Project Zomboid does not report an error — it generates fresh defaults for whatever is missing, which looks exactly as though the world was wiped.

**Deleting** a profile means deleting a world.

Both are one misclick away from unrecoverable, so pzctl leaves them to you and a file manager, where you can see what you are doing. If you rename, move every file in the list at the top of this page together.

## Naming rules

A profile name becomes a filename, so pzctl only accepts letters, digits, spaces, hyphens and underscores. Dots, slashes and other punctuation are refused.
