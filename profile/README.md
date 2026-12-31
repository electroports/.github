# ElectroPorts

Native **iOS (ARM64, Apple Metal, no JIT)** ports and clean-room static recompilers for classic console games, with true engine-level 16:9 widescreen where supported.

## Focus

- **Native iOS ARM64 + Apple Metal, no JIT**: statically linked binaries built for standard Apple signing, with no runtime code generation or tethering workarounds.
- **Engine-level 16:9 widescreen**: aspect-ratio expansion implemented inside the game engine and video pipeline (camera bounds, object spawn range, HUD anchors) instead of stretching or generic emulator cropping.
- **Bring your own game**: zero copyrighted assets, ROMs, ISOs, BIOS files, or generated game code are ever stored or distributed in any repository.

## Projects

| Project | Target | Graphics | Status |
|---|---|---|---|
| [OpenFayth](https://github.com/electroports/OpenFayth) | Final Fantasy X (PS2 PAL) on iOS ARM64 | Apple Metal (`wgpu`, no JIT) | Active port (upstream PR [#15](https://github.com/mugigi/OpenFayth/pull/15)) |

## Legal notice

Every repository under `electroports` contains only clean-room source code, build tooling, and platform integration. You must supply your own legally obtained disc or cartridge dump to build and run any title locally.
