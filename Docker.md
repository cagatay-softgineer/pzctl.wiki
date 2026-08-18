# Docker

Runs pzctl and a Project Zomboid dedicated server in one container. The game is installed for you.

```
docker compose up -d
```

Then open <http://localhost:8077/>. The access token is printed in the container log:

```
docker compose logs pzctl
```

## What happens on first start

The image does **not** contain the game. On first start it runs SteamCMD and installs the dedicated server (Steam app 380870, anonymous login — you do not need to own the game) into a volume.

That first start therefore takes a while and downloads several gigabytes. Later starts reuse what is already there.

By default it also checks for a server update every time it starts. To pin a version instead, set `UPDATE_ON_START: "0"` in `docker-compose.yml`.

## Where things live

Two volumes, and it is worth knowing which is which:

| Volume | Holds | Losing it means |
|---|---|---|
| `pz-server` → `/pz` | The server install and its Workshop mods | Re-downloading the game |
| `pz-data` → `/data` | **Your worlds**, server config, backups | Losing your save |

`pz-data` is the one to back up. See [[Scheduling and Backups]] — and consider pointing the secondary backup destination at a path outside Docker entirely.

## Ports

| Port | For |
|---|---|
| 8077/tcp | The panel |
| 16261/udp, 16262/udp | The game — players connect here |

RCON is deliberately **not** published. It is unencrypted and carries the admin password; pzctl reaches it inside the container, and nothing outside needs to.

## Stopping it

`docker compose down` and `docker compose stop` both stop the world cleanly. pzctl saves and quits the server before exiting.

The compose file sets `stop_grace_period: 120s` for this. **Do not lower it.** pzctl waits up to 90 seconds for the world to save, and Docker's default grace period is 10 seconds — which would kill the server mid-save and lose whatever had not been written.

If you run the container by hand rather than through compose, pass `--stop-timeout 120`.

## Updating

Two separate things, as ever — see [[Updating]].

**The game server** updates on container start, or from the panel.

**pzctl itself** should be updated by pulling a new image and recreating the container:

```
docker compose build --pull
docker compose up -d
```

The panel's own upgrade button works, but the change lives only in the running container: recreate it and you are back to whatever the image holds. Prefer rebuilding.

## The panel is on 0.0.0.0 inside the container

That is normal for a container — it is how Docker publishes the port — but it means **the access token is the only thing protecting the panel** on whatever interface you published to.

If you have mapped 8077 to a public address, treat it exactly as you would [[Security]] describes for `--host 0.0.0.0`: put it behind something, or use the tunnel support instead.

## If the Mods tab is empty

pzctl finds Workshop content by walking up from its own location, so the container mirrors Steam's own directory shape:

```
/pz/steamapps/common/pzserver     the server, with pzctl inside it
/pz/steamapps/workshop/content/   where mods are looked for
```

If you have changed `PZ_SERVER_DIR` to something that does not sit under a `steamapps/common/` parent, mod discovery will find nothing and say nothing. Keep the default unless you have a reason.

## What has not been tested

The image is built and checked on every commit — steamcmd present, Python new enough, paths resolving correctly.

**It has not been run against a live server for a full session.** The first launch on a real host is the part still to be proven, so treat an early run as something to watch rather than to leave unattended.
