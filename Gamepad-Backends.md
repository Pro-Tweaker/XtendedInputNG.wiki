# Gamepad backends

Set `Backend` in `[Input]`:

- **`SDL`** (default): uses [SDL3](https://libsdl.org)'s gamepad API, so Xbox, DualShock/DualSense, Switch Pro and most other pads work without a wrapper. Needs `scripts/SDL3.dll` (included); falls back to XInput, with a log message, if it can't be loaded.
- **`XInput`**: Xbox-compatible pads only, or other pads through a wrapper (Steam Input, DS4Windows, X360CE).

## Duplicate pads

If a wrapper presents the same pad as an Xbox controller at the same time, the game sees it twice. Either use `XInput`, or set `IgnoreDevices` (SDL only): a comma separated list of USB `VID/PID` pairs SDL must not open, for example

```ini
IgnoreDevices = 0x045e/0x028e
```

hides virtual Xbox 360 pads (what Steam Input and DS4Windows create) while the real pad, a DualShock say, stays visible. It also hides a genuine Xbox 360 pad, so only use it if you see duplicates. The log lists each pad SDL opens (`SDL: slot N = ...`).

## Icon sets

`ControllerIconMode` in `[Icons]`:

| Value | Icons |
| --- | --- |
| `-1` | follow the connected pad (SDL backend only) |
| `0` | Xbox One |
| `1` | PS4 |
| `2` | Xbox 360 |
| `3` | PS3 |
| `4` | Switch |
| `5` | Xbox 360 (MW) |

Undercover reads `0`..`4` (`2` and `5` both give the Xbox 360 set); the icons are the glyph packs of `scripts/XtendedInputNGButtons`, see [[Undercover]].
