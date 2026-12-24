# For developers

[← Home](https://github.com/AshenAF92/crimesight-revival/wiki/Home) · [Español](https://github.com/AshenAF92/crimesight-revival/wiki/Para-desarrolladores)

- Code, comments, logs and console messages are in English (players' texts are translated in
  `launcher/i18n.py` and in the plugin).
- `4_launcher.bat`: opens the launcher with Python, without building.
- `plugin/`: source of the optional BepInEx plugin and its compiled `.dll`. It's built against the assemblies
  BepInEx 6 (IL2CPP) generates in `BepInEx\interop` on the first game start; no game files are included. After changing it, build it
  again and commit the `.dll` too: a test checks that they match.
- `build_exe.bat`: builds `dist\CrimeSightRevival.exe` (development build, does not update itself).
- `CHANGELOG.md`: what's new in each version. Its first block is what the launcher shows when it offers an
  update, if the file changes in the push; otherwise it shows the commit message.
- Every push to `main` makes GitHub Actions build the `.exe` on Windows and publish a release
  (`.github/workflows/release.yml`). Installed launchers download it, check its SHA-256 hash and
  replace themselves.
- `tests/`: automated tests (points, profile merging, whole matches, the launcher's texts in every language). Every pull
  request runs them, and checks that all the Python code compiles (`.github/workflows/checks.yml`). To run
  them yourself: `python -m unittest discover -s tests -v`.
- Scripts without the launcher: `1_setup.bat` (dependencies, keys and redirect), `2_server.bat` and
  `3_restore_original_game.bat`.

## Developer mode

Only in the launcher run from the code (`4_launcher.bat`); released versions don't have it. Turn on **Developer mode** in
the mods window, at the bottom of **Settings**. A **Developer** tab appears there with two sections, which only count in
matches you host or play solo:

- **Villain and target**: picks who they are.
- **AI player**: lets Claude, any other AI or a script play one AI seat.

### AI player

The AI needs to read and write files on the PC that hosts. Give it this section and tell it to play.

1. Turn it on, give it a name and start **Play solo** or **Host a game**. The game can stay in the menus.
2. Someone creates a room with an AI seat and a long Time Limit. Async rooms don't count.
3. The AI joins the room, and its name shows there with "(AI)". Then the match starts as usual.

Everything goes through two files in `%APPDATA%\CrimeSightRevival\data\ai_player`. The server looks at them once a
second.

On a dedicated server with an admin page, turn it on there, in **AI player** (off again after a restart). The files are in
the `ai_player` folder of the server's data folder.

**`board.json`** (the AI reads it) is rewritten whenever something changes. `phase` says what is going on:

| `phase` | What to do |
|---|---|
| `no room` | `rooms` lists the rooms it can join |
| `waiting for the match` | wait |
| `orders` | give this turn's orders before `answer_before` |
| `wait` | the turn is being played |
| `deduction` | accuse someone (60 seconds) |
| `ended` | `villain`, `target` and `winner` |

`people` has the players in the room, so the AI can tell when someone leaves. After a rematch, `phase` goes from
`ended` back to `waiting for the match`.

It only has what the seat's role knows. `characters` has the six characters (0 to 5) and, in `options`, every order
the AI can give each one this turn. `history` has what everyone did in the turns before. `reply` says whether the last
`orders.json` was accepted and, if not, why.

**`orders.json`** (the AI writes it) holds one message at a time:

```json
{"room": "000001"}
{"turn": 3, "orders": [{"character": 2, "option": "search:31:3"}], "final": false}
{"turn": 3, "orders": [{"character": 2, "option": "move:14"}], "accuse": 4, "final": true}
{"turn": 10, "accuse": 4}
{"leave": true}
```

- Up to `orders_allowed` orders, each for a different character, with an option copied from `options`.
- It can send orders as often as it likes: the last valid ones count. **Send good ones early and improve them.** The
  turn waits until `final` is true or the time runs out, and then the last ones are played. If it sent none, the normal
  AI gives them. An empty list means no orders.
- Sherlock's side can send `accuse` in any turn: it is its suspect if it doesn't answer the final deduction in time.
  In the `deduction` phase, the accusation can't be changed.

| Option | What it does |
|---|---|
| `move:SQUARE` | go there. `run` is true if it has to run, which looks suspicious. `distance` has the steps from that square to each character, 0 to 5, where they are now |
| `search:SQUARE:FURNITURE` | search that furniture |
| `pick:SQUARE:ITEM` | pick that item up from the floor |
| `heal:SQUARE:CHARACTER`, `feed:SQUARE:CHARACTER` | use medicine on, or give food to, someone on that square. It only works if they stay there |
| `spray:SQUARE:SPRAYED` | go to a square and spray the one next to it |
| `attack:SQUARE:ID` | attack a wild dog or the traitor |
| `fix_gas:SQUARE:LEAK` | fix a gas leak |
| `break_fusebox:SQUARE:FURNITURE` | Moriarty: break a fuse box that isn't protected (dark from the next turn) |
| `fix_light:SQUARE:FURNITURE` | Sherlock's side, in the dark: bring the light back |
| `open_passage:SQUARE:PASSAGE` | open a secret passage someone found |
| `assail` | Moriarty: the villain goes for the target |

A square's number is `x * 10 + z`, and `rooms` says which squares each room has. The game's rules are the usual ones: if
both sides order the same character, Moriarty wins, and characters without orders act on their own.

## How it works inside

Unity 2020.3 with IL2CPP. The server address (`https://cott-game.cs.konami.net`) is changed in
`global-metadata.dat`. Traffic is encrypted with AES-256-CBC; the keys are in the game's own
`resources.assets`. The API is `POST /cott/api/index.php` and matches run over WebSocket with WAMP v2:
the server drives the turn phases, hands out items and decides hazards and murders; the visual
simulation runs on the client. Community server extras: `POST /revival/sync` (profiles), `GET /revival/info`,
`GET /revival/mods` (the room's mod pack) and `GET/POST /revival/discord` (linking Discord for async pings).
The project's public server also keeps the scenario catalog (`--catalog`, `server/catalog.py`):
`/revival/catalog` to browse, get, publish and remove scenarios; each launcher keeps its publish keys in
`catalog.json` in its settings folder.

**Mods (`server/modpack.py`, `server/modimage.py`, `launcher/modinject.py`):**

- Stamps are `StampData` objects in `resources.assets`; the free ones are in `StampSet` 0. The game
  identifies them by `type | face` and sends their **position** in the list over the network (`setIndex`,
  `dataIndex`), so every player in the room needs the same list in the same order. Each new stamp gets a
  type from 1000 to 4095 (the game uses 0-38) computed from the mod folder and the file name, so it's stable
  and the order (the game sorts by type) comes out the same on every PC.
- Avatars are `CursorAvatarData` objects in `sharedassets3.assets`, listed by the `CursorAvatarSet`s of the
  `level3` (menu) and `level4` (match) scenes; over the network they travel by name (`Icon_CSR_<hash>`).
- **Without BepInEx**, `modinject.py` rebuilds those files with UnityPy, always starting from the originals
  (`*.original`): it clones a template `StampData`/`CursorAvatarData`, adds an embedded RGBA32 texture and a
  4-vertex sprite, and appends them to the lists. Messages are added to the game's text (`ctg_name`, in all
  11 languages). If the saved wheel or avatar (PlayerPrefs) points to a mod that's gone, they're replaced with
  one of the game's.
- **With BepInEx**, the game files stay original: the launcher writes the room's set to
  `BepInEx\csr_live\live.json` (in the game folder) and the plugin (`plugin/CrimeSightRevivalMods.cs`) creates
  the objects in memory (`Texture2D` + `Sprite.Create` + `ScriptableObject.CreateInstance`), adds them to the
  game's lists and adds the texts to `TextManager.LangText`. It checks every second and reapplies after every
  scene change.
- Over the network, an internal zip carries the already adjusted and validated images (size, names, format):
  players never have to compress anything.

