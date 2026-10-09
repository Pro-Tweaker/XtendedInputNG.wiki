# Configuration

## Files

| File | Purpose |
| --- | --- |
| `scripts/XtendedInputNG.ini` | general settings |
| `scripts/XtendedInputNG.default.ini` | default key bindings, copied when a profile is first seen or reset |
| `scripts/XtendedInputNGMaps/<save name>/XtendedInputNG.usermap.ini` | your bindings, one per save profile |

This is the same in every game. Underground and Underground 2 used to keep their bindings in `XtendedInputNG.ini`; a profile's file now starts from those if they are still there, otherwise from the default file. The profile is the one the game has loaded, so the bindings follow the save you play.

Every action and button name is listed in the event reference for your game: [[Underground|Event-Reference-UG]], [[Underground 2|Event-Reference-UG2]], [[Most Wanted|Event-Reference-MW]], [[Carbon|Event-Reference-Carbon]], [[Pro Street|Event-Reference-ProStreet]], [[Undercover|Event-Reference-UC]], [[World|Event-Reference-World]].

## Deadzones and thresholds

`[Deadzone]` values are fractions of full stick travel (`0.24` = 24%):

| Key | Meaning |
| --- | --- |
| `PercentLS`, `PercentRS` | left / right stick deadzone (`_P2` variants for port 2) |
| `Percent_Shifting` | how far a stick must go to count as a gear shift |
| `Percent_AnalogStickDigital` | stick travel needed when a stick drives a digital action |
| `Percent_AnalogTriggerDigital` | trigger travel needed when a trigger drives a digital action (shifting, NOS, front end) |
| `RadialDeadzone` | `1` (default) circular deadzone, rescaled to full range; `0` old per-axis cut |

## Other settings

`[Input]`: `KeyboardReadingMode` (0 = `GetAsyncKeyState`, 1 = `GetKeyboardState`), `XInputOmniMode` (read all four pads into players 1 and 2), `PassConnStatus` (pause when the controller disconnects, like the console), `MouseLook`, `MouseLookSensitivity`, `ConfineMouse`, `UseWin32Cursor`, `UseCustomCursor`, `EnableMouseHiding`.

`[Icons]`: `FirstControlDevice`, `UseDynamicFEngSwitching`, `EnableSplashTakeover`, `ButtonTexFilename`, `ControllerIconMode` (see [[Gamepad Backends|Gamepad-Backends]]).

Feature sections: `[Camera]` ([[Chase Camera|Chase-Camera]]), `[Rumble]` ([[Rumble]]), `[Triggers]` ([[Adaptive Triggers|Adaptive-Triggers]]).

## Changing bindings in the game

The games' own controller pages show and change these bindings: see [[In-Game Remapping|In-Game-Remapping]].

## Binding tips

- Stick clicks can be written as `XINPUT_GAMEPAD_LEFT_THUMB` / `RIGHT_THUMB` or the aliases `LSB`/`RSB`, `L3`/`R3`, `LS_CLICK`/`RS_CLICK`.
- Secondary bindings go in `[Events_Secondary]` (gamepad) and `[EventsKB_Secondary]` (keyboard).
- Button remaps also change the on-screen icons (gamepads only).
- Assign buttons by **name**, never by number, and no inline comments on assignment lines.
- `KeyboardReadingMode = 0` reads keys as they are scanned (best performance, but can clash with other hooks on the game's WndProc). `1` buffers them and reads them in `InputDevice::PollDevice()`; try it if you have issues.
