# Chase camera (right-stick orbit)

`[Camera]` in the Most Wanted, Carbon, Pro Street, Undercover, Underground and Underground 2 INI. On by default. It follows the approach of ThirteenAG's Widescreen Fixes ([Most Wanted](https://github.com/ThirteenAG/WidescreenFixesPack/tree/master/source/NFSMostWanted.WidescreenFix), [Carbon](https://github.com/ThirteenAG/WidescreenFixesPack/tree/master/source/NFSCarbon.WidescreenFix), [Pro Street](https://github.com/ThirteenAG/WidescreenFixesPack/tree/master/source/NFSProStreet.FusionFix)) but uses this plugin's deadzone and bindings, so **turn the Widescreen Fix's own camera off** (`Enable = 0` under `[CAMERA]`; in Pro Street and Undercover that is **FusionFix's own `[CAMERA] Enable`** in `NFSProStreet.FusionFix.ini` / `NFSUndercover.FusionFix.ini`): they can't both run. It is also better to set `ImproveGamepadSupport = 0` under `[MISC]` in the Widescreen Fix config.

| Key | Meaning |
| --- | --- |
| `Enable` | `1` on (default), `0` off |
| `StickLookSensitivity` | degrees per frame (at 60 fps) at full deflection (default 1.91, the 2.0 rad/s of SHIFT's free look) |
| `ReturnTimeout` / `ReturnSpeed` | idle seconds before the camera swings back behind the car (default 3), and how fast (default 4, SHIFT's return rate) |
| `ReturnOnRelease` | `1` swings back as soon as you let go of the stick (ignores `ReturnTimeout`) |
| `MouseLook`, `MouseLookSensitivity` | the mouse orbits the camera too; the cursor is hidden and held at the window centre while driving |
| `StickCurve` | `1` linear, higher values give finer control near the centre of the stick |
| `PitchMin`, `PitchMax` | vertical limits in degrees relative to the game's own camera (default -40 / 40) |
| `LimitYaw`, `YawMin`, `YawMax` | sideways limits in degrees (default on, -60 / 75; stick left turns the camera positive). `LimitYaw = 0` lets the camera orbit the whole car |
| `RecenterOnStickClick` | pressing the right stick snaps the camera back (only when that button has no other binding; Pro Street's default bindings leave it free) |
| `InvertLook` | invert vertical look |
| `OnlyAllowHorizontalStickMovement` | left/right only |
| `Debug` | log the camera mode and stick values once a second |

Axes already bound to a driving action are skipped automatically. With the default bindings the right stick's up/down shifts gears, so only left/right orbits.

The defaults are the free look of Need for Speed SHIFT, read from `SHIFT.exe` ([[SHIFT]]): 2.0 rad/s at full stick, return rate 4.0, yaw -60..75 and pitch -40..40 degrees. Older INI files keep the values they already have.

It only affects the chase cameras, not hood/cockpit or looking back, and switching camera also recentres it.

## Camera turns by itself with the stick idle

Another mod is usually reading the stick: the Widescreen Fix's own camera uses `RightStickDeadzone` (default 10, far below many pads' resting offset). Raise it or turn its `[CAMERA]` off. For this plugin check `PercentRS` in `[Deadzone]`; the `Deadzones:` line in the log shows what was loaded.
