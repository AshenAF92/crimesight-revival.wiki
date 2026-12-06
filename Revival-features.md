# Revival features

[← Home](https://github.com/AshenAF92/crimesight-revival/wiki/Home) · [Español](https://github.com/AshenAF92/crimesight-revival/wiki/Novedades-de-Revival)

Everything CRIMESIGHT Revival adds or changes compared to the original game. Each version's list of
changes is in the [CHANGELOG](https://github.com/AshenAF92/crimesight-revival/blob/main/CHANGELOG.md), and the
launcher shows it to you before updating.

## The launcher

- **Four ways to play:** solo against the AI, host for your friends, join a friend, or join a community
  server with a password.
- **Updates when you want:** on launch it shows what's new in the new version and you choose "Update now"
  or "Not now".
- **Your progress is yours:** matches, wins and points are saved on your PC. You can export them to a
  `.csrsave` file or back them up automatically to OneDrive, Google Drive or Dropbox.
- **Start from zero:** **Reset profile…** in "Your progress" deletes all your matches, wins, points
  and tutorial progress. Servers and friends' PCs drop your old profile the next time they sync with you,
  so it never comes back. It can't be undone.
- **In your language:** all 11 of the game's languages.
- **Windows and Linux / Steam Deck** (the latter still being tested).

## Playing with a controller

Xbox, PlayStation, Switch and Steam Deck controllers work in matches, menus and Revival's own windows.
Setup and every button: [Playing with a controller](https://github.com/AshenAF92/crimesight-revival/wiki/Controller).
Needs hot reload (BepInEx).

## AI for every role

- Sherlock, Moriarty, Irene and Watson can all be AI, with five difficulties: Easy, Normal, Hard, Expert
  and Nightmare. In the room, kicking an AI opens a window where you choose its difficulty (with a line
  explaining each one), apply it to every AI at once, or free the seat.
- The AI on your side **pings** which characters it's going to move each turn, so you know what your
  teammate is doing.
- If you tell them you're taking a character ("I'll command…"), they leave it alone and answer
  **"Understood"**. And an order of yours is never overridden by an AI on your own side.
- **They often reply to your stamps** with one that fits ("Hello" → "Hello"), so it doesn't feel like you're
  playing alone. They always reply with a free stamp, also to paid ones. For your own stamps, they go by the
  **Counts as…** you chose for each one in the launcher, and don't reply if it's empty.
- **An AI Watson pings each new food spot** it finds, right on top of it and with Watson's own lines.

## Solo helpers for Irene and Watson

Irene and Watson only move one character, so solo you depend a lot on your AI teammate. When you're the
only person in the room:

- **Your AI teammate plays on Hard** (or Expert if your opponents are on Expert or Nightmare), even if the
  room is on Normal; its level shows next to its name in the match. Your opponents stay on the level you
  picked, and your points go by their level, not your teammate's.
- **As Irene, you give Moriarty instructions:**
  1. Place Irene's **stamp "Here is your villain!"** on a character. Moriarty will move them this turn and
     answers "Understood". If the stamp doesn't land right on top, the nearest character counts.
  2. Right after, place Irene's **"Move"** ping on the **floor** where you want them to go. If you don't,
     Moriarty moves them its own way.
  3. You can do this with **two characters per turn** (stamp and "Move" for each) while you control your
     own.
  4. **To kill:** stamp on the **villain** and "Move" on the **target's tile**. If they're armed and can get
     there this turn, **Moriarty Assails**. Check for witnesses first: Moriarty does what you ask even if
     there are some.
  5. If you don't give orders, Moriarty plays on its own and **Assails by itself** when it can do it
     unseen.
  6. **"I'll command…"** on a character: Moriarty leaves it alone this turn.
- **As Watson, you guide Sherlock:** place **"I suspect they are the villain"** on someone and Sherlock
  will move everyone in their room away from them, turn after turn. With **"I don't think they are the
  villain"** on the same character, he forgets it.

Nothing changes in matches with more people: there, your teammate is you… or your friend.

## Leaving a match and training

- **Forfeit:** in the command phase, **"System Settings"** (the wrench, top right) always has the
  **"Forfeit"** button, with any role, from the first turn and in every match. It counts as a loss. If
  another person is on your team, they must agree first (they have 20 seconds to answer); if they say no
  or don't answer, the match goes on.
- **Leaving mid-match:** you get the loss and, if other people are still playing, an AI named
  "<your name> (AI)" takes your place until the end. If no one else is left, it counts as forfeiting.
- **Rejoining a match:** if your game closes, crashes or loses its connection mid-match, your seat is kept
  for **15 minutes**. If others are playing, an AI covers your role meanwhile; solo, the match waits. Open
  the game again (hosting or solo, the launcher shows **Reopen game**; in a friend's room, join their
  session again) and press **Play**: a window asks whether to rejoin. The match plays back quickly up to
  where it is and you take your role back. After 15 minutes, the AI keeps your role and it counts as a loss.
  Needs hot reload (BepInEx).

## Async matches

On a community server, tick **Async match** when you create a room: nobody has to play in one sitting.
Everyone sends their commands when they have time, and the match waits for them.

- **Leave for now:** in **System Settings**, next to **Forfeit** (**Y** on a controller). It isn't a loss,
  and nobody plays for you while you're away: no AI takes your role.
- **Come back:** your async matches are listed in **Room Selection**, only to their players. They show
  **Your turn** when they're waiting for you; pointing at one shows its players, their roles, who it's
  waiting for and the time left. Click one: the match plays back quickly up to where it is and you take
  your role back.
- **Time limit:** each turn, a side has **3 days** to send its commands. If it doesn't, it forfeits (if
  nobody plays at all, the match ends with no result). Up to **5** async matches at once.
- **Forfeit from the list:** right-click the match in Room Selection (**Y** on a controller), when you're
  alone on your side. With a teammate, you forfeit together from inside the match, as usual.
- **News:** back on the home screen, the game tells you which matches are waiting for you and how the ones
  that ended while you were away went.
- **Discord pings:** on servers that have them, **Link Discord** appears in the launcher's Custom server
  panel. Sign in with Discord (only your account name and ID are shared) and the server mentions you on its
  Discord channel when a match is waiting for you, once more when less than a day is left, and with the
  result when it ends.
- Hosting from the launcher (Host a game, Play solo) has no async matches: the server has to stay on for
  days. Needs hot reload (BepInEx).

## Replays

Every match you finish is saved on your PC, the last 10, and plays again in the game's own replay viewer.
The Results screen's **Replay** button works again too.

- **Replays**, in the Play menu, lists them with the date, scenario, who played which role and your result.
  **Delete** removes one, after asking.
- In the viewer, the arrows change the turn, **Switch Ping Display** shows or hides everyone's orders and
  **Quit** goes back. With a controller: the D-pad and X.
- Replays use the game's original look: no 3D models, new characters or avatars.
- Needs hot reload (BepInEx).

## Discord

- **Rich Presence**: while the game is open from the launcher, your Discord friends see what you're doing
  (in the menus, in a room or in a match, never your role). Turn it off in **Mods → Settings → Discord Rich
  Presence**.
- **Invites**: while your room waits for players, pick **Invite to CRIMESIGHT Revival** from the **+**
  button in a Discord chat. When your friend accepts, their launcher joins your server and the game asks
  them to join your room.

## Mods: stamps and avatars

- Add **your own stamps and avatars** from the launcher (Mods), from any image. A sheet with several stamps
  is split up automatically and their background is removed.
- Avatars **fill the frame** you pick in the game, with no gaps.
- They're **shared with the room**: whoever joins downloads the host's, and you can offer yours.
- They never touch the original stamps or avatars, including the paid ones.
- **Turn your stamps or avatars on or off** with their switch in **Mods → Stamps & avatars**.
- With **hot reload** (BepInEx, on by default) changes show up without restarting the game.

## 3D models

- Give the characters **your own 3D models** from the launcher (**Mods → Models**): `.fbx` or `.glb` files,
  or a folder with a model and its textures. Humanoid models (Mixamo, VRChat/Unity, VRoid, Blender, DAZ,
  MMD…) are fitted automatically, and the game's animations play on them.
- **Your own animations:** replace any character's idle, walk or run with an animation (for example from
  Mixamo), on the game's models or yours.
- **Transparent materials** (glass, lenses…) stay see-through, in `.fbx` models too.
- They're **shared with the room**: everyone in your room sees your models, and if you join someone else's
  room, yours are offered to the host.
- Needs hot reload (BepInEx).

## New characters and Character Selection

- A model can also be a **new character** that joins the draw of every match instead of always replacing
  someone: each match picks 6 of the enabled characters, and original and new ones have the same chance.
- Give it a name, a portrait, its own lines and animations. Without a name or lines, it uses those of the
  character whose place it takes; without a portrait, one is made from its model; without animations, it
  moves like the character chosen in **Animations of**. It always plays like the character whose place it
  takes.
- The **Character Selection** button in the waiting room shows every character with their portrait and
  spinning 3D model. The host ticks who can appear (at least 6); the others can look but can't change it.
- Characters of the **Traitor** type don't appear in matches yet.
- Needs hot reload (BepInEx).

## Custom cursor

Turn any image into your mouse cursor in **Mods → Settings → Cursor**, and choose its click point. Only you
see it. Needs hot reload (BepInEx).

## In the game

- **Revival Guide:** a button in the Play menu, next to Tutorial, that explains what Revival adds, with
  your controller's buttons if you use one. Available in all 11 of the game's languages.
- **Revival Credits:** a button in the Options window, under Staff Credits.
- **Player list:** if the host turns on **Reveal Partner (Detective Team)** in the Match Settings (off by
  default, as in the original game), Sherlock sees Watson's icon next to his name, and Watson sees Sherlock's.

## Scenario Creator

In **Mods → Scenario Creator** you rearrange the rooms of one of the game's scenarios and save it as a new
one:

- Move, rotate, remove or repeat rooms; swap doors for furniture or secret passages; choose which windows
  the dogs come in through, where the gas is and where the characters start. The creator warns you about
  anything that would make the scenario unplayable.
- **Quick test:** see it in the game in the "Test Stage (CSR)" slot without saving it.
- Each saved scenario shows up in the **game's scenario list** with its name, and its name appears in the
  case title when the match starts. The originals are never changed.
- Up to **20 turned on** at once; the ones turned off keep their design.
- **Export / Import** them as `.csrstage` files to share them.
- In a room, everyone gets the host's scenarios. If someone doesn't have it yet, their name says so
  ("loading stage…") and the match won't start until everyone has it.
- Needs hot reload (BepInEx).

## Matches and rules

- **Watson finds food** every turn, like in the original. The ability relied on the official server;
  Revival has turned it back on.
- **Irene knows a couple of food spots** from the start, like Sherlock.
- **Different accusations:** if Sherlock and Watson accuse different characters, only the one who is right
  wins; the other gets a draw.
- **Quick Match:** with "No preference", one of the game's modes is picked at random (2, 3 or 4 players,
  or 4 with Irene and Watson) and AIs fill the free seats.
- **Steam achievements:** you still earn them.
- **The "Project Winter" event** stays open, with its avatar unlocked. Paid content still requires owning
  it on Steam.

Next: **[FAQ](https://github.com/AshenAF92/crimesight-revival/wiki/FAQ)**.
