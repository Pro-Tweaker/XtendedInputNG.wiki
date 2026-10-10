# Known limitations

- The plugin disables the game's DirectInput initialization, so wheels and other DirectInput-only devices are not supported.
- Rumble exists for Most Wanted, Carbon, Pro Street, Undercover, Underground and Underground 2. Most Wanted, Carbon, Pro Street, Undercover and Underground have none of their own on PC, so it is derived from the car; Underground 2 reuses the game's force feedback effects. World has none yet.
- The Rumble option of the controller page gates the rumble in Most Wanted, Carbon and Pro Street, Undercover's Vibration option (in the game's options) gates Undercover's. Underground and Underground 2 have no such switch.
- Rumble has no road surface or steering grip effects, and the pause is only detected in Most Wanted, Carbon, Pro Street and Undercover (in the Undergrounds the effects simply stop with the game's force feedback tick).
- **Undercover:** only `nfs.exe` 1.1.2.1 is supported; the menus are Apt/Flash, so the FEng-only extras (mouse cursor skin, icon switching between keyboard and pad) don't exist there. See [[Undercover]].
- **SHIFT:** only `SHIFT.exe` 1.0.2.0. The game keeps its own bindings, so the plugin's remapping, adaptive triggers and debug camera don't apply. The pad names and button images are replaced for every pad type, and a steering wheel listed on the same page would show them too. See [[SHIFT]]. **SHIFT 2:** only `shift2u.exe` 1.0.2.0, same limits, no button name rewriting (it draws glyphs); see [[SHIFT 2|SHIFT-2]].
- **Pro Street:** the Rumble button of the controller page shows only its value ("On"), without the "Rumble:" caption. The language file has the text but the PC page doesn't use it.
- **Pro Street:** the plugin's fixed addresses are for the 1.1 retail executable (the one that the Booster Pack patch produces). Other builds, such as the 1.0 exe or a repacked or no-DVD one, can crash or misbehave.
- Adaptive trigger effects are static; they don't react to the game.
- Some screens don't react to the dynamic icon switching, and a few have missing strings or icons. See the [issue tracker](https://github.com/Pro-Tweaker/XtendedInputNG/issues) for the list.
