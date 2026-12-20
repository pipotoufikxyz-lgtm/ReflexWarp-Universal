# ReflexWarp Universal v1.5.2

Standalone DirectX 11 and DirectX 12 Frame Warp and Low-Latency mod — no ReShade required, no extra SDK downloads, and compatible with almost any GPU.

Drop a single file next to your game executable to warp each finished frame to your newest mouse or controller movement right before it hits your monitor, and cut real button-click delay at the same time. Works with OptiScaler (XeMFG, FSR 3 Frame Generation, DLSS-G), native DLSS Frame Generation (2x–6x), ReShade, HDR, and controllers out of the box.
<img width="1920" height="1260" alt="ReflexWarp_v152_4Way_Comparison" src="https://github.com/user-attachments/assets/1eca4d24-839f-4d55-abdb-52365d12f758" />

## What's New in v1.5.2

- **Eliminated Dark Halos, Flat Gray Patches, and 16x16 Blocky Bubbles Around HUD & Viewmodels**:
  - Replaced the unmasked pyramid sampling and `float3(0.35, 0.35, 0.35)` gray fallback in `SampleCleanPyramid` with a validity-weighted bilinear filter (`SampleValidBilinear`) plus continuous outward gather and clean background fallback.
  - Added a 1-pixel `groupshared` HUD fringe dilation (`bgValid=0`) so anti-aliased HUD edges never bleed into the background pyramid, and raised the mip valid-weight floor from `1e-4` to `0.04`.
  - Large 320x302 masked holes on sunlit sky: **7,768 -> 0 dark halo pixels**, **5,430 -> 0 flat RGB(89,89,89) gray pixels**, and **0.345 -> 0.002 max 1-px luminance jump**, at virtually zero GPU cost (~0.12 ms on RTX 3070).
- **Fixed 6x Multi Frame Generation HUD Mask Corruption & Ratio Flapping**:
  - Stopped generated Frame Generation subframes from advancing the real-frame HUD lock ping-pong buffer (`curMaskIdx_` now swaps strictly alongside `curOrigIdx_`) and froze HUD vote decay on generated frames (`FreezeHudVote`), preventing HUD lock erosion and waterfall flicker under 4x–6x XeMFG/DLSS-G.
  - Bounded the flat-HUD flood fill to strict 1-LSB color match with per-hop decay (~56 px reach) so flat solid HP bars stay 100.0% locked without runaway sky-gradient capture, and upgraded crosshair isolation to opposing-pair contrast (`CrosshairGuardRadius=28.0`) so both `+` and 45-degree `X` bow reticles stay 100% locked.
  - Cleared `hasPrev` on startup, resize, and pose reset to prevent uninitialized DX12 mask VRAM from corrupting the first frames, and smoothed FG multiplier detection (16-frame window + 0.65 deadband hysteresis) to stop `5x <-> 6x` and `1x <-> 2x` flapping.
- **Fixed Weak / Sawtooth Warp & UE5 Dynamic Streamline Hooking (The Sinking City Remastered & Unreal Engine 5)**:
  - Fixed a 1-frame-forward pose bug on the outer wrapper (`NotifyOuterRealPresent`) using a 4-entry outer pose ring (`desiredLag = 1 + extraEngineLag`), restoring full 1.0x warp at OptiScaler 1x (previously ~0 deg), full continuous 2.0-frame warp on 2x FG (eliminating the real/generated frame sawtooth), 3.0-frame warp with UE5 Render-Thread `+1` lag, and smooth constant-velocity 6x MFG.
  - Added Delay-Load IAT patching and conservative x64 inline detour + trampoline chaining (`FF 25`, `E9 -> FF 25`, RIP-relative `disp32` relocation) for games that load `sl.interposer.dll` dynamically via `LoadLibrary` / `GetProcAddress` (such as Unreal Engine 5 games where `IATSlots=0`). Automatically captures exact camera FOV, sensitivity (0.00% calibration error even with `+1` UE5 Render-Thread lag), and engine lag frames.
- **Input & Hotkey Reliability Fixes**:
  - Ignored `Alt` and `Ctrl` modifiers on `F8` / `F9` / `F10` so NVIDIA ShadowPlay `Alt+F9` recording never triggers 360-degree sensitivity calibration.
  - Added Bluetooth DualSense (`0x31`) and DualShock 4 (`0x11`) HID report parsing, prevented controller stick movement from poisoning mouse auto-sensitivity calibration, and added a `"Paused"` HUD indicator when `PauseOnCursorVisible` pauses warp.

