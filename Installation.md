# Installation

1. Install an **ASI loader** in the game folder, for example [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) (as `dinput8.dll`).
2. Extract the release package into the game folder. It adds:
   - `scripts/`: the `.asi`, `XtendedInputNG.ini`, `XtendedInputNG.default.ini`, `SDL3.dll`, `nfs_cursor.cur`
   - `GLOBAL/XtendedInputNGButtons.tpk` (the button icons), for MW, Carbon and Pro Street
   - `scripts/XtendedInputNGButtons/*.tpk` (the button icons), for Undercover only, see [[Undercover]]
   - `LICENSE` (you can delete it, or leave it in the game folder)
3. Start the game and plug in a controller. If something doesn't work, check `scripts/XtendedInputNG.log`.

## Tips

- Install the game **outside `Program Files`**. UAC file virtualization can hand the game a stale copy of the INI files there (see [[Troubleshooting]]).
- Use exactly one ASI loader and make sure no other mod ships a conflicting `dinput8.dll`.
- Supported: 32-bit game executables. Windows 7 builds have been dropped. **Undercover: only `nfs.exe` 1.1.2.1** (the last official patch), any other build is left alone.
- Using ThirteenAG's Widescreen Fix? In its config, it is better to set `ImproveGamepadSupport = 0` under `[MISC]`, so it doesn't compete with this plugin's gamepad handling. On Carbon and Underground 2 also set `Enable = 0` under `[CAMERA]`, see [[Chase Camera|Chase-Camera]].
