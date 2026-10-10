# Need for Speed SHIFT 2 Unleashed

What the plugin does in SHIFT 2 Unleashed. It is the same engine and the same pad layer as [[SHIFT]], so most of that page applies: any pad through the SDL3 backend, rumble smoothing, focus handling. This page lists what is different. Everything here is for `shift2u.exe` **1.0.2.0**.

## Installation

Install an ASI loader (the game imports `DINPUT8.dll`, for example Ultimate ASI Loader as `dinput8.dll`) and extract the release package into the game folder:

```
scripts/XtendedInputNG.asi
scripts/XtendedInputNG.ini
scripts/XtendedInputNG.default.ini
scripts/SDL3.dll
scripts/XtendedInputNGButtons/PS3.pak, PS4.pak, Switch.pak, Xbox360.pak, XboxOne.pak
```

The plugin only patches `shift2u.exe` 1.0.2.0. It first checks that the three XInput stubs it redirects are where it expects them, and on any other build it logs `nothing is patched` and does nothing.

## Button glyphs

SHIFT 2 draws its prompts from one 512 x 512 atlas of 48 pixel cells (`consolebuttons000` in `MenuTextures.bff`: Xbox glyphs, PlayStation glyphs and keycaps). The game picks the cells from the device type, which through the plugin is always an Xbox 360 pad, and the PC menus draw the Enter and Backspace keycaps for accept and back.

The plugin therefore keeps the atlas texture and rewrites its cells with the glyphs of the connected pad's set, once the pad is known and again if the pad changes (the atlas is built before the pad is detected). Each set is a pack, `scripts/XtendedInputNGButtons/<set>.pak` (`PS3`, `PS4`, `Switch`, `Xbox360`, `XboxOne`), of 21 cells:

| Cells | Glyph |
| --- | --- |
| A, B, X, Y | the four face buttons of the set (a Switch pad's south button is B) |
| Enter, Backspace | A and B: the accept and back prompts of the menus |
| LB, RB, LT, RT | shoulders and triggers (`L1`, `R1`, `L2`, `R2` / `L`, `R`, `ZL`, `ZR`) |
| Back, Start | `Share` / `Options` (PS4), `Select` / `Start` (PS3), `View` / `Menu`, `-` / `+` |
| L3, R3 | stick clicks |
| left and right stick | plain, with the direction markers the game draws |

The art is this repository's own icon sets, fitted to the box the game's own glyph of that cell fills, so the layout stays the game's. They are white and monochrome, where the game's own Xbox A/B/X/Y are coloured. A PlayStation pad without a pack falls back to the game's own PlayStation cells. No game asset is stored: the packs hold only the replacement cells, and the original atlas is the game's.

`DumpTextures = 1` in `[Glyphs]` also writes uncompressed images up to 4 MB, which is how the atlas was found.

## What is not there

- **Button names.** SHIFT 2 has no `JOY BUTTON n` text table (its controls page uses glyphs), so SHIFT's name rewriting is not built for it.
- **Switch and Xbox One glyphs in-race.** If the in-race HUD uses a separate atlas copy it is picked up automatically by its content; a different layout would need its own cells.

## Known limits

- Only `shift2u.exe` 1.0.2.0.
- The game's own bindings, options pages and chase camera are untouched; there is no plugin remapping, adaptive triggers or debug camera.
- Which family is shown follows the pad in slot 0 (the first connected).

See also [[SHIFT]], [[Known Limitations|Known-Limitations]] and [[Troubleshooting]].
