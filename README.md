# ReflexWarp Universal v1.4.0

Standalone DirectX 11 and DirectX 12 Frame Warp and Low-Latency mod — no ReShade required, no extra SDK downloads, and compatible with almost any GPU.

Drop a single file next to your game executable to warp each finished frame to your newest mouse or controller movement right before it hits your monitor, and cut real button-click delay at the same time. Works with DLSS Frame Generation (2x–6x), OptiScaler, ReShade, HDR, and controllers out of the box.
<img width="1920" height="1100" alt="ReflexWarp_v140_vs_v130_vs_Chasmlol" src="https://github.com/user-attachments/assets/f90b7423-e0de-4f38-bd9d-809dc58279f0" />


## Why ReflexWarp Universal

Existing Reflex 2 Frame Warp add-ons require ReShade, only work on DirectX 12 NVIDIA RTX games with Streamline, require extracting `nvngx_latewarp.dll`, ignore controllers, conflict with DLSS Frame Generation, and do not reduce button-click latency.

ReflexWarp Universal v1.4.0 solves all of that in a single ~420 KB binary with zero third-party DLL dependencies:

- **One-File Install (`dxgi.dll` or `ReflexWarp.asi`)**: Use `dxgi.dll` for standalone drop-in installs, or use `ReflexWarp.asi` if you already run ReShade or OptiScaler on `dxgi.dll`.
- **One Automatic Low-Latency Mode**: Enabled by default (`Low latency: On / Off` in the menu — no confusing sub-modes). Synchronizes frame submission directly with your GPU so extra buffered frames are eliminated automatically, cutting both button-click delay and camera turn delay.
- **Works on Any DirectX 11 or DirectX 12 GPU**: Supports NVIDIA GTX (900/10-series and newer), NVIDIA RTX (20/30/40/50-series), AMD Radeon, and Intel Arc — no NVIDIA DLL required.
- **Optional Official NVIDIA Reflex 2 Auto-Hook**: If you place NVIDIA's `nvngx_latewarp.dll` next to a DirectX 12 game on an RTX GPU, ReflexWarp automatically detects and hooks it while keeping ReflexWarp's low-latency pacing active. You can switch between Built-In and NVIDIA's engine live in the in-game menu.
- **Full DLSS Frame Generation & Multi Frame Generation Support (2x–6x)**: Automatically detects Frame Generation cadence, spaces generated subframes cleanly so there is no sawtooth judder, and automatically switches to the Built-In engine when Frame Generation is active (even though NVIDIA's official Reflex 2 blocks Frame Generation).
- **Clean Edges at 30–60 FPS**: Keeps a 6-frame background history so turning back reveals the real world instead of blurry stretched borders, paired with sharp bicubic warping and edge fill for newly exposed areas.
- **Protected Crosshairs, HUD, and Weapons**: Automatically separates your weapon viewmodel using the game's depth buffer and locks static HUD elements and crosshairs in place.
- **1000 Hz Mouse and Controller Support**: Works with raw mouse input, Xbox/XInput controllers, and Sony DualSense / DualShock 4 controllers over USB or Bluetooth.
- **Built-In In-Game Settings Menu (`INSERT`)**: Clean modern overlay rendered directly on the GPU — no ReShade or ImGui required, with HDR brightness support and automatic per-game `.ini` profiles.

## Minimum Hardware Requirements

- **Built-In Engine (Default)**: Any DirectX 11 or DirectX 12 GPU with Feature Level 11.0+ (practically NVIDIA GTX 900/10-series or newer, AMD RX 400/500 or newer, Intel Arc / modern integrated graphics) on 64-bit Windows 10 or Windows 11.
- **Optional Official NVIDIA Reflex 2 DLL Mode**: NVIDIA GeForce RTX 20, 30, 40, or 50 series GPU, DirectX 12 game, and `nvngx_latewarp.dll`.

## Installation

### Option A — Standalone Proxy (No ReShade)
1. Download `ReflexWarp-Universal-v1.4.0.zip` from Releases.
2. Copy `Proxy\dxgi.dll` (and optionally `ReflexWarp.ini`) into the folder containing the game's main `.exe` (for Unreal Engine games, place it next to `*-Win64-Shipping.exe`), or run `Install_ReflexWarp.bat`.
3. Launch the game.

### Option B — Native ASI Plugin (With ReShade or OptiScaler)
1. Install an ASI loader (such as Ultimate ASI Loader) in your game folder if you do not already have one.
2. Copy `ASI\ReflexWarp.asi` and `ReflexWarp.ini` into your game's ASI plugin folder (`scripts\` or `plugins\`).
3. Launch the game — ReShade stays on `dxgi.dll` with zero conflicts.

### Using Alongside OptiScaler (Without an ASI Loader)
If you prefer `dxgi.dll` instead of `.asi`, rename OptiScaler's DLL to `version.dll` (or another supported name) and change OptiScaler's menu hotkey away from `INSERT` so both menus open cleanly. You can also chain another `dxgi.dll` mod by renaming it to `dxgi_chain.dll` next to ReflexWarp's `dxgi.dll`.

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

All measurements were captured live on Windows 11 with an NVIDIA GeForce RTX 3070 (Driver 621.01) under GPU-bound workloads.

### chasmlol's Reflex2 vs Previous (v1.3.0) vs Current (v1.4.0)

| Workload | Native Game | chasmlol's Reflex2 | ReflexWarp v1.3.0 | ReflexWarp v1.4.0 | v1.4.0 vs chasmlol |
| --- | --- | --- | --- | --- | --- |
| **30 FPS Click Delay** | 125.6 ms | 125.3 ms | 73.7 ms | **49.7 ms** | **-60.3%** (-24.0 ms vs v1.3) |
| **30 FPS Camera Turn** | 125.6 ms | 105.7 ms | 54.3 ms | **30.0 ms** | **-71.6%** (-24.3 ms vs v1.3) |
| **40 FPS Click Delay** | 94.3 ms | 95.0 ms | 58.1 ms | **38.2 ms** | **-59.8%** (-19.9 ms vs v1.3) |
| **40 FPS Camera Turn** | 94.3 ms | 79.6 ms | 42.8 ms | **22.7 ms** | **-71.5%** (-20.1 ms vs v1.3) |
| **60 FPS Click Delay** | 60.7 ms | 63.2 ms | 41.2 ms | **27.3 ms** | **-56.8%** (-13.9 ms vs v1.3) |
| **60 FPS Camera Turn** | 60.7 ms | 51.9 ms | 30.0 ms | **16.1 ms** | **-69.0%** (-13.9 ms vs v1.3) |
| **Active Warp GPU Cost** | — | ~0.48 ms (DX12) | 0.184 ms | **0.155 ms** | **-15.8% faster than v1.3** |
| **Idle GPU Cost (Still)** | — | Always runs warp | 0.101 ms | **0.085 ms** | **0.077 ms with 2x FG** |

### Head-to-Head vs Official NVIDIA Reflex 2 DLL (`nvngx_latewarp.dll` v310.2.0, 1080p DX12)

| Metric (RTX 3070, 1080p DX12) | NVIDIA DLL alone (no pacer) | ReflexWarp v1.4.0 + NVIDIA DLL | ReflexWarp v1.4.0 Built-In |
| --- | --- | --- | --- |
| **30 FPS Click / Turn** | 134.1 ms / 114.0 ms | 52.8 ms / 32.5 ms | **52.4 ms / 32.1 ms** |
| **40 FPS Click / Turn** | 102.0 ms / 86.1 ms | 40.2 ms / 24.3 ms | **40.1 ms / 24.2 ms** |
| **60 FPS Click / Turn** | 63.4 ms / 51.8 ms | 27.1 ms / 15.5 ms | **27.2 ms / 15.4 ms** |
| **Active Warp GPU (60 FPS)** | 0.613 ms | **0.475 ms** | 0.496 ms |
| **Idle GPU (Mouse Still)** | 0.186 ms | 0.186 ms | **0.169 ms** |
| **Full-Frame Quality (+8 deg)** | 26.0 dB | 26.0 dB | **26.7 dB** |
| **Return-Edge Quality (Flick Back)** | 16.6 dB | 16.6 dB | **36.1 dB (+19.5 dB)** |
| **Works With DLSS Frame Gen** | Blocked officially | Auto-switches to Built-In | **Yes (2x–6x)** |
| **Supported GPUs & APIs** | DX12 RTX 20+ only | DX12 RTX 20+ (fallback on all) | **DX11 & DX12, GTX/RTX/AMD/Intel** |

## Building From Source

Requires Visual Studio 2022 Build Tools (MSVC C++17 and Windows 10/11 SDK). No NuGet or external NVIDIA SDK packages are required:

```bat
build_v140.bat
```

This builds both `build\dxgi.dll` (standalone proxy) and `build\ReflexWarp.asi` (native ASI plugin).

## Anti-Cheat Notice

ReflexWarp Universal hooks DirectX locally as a proxy DLL or ASI plugin. Use it in single-player and offline games only; do not place proxy DLLs or ASI plugins into multiplayer games protected by anti-cheat software.

## Credits & Inspiration

Inspired by NVIDIA Reflex 2 Frame Warp and community projects [chasmlol/reflex2-framewarp-reshade](https://github.com/chasmlol/reflex2-framewarp-reshade) and [JeanueOW/reflex2warp](https://github.com/JeanueOW/reflex2warp).
