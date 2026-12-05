# FAQ

[← Home](https://github.com/Amras95/crimesight-revival/wiki/Home) · [Español](https://github.com/Amras95/crimesight-revival/wiki/Preguntas-frecuentes)

### Do I need to buy anything?

Only to own **CRIMESIGHT on Steam**. Revival is free and doesn't include any game files: it uses your own
copy. Steam has to be running with your account.

### Windows says "Windows protected your PC" when I open the launcher

Click **More info → Run anyway**. It happens with any new program that doesn't carry a paid signature.

### My friend can't join my match

As the host, your router has to let port **18080 (TCP)** through. The launcher tries to open it by itself;
if it can't, open it by hand in your router or use a free private network such as **Radmin VPN**,
**Tailscale** or **ZeroTier**. Details are in the
[README](https://github.com/Amras95/crimesight-revival/blob/main/README.md#if-your-friend-cant-get-in).

### Do I lose my progress if I reinstall the game?

No. It's saved in `%APPDATA%\CrimeSightRevival`, outside the game folder. With **Your progress** in the
launcher you can export it or back it up automatically to the cloud. To start from zero on purpose, use
**Reset profile…** in that same window.

### I picked a custom scenario and a different one was played

That happens when someone in the room didn't have it when the match started, usually because they don't
have hot reload (BepInEx). In the room, their name says "stage missing". Everyone should turn it on in
**Mods**, or pick another scenario.

### I can't see my scenarios in the game's list

- Check they're **turned on** in the creator (20 at most at once) and have no problems marked in red.
- You need **hot reload** (BepInEx) turned on in **Mods**.
- If you're in someone else's room, you see that room's scenarios; yours come back when you leave.

### My avatar looks cropped, like a bubble, or with gaps

Update the launcher: the avatar now fills the frame you pick with no gaps, and it's prepared again at the
start of every session, so there's no need to add it again.

### How do I leave a match without closing the game?

During the command phase, open **"System Settings"** (the wrench, top right) and press **"Forfeit"**. Any
role can do it from the first turn; it counts as a loss. If another person is on your team, they're asked
first and have 20 seconds to agree; if they say no or don't answer, the match goes on.

If you simply leave while other people are still playing, you get the loss and an AI plays your role until
the end.

### My game crashed or closed in the middle of a match

Your seat is kept for 15 minutes, and if other people are playing, an AI covers your role meanwhile. Open
the game again (as the host or solo, press **Reopen game** in the launcher; in a friend's room, join their
session again) and press **Play**: a window asks whether to rejoin. Details in
**[Revival features](https://github.com/Amras95/crimesight-revival/wiki/Revival-features#leaving-a-match-and-training)**.

In an async match there's no 15-minute limit and no AI takes your role: the match waits for you. Go back to
it from **Room Selection**.

### How do I play a match over several days?

On a community server, tick **Async match** when you create the room. Everyone sends their commands when
they have time; to leave until later, use **Leave for now** in **System Settings** (it isn't a loss), and
come back from **Room Selection**. Each turn, a side has 3 days to play. Details in
**[Revival features](https://github.com/Amras95/crimesight-revival/wiki/Revival-features#async-matches)**.

### I'm not getting Discord pings

- The server has to have them: if it does, **Link Discord** shows in the launcher's Custom server panel
  once you've entered its address. Press it and sign in with Discord.
- You're only pinged in async matches, when a match has been waiting for you for a few minutes and you're
  not in it, and with the result when it ends.
- Check that you can see the server's Discord channel and that its notifications aren't muted.

### As Irene, how do I tell the AI Moriarty what to do?

With the stamp "Here is your villain!" on a character, then the "Move" ping on the floor. Step by step in
**[Revival features](https://github.com/Amras95/crimesight-revival/wiki/Revival-features#solo-helpers-for-irene-and-watson)**.

### Can I play with a controller?

Yes, with hot reload (BepInEx) turned on. The buttons, and what you need for your controller, are in
[Controls](https://github.com/Amras95/crimesight-revival/wiki/Controller).

### Can I play on Linux or Steam Deck?

Yes, still being tested. Download `CrimeSightRevival-linux` and follow the steps in the
[README](https://github.com/Amras95/crimesight-revival/blob/main/README.md#linux--steam-deck-testing).

### Can I run a server for my community?

Yes, on any computer or VPS with Python. See the server section of the
[README](https://github.com/Amras95/crimesight-revival/blob/main/README.md#running-a-server-for-example-on-a-vps).

### My 3D model or new character doesn't show up

- Check that **hot reload** (BepInEx) is turned on in **Mods → Settings**.
- If the game is open, press **Reload** in the Mods window after adding a model or exporting it again.
- If the model looks wrong, `BepInEx\LogOutput.log` (in the game folder) has lines starting with
  `[Models]` that say which bones were recognised.

### How do I choose which characters can appear?

As the host, press **Character Selection** in the game's waiting room and tick who can appear (at least 6).
Each match picks 6 of the ticked ones at random.

### I found a bug

Open an [issue on GitHub](https://github.com/Amras95/crimesight-revival/issues) explaining what happened,
on which scenario and with which role. If you can, attach the server log
(`%APPDATA%\CrimeSightRevival\data\server.log`).
