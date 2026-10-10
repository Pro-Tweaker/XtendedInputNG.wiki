# Need for Speed: Undercover

What the plugin does in Undercover, and what is different from the other games. Everything here is for `nfs.exe` **1.1.2.1**, the last official patch (22,435,088 bytes, no SecuROM).

## Supported build

The plugin only patches that executable. Every address it uses belongs to that build, so it first checks the bytes at the places it is going to change; on any other build (earlier patch, cracked or repacked exe) it logs

```
Undercover: this is not nfs.exe 1.1.2.1 ...: nothing is patched
```

and does nothing at all rather than corrupt the game.

## Installation

Install the release package into the game folder like the other games ([[Installation]]). For Undercover it adds, next to the `.asi`, the button icon packs:

```
scripts/XtendedInputNG.asi
scripts/XtendedInputNG.ini
scripts/XtendedInputNG.default.ini
scripts/SDL3.dll
scripts/XtendedInputNGButtons/XboxOne.tpk, PS4.tpk, Xbox360.tpk, PS3.tpk, Switch.tpk
```

Undercover has no `GLOBAL/XtendedInputNGButtons.tpk` like Most Wanted, Carbon and Pro Street. Its menus are Apt/Flash and do not use the FEng front end, so the icons work differently, see below.

## The controller page

The Controller page of the game's options (the Apt/Flash page `PCControllerConfig`) shows the plugin's bindings, and what you change there is written back to your profile's `XtendedInputNG.usermap.ini`.

- **Change a binding:** select a cell (A or Enter) and press the new key or pad button. The "press a button or cancel" prompt stays until you press something, with no timer, and you don't have to hold anything. Selecting the same cell again, or **Esc**, cancels.
- **Clear** and **Defaults** work: Clear empties the cell, Defaults rebuilds the profile's bindings from `XtendedInputNG.default.ini`.
- **LT / RT** switch between the keyboard and the pad page, as in the game.
- The actions the page lists are: throttle, brake, steer left and right, handbrake, speedbreaker, NOS, shift down and up, the six gears, reverse, neutral, reset car, change camera and look back. Everything else stays in the INI ([[Configuration]]); the names are in the [[Undercover event reference|Event-Reference-UC]].
- The button that opened a cell is ignored until you let go of it, so it doesn't become its own binding.

## Button icons

The hint icons of the menus (the footer of the controller page, the controller selector and the other menus that draw them) are keyboard keycaps in the PC game. The plugin loads a texture pack of the same name, `GlobalFrontEndTexturesPC`, ahead of the game's own, whose glyphs (`A`, `B`, `X`, `Y`, `LB`, `RB`, `LT`, `RT`, `L3`, `Left_Analog`, `Right_Analog`) are the icons of a pad. The cells of the controller page itself show the names of the bindings as text, as in the game.

```ini
[Icons]
Enable = 1                  ; 1 = load the icon pack (default)
ControllerIconMode = 0      ; 0 = Xbox One, 1 = PlayStation 4, 2 = Xbox 360, 3 = PlayStation 3, 4 = Switch
ButtonTexFilename =         ; optional: your own pack instead of scripts\XtendedInputNGButtons\<set>.tpk
```

- Icons are not switched between keyboard and pad while you play (that is FEng-only): the glyphs are always the ones of the chosen set.
- A pack is the game's own button pack with only the pixels of those glyphs replaced; the keycaps for Esc, the online icons and the rest stay the game's. Changing `ControllerIconMode` needs a game restart.
- If the pack file is missing the log says so and the game keeps its own icons.

## Camera

- **Chase camera:** right-stick orbit of the in-race chase camera, `[Camera]` in the INI, on by default. Turn FusionFix's own camera off (`[CAMERA] Enable = 0` in its ini), they can't both run. See [[Chase Camera|Chase-Camera]].
- **Debug camera:** restored analog debug camera, with optional mouse look (`MouseLook` in `[Input]`).

## Rumble

The PC game has no pad vibration (the console's `ControllerRumble` effects compute their values and drop them), so the plugin derives it from the car while you race. It follows the game's own **Vibration** option (Main > Vibration, On/Off): Off is silent, switching it On gives a short buzz, and it stops while the game is paused. See [[Rumble]] for the effects and keys, including the gear change pulse that comes from the game's own shift event (automatic shifts too).

## Known limits

- Only `nfs.exe` 1.1.2.1.
- The FEng-only extras of the other games are not there: no mouse cursor skin in the menus, no icon switching between keyboard and pad.
- Rumble has no road surface or steering grip effects, the game gives no data for them.
- The in-race HUD may still show keyboard hints where it draws them from a pack the plugin doesn't replace (FusionFix also swaps `HUDTEXTURESSINGLERACE`; not done here).

See also [[Known Limitations|Known-Limitations]] and [[Troubleshooting]].
