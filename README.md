# ReflexWarp Universal v1.5.0

Standalone DirectX 11 and DirectX 12 Frame Warp and Low-Latency mod — no ReShade required, no extra SDK downloads, and compatible with almost any GPU.

Drop a single file next to your game executable to warp each finished frame to your newest mouse or controller movement right before it hits your monitor, and cut real button-click delay at the same time. Works with OptiScaler (XeMFG, FSR 3 Frame Generation, DLSS-G), native DLSS Frame Generation (2x–6x), ReShade, HDR, and controllers out of the box.<img width="1600" height="1020" alt="ReflexWarp_v150_Comparison_Graph" src="https://github.com/user-attachments/assets/1987ff5a-4ea0-48ca-9b53-cb540cfcb453" />


## What's New in v1.5.0

- **64% to 81% Lower Camera Turn Delay**: Reads your newest mouse or controller movement and warps the frame after waiting for the GPU instead of before — bringing camera turn delay down to **5.8–6.0 ms** across 30, 40, and 60 FPS (down from 15.9–31.4 ms in v1.4.0, and 60.8–126.9 ms native).
- **29% to 37% Lighter Active Warp GPU Cost**: Lowered 1080p active warp compute time to **0.391–0.432 ms** (down from 0.606–0.624 ms in v1.4.0), and skips all GPU copy and compute work completely when Frame Warp is turned off.
- **Automatic OptiScaler & Multi Frame Generation Support (XeMFG, FSR 3 FG, DLSS-G 2x–6x)**: Automatically attaches to the real post-Frame-Generation OS SwapChain beneath Streamline and OptiScaler wrappers (even on async presenter threads with separate DX12 CommandQueues), detects the exact live 2x–6x multiplier automatically, and warps 100% of real and generated output frames after Frame Generation so optical flow and motion vectors stay untouched.
- **Fixed False 60 FPS Lock With Frame Generation**: Fixed a bug in older builds (v1.2.2–v1.4.0) where handing pacing over to Frame Generation could trigger an unintended sleep loop on non-waitable SwapChains, cutting base FPS down toward ~19 FPS (~56–60 FPS after 3x Frame Generation). With Frame Generation active, ReflexWarp now adds 0.0 ms of sleep.
- **Built-In Force V-Sync Off Toggle**: Added `Force V-Sync off` directly in the `INSERT` menu (`ForceVSyncOff=1` under `[Latency]` in `.ini`). Forces `SyncInterval=0` (and safe windowed tearing when supported) on both wrapper and output SwapChains.

## Why ReflexWarp Universal

Existing Reflex 2 Frame Warp add-ons require ReShade, only work on DirectX 12 NVIDIA RTX games with Streamline, require extracting `nvngx_latewarp.dll`, ignore controllers, conflict with Frame Generation, and do not reduce button-click latency.

ReflexWarp Universal v1.5.0 solves all of that in a single ~430 KB binary with zero third-party DLL dependencies:

- **One-File Install (`dxgi.dll` or `ReflexWarp.asi`)**: Use `dxgi.dll` for standalone drop-in installs, or use `ReflexWarp.asi` when running alongside OptiScaler or ReShade on `dxgi.dll`.
- **One Automatic Low-Latency Mode**: Enabled by default (`Low latency: On / Off` in the menu — no confusing sub-modes). Keeps frames from piling up in the render queue so both button-click delay and camera turn delay drop automatically.
- **Full OptiScaler & Frame Generation Support (2x–6x)**: Works automatically with OptiScaler XeMFG (XMX / DP4a), OptiScaler FSR 3 / Nukem Frame Generation, native NVIDIA DLSS-G / Multi Frame Generation, and Smooth Motion — warping every real and generated output frame cleanly after Frame Generation.
- **Works on Any DirectX 11 or DirectX 12 GPU**: Supports NVIDIA GTX (900/10-series and newer), NVIDIA RTX (20/30/40/50-series), AMD Radeon, and Intel Arc — no NVIDIA DLL required.
- **Optional Official NVIDIA Reflex 2 Auto-Hook**: If you place NVIDIA's `nvngx_latewarp.dll` next to a DirectX 12 game on an RTX GPU, ReflexWarp automatically detects and hooks it while keeping ReflexWarp's low-latency pacing active (and automatically switches to the Built-In engine when Frame Generation is on).
- **Clean Edges at 30–60 FPS**: Keeps a 6-frame background history so turning back reveals the real world instead of blurry stretched borders, paired with sharp bicubic warping and edge fill for newly exposed areas.
- **Protected Crosshairs, HUD, and Weapons**: Automatically separates your weapon viewmodel using the game's depth buffer and locks static HUD elements and crosshairs in place.
- **1000 Hz Mouse and Controller Support**: Works with raw mouse input, Xbox/XInput controllers, and Sony DualSense / DualShock 4 controllers over USB or Bluetooth.
- **Built-In In-Game Settings Menu (`INSERT`)**: Clean modern overlay rendered directly on the GPU — no ReShade or ImGui required, with HDR brightness support and automatic per-game `.ini` profiles.

