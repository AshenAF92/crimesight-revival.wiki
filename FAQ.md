# FAQ

[← Home](https://github.com/AshenAF92/crimesight-revival/wiki/Home) · [Español](https://github.com/AshenAF92/crimesight-revival/wiki/Preguntas-frecuentes)

### Do I need to buy anything?

Only to own **CRIMESIGHT on Steam**. Revival is free and doesn't include any game files: it uses your own
copy. Steam has to be running with your account.

### Windows says "Windows protected your PC" when I open the launcher

Click **More info → Run anyway**. It happens with any new program that doesn't carry a paid signature.

### Something from Revival doesn't show up in the game

Replays, the controller, 3D models, custom scenarios, the Revival Guide and most other in-game extras need
**BepInEx**. Check it's turned on in **Mods → Settings**. More in
[Getting started](https://github.com/AshenAF92/crimesight-revival/wiki/Getting-started#bepinex-hot-reload).

### My friend can't join my match

As the host, your router has to let port **18080 (TCP)** through. The launcher tries to open it by itself;
if it can't, open it by hand in your router or use a free private network such as **Radmin VPN**,
**Tailscale** or **ZeroTier**. Details in
[Getting started](https://github.com/AshenAF92/crimesight-revival/wiki/Getting-started#if-your-friend-cant-join).

### Do I lose my progress if I reinstall the game?

No. It's saved in `%APPDATA%\CrimeSightRevival`, outside the game folder. With **Your progress** in the
launcher you can export it or back it up automatically to the cloud. See
[Progress and points](https://github.com/AshenAF92/crimesight-revival/wiki/Progress-and-points).

### Do achievements and the Project Winter event still work?

Yes. Steam achievements can still be earned, and the Project Winter event stays open with its avatar
unlocked. Paid content still depends on owning it on Steam.

### How do I leave a match without closing the game?

During the command phase, open **System Settings** (the wrench, top right) and press **Forfeit**. It counts
as a loss. If another person is on your team, they're asked first. See
[Forfeit and rejoining](https://github.com/AshenAF92/crimesight-revival/wiki/Forfeit-and-rejoining).

### My game crashed or closed in the middle of a match

Your seat is kept for 15 minutes. Open the game again (as the host or solo, press **Reopen game** in the
launcher; in a friend's room, join their session again) and press **Play**: a window asks whether to rejoin.
See [Forfeit and rejoining](https://github.com/AshenAF92/crimesight-revival/wiki/Forfeit-and-rejoining#rejoining-after-a-crash).

In an async match there's no time limit like that: go back to it from **Room Selection**.

### How do I play a match over several days?

On a community server, tick **Async match** when you create the room. See
[Async matches](https://github.com/AshenAF92/crimesight-revival/wiki/Async-matches).

### I'm not getting Discord pings

- The server has to have them: if it does, **Link Discord** shows in the launcher's Custom server panel
  once you've entered its address. Press it and sign in with Discord.
- You're only pinged in async matches, when a match has been waiting for you for a few minutes and you're
  not in it, and with the result when it ends.
- Check that you can see the server's Discord channel and that its notifications aren't muted.

### As Irene, how do I tell the AI Moriarty what to do?

With the stamp "Here is your villain!" on a character, then the "Move" ping on the floor. Step by step in
[AI and solo play](https://github.com/AshenAF92/crimesight-revival/wiki/AI-and-solo-play#irene-telling-moriarty-what-to-do).

### Can I play with a controller?

Yes. The buttons, and what you need for your controller, are in
[Playing with a controller](https://github.com/AshenAF92/crimesight-revival/wiki/Controller).

### Can I play on Linux or Steam Deck?

Yes, though it's still being tested. Download `CrimeSightRevival-linux` and follow the steps in
[Getting started](https://github.com/AshenAF92/crimesight-revival/wiki/Getting-started#linux--steam-deck-testing).

### Can I run a server for my community?

Yes, on any computer or VPS with Python. See
[Running a server](https://github.com/AshenAF92/crimesight-revival/wiki/Running-a-server).

### My 3D model or new character doesn't show up

- Check that BepInEx is turned on in **Mods → Settings**.
- If the game is open, press **Reload** in the Mods window after adding a model or exporting it again.
- If the model looks wrong, `BepInEx\LogOutput.log` (in the game folder) has lines starting with
  `[Models]` that say which bones were recognised.

### How do I choose which characters can appear?

As the host (on other servers, as the room's creator), press **Character Selection** in the game's waiting room and tick who can appear (at least 6).
Each match picks 6 of the ticked ones at random.

### I can't see my scenarios in the game's list

- Check they're **turned on** in the creator (20 at most at once) and have no problems marked in red.
- Check that BepInEx is turned on in **Mods → Settings**.
- In a room, the list has the scenarios of everyone in it, yours included. On a dedicated server started
  without `--accept-player-mods`, only the server's own show.

### I found a bug

Press **Report a bug** at the bottom of the launcher. It saves a zip on your Desktop with the logs and your last
replay, and opens our [Discord bug reports channel](https://discord.gg/RAdXm7RQA3). Post there what happened, on
which scenario and with which role, and attach the zip.
