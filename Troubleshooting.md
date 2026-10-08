# Troubleshooting

Always start with `scripts/XtendedInputNG.log`: it lists the backend, the detected pads and warnings.

## Widescreen Fix interferes with the gamepad

In ThirteenAG's Widescreen Fix config, set `ImproveGamepadSupport = 0` under `[MISC]` and, on Carbon and Underground 2, `Enable = 0` under `[CAMERA]`.

## The game won't start, or there is no input at all

- Check that exactly one ASI loader is installed and that no other mod ships a conflicting `dinput8.dll` (a common cause for Pro Street with the generic fix).
- Pads are read through SDL by default, so `scripts/SDL3.dll` must be present. If it can't be loaded the plugin falls back to XInput, which only sees Xbox-compatible pads: use DS4Windows or Steam Input for others, or put `SDL3.dll` back.
- Chinese-language game builds have been reported not to work.

## My edits to the INI files have no effect

UAC file virtualization can hand the game a stale copy of files in `Program Files`. Install the game outside it, or run the game as administrator. The log warns when this applies.

## The controller shows up twice

A wrapper (Steam Input, DS4Windows) is presenting the same pad as an Xbox controller. See [[Gamepad Backends|Gamepad-Backends]] (`IgnoreDevices`).

## The camera turns by itself with the stick idle

See [[Chase Camera|Chase-Camera]].

## LT/RT don't trigger shifting, NOS or menu actions

Make sure you are on a build with the trigger threshold fix, and look at `Percent_AnalogTriggerDigital` (a fraction of full trigger travel; `0.12` by default).

## Icons are wrong or missing

Check `ControllerIconMode` and that `GLOBAL/XtendedInputNGButtons.tpk` exists in the game folder. Not every screen reacts to the dynamic icon switching; that is a known limitation.

## The Rumble button of the controller page does nothing

In Carbon the keyboard shortcut is `4` (the front end button 3, `FRONTENDACTION_BUTTON3`); profiles created before that change still have `R` there, so change it in the profile's `usermap.ini` or delete the file. Clicking the button with the mouse always works.

## Still stuck?

Open an [issue](https://github.com/Pro-Tweaker/XtendedInputNG/issues) with your game and version, the backend, your pad model and the log file.