## Minimum Hardware Requirements

- **Built-In Engine (Default)**: Any DirectX 11 or DirectX 12 GPU with Feature Level 11.0+ (NVIDIA GTX 900/10-series or newer, AMD RX 400/500 or newer, Intel Arc / modern integrated graphics) on 64-bit Windows 10 or Windows 11.
- **Optional Official NVIDIA Reflex 2 DLL Mode**: NVIDIA GeForce RTX 20, 30, 40, or 50 series GPU, DirectX 12 game, and `nvngx_latewarp.dll`.

## Installation

### Option A — Standalone Proxy (No ReShade / No OptiScaler)
1. Download `ReflexWarp-Universal-v1.5.0.zip` from Releases.
2. Copy `Proxy\dxgi.dll` (and optionally `ReflexWarp.ini`) into the folder containing the game's main `.exe` (for Unreal Engine games, place it next to `*-Win64-Shipping.exe`), or run `Install_ReflexWarp.bat`.
3. Launch the game.

### Option B — Native ASI Plugin (Recommended With OptiScaler or ReShade)
1. Place `ASI\ReflexWarp.asi` and `ReflexWarp.ini` into your game's ASI plugin folder (or alongside OptiScaler if OptiScaler's ASI loader is enabled).
2. Change `MenuHotkey=HOME` (or `F11`) in `ReflexWarp.ini` if you want a separate menu key from OptiScaler's `INSERT`.
3. Keep `FrameGenCompat=0` (Auto). ReflexWarp automatically detects OptiScaler Frame Generation and attaches to the post-FG output SwapChain.
4. **Upgrading from an older version**: Once you change a setting in-game or run `F9` calibration, ReflexWarp creates `ReflexWarp_<GameExe>.ini` in the game folder and loads that file instead of `ReflexWarp.ini`. Delete old per-game `.ini` files (or edit them directly) when updating.

### Disabling V-Sync With OptiScaler + ReflexWarp
1. Disable V-Sync in the game's graphics settings.
2. Open ReflexWarp's menu (`INSERT`) and set **Force V-Sync off** to **On** (or set `ForceVSyncOff=1` under `[Latency]` in `ReflexWarp_<GameExe>.ini`).
3. In OptiScaler's menu (`INSERT` -> `Latency` tab), check **Override Vsync**, select **V-Sync Off**, and set **Sync Int.** to **0** (or set `OverrideVsync=true` and `ForceVsync=false` in `OptiScaler.ini`).

### Optional: Native NVIDIA Reflex 2 Mode (RTX DX12 Games)
Place `nvngx_latewarp.dll` next to `dxgi.dll` (or set `NvNgxLatewarpDir=` in `ReflexWarp.ini`). ReflexWarp automatically detects your NVIDIA driver runtime and enables native NVIDIA Latewarp on DirectX 12 games.

## In-Game Controls

| Key | Action |
| --- | --- |
| `INSERT` | Open or close the built-in Settings Menu (customizable via `MenuHotkey=` in `.ini`) |
| `Up` / `Down` | Select menu option |
| `Left` / `Right` | Change setting (auto-saves per game to `ReflexWarp_<GameExe>.ini`) |
| `F8` | Toggle Frame Warp On / Off |
| `F9` | Start / finish 360-degree sensitivity calibration (automatic on Streamline games) |
| `F10` | Cycle Debug View (`Off` / `History & Edges` / `Weapon & HUD Mask`) |

