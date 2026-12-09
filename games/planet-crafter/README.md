# The Planet Crafter server

Persistent dedicated server for [The Planet Crafter](https://store.steampowered.com/app/1284190/), based on the community project
[`perara/planet-crafter-dedicated-server`](https://github.com/perara/planet-crafter-dedicated-server) (GPL-3.0-or-later).

The game has no official dedicated server. **No image is built in this repository**: `docker-compose.yml` runs the upstream image
`ghcr.io/perara/planet-crafter-dedicated-server`, pinned to a tag. Players use the unmodified game; no mod is needed on the client.

## How it works

- The server reads the game tables from the game files (the folder with `Planet Crafter.exe`), mounted read-only on `/game`.
  The files must be present at every start.
- The game is **account-bound**: SteamCMD refuses anonymous downloads (`No subscription`). Do not put Steam credentials on the VPS.
  Download the game on a PC with the account that owns it and copy it to the VPS with `pc/updateGaming.sh`.
- Do not use the image's `STEAM_USER` download mode on the VPS: it leaves a Steam session in `/data/home`.

## Known issue: game 2.206

The game was updated on 2026-12-08 (version 2.206, Unity 6000.3, build `27227092`). Server `0.8.10` fails to read these files
(`read-game: PlayerSettings is not Unity 6000.3.27f2's`) and the container does not start. This is an upstream issue, tracked in the
upstream repository (issue 22): wait for a server release that supports 2.206, then change the image tag in `docker-compose.yml`.
Downgrading the game does not help, because players' clients update automatically and must match the server version.

## Prerequisites

1. On the PC, enable the target and run the updater (it asks for the Steam password and Steam Guard code in the terminal):

   ```bash
   PLANET_CRAFTER_ENABLED=1 ASSETTO_CORSA_ENABLED=0 SUBNAUTICA_ENABLED=0 ./pc/updateGaming.sh
   ```

   Files land in `/opt/gaming/planet-crafter-game` on the VPS (about 7 GB). The target is disabled by default.
   Manual alternative on a machine that owns the game:

   ```bash
   steamcmd +@sSteamCmdForcePlatformType windows +force_install_dir <dir> +login <steam_user> +app_update 1284190 validate +quit
   ```

2. On the VPS, open the game port: `./vps/configureGaming.sh` adds `7777/udp` (`PLANET_CRAFTER_GAME_PORT`). Docker publishes ports through its own iptables rules, so UFW cannot restrict this port and it is reachable even without the UFW rule.
3. Optional: create the data directory owned by UID/GID `1000` (`sudo install -d -o 1000 -g 1000 /opt/gaming/planet-crafter`). The entrypoint also fixes ownership of `/data` at start; this step only matters if you run the container with `--user`.

## Deploy

```bash
docker compose up -d        # from games/planet-crafter
docker logs -f planet-crafter
```

On Coolify, deploy `docker-compose.yml` as a Docker Compose resource and set the variables below if needed.

| Variable | Default | Purpose |
|---|---|---|
| `PLANET_CRAFTER_DATA_DIR` | `/opt/gaming/planet-crafter` | Server data (`/data`) |
| `PLANET_CRAFTER_GAME_DIR` | `/opt/gaming/planet-crafter-game` | Game files (`/game`, read-only) |
| `PLANET_CRAFTER_GAME_PORT` | `7777` | Published UDP game port |
| `PLANET_CRAFTER_ADMIN_PORT` | `7782` | Admin HTTP port, bound to `127.0.0.1` |

While `/game` is empty the server exits with `no game in /game` and `restart: unless-stopped` makes the container loop. Copy the game first.

If the first start finds no save in `/data/worlds`, it creates a new world (planet Prime by default; uncomment `command` in the compose
file to choose another planet, for example `--planet Selenea`). If saves exist, the most recent one is loaded.

## DLC planets

- **Nothing more to download or copy.** The DLC are Steam apps without a depot of their own: the planets' scenes are in the base
  game's depot (`1284192`), so `pc/updateGaming.sh` already fetches everything. The server reads them when it extracts the tables.
- **Supported by server `0.8.10`:** Humble and Toxicity. Magnetaris (released 2026-12-08) is not known to this version. Check the
  upstream release notes before declaring it.
- **Ownership is your declaration.** The server cannot ask Steam about an account (it runs with `PCDS_STEAM=off`), so list the DLC
  planets you own in the rule `world.dlcPlanets`. It is empty by default; a world on a DLC planet does not start unless the planet is
  listed, and players can only travel to the listed ones.
- **Set it while the server runs** (the command talks to the admin API; it applies at once and is saved in `/data/rules.json`):

  ```bash
  docker exec -u 1000:1000 planet-crafter pcds rules set world.dlcPlanets=Humble,Toxicity
  docker exec -u 1000:1000 planet-crafter pcds rules set world.dlcPlanets=null   # back to none
  ```

  `/api/status` shows the planets as `dlcPlanets`.
- **Importing a save made on a DLC planet:** that world refuses to start until the planet is listed, so the server never becomes
  reachable for the command above. Stop the container and write the rule in `/data/rules.json` first (upstream format: dotted rule
  names as keys, for example `{"world.dlcPlanets": ["Humble", "Toxicity"]}`; untested here), then start the server.
- **New worlds** on a DLC planet cannot be created with `world new --planet` (Prime and Selenea only): import a save made on that planet.
- A DLC world needs the planet's ground in the tables. After a game update, run `docker restart planet-crafter` so the tables are
  extracted again; a world on a DLC planet with empty ground would run on an empty planet.
- There is no compose variable for this: the rule lives in `rules.json`, not in `server.env`, and a name in `server.env` that is not a
  setting stops the server at start.

## Network

- Game: `7777/udp`, published directly on the host. Traefik routes HTTP(S) by host name and cannot route this UDP traffic, so there are
  no Traefik labels. The protocol is neither encrypted nor authenticated: anyone who knows the IP address can join under any name.
  Restrict who can join with `access.json` in the data directory (`allowedIPs`, `whitelist`; see the upstream documentation).
- Admin: `7782/tcp` HTTP with a token (stored in `/data/server.env`), bound to `127.0.0.1` on the host. Reach it through an SSH tunnel:
  `ssh -L 7782:127.0.0.1:7782 <ssh_user>@<vps_host>`. Inside the container the API listens on `0.0.0.0`, so other containers on the same
  Docker network can reach it (token only): keep this service off shared networks.
- StarRupture and Abiotic Factor also use `7777/udp`; run one game at a time, or change `PLANET_CRAFTER_GAME_PORT` (and the UFW port).
- Players connect with the host's IP address. The client and server game versions must match.

## Operations

Commands while the server **runs** go through `docker exec` (as UID `1000`, so files in `/data` keep the right owner):

```bash
docker exec -u 1000:1000 planet-crafter pcds <command>
```

Useful commands: `status`, `doctor`, `check-settings`, `worlds`, `save`, `backup list`.

For actions that need the server **stopped**, use a throwaway container on the same volumes:

```bash
docker run --rm -it --read-only --cap-drop ALL --security-opt no-new-privileges:true \
  --entrypoint /opt/pcds/pcds -e PCDS_STEAM=off --user 1000:1000 \
  -v /opt/gaming/planet-crafter:/data -v /opt/gaming/planet-crafter-game:/game:ro \
  ghcr.io/perara/planet-crafter-dedicated-server:0.8.10 <command>
```

- **Saves**: autosave every 5 minutes (`save.autosaveMinutes`), a save on shutdown (`stop_grace_period: 90s`), and a dated backup every
  60 minutes (24 kept) in `/data/worlds/backups`.
- **Empty server**: the world keeps running by default. Set `world.pauseWhenEmpty=true` to freeze it.
- **Import a save** (Windows folder `%USERPROFILE%\AppData\LocalLow\MijuGames\Planet Crafter\`): copy the file to
  `/opt/gaming/planet-crafter/SAVE.json`, run `world import /data/SAVE.json` and `world use NAME`, then `docker restart planet-crafter`.
- **Restore a backup**: the tool refuses to restore while the server runs, and keeps the previous world as `<world>-replaced-<time>.json`.

  ```bash
  docker stop planet-crafter
  # throwaway container, with -it (or add --yes to skip the confirmation):
  #   ... <image> backup restore NAME
  docker start planet-crafter
  ```

- **Off-VPS copy**: backups live on the same disk as the server. Regularly copy `worlds/` (and `rules.json`, `access.json`) off the VPS.
  `server.env` holds the admin token: leave it out of the copy or encrypt it.
- **Update the game**: rerun `pc/updateGaming.sh`, then `docker restart planet-crafter` (tables are extracted again).
- **Update the server**: change the image tag and redeploy. `pcds upgrade` works in place but stores the release in `/data/bin`, which
  **takes precedence over the image tag**, so the pinned tag no longer describes what runs. Roll back with `pcds upgrade vX.Y.Z --restart`.
  Keep the `update.auto` rule at `false` (the default).
- Never commit `/data` (it holds `server.env` with the admin token), saves or game files.

## Tests

| Check | Status |
|---|---|
| Compose YAML parses | done |
| Start with the hardened settings (read-only root, `cap_drop ALL`, tmpfs) | done, image `0.8.10` |
| Empty `/game` exits 1 with `no game in /game` | done |
| `worlds`, `backup list`, `doctor`, `check-settings` without a game | done |
| `docker compose config` | not done (Compose plugin missing locally) |
| Table extraction, save, restart persistence with real game files | to do (needs the game files and a server release that supports 2.206) |
| DLC planets (Humble, Toxicity): `world.dlcPlanets`, DLC world import | to do (needs the game files) |
| `rules set` before the first start | not possible: it needs the running server (checked) |
| Game version vs upstream "tested with 2.103" | blocked: current game is 2.206 and server `0.8.10` cannot read it |
| Real connection by IP from a second client | to do |
