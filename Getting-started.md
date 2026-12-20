# Getting started

[← Home](https://github.com/AshenAF92/crimesight-revival/wiki/Home) · [Español](https://github.com/AshenAF92/crimesight-revival/wiki/Primeros-pasos)

## What you need

- **CRIMESIGHT in your Steam library**, installed, and **Steam running** with your account. Revival
  includes no game files: everything is read from your own copy.
- **Windows 10/11 (64-bit)**, or Linux / Steam Deck (see below). There is no Mac version of the game.

## Install

1. Download **`CrimeSightRevival.exe`** from
   [the latest release](https://github.com/AshenAF92/crimesight-revival/releases/latest).
2. Open it. The first time, it takes a few seconds to prepare the keys and artwork from your copy of the
   game. If Windows says "Windows protected your PC", click *More info* → *Run anyway*: it happens with any
   new program that doesn't carry a paid signature.
3. Choose how to play and press the button. The game opens by itself, and the session ends when you close
   it.

| Option | What it does |
|---|---|
| **Play solo** | Matches against the AI on your PC. |
| **Host a game** | Your friends connect to your PC. The launcher tries to open your router's port and gives you the address to share. |
| **Join a friend** | Enter the address your host friend gives you. |
| **Custom server** | Join a community server, with its password if it has one. Before you connect, the panel shows how many people are online, the open rooms and the matches being played. |

The launcher is in your game's language (all 11 of the game's languages). **Game → Restore original game** undoes
everything Revival changed.

## Updates

When a new version is out, the launcher tells you on launch, shows what's new and lets you choose
**Update now** or **Not now** (a notice stays next to the version number). To play with other people,
everyone needs the same version: you can only join a server running the same version as your launcher,
and the launcher tells you if they differ.

## BepInEx (hot reload)

Most of what Revival adds inside the game runs on [BepInEx](https://github.com/BepInEx/BepInEx), a mod
loader for Unity games: replays, rejoining, async matches, controller support, 3D models, new characters,
custom scenarios, the custom cursor, and the Revival Guide, Revival Credits and Character Selection buttons.
It also makes mod changes show up while the game is open (**hot reload**).

- It's **on by default**. The launcher downloads it from its GitHub (34 MB, not bundled) and installs it in
  the game folder with Revival's plugin. The first game start takes about a minute while it sets up.
- If the download fails, you can still play without it, and the launcher tries again next time.
- **Mods → Settings → Remove BepInEx** (or **Game → Restore original game**) takes it out. The launcher won't
  install it again until you press **Turn on**.

## If your friend can't join

When you host, your router has to let port **18080 (TCP)** through. The launcher tries to open it by itself
(UPnP). If your router doesn't allow it:

- Open it by hand in your router settings (forward port 18080 TCP to your PC's IP), **or**
- Use a free private network such as **Radmin VPN** (the simplest), **Tailscale** or **ZeroTier**, and give
  your friend the IP that network gives you (for example `100.64.1.2:18080`).

## Linux / Steam Deck (testing)

The game runs through **Proton**, and there's a Linux build of the launcher:
**`CrimeSightRevival-linux`** in [the latest release](https://github.com/AshenAF92/crimesight-revival/releases/latest).

1. Download it, make it executable (right click → Properties → "Is executable", or
   `chmod +x CrimeSightRevival-linux`) and open it. On Steam Deck, from **Desktop Mode**.
2. The launcher opens in your **web browser** (it's the same one as on Windows). It keeps running while the
   tab is open; if you close the tab with no match running, it closes by itself.
3. It finds Steam and the game on its own (regular Steam, Flatpak or Snap) and starts the game through
   Steam with Proton.

For BepInEx, also add this to CRIMESIGHT's **launch options** in Steam (Properties → General). The launcher
tells you if it's missing:

```
WINEDLLOVERRIDES="winhttp=n,b" %command%
```

Linux is still being tested. If something doesn't work, please
tell us in our [Discord bug reports channel](https://discord.gg/RAdXm7RQA3).

Next: **[How to play](https://github.com/AshenAF92/crimesight-revival/wiki/How-to-play)**.
