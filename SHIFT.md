# Need for Speed SHIFT

What the plugin does in SHIFT, and how it differs from the other games. Everything here is for `SHIFT.exe` **1.0.2.0** (the last patch).

SHIFT already has a complete pad layer of its own: XInput, a controller page, its bindings (`ControllerDefaults\PC\*.xml`) and rumble. So the plugin does **not** replace the input engine here. It changes where the pad data comes from, and what the menus show for it.

## What it adds

| Feature | What changes |
| --- | --- |
| **Any pad** | The game's XInput calls are answered by the plugin's backend ([[Gamepad Backends\|Gamepad-Backends]], SDL3 by default). DualShock, DualSense, Switch Pro and others work like an Xbox pad, rumble included. |
| **Button images** | The pad prompts of the menus are keyboard keycaps in the PC game (Enter, Esc, `1`, `2`, ...). They are replaced by the glyphs of the connected pad: Xbox 360, Xbox One, PlayStation 3/4 or Switch. |
| **Button names** | The controls page lists pad inputs as `JOY BUTTON 13`, `JOY TRIGGER 1`, `JOY -X`. They are rewritten for the pad: `CROSS`, `R2`, `LS -X`... in any language. |
| **Rumble** | Smoothed for pads whose actuators have no inertia (see below). |
| **Focus loss** | The game's `XInputEnable` is honoured: rumble stops and input goes neutral when the window is not in the foreground. |

The game's own bindings, options pages, pause on unplug and chase camera are untouched.

## Installation

Install an ASI loader (for example Ultimate ASI Loader as `dinput8.dll`, the game imports `DINPUT8.dll`) and extract the release package into the game folder:

```
scripts/XtendedInputNG.asi
scripts/XtendedInputNG.ini
scripts/XtendedInputNG.default.ini
scripts/SDL3.dll
scripts/XtendedInputNGButtons/<set>.pak
```

The plugin only patches `SHIFT.exe` 1.0.2.0. It first checks that the three XInput stubs it redirects are where it expects them, and on any other build it logs

```
SHIFT: the XInput thunks are not where this plugin expects them (SHIFT.exe 1.0.2.0), nothing is patched
```

and does nothing.

## Configuration

SHIFT's INI has only three sections. The rest of the plugin's settings do not apply, since the game keeps its own bindings and deadzones.

```ini
[Input]
Backend = SDL             ; SDL (default, reads DualShock/DualSense, Switch Pro...) or XInput
IgnoreDevices =           ; SDL only: VID/PID pairs to hide, e.g. 0x045e/0x028e

[Rumble]
Smoothing = 60            ; ms, 0 = send the game's values unchanged
Strength = 100            ; percent of the game's rumble
Debug = 0                 ; 1 = log what the game asks the motors for (first 600 calls)

[Glyphs]
Replace = 1               ; 0 = leave the game's button images alone
DumpTextures = 0          ; 1 = write every small image the game loads to scripts\TextureDump\
```

## Rumble

SHIFT drives its motors for ERM rumble motors, whose inertia smooths the engine and road effects it sends at frame rate. A DualSense has voice coil actuators with no such inertia, and would reproduce those changes as a buzz at the engine frequency. The plugin therefore low-pass filters the requested speeds the way an ERM motor would: spin-up takes half of `Smoothing`, spin-down all of it. Raise `Smoothing` if you still hear the engine; set it to `0` for the game's raw values.

> If you hear the **menu music** in the pad, that is not rumble: the game makes no motor calls in the menus. It is Windows sending game audio to the DualSense's audio device (audio-to-haptics, which Steam Input or DS4Windows can also enable). Disable the controller's playback device in the Windows sound settings, or pick another default output.

## Button images

Every image the game builds is identified by a hash of its bytes (FNV-1a 64 of the DDS file). Each icon set is one pack file, `scripts/XtendedInputNGButtons/<set>.pak`, that maps those hashes to replacement images (the "Enter" keycap, hash `89aac28c4046f494`, becomes Cross in `PS4.pak`). The pack of the connected pad is read once, and the game's own images are used when it is missing.

| Pack | Pads |
| --- | --- |
| `Xbox360.pak`, `XboxOne.pak` | Xbox 360, Xbox One / Series |
| `PS3.pak`, `PS4.pak` | DualShock 3, DualShock 4, DualSense |
| `Switch.pak` | Switch Pro and Joy-Con |

The images replace: A, B (and Esc, Pause and the French Esc), X, Y, LB, RB, LT, RT, L3, R3, Start (and its translations), the D-pad and the two analog sticks. The glyphs come from this repository's own icon sets and are fitted to the game's images and packed at build time by `build/scripts/gen-shift-glyphs.py` into the package (needs Python with Pillow; format: `XBTN`, version, count, `{hash, offset, size}` entries, then the DDS files). To find other images, set `DumpTextures = 1`, play, and look at `scripts\TextureDump\<hash>_<size>_<format>.dds` and the log.

## Button names

The names come from the game's text database, which keeps the 27 axis, 32 button, 36 POV and trigger names together in the same order in every language. The plugin finds that block in memory by its numbering, keeps the original text, and rewrites the names for the pad that is connected; it follows the pad if you change it and restores the game's text when none is connected. The page numbers are the bits of the pad's button word plus one (`JOY BUTTON 13` = A).

| Number | Xbox | PlayStation | Switch |
| --- | --- | --- | --- |
| 5 / 6 | `START` / `BACK` (`MENU` / `VIEW` on Xbox One) | `OPTIONS` / `SHARE` | `PLUS` / `MINUS` |
| 7 / 8 | `LS` / `RS` | `L3` / `R3` | `L STICK` / `R STICK` |
| 9 / 10 | `LB` / `RB` | `L1` / `R1` | `L` / `R` |
| 13 to 16 | `A` `B` `X` `Y` | `CROSS` `CIRCLE` `SQUARE` `TRIANGLE` | `B` `A` `Y` `X` (by position) |
| triggers | `LT` / `RT` | `L2` / `R2` | `ZL` / `ZR` |

A new name has to fit in the old one, so the shortest languages may truncate a long name. The names are rewritten for every pad type, so a steering wheel listed on the same page would show them too.

## Known limits

- Only `SHIFT.exe` 1.0.2.0.
- A pad connected after the game started depends on how the game creates its pad objects; all four slots are polled from the start, so this is expected to work, but it has not been confirmed with an unplug and replug.
- The in-game right-stick free look is SHIFT's own. Its rate and limits (`2.0` rad/s, yaw `-60..75`, pitch `-40..40`) are what the other games' [[Chase Camera|Chase-Camera]] defaults are based on.
- No adaptive triggers, debug camera or plugin remapping: SHIFT's controller page and XML bindings do that.

See also [[Known Limitations|Known-Limitations]] and [[Troubleshooting]].
