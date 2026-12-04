# Changelog

## 1.1.1 (2026-12-04)

Fixes for problems players reported with 1.1.0. To update, replace `RebirthRipples.asi`; your settings are kept.

### Fixes
- The download unpacks into proper folders again. The 1.1.0 zip made some unzip tools create one file named `End\Binaries\Win64\RebirthRipples.asi`.
- Wet characters work alongside D3D12 wrapper mods such as DX12 Async Shader Compile (`d3d12.dll`). Rebirth Ripples now hooks the system's DirectX 12 underneath them.
- If the simulated ocean isn't what's being drawn (for example when another mod changes the water), swimming and floating keep the game's own waves, so the water line no longer ends up above a swimmer's head.

### Install
- Clearer install steps for the ASI loader: keep ShaderInjector's `dsound.dll`, and install Ultimate ASI Loader as `winhttp.dll` if you need one. See the README.
- At start-up the mod checks for the two most common setup problems (ShaderInjector installed but not running, two ASI loaders) and says so in the corner note.

### For bug reports
- The log now names the ASI loader in use, ShaderInjector's state, and the order in which mods hook DirectX 12.

## 1.1.0 (2026-12-03)

Adds support for game update 1.005. Update 1.004 is still supported; the mod detects which one is installed.

### Game update 1.005
- The ocean, swimming on the waves, wakes, wading, the river current, weapon splashes and wet characters all work on 1.005.
- Rivers, lakes and swamps get their waves even where the game no longer draws the sea in the background.
- The game's own grey swim disc is hidden again under the simulated waves.

### Changes
- Chocobo wakes are lighter: the bow spray is gone, the white water around the chest is reduced, and it settles quickly once the Chocobo stops.
- Wet characters now work reliably in and near rivers and lakes.
- Tested alongside Final Foliage Reenabled.

## 1.0.0 (2026-11-25)

First release, for the Steam version of FINAL FANTASY VII REBIRTH, update 1.004.

### Ocean
- Wind-driven FFT ocean with whitecaps, sea-state presets and per-pixel wave detail.
- Swimming, floating objects and the Tiny Bronco follow the simulated waves.

### Wakes and splashes
- Wakes, bow waves and entry rings, with drifting foam.
- A swimming Chocobo's chest collar of white water.
- Splashes and ripples from strokes and limbs.
- Weapon splashes and the game's own splash effects on impact.

### Rivers and lakes
- Wakes, ripples and a current that carries you.

### Characters
- Characters wade in shallow water instead of clipping through the seabed.
- Wet clothes, skin and fur, drying over time.

### Release features
- In-game settings panel (Ctrl+Shift+F1) with live tuning, save and quality presets.
- Game-version check: the mod switches itself off on an unknown game version.
- With ShaderInjector installed, the water shaders are built on your PC from your own ShaderInjector settings.
