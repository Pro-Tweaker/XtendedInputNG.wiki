# Building

Requires Visual Studio 2022 (v143 toolset) and the mINI submodule (`git submodule update --init`).

Open `build/XtendedInputNG.sln`, or from a Developer Command Prompt:

```
msbuild build/XtendedInputNG.vcxproj -p:Configuration=Release-MW -p:Platform=Win32
```

Configurations are `<Debug|Release>-<MW|Carbon|ProStreet|UC|World|UG|UG2>`. Everything that differs between them (game define, packaging) is derived from the configuration name in `build/XtendedInputNG.vcxproj`; shared compiler and linker settings live in `build/XtendedInputNG.props`. `build/scripts/build-all.sh` builds every configuration, or the ones you name, and prints one line each.

Output goes to `bin/<configuration>/` and the ready-to-use package (binary, config, SDL3, button TPK) to `dist/<configuration>/`. Building the TPK uses `xnfstpktool`; a copy is bundled in `data/XtendedInputNGButtons/`.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/plugin/` | entry point: `Init` (per-game hook/patch table), `Config` (INI loading), `Log`, exported API, shared state |
| `src/input/` | gamepad backends (`GamepadBackend`, `SDLBackend`), polling (`Controller`), key/button mapping and profiles (`Mapping`), `InputDevice`/`InputMapping`, debug camera, Carbon chase camera, XInput/VK name tables |
| `src/fe/` | front end (FEng) integration: icon/text swapping, cursor handling, window hooks |
| `src/game/` | per-game data: addresses and macros (`Definitions.h`), action IDs |
| `src/pch/` | precompiled header |
| `third_party/` | `injector`, the `mINI` submodule and the SDL3 headers (the DLL is loaded at runtime) |
| `data/` | per-game default configs, button textures, mouse cursor, the SDL3 runtime |
| `build/` | solution, project, shared props, packaging script |
