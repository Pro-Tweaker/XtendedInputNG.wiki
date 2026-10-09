# Rumble (Most Wanted, Carbon, Pro Street, Underground, Underground 2)

`[Rumble]` in the INI of these games, on either gamepad backend (SDL or XInput). Undercover and World don't have it yet. The games feed it differently:

- **Most Wanted, Carbon, Pro Street and Underground:** the game has no pad vibration on PC (Pro Street's force feedback code only drives wheels), so the plugin derives it from the player's car while you race.
- **Underground 2:** the game's own force feedback (the surface, tire slip and bump effects it normally sends to a wheel) drives the pad motors.

Set `Strength = 0` if your pad's motors are weak or you simply don't like it.

## The Rumble option of the controller page (Most Wanted, Carbon and Pro Street)

The controller page has a **Rumble: On/Off** button (key `4` in Carbon, Most Wanted and Pro Street, or click it). It is the player's own switch, saved in the profile:

- **Off:** the driving rumble stays silent, whatever `[Rumble]` says.
- **On:** a short buzz tells you it works, and the rumble follows `[Rumble]`.

The PC game only flipped a flag with this button and never vibrated anything; the plugin now acts on it. In Carbon the page only toggled the option when the input device claimed a vibrating pad, which the plugin's device now does.

## Most Wanted

Same keys as Carbon (`Enable`, `Strength`, `Road`, `NOS`, `Impact`, `OnlyWhileRacing`, `Debug`). The player's speed is read from the game's player object (metres per second) and checked against the speedometer; a hit is a loss of more than about 14 m/s per second.

## Carbon

| Key | Meaning |
| --- | --- |
| `Enable`, `Strength` | on/off and an overall scale (0 to 2) |
| `Road` | low rumble that grows with speed and throttle |
| `NOS` | stronger rumble while the NOS button is held |
| `Impact` | a pulse when the car loses speed faster than any braking can |
| `OnlyWhileRacing` | `0` also vibrates in menus (there is nothing to feel there) |
| `Debug` | log the speed and every detected impact (in Most Wanted the speed is logged in m/s and mph) |

### How impacts are detected

From the car's speed: a loss of more than about 100 speed units per second counts as a hit, while hard braking stays below 40. Glancing scrapes that don't slow the car noticeably aren't detected yet.

The player and the racing state are found by scanning the game's code, so it doesn't depend on one exe build. If the code isn't found, rumble switches itself off.

## Underground 2

| Key | Meaning |
| --- | --- |
| `Enable`, `Strength` | on/off and an overall scale, `0` turns everything off |
| `Road` | scale of the road surface rumble |
| `Impact` | scale of the bump and tire slip pulses |
| `NOS` | rumble while the nitro button is held and the car is moving |
| `Speed` | slight rumble at high speed |
| `SpeedStart`, `SpeedFull` | km/h where the speed rumble begins and where it reaches its full level |
| `Drift` | rumble while the car slides sideways (measured from the car's sideways acceleration) |
| `DriftStart`, `DriftFull` | sideways acceleration (m/s²) where the drift rumble begins and where it reaches its full level |
| `Handbrake` | rumble while the handbrake is held at speed |
| `NosField` | optional: where the car keeps its nitrous (for example `0x3C4` or `0x40:0x3C4`). Not known yet, so it is empty and the nitro rumble follows the button |
| `Debug` | log the effect values the game asks for once a second |
