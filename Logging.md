# Logging

How much the game server writes to its logs, and how to change it.

This is usually the first thing to reach for when [[Diagnosing crashes]] comes back with nothing — turning the relevant category up gives the next attempt something to find.

## Two controls

| Where | What it does | Takes effect |
|---|---|---|
| **Launcher tab → Logging** | Sets the categories passed on the command line (`-debuglog` / `-disablelog`) | At the next server start |
| **Logs tab → set level** | Adjusts logging on the server that is running now | Immediately |

The launcher settings live in `pzctl.json` under `logging` and persist. The runtime control is a one-off for the current session — it is not remembered, and a restart returns to whatever the launcher settings say.

## Categories

The names are the game's own `DebugType` values. Enter one per line on the Launcher tab.

**pzctl does not offer a fixed list of them**, and that is deliberate. There is no authoritative published enumeration, and the set differs between game builds. A dropdown would look authoritative while quietly leaving out whatever it did not know about, and you would have no way to enable a category that genuinely exists.

So pzctl passes what you type through to the server and lets the server decide whether it recognises it. Names that appear in the documentation, as a starting point:

`All`, `General`, `Network`, `Sound`, `Lua`, `Mod`

If a category is wrong, the effect is simply that nothing changes for it — the server ignores what it does not know.

## What is rejected

A category name ends up on the server's command line, and the runtime type and level end up inside an RCON command. So pzctl only accepts plain identifiers — letters, digits and underscores.

Anything else is refused before it is used. `Network -adminpassword hunter2` is not a category name; it is an attempt to append an argument to the server launch, and it does not get through.

If a value already saved in `pzctl.json` is malformed, the flag is **left out entirely** rather than passed along. A bad launch flag can stop the server booting at all, which is a far worse outcome than logging at the wrong level.

## Turning it down

`-disablelog` is worth knowing about for a busy server. A noisy category fills the log with entries you will never read, which makes the entries you *do* need harder to find and grows the files on disk.

`All` in the disable box quiets everything the flag governs — useful when you know exactly which one category you want and would rather not wade through the rest.

## Where the output goes

Nowhere different — this changes the *volume*, not the destination. Everything still lands in the game's own logs, readable from the **Logs** tab. See [[Web Panel]].
