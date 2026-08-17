# Scheduling and Backups

## Scheduled restarts

Configured as `schedule.restarts` in `pzctl.json`, or from the **Launcher** tab.

```json
{ "enabled": true, "time": "04:00", "warn_minutes": [30, 15, 5, 1] }
```

At each entry in `warn_minutes`, pzctl broadcasts an in-game `servermsg` countdown warning, then restarts at `time`.

Scheduled restarts are the standard answer to memory creep on heavily modded servers, which is why the feature exists.

### Current limitation

Jobs are **daily only** — a single `HH:MM` per job. There is no day-of-week or interval scheduling yet. That is [issue #8](https://github.com/cagatay-softgineer/pzctl/issues/8).

You can approximate other patterns by adding multiple jobs, but not "weekends only" or "every 6 hours".

## Scheduled backups

Configured as `schedule.backups`, same `time`/`enabled` shape. `warn_minutes` does not apply.

Each run:

1. Issues `save` to the server
2. Zips the world save — plus the INI and SandboxVars when `backup.include_config` is true
3. Writes the archive to `backup.dir`
4. Prunes the oldest archives beyond `backup.retention`

Backups run on a separate thread, so a slow archive never delays the scheduler tick.

## Restoring

Each archive on the **Backups** tab has a **restore** button.

Restoring replaces your current world. It cannot be undone from the panel, so it is deliberately guarded.

### What it does

1. Validates the archive — it must be a readable zip containing `Saves/` entries
2. Extracts it to a staging folder **before** touching anything, so a corrupt archive is rejected while your world is still intact
3. Backs up your current world
4. Swaps the restored world into place
5. Restores `servertest.ini`, `servertest_SandboxVars.lua` and `servertest_spawnregions.lua` if the archive contains them

### What it refuses to do

**It will not restore while the server is running.** You get `server is running - stop it before restoring`. Writing over a world the server has open would corrupt it, so stop the server first — pzctl deliberately does not stop it for you, since that would mean disconnecting players from a single button.

A **crashed** server is fine to restore over. That is usually when you want to.

### Your old world is not deleted

The world being replaced is renamed to `<server_name>.replaced-<timestamp>` next to the save folder rather than removed. Together with the automatic pre-restore backup, that means a restore of the wrong archive is itself recoverable.

Two consequences worth knowing:

- A restore creates **one extra backup archive** (the safety copy) each time.
- The `.replaced-*` folders are **never cleaned up automatically**. They are your last line of defence, but they will accumulate — delete old ones by hand once you are confident the restore was correct.

### Confirmation

The panel asks twice: once showing what the archive contains, and once requiring you to type the world name. The API behind it refuses any restore request that does not explicitly set `confirm: true`, so a stray request cannot trigger one.

## Overlap with the game's own backups

This trips people up. **Project Zomboid has its own backup system**, configured in the server INI, entirely separate from pzctl's:

| INI option | Default |
|---|---|
| `BackupsCount` | 5 |
| `BackupsOnStart` | **true** |
| `BackupsOnVersionChange` | true |
| `BackupsPeriod` | 0 (off) |

Because `BackupsOnStart` defaults to **true**, every pzctl-initiated restart already triggers a PZ-side backup on top of anything pzctl does. Combined with scheduled restarts, you can end up with two independent retention policies quietly competing over your disk.

If your backup folder is growing faster than you expect, this is usually why. Reconciling the two is [issue #33](https://github.com/cagatay-softgineer/pzctl/issues/33).

## Disabling for a run

Start with `--no-schedule` to ignore all timed restarts and backups for that session — useful when testing.

## A caution

`backup.dir` defaults to a folder on the same machine, and by default the same drive, as the live save. That protects you from a bad update or a corrupted world; it does **not** protect you from losing the disk. An off-host destination is [issue #5](https://github.com/cagatay-softgineer/pzctl/issues/5).
