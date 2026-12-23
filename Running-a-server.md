# Running a server

[← Home](https://github.com/AshenAF92/crimesight-revival/wiki/Home) · [Español](https://github.com/AshenAF92/crimesight-revival/wiki/Montar-un-servidor)

For a group or community that wants its own always-on server, for example on a VPS. To play with friends
now and then, **Host a game** in the launcher is enough.

## Setup

1. On your PC, with the game installed: `python tools/extract_keys.py "<game folder>"`. This creates
   `server/keys.json` with the keys from **your** copy. Upload it to the server together with the
   `server/` folder.
2. On the server (Python 3.10+): `pip install aiohttp pycryptodome` and
   `python server.py --password A_PASSWORD` (port 18080; open it in the firewall).
3. Players use "Custom server" with `IP_OR_DOMAIN:18080` and the password.
4. Optional: `--mods-dir FOLDER` offers players the mods in that folder (same layout as the launcher's mods
   folder; needs `pip install pillow`).
5. Optional: `--stages-dir FOLDER` adds the Scenario Creator scenarios in that folder to every room (the
   `.json` files from `%APPDATA%\CrimeSightRevival\mods\stages`). With `--accept-player-mods`, the mods,
   3D models and scenarios players bring reach the rooms they join, like on a server someone hosts; without
   it, only the server's own are used.
6. Async matches are on by default; `--no-async` turns them off. They're kept in memory: restarting the
   server ends them.
7. Optional, Discord pings for async matches: `--discord FILE`, a JSON file kept on the server (never share
   it): `{"webhook": "...", "client_id": "...", "client_secret": "..."}`. The webhook is your channel's
   (Channel settings → Integrations → Webhooks). The client ID and secret come from an application in the
   [Discord Developer Portal](https://discord.com/developers/applications) (OAuth2), with
   `http://localhost:18089/discord` added as a redirect. Players only share their Discord account ID and
   name with your server.

8. Optional, an admin page: `--admin-password A_SECOND_PASSWORD` (or the `CSR_ADMIN_PASSWORD` environment
   variable), then open `http://IP_OR_DOMAIN:18080/revival/admin`. It shows the rooms and matches (who an
   async match waits for, and its deadline), the connected players, the stamps, avatars, 3D models and
   scenarios players share, the recent matches and the server log. From it you can close a stuck room,
   disconnect a player, remove something a player shared (it stays refused for that player), send an
   announcement, let [an outside AI](For-developers#ai-player) play an AI seat and restart the
   server. Restarting only brings it back if something starts it again, such as a systemd service with `Restart=always`. Without the option, the page doesn't exist. The page isn't
   encrypted (plain HTTP), so use a password you don't use anywhere else.

The password protects profile sync: the game only identifies itself with its Steam ID, so a server
without a password would let anyone pretend to be another player.