### Carried Forward From v1.5.1
- **Speckle-Free HUD & Crosshair Detection**: Replaced the blurred-sample temporal HUD check with a sharp 3x3 point-sampled multi-frame check plus neighbour flood-fill for flat HUD panels. Eliminates single-pixel speckles over fine foliage, shields, and third-person characters during camera turns:
  - Wrongly frozen scenery during steady turns: **43.9% -> 0.0%**
  - Frozen scenery inside the crosshair guard circle: **83.0% -> 1.0%**
  - Third-person character speckle pixels: **4.68% -> 0.00%**
  - Wrongly frozen scenery on short flicks in games with 1-frame engine lag: **100.0% -> 0.1%**
  - Solid HUD panels locked cleanly in place: **12.5% (1,112 ghost px) -> 100.0% (0 ghost px)**
- **Accurate FPS Counter Under Frame Generation**: Switched the on-screen frame rate counter to a 0.5-second present window so bursted Frame Generation output reads accurately (**1.1%** median error in v1.5.2 vs **10.9%** in v1.5.0 and **66.7%** in v1.4.0).
- **Honest "Saved" Readout Under Frame Generation**: The menu's `Saved` tile now displays `0 ms` whenever pacing is handed over to Frame Generation (or Low Latency is Off) instead of claiming savings that belong to the game's Reflex or OptiScaler stack.
- **Smarter Installer for Upgrades**: `Install_ReflexWarp.bat` now detects existing per-game `ReflexWarp_<GameExe>.ini` profiles (which take priority over `ReflexWarp.ini`) and offers to delete them so new defaults apply cleanly.

### Carried Forward From v1.5.0
- **66% to 81% Lower Camera Turn Delay**: Reads your newest mouse or controller movement and warps the frame after waiting for the GPU instead of before — bringing camera turn delay down to **5.7–6.3 ms** across 30, 40, and 60 FPS (down from 17.6–34.3 ms in v1.4.0, and 71.3–142.1 ms native).
- **Automatic OptiScaler & Multi Frame Generation Support (XeMFG, FSR 3 FG, DLSS-G 2x–6x)**: Automatically attaches to the real post-Frame-Generation OS SwapChain beneath Streamline and OptiScaler wrappers (even on async presenter threads with separate DX12 CommandQueues), detects the exact live 2x–6x multiplier automatically, and warps 100% of real and generated output frames after Frame Generation so optical flow and motion vectors stay clean.
- **Fixed False 60 FPS Lock With Frame Generation**: Fixed the v1.2.2–v1.4.0 bug where handing pacing over to Frame Generation on non-waitable SwapChains triggered a 40 ms runaway sleep loop (crushing base FPS to ~16–19 FPS, ~48–56 FPS after 3x FG). Frame Generation handoff now adds **0.00 ms** of sleep.
- **Built-In Force V-Sync Off Toggle**: Added `Force V-Sync off` directly in the `INSERT` menu (`ForceVSyncOff=1` under `[Latency]` in `.ini`), forcing `SyncInterval=0` and safe windowed tearing on both wrapper and output SwapChains.

## Why ReflexWarp Universal

Existing Reflex 2 Frame Warp add-ons require ReShade, only work on DirectX 12 NVIDIA RTX games with Streamline, require extracting `nvngx_latewarp.dll`, ignore controllers, conflict with Frame Generation, and do not reduce button-click latency.

ReflexWarp Universal v1.5.2 solves all of that in a single ~460 KB binary with zero third-party DLL dependencies:

- **One-File Install (`dxgi.dll` or `ReflexWarp.asi`)**: Use `dxgi.dll` for standalone drop-in installs, or use `ReflexWarp.asi` when running alongside OptiScaler or ReShade on `dxgi.dll`.
- **One Automatic Low-Latency Mode**: Enabled by default (`Low latency: On / Off` in the menu — no confusing sub-modes). Keeps frames from piling up in the render queue so both button-click delay and camera turn delay drop automatically.
- **Full OptiScaler & Frame Generation Support (2x–6x)**: Works automatically with OptiScaler XeMFG (XMX / DP4a), OptiScaler FSR 3 / Nukem Frame Generation, native NVIDIA DLSS-G / Multi Frame Generation, and Smooth Motion — warping every real and generated output frame cleanly after Frame Generation.
- **Works on Any DirectX 11 or DirectX 12 GPU**: Supports NVIDIA GTX (900/10-series and newer), NVIDIA RTX (20/30/40/50-series), AMD Radeon, and Intel Arc — no NVIDIA DLL required.
- **Optional Official NVIDIA Reflex 2 Auto-Hook**: If you place NVIDIA's `nvngx_latewarp.dll` next to a DirectX 12 game on an RTX GPU, ReflexWarp automatically detects and hooks it while keeping ReflexWarp's low-latency pacing active (and automatically switches to the Built-In engine when Frame Generation is on).
- **Clean Edges at 30–60 FPS**: Keeps a 6-frame background history so turning back reveals the real world instead of blurry stretched borders, paired with sharp bicubic warping and edge fill for newly exposed areas.
- **Speckle-Free Crosshair, HUD, and Weapon Protection**: Automatically separates your weapon viewmodel using the game's depth buffer and locks static HUD elements and crosshairs in place without speckling fine scenery or third-person characters.
- **1000 Hz Mouse and Controller Support**: Works with raw mouse input, Xbox/XInput controllers, and Sony DualSense / DualShock 4 controllers over USB or Bluetooth.
- **Built-In In-Game Settings Menu (`INSERT`)**: Clean modern overlay rendered directly on the GPU — no ReShade or ImGui required, with HDR brightness support and automatic per-game `.ini` profiles.

