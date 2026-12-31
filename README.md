# TrippedUp77

Independent, early-stage developer focused on lightweight Windows software, real-time graphics and interactive experiences.

## Flagship project — [smiley.exe](https://github.com/TrippedUp77/smiley.exe)

> **Because it makes you smile.**

A lightweight, native Rust wallpaper engine for Windows 11. Designed to keep the desktop experience expressive without an unnecessarily heavy background application.

**[DOWNLOAD SMILEY — Windows installer (.exe)](https://github.com/TrippedUp77/smiley.exe/releases/latest/download/SmileySetup.exe)**

**[Download portable ZIP (.zip)](https://github.com/TrippedUp77/smiley.exe/releases/latest/download/Smiley-win64.zip)** — extract and run `Smiley.exe` (v0.4.7 ZIP is under 20 MB).

[View releases](https://github.com/TrippedUp77/smiley.exe/releases/latest) · [Source code](https://github.com/TrippedUp77/smiley.exe) · [Benchmarks](https://github.com/TrippedUp77/smiley.exe/blob/main/BENCHMARK.md)

- Native Rust and Win32 library and background host; WebView2 only when needed for HTML/WebGL wallpapers.
- Supports native executable, video, still-image and web wallpapers, with Lively-compatible imports.
- Built-in verified updates, side-by-side installation and rollback, plus a command-line diagnostics interface.
- OLED-black terminal library with collapsible Explorer, Favorites, recency and compact grids; six selectable backgrounds and an optional original retro confirmation chime.
- Three bundled native DX12 Favorites: Red Iris Raptor, DinoEye Amber and BlackHole Spectacle.
- Stable v0.4.7 confirms wallpaper host shutdown before closing the manager and avoids inadvertently restarting playback during background settings refreshes. It retains the v0.4.6 thumbnail-cache improvement. 62 standard Rust tests, isolated installer, upgrade, rollback, Favorites and native UI/shutdown checks passed.

### Performance engineering

In a matched local test of the same native wallpaper, Smiley 0.4.0-rc.2 measured substantially lower engine working-set memory than Lively 2.2.1.0:

| Workload | Smiley | Lively |
| --- | ---: | ---: |
| Background engine | 14.05 MiB | 239.28 MiB |
| Library open | 34.83 MiB | 618.82 MiB |

These are historical, machine-specific engine-memory measurements, excluding the wallpaper renderer itself; they are not universal performance guarantees or new v0.4.6 measurements. [Methodology and limitations](https://github.com/TrippedUp77/smiley.exe/blob/main/BENCHMARK.md).

## Other projects — direct downloads

### [BlackHole_Spectacle](https://github.com/TrippedUp77/BlackHole_Spectacle)
4K interactive black-hole wallpaper with a cinematic supernova effect.

**[Download native DX12 ZIP](https://github.com/TrippedUp77/BlackHole_Spectacle/releases/download/v1.0.0/EventHorizon-Native-DX12-Lively.zip)** · **[Download HTML / WebGL2 ZIP](https://github.com/TrippedUp77/BlackHole_Spectacle/releases/download/v1.0.0/EventHorizon-HTML-Optimized-Lively.zip)** · [View stable v1.0.0 release](https://github.com/TrippedUp77/BlackHole_Spectacle/releases/tag/v1.0.0)

### [MechaEyeRed](https://github.com/TrippedUp77/MechaEyeRed)
Interactive crimson ASCII cybernetic eye with a CRT containment-breach animation.

**[Download HTML / WebGL2 ZIP](https://github.com/TrippedUp77/MechaEyeRed/releases/download/MechaEyeRed-v1.0/MechaEyeRed.zip)** · [View release](https://github.com/TrippedUp77/MechaEyeRed/releases/tag/MechaEyeRed-v1.0)

### [DinoEye Wallpapers](https://github.com/TrippedUp77/DinoEye-Wallpapers)
Interactive ASCII eye wallpapers for Smiley and Lively.

- **[Download Red Iris Raptor native DX12 ZIP](https://github.com/TrippedUp77/DinoEye-Wallpapers/releases/download/v0.2.1-native-inputfix/Red-Iris-Raptor-DX12-InputFix.zip)** · **[Download DinoEye Amber native DX12 ZIP](https://github.com/TrippedUp77/DinoEye-Wallpapers/releases/download/v0.2.1-native-inputfix/DinoEye-Amber-DX12-InputFix.zip)**
- **[Download Crimson HTML ZIP](https://raw.githubusercontent.com/TrippedUp77/DinoEye-Wallpapers/main/releases/CrimsonDinoEye.zip)** · **[Download Amber HTML ZIP](https://raw.githubusercontent.com/TrippedUp77/DinoEye-Wallpapers/main/releases/ColoredDinoEye.zip)**
- [View stable native release](https://github.com/TrippedUp77/DinoEye-Wallpapers/releases/tag/v0.2.1-native-inputfix) · [Experimental Blood research ZIP](https://github.com/TrippedUp77/DinoEye-Wallpapers/releases/download/v0.1.0-blood-research/Red-Iris-Raptor-Blood.zip) (research only, not daily use) · [Research release](https://github.com/TrippedUp77/DinoEye-Wallpapers/releases/tag/v0.1.0-blood-research)

Import a wallpaper ZIP directly into Smiley or a compatible Lively installation; no manual extraction required.

## Languages & technologies

Rust · Win32 · DirectX 12 · HTML/CSS/JavaScript · WebGL 2 · Blood (experimental native development)

**Engineering focus:** performance, reproducible testing, reliable releases and thoughtful desktop experiences.
