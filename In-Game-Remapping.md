# In-game remapping

The games' own controller pages work with the plugin: they show the bindings of the INI (`XtendedInputNG.usermap.ini` of your profile) and what you change there is written back to it, so the INI and the game never disagree. Every change is also seen at once by the on-screen icons.

| Game | Page | Notes |
| --- | --- | --- |
| Most Wanted | Options > Controls | opens on the pad when one is connected, switch with LT/RT. The menu used to be hidden because it crashed the game; it works now |
| Carbon | Options > Controller config | keyboard and pad pages, Primary and Secondary columns, Defaults, Clear |
| Pro Street | the controller options page | keyboard and pad |
| Underground, Underground 2 | Options > Controls | keyboard and pad pages (Underground 2 checked: capture starts and waits for the button) |
| Undercover | the Controller page of the options (Apt/Flash) | keyboard and pad pages (LT/RT switch), Primary and Secondary, Defaults, Clear; see [[Undercover]] |

## Using it

- Click a cell (or press Enter on it) and press the key or pad button; **Esc** cancels. The button that opened the cell is ignored until you let go of it.
- **Clear** empties the cell, **Defaults** rebuilds the profile's bindings from `XtendedInputNG.default.ini`.
- A key or button that is already used by another action is taken away from it.
- The pad can be the Primary or the Secondary binding of an action, independently of the keyboard.
- **Rumble: On/Off** (Most Wanted and Carbon): see [[Rumble]]. Undercover has its own Vibration option in the game's options, which the rumble follows too.

## Notes

- In Carbon the Rumble button listens to `FRONTENDACTION_BUTTON3`, which defaults to the key `4`.
- A very short tap can be missed while it waits for a key: press it as you normally would.
- Only the actions the page lists are rebound there; the rest stay in the INI ([[Configuration]]).
- **Undercover:** the "press a button or cancel" prompt stays until you press something (no timer); selecting the cell again or Esc cancels.
