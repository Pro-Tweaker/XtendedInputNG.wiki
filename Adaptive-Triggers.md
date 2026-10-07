# DualSense adaptive triggers

`[Triggers]` in the INI, all games. Tested on Most Wanted, Carbon, Pro Street, Undercover and World; on **Underground and Underground 2** the section is new and has not been verified yet, so report any problem. With the SDL backend (the default) and a PS5 DualSense, the triggers get a resistance effect while you are racing and switch off in the menus. **Off by default.**

| Effect | Meaning |
| --- | --- |
| `Off` | no effect |
| `Feedback <pos> <strength>` | resistance from that point of the pull onwards (pos 0-9, strength 1-8) |
| `Weapon <start> <end> <strength>` | resistance with a click-and-release at the end (start 2-7, end 3-8) |
| `Vibration <pos> <amplitude> <frequency>` | pulsing from that point onwards (amplitude 1-8, frequency 1-255) |
| `Slope <start> <end> <start strength> <end strength>` | resistance ramping between two points |

`LeftTrigger` is the brake, `RightTrigger` the throttle by default; the effect follows the physical trigger, not the binding. The defaults `Slope 1 8 2 7` / `Feedback 4 2` give a progressive brake pedal and a lightly sprung throttle.

## Limitations

- The effect is static: it doesn't react to the game (no ABS or rev-limit pulses yet).
- Bluetooth DualSense pads may need SDL's enhanced reports to accept effects. Check the log for `trigger effect failed`.

The encoder is a port of [Nielk1's trigger effect factories](https://gist.github.com/Nielk1/6d54cc2c00d2201ccb8c2720ad7538db).
