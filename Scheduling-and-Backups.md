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

**There is no restore workflow in the panel.** Backups are archives you restore by hand: stop the server, unpack over your save directory, restart.

Adding a guarded restore flow is [issue #4](https://github.com/cagatay-softgineer/pzctl/issues/4).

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