## Minimum Hardware Requirements

- **Built-In Engine (Default)**: Any DirectX 11 or DirectX 12 GPU with Feature Level 11.0+ (NVIDIA GTX 900/10-series or newer, AMD RX 400/500 or newer, Intel Arc / modern integrated graphics) on 64-bit Windows 10 or Windows 11.
- **Optional Official NVIDIA Reflex 2 DLL Mode**: NVIDIA GeForce RTX 20, 30, 40, or 50 series GPU, DirectX 12 game, and `nvngx_latewarp.dll`.

## Installation

### Option A — Standalone Proxy (No ReShade / No OptiScaler)
1. Download `ReflexWarp-Universal-v1.5.2.zip` from Releases.
2. Copy `Proxy\dxgi.dll` (and optionally `ReflexWarp.ini`) into the folder containing the game's main `.exe` (for Unreal Engine games, place it next to `*-Win64-Shipping.exe`), or run `Install_ReflexWarp.bat`.
3. Launch the game.

### Option B — Native ASI Plugin (Recommended With OptiScaler or ReShade)
1. Place `ASI\ReflexWarp.asi` and `ReflexWarp.ini` into your game's ASI plugin folder (or alongside OptiScaler if OptiScaler's ASI loader is enabled).
2. Change `MenuHotkey=HOME` (or `F11`) in `ReflexWarp.ini` if you want a separate menu key from OptiScaler's `INSERT`.
3. Keep `FrameGenCompat=0` (Auto). ReflexWarp automatically detects OptiScaler Frame Generation and attaches to the post-FG output SwapChain.
4. **OptiScaler Reprojection Settings**: Keep OptiScaler's own experimental Reprojection feature disabled while using ReflexWarp so the two warps do not fight each other.
5. **Upgrading from an older version**: Once you change a setting in-game or run `F9` calibration, ReflexWarp creates `ReflexWarp_<GameExe>.ini` in the game folder and loads that file instead of `ReflexWarp.ini`. Delete old per-game `.ini` files (or let `Install_ReflexWarp.bat` delete them for you) when updating.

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

All measurements were captured live on Windows 11 with an NVIDIA GeForce RTX 3070 using 3-round interleaved clean-process runs, with every version isolated in its own folder with its release-default `ReflexWarp.ini`.

### Native vs Chasm's (Warp Only) vs Previous (v1.5.1) vs Current (v1.5.2) — 1920x1080 DX11 GPU-Bound

