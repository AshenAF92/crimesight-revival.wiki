# Playing with a controller

[← Home](https://github.com/AshenAF92/crimesight-revival/wiki/Home) · [Español](https://github.com/AshenAF92/crimesight-revival/wiki/Mando)

CRIMESIGHT was designed to be played with a mouse, but with Revival you can play with a controller: Xbox,
DualSense (PS5), DualShock (PS4), Switch Pro, Steam Deck and similar. The controller moves a cursor around
the screen, the help bar at the bottom shows your controller's buttons, and it rumbles at key moments.

## 1. What you need

- **Hot reload (BepInEx)** turned on in the launcher's **Mods**. That's what adds controller support to the
  game.
- **Launch the game through Steam**, as usual (the launcher already does).
- **Steam Input with the "Gamepad" template**, unless you use an Xbox controller (step 2).

## 2. Set up Steam (just once)

The game understands controllers as an **Xbox controller**. Xbox controllers just work; for the rest,
Steam translates through **Steam Input**. The catch is that, by default, Steam translates the controller
into **keyboard and mouse** for CRIMESIGHT (the right stick moves the mouse, R2 and L2 click…). You need
to tell it to present it as a controller:

1. In your **Steam library**, open **CRIMESIGHT**.
2. Click the **controller icon** (on the right, next to the cog) → **Controller Configuration**.
3. Make sure Steam Input is **on** for your controller (don't turn it off: without Steam Input, Windows
   doesn't present PlayStation or Switch controllers as a controller the game understands).
4. Click the **current layout** (at the top) → **Templates** tab → pick **Gamepad** → **Apply**.

If you see a layout called **"CRIMESIGHT Revival – Gamepad"** under the **Community** tab, that works too:
it's the same template, ready to go.

**On Steam Deck** it's the same: ⋯ button (or the controller icon on the game's page) → **Controller
Configuration** → **Gamepad** template.

To check: launch the game and move the **left stick**. If it moves the cursor, you're set. If the right
stick moves the cursor instead, Steam is still using the keyboard and mouse template.

## 3. Buttons

| Action | Xbox | PlayStation | Switch |
|---|---|---|---|
| Move the cursor | Left stick | Left stick | Left stick |
| Click: select, confirm, press buttons | **A** | **✕** | **B** |
| Right click: cancel, or pings on a character | **B** | **○** | **A** |
| Ping and stamp menu | **X** | **□** | **Y** |
| View suspects | **Y** | **△** | **X** |
| Move the camera (in a match) | Right stick | Right stick | Right stick |
| Scroll lists (menus, room settings, Log) | Right stick | Right stick | Right stick |
| Rotate the camera | **LB / RB** | **L1 / R1** | **L / R** |
| Zoom out / in | **LT / RT** | **L2 / R2** | **ZL / ZR** |
| Commit Command (Skip Action during the action phase) | **Menu** (≡) | **Options** | **+** |
| Open or close the Log | **View** | **Share / Create** | **−** |
| Arrow keys | D-pad | D-pad | D-pad |
| Cursor speed | Press the left stick (**L3**) | Press the left stick (**L3**) | Press the left stick |
| Camera speed | Press the right stick (**R3**) | Press the right stick (**R3**) | Press the right stick |

The Switch column goes **by position**, which is what Steam does with the Gamepad template: the bottom
button clicks, the right one cancels.

The **Commit Command** button presses the on-screen button for you: no need to move the cursor all the
way up there. If the button is greyed out (for example, because you've already committed), it does nothing.

The right stick switches role on its own: **in a match it moves the camera**; in menus, in the room
settings (the scenario list, for example) and with the **Log** open, it **scrolls the list** like the
mouse wheel. The more you tilt it, the faster it goes.

Character intros (F1 to F6) stay on the keyboard.

### Speeds

Pressing **L3** changes the cursor speed and pressing **R3** the camera speed: **slow → medium → fast**.
The controller rumbles 1, 2 or 3 times to tell you which one you're on. It's remembered for next time.

The camera is analogue: the less you tilt the right stick, the slower it moves.

## 4. Menus and windows

Outside the match (and in Revival's own windows), each button you can press shows your controller's icon
right in front of its text (**B** has none).

| Where | Buttons |
|---|---|
| Any menu or window | **Start** accepts, **B** goes back or closes |
| Waiting room | **Start** starts the match, **B** leaves, **Back** opens the game settings |
| Waiting room, players | **Y** picks a player, **D-pad left** kicks them (on an AI, opens its difficulty), **D-pad right** adds players, **D-pad down** removes the empty seats |
| AI difficulty window | **Y** only this AI / all of them, **X** frees the seat, **B** cancels |
| Home screen | **Start** Play, **Back** Profile |
| Settings | **LB / RB** switch tabs, **Back** resets |
| Profile | **Y** changes your avatar, **Back** shows your results |
| Room Selection | **Y** forfeits the async match you point at |
| System Settings in an async match | **Y** Leave for now |
| Character Selection | **Start** saves (host), **B** cancels, **LB / RB** change page |
| Replays list | **D-pad up / down** next / previous replay, **D-pad left / right** the replay, its lock or its Delete, **Start** confirms deleting, **B** closes |
| Watching a replay | **D-pad left / right** previous / next turn (on the last one, **right** plays the ending), **X** Switch Ping Display, **B** Quit |
| A room's mods (before joining) | **Start** downloads and joins, **B** doesn't join |
| Teammate's forfeit vote | **Start** yes, **B** no |
| Settings cog (the wrench in the match) | **D-pad up** |
| A character's dialogue | **B** skips it |
| In the match | **D-pad left / right** switches character |

## 5. On-screen icons

While you play with a controller, the help bar at the bottom swaps the keys for **your controller's
buttons** (Xbox, PlayStation or Switch, depending on the controller connected; even if Steam Input presents it as
an Xbox controller, Revival asks Steam which one it really is). If you touch the mouse or
keyboard, it goes back to showing the keys.

This is how the bar looks with a PlayStation controller:

> □ : Use ping/stamp · ○ : Cancel · R : Move camera · L1 R1 : Rotate camera · L2 R2 : Zoom camera ·
> △ : View suspects

Actions you can't use at that moment (like Cancel) are greyed out, just as with the keyboard.

If you get another brand's icons, you can set them: in the game folder, open `BepInEx\csr_live\pad.txt`
and put `xbox`, `ps` or `sw` as the third value (for example `1,1,ps`).

## 6. Rumble

| Moment | Rumble |
|---|---|
| You select a character | Short tap |
| You confirm an order | Slightly stronger tap |
| Two characters are left alone and one has a weapon | **Heartbeat**, until they start talking |
| …and it's an execution | The heartbeat goes on until the **blow**, which rumbles hard |
| Sherlock appears to make his deduction | Normal rumble |

With PlayStation and Switch controllers, Steam passes the rumble on to the controller; if you don't feel
anything, check that rumble is on in Steam's controller settings.

## If something doesn't work

- **The right stick moves the cursor and R2/L2 click:** Steam is still on the keyboard and mouse template.
  Repeat step 2.
- **The controller does nothing:** check that Steam Input is on for your controller and that hot reload
  is on in Mods. The BepInEx log (`BepInEx\LogOutput.log`) should say "[Pad] controller connected".
- **No controller icons at the bottom:** they load a few seconds after the game starts; move a stick so
  the bar refreshes. The BepInEx log should say "[Pad] controller icons ready".
- **Xbox icons with a PlayStation or Switch controller:** the log should say "Steam says the controller
  is of type…". If it doesn't, set them by hand with `pad.txt` (step 5).
- **Start doesn't end the turn:** it only works while the on-screen "Commit Command" button is lit.
