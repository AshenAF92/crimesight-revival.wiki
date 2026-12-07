# Stamps, avatars and cursor

[← Home](https://github.com/AshenAF92/crimesight-revival/wiki/Home) · [Español](https://github.com/AshenAF92/crimesight-revival/wiki/Stickers-avatares-y-cursor)

Add your own stamps and avatars to the game. **They're new slots:** the game's own ones (paid ones
included, which still depend on owning them on Steam) are never changed.

## Adding them

1. In the launcher, click **Mods → Open mods folder** (`%APPDATA%\CrimeSightRevival\mods`). It comes ready
   with its folders and a `README.txt`.
2. Put your images (PNG, JPG, WEBP…) in `stamps\` and/or `avatars\`.
3. Play. With the game open, changes show up within seconds.

```
mods\
  stamps\          01_hello.png, Good night!.png…
  avatars\         me.png
  mod.json         your mods' name and author, and your stamp messages
  models\          your 3D models, skeletons, animations and images
  cursor\          your custom cursor
  stages\          the scenarios you save in the Scenario Creator
```

- **Any image works.** It's fitted to the game's size (128×128 stamps with their white border, 256×256
  avatars placed like the original ones). A **sheet with many stamps** in a grid is split automatically, and
  images without transparency get their background removed. Avatars that reach the edges go inside a circle
  so they fit every frame.
- **The stamp's message** (what the log shows: "Amras: Good night!") is the file name; a number at the start
  (`01_`) only sets the order. For characters Windows doesn't allow in file names (`? : " *`), type it in
  **Mods → Stamps & avatars → Messages**.
- **Counts as…:** for each stamp, pick which of the game's stamps it counts as, so the AI players can reply
  to it. Left empty, they don't reply.
- **Turn your stamps or avatars on or off** with their switch in **Mods → Stamps & avatars**.
- Your stamp wheel and chosen avatar **are kept** when you add images, change messages or the launcher
  updates. A stamp is only removed if you delete or rename its image (the game puts "Hello!" in its slot).

## In other people's rooms

- Before you join someone's room, you see their mods: **Download and join** or **Don't join**. Their mods are
  downloaded as temporary ones, yours are paused during the match, and when you leave the temporary ones are
  deleted and yours come back.
- If you join with stamps and avatars of your own, they're added to the room and everyone sees them (the
  host needs hot reload on). Only 3D models ask the host first.
- Mod changes never apply mid-match: they wait for the menu, so everyone keeps the same list.

## Custom cursor

**Mods → Settings → Cursor → Choose image…** turns any image into your mouse cursor; then pick its click
point (tip or centre). Only you see it.

Next: **[3D models and new characters](https://github.com/AshenAF92/crimesight-revival/wiki/3D-models-and-new-characters)**.
