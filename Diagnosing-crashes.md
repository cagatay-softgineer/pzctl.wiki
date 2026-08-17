# Diagnosing crashes

The **diagnose crash** button on the [[Web Panel|Logs]] tab reads the game's logs and reports which mod, if any, they blame.

Bad Workshop mods are the usual cause of a dedicated server that will not stay up. This is the first thing to try when that happens.

## What it does

It reads the end of every game log and looks for two things the game writes itself.

**Its own attribution on stack trace lines:**

```
function: onTick -- file: Bad.lua line # 42 | MOD: SuperCoolMod
```

**Workshop file paths**, which name both the Workshop item and the mod folder:

```
...\steamapps\workshop\content\108600\2101234567\mods\FirearmsExpansion\media\lua\Foo.lua
```

Both name a mod outright. Nothing is inferred.

Frames marked `| Vanilla` are base-game code and are never blamed on a mod.

## Reading the result

Each mod found is listed with **how** it was named and whether it is currently in your load order:

- **in your load order** — this one is worth disabling first
- **not in your current load order** — the mention is probably from an older session still present in the log, not a live problem

Error excerpts are shown underneath regardless, so you can read what actually happened.

If more errors were found than are displayed, the count says so — "showing 15 of 240". A crash loop produces a lot of them, and the total is a useful signal on its own.

## It will not guess

**If the logs do not name a mod, pzctl names nobody.** You will see:

> No mod is named in the logs. The errors below may still be informative, but pzctl will not guess at a culprit.

It does not blame the mod you added most recently, or the last one in your load order, or the one that "looks suspicious". Two reasons:

- pzctl keeps no record of when mods were added or reordered, so it genuinely does not know what is recent.
- A confident wrong answer costs you more than no answer. You would disable an innocent mod, restart, crash again, and have lost time while the real cause sat untouched.

So a blank result is not a failure of the tool. It means the evidence is not there.

Two things to try next:

- **Turn the logging up** and reproduce the crash, so the next attempt has something to read — see [[Logging]].
- **Bisect your mod list** by hand: halve it, start, repeat. Tedious, but conclusive.

## What it does not cover

- **Crashes that leave nothing in the log.** An out-of-memory kill or a hard process death may not write a stack trace at all. Check memory settings — see [[Troubleshooting]].
- **Mods that break other mods.** The log names where the error surfaced, which is not always where the problem originates. A mod named repeatedly is a strong lead; a mod named once may be the victim of a conflict.
- **Deciding for you.** It reports evidence. Disabling and restarting is yours to do.

## Related

- [[Web Panel]] — the Logs tab this lives on
- Checking whether mods need updating, on the Mods tab — see [[Mods]]
- [[Troubleshooting]] — crash loops and their other causes
