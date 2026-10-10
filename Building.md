# Building

Requires Visual Studio 2022 (v143 toolset) PowerShell, and the submodules (`git clone --recurse-submodules`, or `git submodule update --init`): `third_party/SDL`, `third_party/injector` and `third_party/mINI`. The build needs internet access the first time (see below).

Open `build/XtendedInputNG.sln`, or from a Developer Command Prompt:

```
msbuild build/XtendedInputNG.vcxproj -p:Configuration=Release-MW -p:Platform=Win32
```

Configurations are `<Debug|Release>-<MW|Carbon|ProStreet|UC|World|UG|UG2|SHIFT|SHIFT2>`. Everything that differs between them (game define, packaging) is derived from the configuration name in `build/XtendedInputNG.vcxproj`; shared compiler and linker settings live in `build/XtendedInputNG.props`. `build/scripts/build-all.ps1` builds every configuration, or the ones you name (`build-all.ps1 Release-MW Debug-UC`), and prints one line each.

Output goes to `bin/<configuration>/` and the ready-to-use package (binary, config, SDL3, button TPK) to `dist/<configuration>/`. Packaging runs `build/scripts/package.ps1` as a post-build step. It downloads, hash-checks and caches two tools instead of storing them in git: the SDL3 runtime (`fetch-sdl3.ps1` into `build/data/SDL3/`, checked against the `third_party/SDL` submodule version) and XNFSTPKTool (`fetch-xnfstpktool.ps1`, used to build the button TPK for Most Wanted, Carbon and Pro Street). `gen-tpk-ini.ps1` generates the TPK's ini. The package also contains `LICENSE`.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/plugin/` | entry point: `Init` (per-game hook/patch table), `Config` (INI loading), `Log`, exported API, shared state |
| `src/input/` | gamepad backends (`GamepadBackend`, `SDLBackend`), polling (`Controller`), key/button mapping and profiles (`Mapping`), `InputDevice`/`InputMapping`, debug camera, chase camera, XInput/VK name tables |
| `src/fe/` | front end (FEng) integration: icon/text swapping, cursor handling, window hooks |
| `src/game/` | per-game data: addresses and macros (`Definitions.h`), action IDs |
| `src/pch/` | precompiled header |
| `third_party/` | the `injector`, `mINI` and `SDL` submodules (SDL's headers are used; the DLL is loaded at runtime) |
| `build/data/` | per-game default configs, button textures (SHIFT's packs are generated into the package from them, which needs Python with Pillow), mouse cursor; the SDL3 runtime and XNFSTPKTool are fetched here at build time |
| `build/` | solution, project, shared props, PowerShell build and packaging scripts |

## Releases

Pushing a `v*` tag runs `.github/workflows/release.yml`, which builds every game, zips each package and publishes a GitHub release. Pull requests build everything without publishing.
