# TrippedUp77

Independent, early-stage developer focused on lightweight Windows software, real-time graphics and interactive experiences.

## Flagship project — [smiley.exe](https://github.com/TrippedUp77/smiley.exe)

> **Because it makes you smile.**

A lightweight, native Rust wallpaper engine for Windows 11. Designed to keep the desktop experience expressive without an unnecessarily heavy background application.

**[DOWNLOAD SMILEY — Windows installer (.exe)](https://github.com/TrippedUp77/smiley.exe/releases/latest/download/SmileySetup.exe)**

**[Download portable ZIP (.zip)](https://github.com/TrippedUp77/smiley.exe/releases/latest/download/Smiley-win64.zip)** — extract and run `Smiley.exe` (v0.4.5 ZIP is under 20 MB).

[View releases](https://github.com/TrippedUp77/smiley.exe/releases/latest) · [Source code](https://github.com/TrippedUp77/smiley.exe) · [Benchmarks](https://github.com/TrippedUp77/smiley.exe/blob/main/BENCHMARK.md)

- Native Rust and Win32 library and background host; WebView2 only when needed for HTML/WebGL wallpapers.
- Supports native executable, video, still-image and web wallpapers, with Lively-compatible imports.
- Built-in verified updates, side-by-side installation and rollback, plus a command-line diagnostics interface.
- OLED-black terminal library with collapsible Explorer, Favorites, recency and compact grids; six selectable backgrounds and an optional original retro confirmation chime.
- Three bundled native DX12 Favorites: Red Iris Raptor, DinoEye Amber and BlackHole Spectacle.
- Stable v0.4.5 passed 58 standard Rust tests, real high-DPI header resize and preview checks, clean installation, upgrade and staged rollback; packaged starter checks passed. v0.4.3 runtime verification included audible confirmation and renderer recovery.

### Performance engineering

In a matched local test of the same native wallpaper, Smiley 0.4.0-rc.2 measured substantially lower engine working-set memory than Lively 2.2.1.0:

| Workload | Smiley | Lively |
| --- | ---: | ---: |
| Background engine | 14.05 MiB | 239.28 MiB |
| Library open | 34.83 MiB | 618.82 MiB |

These are historical, machine-specific engine-memory measurements, excluding the wallpaper renderer itself; they are not universal performance guarantees or new v0.4.5 measurements. [Methodology and limitations](https://github.com/TrippedUp77/smiley.exe/blob/main/BENCHMARK.md).

## Other projects

- [BlackHole_Spectacle](https://github.com/TrippedUp77/BlackHole_Spectacle) — 4K interactive black-hole wallpaper with a cinematic supernova effect, available in native Rust / DirectX 12 and optimized HTML / WebGL 2 ([stable v1.0.0](https://github.com/TrippedUp77/BlackHole_Spectacle/releases/tag/v1.0.0)).
- [MechaEyeRed](https://github.com/TrippedUp77/MechaEyeRed) — interactive crimson ASCII cybernetic eye with a CRT containment-breach animation.
- [DinoEye Wallpapers](https://github.com/TrippedUp77/DinoEye-Wallpapers) — interactive ASCII wallpapers for Lively, including Amber and Red Iris Raptor in HTML and [native Rust / DirectX 12](https://github.com/TrippedUp77/DinoEye-Wallpapers/releases/tag/v0.2.1-native-inputfix). Also includes a [Blood / OpenGL research preview](https://github.com/TrippedUp77/DinoEye-Wallpapers/releases/tag/v0.1.0-blood-research), an experimental port for reference rather than daily use.

## Languages & technologies

Rust · Win32 · DirectX 12 · HTML/CSS/JavaScript · WebGL 2 · Blood (experimental native development)

**Engineering focus:** performance, reproducible testing, reliable releases and thoughtful desktop experiences.
