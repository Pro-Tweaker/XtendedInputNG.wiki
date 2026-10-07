# Rumble (Carbon)

`[Rumble]` in the Carbon INI. The game has no pad vibration on PC, so the plugin derives it from the player's car while you race, on either backend (SDL or XInput). Other games don't have it yet.

| Key | Meaning |
| --- | --- |
| `Enable`, `Strength` | on/off and an overall scale (0 to 2) |
| `Road` | low rumble that grows with speed and throttle |
| `NOS` | stronger rumble while the NOS button is held |
| `Impact` | a pulse when the car loses speed faster than any braking can |
| `OnlyWhileRacing` | `0` also vibrates in menus (there is nothing to feel there) |
| `Debug` | log the speed and every detected impact |

## How impacts are detected

From the car's speed: a loss of more than about 100 speed units per second counts as a hit, while hard braking stays below 40. Glancing scrapes that don't slow the car noticeably aren't detected yet.

The player and the racing state are found by scanning the game's code, so it doesn't depend on one exe build. If the code isn't found, rumble switches itself off.

Set `Strength = 0` if your pad's motors are weak or you simply don't like it.