## Live RTX 3070 Benchmarks

All measurements were captured live on Windows 11 with an NVIDIA GeForce RTX 3070 (Driver 621.01) using 3-round interleaved clean-process runs at 1920x1080.

### Native vs Warp Only vs ReflexWarp v1.4.0 vs ReflexWarp v1.5.0 (1080p DX11, GPU-Bound)

| Workload | Native Game | Warp only (no pacing) | ReflexWarp v1.4.0 | ReflexWarp v1.5.0 | v1.5.0 vs v1.4.0 |
| --- | --- | --- | --- | --- | --- |
| **30 FPS Camera Turn** | 126.9 ms | 109.8 ms | 31.4 ms | **6.0 ms** | **-80.9%** (-25.4 ms) |
| **40 FPS Camera Turn** | 94.0 ms | 80.0 ms | 23.7 ms | **5.9 ms** | **-75.1%** (-17.8 ms) |
| **60 FPS Camera Turn** | 60.8 ms | 50.8 ms | 15.9 ms | **5.8 ms** | **-63.5%** (-10.1 ms) |
| **30 FPS Click Delay** | 126.9 ms | 129.3 ms | 51.0 ms | **51.8 ms** | ~flat (-59% vs Native) |
| **40 FPS Click Delay** | 94.0 ms | 95.4 ms | 39.1 ms | **40.0 ms** | ~flat (-57% vs Native) |
| **60 FPS Click Delay** | 60.8 ms | 62.1 ms | 27.2 ms | **28.5 ms** | +1.3 ms (-53% vs Native) |
| **30 FPS Warp GPU Cost** | — | 0.316 ms | 0.624 ms | **0.391 ms** | **-37.3% lighter** |
| **40 FPS Warp GPU Cost** | — | 0.302 ms | 0.623 ms | **0.404 ms** | **-35.2% lighter** |
| **60 FPS Warp GPU Cost** | — | 0.303 ms | 0.606 ms | **0.432 ms** | **-28.7% lighter** |
| **30 FPS Avg / 1% Low** | 35.9 / 32.8 | 35.0 / 18.8 | 33.0 / 24.3 | **33.1 / 27.4** | **+12.8% 1% low** |
| **40 FPS Avg / 1% Low** | 48.5 / 43.2 | 47.7 / 42.1 | 44.2 / 39.0 | **43.9 / 38.1** | ~tied |
| **60 FPS Avg / 1% Low** | 74.8 / 62.7 | 73.2 / 59.0 | 68.5 / 56.6 | **65.2 / 57.9** | +2.3% 1% low, -4.8% avg |

### OptiScaler 3x Frame Generation (DX12 Async Presenter + Separate Queue, Live RTX 3070)

| Configuration | Output FPS (3x FG) | Frames Warped | Where Warp Runs |
| --- | --- | --- | --- |
| **No ReflexWarp (Native 3x FG)** | 170.4 FPS | 0 / 120 (0%) | — |
| **ReflexWarp v1.4.0** | 140.9 FPS (-17.3%) | 40 / 120 (33.3%) | Pre-FG wrapper only (misses generated frames) |
| **ReflexWarp v1.5.0** | **162.9 FPS (+15.6% vs v1.4.0)** | **120 / 120 (100%)** | **Post-FG real OS SwapChain (auto-detected 3x)** |

## Building From Source

Requires Visual Studio 2022 Build Tools (MSVC C++17 and Windows 10/11 SDK). No NuGet or external SDK packages are required:

```bat
build_v150.bat
```

This builds both `build\dxgi.dll` (standalone proxy) and `build\ReflexWarp.asi` (native ASI plugin).

## Anti-Cheat Notice

ReflexWarp Universal hooks DirectX locally as a proxy DLL or ASI plugin. Use it in single-player and offline games only; do not place proxy DLLs or ASI plugins into multiplayer games protected by anti-cheat software.

## Credits & Inspiration

Inspired by NVIDIA Reflex 2 Frame Warp and community projects [chasmlol/reflex2-framewarp-reshade](https://github.com/chasmlol/reflex2-framewarp-reshade) and [JeanueOW/reflex2warp](https://github.com/JeanueOW/reflex2warp).
