# Game master tools

Actions that change the game world rather than administer the server: giving items and granting XP.

Everything here runs through the game's own admin commands and needs the server running.

## Give item

The **Give item** card on the Dashboard puts an item into a player's inventory.

Type part of a name in the search box, press **select** on the result you want, set a quantity, then **Give**.

### Search by the name, not the id

The command underneath needs an id like `Base.Axe`. There are around **5000 of them** on a Build 42 install, which is why admins normally keep a wiki tab open to copy one.

Search instead. Type "axe" and you get every match, each showing the id it will send beside the name — so you can still cross-reference a guide, and you can see exactly what is going to the server.

Modded items appear automatically, since the list is read from your install rather than baked into pzctl. A modded item with no translation shows the name from its own script.

### A bare name will not work

`Axe` is not an item id; `Base.Axe` is. If you somehow send the short form, the server accepts the command and does nothing — so pzctl refuses it up front and tells you, rather than letting it fail silently.

This is why picking from the results matters: the id is filled in for you.

### Quantity

Capped at 1000 per grant. Spawning tens of thousands of items will bog a server down, and a number that large is almost always a typo.

### No pictures

A dedicated server ships no item textures, so there is nothing to show. See [[Game data]].

## Grant XP

The **Grant XP** card on the Dashboard gives a player experience in a skill.

Pick the player, pick the skill, enter an XP amount, press Grant.

### The skill list is not a guess

The dropdown is read from your game install, so it matches the build you are running and includes anything mods add. It is never a list baked into pzctl.

That matters because **the id a command needs is frequently not the name you see in game**:

| Shown in game | Id actually sent |
|---|---|
| Running | `Sprinting` |
| First Aid | `Doctor` |
| Long Blunt | `Blunt` |
| Short Blunt | `SmallBlunt` |
| Carpentry | `Woodwork` |

Type "Running" into a console and the server accepts the command and does nothing — no error, no XP, no clue why. Picking from the list avoids that entirely. Where the id differs from the name, the dropdown shows both, so you can see what is being sent.

Two quirks that are real in Build 42:

- **Carpentry appears twice** — as `Woodwork` and as `Carpentry`. Both exist in the game data.
- **`PlantScavenging` is gone.** It is `Foraging` now. Guides written for Build 41 still name the old one.

### Not everything in the list is a skill

The list also contains entries like `Combat`, `Agility` and `Crafting`, which are headings the game uses to group skills rather than skills you can grant.

pzctl does not filter them out, and that is deliberate: **nothing in the game data marks which is which.** Guessing would risk hiding a skill that is real. If you pick one of these, the server declines it and says so — harmless, and the message tells you.

### XP, not levels

The amount is **experience points**, not a level. How much XP a level takes varies by skill and by how many levels the player already has, so there is no fixed conversion.

**Negative amounts are allowed** — if you granted too much, grant the difference back. Zero is refused, since it is always a mistake.

### There are no skill icons

For the same reason there are no item icons: a dedicated server ships no textures. See [[Game data]].

## Requirements

The server must be running. Commands go over RCON when configured, otherwise to the server console — but without RCON you will not see the server's reply. See [[RCON Setup]].

Every grant is written to the pzctl console log, as with [[Moderation]] actions.

## Not yet available

Vehicle spawning, teleporting, weather control, horde spawning and player state toggles are all planned — see the [Game Master Tools milestone](https://github.com/cagatay-softgineer/pzctl/milestone/8). All of them work today by typing the command into the Dashboard console box.
