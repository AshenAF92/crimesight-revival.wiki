# Revival features

[← Home](https://github.com/Amras95/crimesight-revival/wiki/Home-EN) · [Español](https://github.com/Amras95/crimesight-revival/wiki/Novedades-de-Revival)

Everything CRIMESIGHT Revival adds or changes compared to the original game. Each version's list of
changes is in the [CHANGELOG](https://github.com/Amras95/crimesight-revival/blob/main/CHANGELOG.md), and the
launcher shows it to you before updating.

## The launcher

- **Four ways to play:** solo against the AI, host for your friends, join a friend, or join a community
  server with a password.
- **Updates when you want:** on launch it shows what's new in the new version and you choose "Update now"
  or "Not now".
- **Your progress is yours:** matches, wins and points are saved on your PC. You can export them to a
  `.csrsave` file or back them up automatically to OneDrive, Google Drive or Dropbox.
- **In your language:** all 11 of the game's languages.
- **Windows and Linux / Steam Deck** (the latter still being tested).

## Playing with a controller

Revival adds controller support (Xbox, PlayStation, Switch, Steam Deck…): the left stick moves the cursor,
A and B click, the camera uses the right stick, the bumpers and the triggers, and Start commits your turn.
Every button is listed in [Controls](https://github.com/Amras95/crimesight-revival/wiki/Controller).
Needs hot reload (BepInEx).

## AI for every role

- Sherlock, Moriarty, Irene and Watson can all be AI, with three difficulties. In the room, kicking an AI
  changes its difficulty (Normal → Hard → Easy → empty seat).
- The AI on your side **pings** which characters it's going to move each turn, so you know what your
  teammate is doing.
- If you tell them you're taking a character ("I'll command…"), they leave it alone and answer
  **"Understood"**. And an order of yours is never overridden by an AI on your own side.
- **They answer your stamps** with a random one, so it doesn't feel like you're playing alone.

## Solo helpers for Irene and Watson

Irene and Watson only move one character, so solo you depend a lot on your AI teammate. When you're the
only person in the room:

- **Your AI teammate plays on Hard**, even if the room is on Normal. Your opponents stay on the level you
  picked.
- **As Irene, you give Moriarty instructions:**
  1. Place **"Here is your villain!"** on a character: Moriarty will move them this turn.
  2. Then place one of your pings on the **floor** ("Move") where you want them to go.
  3. You can do this with **two characters per turn** while you control your own.
  4. If you pick the **armed killer** and send them to the victim's tile, **Moriarty Assails**.
- **As Watson, you guide Sherlock:** place **"I suspect they are the villain"** on someone and Sherlock
  will move everyone in their room away from them, turn after turn. With **"I don't think they are the
  villain"** on the same character, he forgets it.

Nothing changes in matches with more people: there, your teammate is you… or your friend.

## Mods: stamps and avatars

- Add **your own stamps and avatars** from the launcher (Mods), from any image. A sheet with several stamps
  is split up automatically and their background is removed.
- Avatars made from a photo **take the shape of the frame** you pick in the game.
- They're **shared with the room**: whoever joins downloads the host's, and you can offer yours.
- They never touch the original stamps or avatars, including the paid ones.
- With **hot reload** (BepInEx, optional) changes show up without restarting the game.

## Scenario creator

In **Mods → Scenario creator** you rearrange the rooms of one of the game's scenarios and save it as a new
one:

- Move, rotate, remove or repeat rooms; swap doors for furniture or secret passages; choose which windows
  the dogs come in through, where the gas is and where the characters start. The creator warns you about
  anything that would make the scenario unplayable.
- **Quick test:** see it in the game in the "Test scenario (CSR)" slot without saving it.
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
- **Irene sees all the food** from the start.
- **Fixes:** the fog and character navigation in custom scenarios, and a bug in the game itself that
  sometimes left the killer walking endlessly and froze the turn.
- **Steam achievements:** you still earn them.
- **The "Project Winter" event** stays open, with its avatar unlocked. Paid content still requires owning
  it on Steam.

Next: **[FAQ](https://github.com/Amras95/crimesight-revival/wiki/FAQ)**.