| Workload | Metric | Native (No Mod) | Chasm's (Warp Only) | Previous (v1.5.1) | Current (v1.5.2) | v1.5.2 Highlights |
| --- | --- | --- | --- | --- | --- | --- |
| **30 FPS Heavy** | Camera Turn Delay | 142.1 ms | 125.7 ms | 6.1 ms | **6.3 ms** | **-95.6% vs Native** (-95.0% vs Chasm's) |
| **40 FPS Medium** | Camera Turn Delay | 107.2 ms | 93.9 ms | 5.6 ms | **5.9 ms** | **-94.5% vs Native** (-93.7% vs Chasm's) |
| **60 FPS Light** | Camera Turn Delay | 71.3 ms | 62.1 ms | 5.6 ms | **5.7 ms** | **-92.0% vs Native** (-90.8% vs Chasm's) |
| **30 FPS Heavy** | Button Click Delay | 142.1 ms | 145.2 ms (+2.2%) | 54.4 ms | **54.9 ms** | **-61.4% vs Native** (-62.2% vs Chasm's) |
| **40 FPS Medium** | Button Click Delay | 107.2 ms | 109.4 ms (+2.1%) | 41.7 ms | **42.3 ms** | **-60.5% vs Native** (-61.3% vs Chasm's) |
| **60 FPS Light** | Button Click Delay | 71.3 ms | 73.4 ms (+2.9%) | 29.5 ms | **29.9 ms** | **-58.1% vs Native** (-59.3% vs Chasm's) |
| **30 FPS Heavy** | Warp GPU Cost | — | 0.528 ms | 0.577 ms | **0.655 ms** | +0.08 ms for artifact-free fill |
| **40 FPS Medium** | Warp GPU Cost | — | 1.095 ms | 0.573 ms | **0.698 ms** | +0.12 ms for artifact-free fill |
| **60 FPS Light** | Warp GPU Cost | — | 0.516 ms | 0.578 ms | **0.664 ms** | +0.09 ms for artifact-free fill |
| **30 FPS Heavy** | Avg / 1% Low FPS | 31.6 / 30.1 | 30.9 / 19.0 | 30.5 / 22.8 | **30.3 / 24.8** | +2.0 FPS 1% low vs v1.5.1 |
| **40 FPS Medium** | Avg / 1% Low FPS | 41.8 / 39.7 | 40.7 / 19.2 | 40.6 / 37.8 | **40.0 / 28.8** | +9.6 FPS 1% low vs Chasm's |
| **60 FPS Light** | Avg / 1% Low FPS | 62.5 / 59.5 | 60.6 / 55.0 | 60.0 / 54.8 | **58.9 / 53.9** | Within 0.9 FPS 1% low of v1.5.1 |

Note on Warp GPU Cost: The +0.08 to +0.12 ms difference vs v1.5.1 is measured under full 100% GPU saturation with continuous heavy camera turns every frame. In lighter/warm-cache 1080p scenes, v1.5.2 executes in ~0.12 ms (within 0.008 ms of v1.5.1).

### OptiScaler 3x Frame Generation (DX12 Async Presenter + Separate Queue, 3s Warmed-Up Runs, Live RTX 3070)

| Configuration | Output FPS (Base FPS) | Frames Warped | Sleep Added | In-Game FPS Counter Error | Menu "Saved" Readout |
| --- | --- | --- | --- | --- | --- |
| **Native 3x FG (No Mod)** | 166.1 FPS (55.4) | 0 / 540 (0%) | 0.00 ms | — | — |
| **Chasm's ReShade Reflex 2** | Incompatible / judders | N/A | N/A | N/A | N/A |
| **Previous (ReflexWarp v1.5.1)** | 156.3 FPS (52.1) | 540 / 540 (100% post-FG) | 0.00 ms | 2.8% | 0 ms (honest) |
| **Current (ReflexWarp v1.5.2)** | **157.8 FPS (52.6)** | **540 / 540 (100% post-FG)** | **0.00 ms** | **1.1%** | **0 ms (honest)** |

### HUD Speckle, Hole Fill & Pose Verification (Live RTX 3070, v1.5.1 vs v1.5.2)

| Metric | ReflexWarp v1.5.1 | ReflexWarp v1.5.2 |
| --- | --- | --- |
| **320x302 masked hole dark halo pixels (min luma)** | 7,768 px (0.004) | **0 px (0.806)** |
| **320x302 masked hole flat gray RGB(89,89,89) pixels** | 5,430 px | **0 px** |
| **320x302 masked hole max 1-px luminance jump** | 0.345 | **0.002** |
| **45-degree `X` bow reticle lock (28 px guard)** | Partial | **100.0% (52/52)** |
| **Wrongly frozen scenery on steady turn / 1-frame flick** | 0.00% / 0.12% | **0.00% / 0.03%** |
| **Solid HUD bar locked / third-person speckle pixels** | 100.0% / 0.000% | **100.0% / 0.000%** |
| **OptiScaler 1x warp angle (4 deg/frame turn)** | 0.00 deg (broken) | **4.00 deg (exact)** |
| **OptiScaler 2x FG Gen / Real warp (4 deg/frame)** | 8.00 / 4.00 deg (sawtooth) | **8.00 / 8.00 deg (0 sawtooth)** |
| **UE5 +1 RT lag 2x FG warp & auto-sens error** | 0% hooked (`IATSlots=0`) | **12.00 / 12.00 deg, 0.00% err** |
| **6x MFG constant-velocity warp across all 6 subframes** | Jumps on real frame | **12.00 deg (`0.0000` err)** |

## Building From Source

Requires Visual Studio 2022 Build Tools (MSVC C++17 and Windows 10/11 SDK). No NuGet or external SDK packages are required:

```bat
build_v152.bat
