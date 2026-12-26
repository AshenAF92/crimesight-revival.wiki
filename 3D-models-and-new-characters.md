# 3D models and new characters

[← Home](https://github.com/AshenAF92/crimesight-revival/wiki/Home) · [Español](https://github.com/AshenAF92/crimesight-revival/wiki/Modelos-3D-y-personajes-nuevos)

## 3D models

Give the characters your own 3D models and animations from **Mods → Models**.

- Put `.fbx` or `.glb` files (or a subfolder with a model and its textures) in `mods\models\`, then choose
  which character each one replaces. Humanoid models (Mixamo, VRChat/Unity, VRoid, Blender, DAZ, MMD…) are
  fitted automatically, and the game's animations play on them.
- Every character's row also lists the game's **Sherlock** and **Moriarty** models, and the **Traitor** can
  wear the **Survivor** model. Each row only lists the models that fit it.
- **Sherlock** and **Moriarty** have their own rows too: their scenes, lines and pictures use the new model.
  In the 3D scenes it makes the original's faces if the model has expressions (face shapes) of its own.
- A character wearing another character's model keeps that model's proportions, and what they hold stays in
  its hands.
- **Your own animations:** replace any character's idle, walk or run with an `.fbx` or `.glb` animation
  (for example from Mixamo), on the game's models or yours.
- Transparent materials (glass, lenses…) stay see-through, in `.fbx` models too.
- The villain's eyes turn red like the originals' if the model's eyes are a separate material or mesh with
  "eye" or "iris" in its name (EyeWhite, EyeIris…).
- For a perfect fit, the launcher makes one skeleton per character from your copy of the game. The
  `README.txt` in the models folder explains how to use it in Blender.
- **Shared with the room:** everyone in a room sees the models of everyone in it. When two players change
  the same character, the one who came into the room first wins (the host when you play on their server).
  When you join someone's server, the host needs hot reload on. Downloaded models are deleted when you leave.

## New characters

A model can also be a **new character** (**Mods → Models → New characters**) instead of replacing one:

- It joins the draw of every match: each match picks 6 of the enabled characters, and original and new ones
  have the same chance.
- Give it a name, a portrait, its own lines for each situation, and the animations of any game character
  (**Animations of**) or your own. Without a name or lines, it uses those of the character whose place it
  takes; without a portrait, one is made from its model.
- It always plays like the character whose place it takes.
- New characters are shared with the room like models.
- A new character can also be of the **Traitor** type: it joins the traitor draw with the same chance as
  the original. In matches it's still called the Traitor.

## Character Selection

The **Character Selection** button in the game's waiting room (next to "Online Manual") shows every
character with their portrait, name and spinning 3D model. The host (on other servers, the room's creator) ticks who
can appear (at least 6), and it's saved for next time. The other players can look but can't change it. In Project Winter rooms it also
lists the traitors.

Next: **[Scenario Creator](https://github.com/AshenAF92/crimesight-revival/wiki/Scenario-Creator)**.
