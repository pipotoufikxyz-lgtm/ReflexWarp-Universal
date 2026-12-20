# ReflexWarp Universal v1.5.7

Standalone DirectX 11 and DirectX 12 Frame Warp and Low-Latency mod — no ReShade required, no extra SDK downloads, and compatible with NVIDIA, AMD Radeon (RDNA / GCN), and Intel Arc GPUs.

Drop a single file next to your game executable to warp each finished frame to your newest mouse or controller movement right before it hits your monitor, and cut real button-click delay at the same time. Works with OptiScaler (XeMFG, FSR 3 Frame Generation, DLSS-G), native DLSS Frame Generation (2x–6x), ReShade, HDR, and controllers out of the box.

## What's new and fixed in v1.5.7

• Smarter HUD detection: Prevents stationary character textures, clothing and reflections from being mistaken for interface elements.
• Character fragmentation: Eliminates the reproduced issue where parts of the character stayed behind while the rest moved.
• Adaptive HUD stabilization: Automatically detects structured interface panels along all four screen edges and smoothly reduces distortion around them.
• Frame generation protection: Revalidates HUD classifications on generated frames instead of blindly reusing outdated masks.
• Crosshair protection: Recognizes high-contrast aiming marks immediately, including when they appear or disappear.
• History reset: Prevents previous HUD and weapon protection settings from contaminating subsequent frames.

## What's New in v1.5.4 (M&K RawInput Sniffer, Controller Shake Cure & Pink HUD Fix)

Fixes all three issues caught by frame-by-frame video and log forensics on Crimson Desert and Phantom Blade Zero (PBZ), on top of every v1.5.3 Reflex 2 upgrade:

1. **Fixed Missing / Frozen M&K Turn & Click Numbers + Dead M&K Warp (`USER32!GetRawInputData` & `GetRawInputBuffer` Passive Sniffer)**:
   - Games that call `RegisterRawInputDevices()` for their own game window after DLL load (such as Crimson Desert, PBZ, and Unreal Engine titles) silently overwrite our sink window on Windows and steal 100% of `WM_INPUT` mouse messages.
   - v1.5.4 installs safe passive x64 detours on `USER32!GetRawInputData` (atomic Win11 IAT-thunk swap) and `USER32!GetRawInputBuffer` (near-trampoline with `GS:` prefix relocation) with a `thread_local` own-read guard and 100 us handle-reuse-safe deduplication. ReflexWarp now captures 100% of 1000+ Hz mouse deltas, clicks, live `Turn`/`Click` latency numbers, and automatic Streamline `Mouse sensitivity` calibration without fighting the game for RawInput focus.
2. **Fixed Controller Camera Shake, 3-Frame Recoil Sawtooth & 250-px Border Smears**:
   - **Live Streamline Controller Auto-Calibration (Yaw + Pitch + Lag)**: Previously `StreamlineHook` skipped controller telemetry completely, leaving `StickSpeedYawDegSec` hardcoded at 210 deg/s (2.3x faster than real third-person camera speeds) and causing massive over-warp + violent snap-back recoil. v1.5.4 auto-calibrates BOTH `StickSpeedYawDegSec` and `StickSpeedPitchDegSec` directly from live 3D Streamline camera rotations in under 70 ms (plus controller `+1` Render-Thread lag detection).
   - **Live Blocked / Damped Camera Guard**: Automatically detects when the game blocks or slows right-stick camera rotation (climbing, lock-on, hitstop, pitch ceiling/floor, cutscenes) and smoothly scales controller warp down to 0.00 deg until real camera rotation resumes, eliminating waterfall smears and shake.
   - **3x/4x MFG `outerPoseRing_` Hitch Recovery**: When `outerEvents >= 2` arrives during a stutter on an async Frame Generation queue, both `curRealPose_` and `prevRealPose_` now pull cleanly from `outerPoseRing_` (zero backward snap).
   - **Sony HID Vendor ID (`0x054C`) Guard & Lower Fallback Defaults**: Verifies `VID == 0x054C` before parsing DualSense/DS4 HID reports (preventing non-Sony HID devices from injecting stick spikes) and lowers uncalibrated non-Streamline fallback defaults from `210 / 140` to `135 / 95` deg/s.
3. **Fixed Accidental Pink HUD & False Pink Overcast Sky Lock**:
   - Moved the Debug Overlay hotkey from bare **`Ctrl+F10`** to **`Ctrl+F10`** (still toggleable in the `INSERT` menu) so accidental `Ctrl+F10` presses never tint the HUD neon magenta (Mode 2) or character cyan (Mode 1).
   - Added a visible **`DbgMask`** / **`DbgEdge`** status indicator to the compact HUD bar whenever Debug Overlay is active.
   - Added a GPU flat clipped-white sky guard (`min(r,g,b) >= 0.94` with `< 0.025` +/-2px neighbor contrast) in `HLSL_BUILD_MASKS_CS` so bright overcast clouds never falsely vote as static HUD (verified on live RTX 3070: **0.000%** false sky lock, **96.7%** HP bar lock, **100.0%** crisp white HUD text lock).

## What's New in v1.5.3 (Reflex 2 Architecture Upgrade)

Implemented all 5 core techniques from NVIDIA's Reflex 2 Frame Warp architecture in pure Shader Model 5.0 compute shaders (DX11 + DX12, universal across NVIDIA, AMD, and Intel) plus expanded native unmodified `nvngx_latewarp.dll` support:

1. **6-DOF 3D Depth-Tested Forward Scatter + Adaptive Quad Splatting (`HLSL_DEPTH_SCATTER_CS`)**:
   - Uses a `(W+14)/15 x (H+14)/15` 16x16 `groupshared` overlapped tile pass with depth-continuity cliff guards, 31-bit IEEE-754 near-depth `InterlockedMax` with LSB `noWarpMask` packing, race-free winner-write `f16x2` sub-pixel vectors, and 1/5/9-tap crack-sealing resolve (`ResolveScatterPixel`).
   - **Automatic 2.0 px Parallax Switch + Specialized Split PSOs**: Pure camera rotation stays on the ultra-fast `RW_ENABLE_SCATTER=0` compute shader (**0.225 ms** at 1080p — zero scatter cost, lazy shader compilation). When depth + 6-DOF translation parallax exceeds 2.0 px, the specialized 3D scatter pipeline engages automatically (**0.582 ms** at 144+ FPS / **0.693 ms** at 60 FPS on RTX 3070).
   - **Live 6-DOF 3D Parallax Benchmark (1280x720 crate + pillar + brick wall, +0.22 m strafe + 3.5 deg yaw)**:
     - PSNR: **13.16 dB (v1.5.2) -> 23.29 dB (v1.5.3)** (**+10.13 dB improvement**)
     - Foreground pillar/crate bleed into the 48,544-px 3D disocclusion hole: **37,392 px (77.0%) -> 0 px (0.0%)**
     - Foreground pillar & crate screen alignment vs 3D raytraced ground truth: **+58 / +88 px error -> 0 px error**
     - Mean Absolute Error (MAE): **0.1094 -> 0.0216** (**5.1x lower**)
2. **Depth-Gated Blue-Noise Concentric-Disk Antithetic Inpainting + 144+ FPS Adaptive Radius**:
   - Uses zero-table Jimenez Interleaved Gradient Blue-Noise + 3D spatial-temporal Murmur3 hashing (`73856093`, `19349663`, `83492791`, `0x85ebca6b`, `0xc2b2ae35`) + Shirley–Chiu concentric unit-disk antithetic pairs (`+r / -r`) gated strictly to discovered farthest background depth (`BlueNoiseInpaintScatter` & `BlueNoiseInpaintPureRot`).
   - Automatically compacts search radius and tap count when live FPS reaches `AdaptiveInpaintFps` (default **144 FPS**), cutting 6-DOF resolve cost from **0.507 ms -> 0.395 ms** (-22%).
   - Preserves **0 dark halos** and **0 flat gray patches** on 320x302 sunlit sky holes.
3. **Exact Differential Translucent / Additive Glow HUD Reconstruction**:
   - When Streamline supplies HUD-less color (`t12`) and UI Color+Alpha (`t13`), computes `Out = Backbuffer + (1 - UIAlpha) * (WarpedHudless - UnwarpedHudless)` (or premultiplied alpha when requested), preserving translucent UI, glow effects, and drop shadows to **0.00235 max error** while keeping pixel-locked heuristic HUD protection on all non-Streamline games.
4. **Sub-Pixel TAA Jitter Compensation & Strict 1e-6 Identity Fast-Path**:
   - Captures Streamline per-frame `jitterOffset` and un-jitters before reprojection / 3D scatter before re-applying jitter, preventing micro-shimmer on fine edges.
   - Matches Reflex 2's strict `1e-6` matrix identity check and keeps `ZeroDeltaFastPath` aware of 6-DOF translation steps.
5. **Native Unmodified `nvngx_latewarp.dll` Support on DirectX 11 + Flat Fallback Depth**:
   - Added `NvidiaLatewarpBridgeD3D11` using `_nvngx.dll`'s verified `NVSDK_NGX_D3D11_*` exports, enabling unmodified signed `nvngx_latewarp.dll` v310.7.0 natively in DX11 games on RTX GPUs (in addition to DX12).
   - Added a lazy flat far-plane `R32_FLOAT` fallback depth texture on both DX11 and DX12 so unmodified `nvngx_latewarp.dll` runs cleanly even in games whose depth buffer cannot be captured.

### Carried Forward From v1.5.2 & v1.5.1
- **Zero Dark Halos & Zero Flat Gray Blocks**: Validity-weighted pyramid sampling (`SampleValidBilinear`) + 1-px `groupshared` HUD fringe dilation (`7,768 -> 0` dark halo px, `5,430 -> 0` gray px).
- **6x Multi Frame Generation & OptiScaler Fixes**: Frozen HUD vote decay on generated frames, bounded flat-HUD flood fill, opposing-pair `X`/`+` crosshair lock (`100.0%`), 4-entry outer pose ring (zero sawtooth on 2x–6x FG), and UE5 dynamic `sl.interposer.dll` IAT + inline trampoline hooking (`0.00%` auto-sensitivity error).
- **Input & Hotkey Reliability**: `Alt`/`Ctrl` guard on `F8`/`F9`/`Ctrl+F10` (ShadowPlay `Alt+F9` safe), Bluetooth DualSense (`0x31`) & DualShock 4 (`0x11`) HID parsing, controller/mouse calibration isolation, and `"Paused"` HUD badge.
- **Speckle-Free Temporal HUD Detection & Accurate Burst FG FPS Counter**: 0.0% scenery speckle during steady turns, 0.00 ms sleep added under OptiScaler 3x FG.

## Why ReflexWarp Universal

Existing Reflex 2 Frame Warp add-ons require ReShade, only work on DirectX 12 NVIDIA RTX games with Streamline, require extracting `nvngx_latewarp.dll`, ignore controllers, conflict with Frame Generation, and do not reduce button-click latency.

ReflexWarp Universal v1.5.4 solves all of that in a single ~490 KB binary with zero third-party DLL dependencies (imports only 5 stock Windows DLLs: `WINMM.dll`, `AVRT.dll`, `D3DCOMPILER_47.dll`, `USER32.dll`, `KERNEL32.dll`):

- **One-File Install (`dxgi.dll` or `ReflexWarp.asi`)**: Use `dxgi.dll` for standalone drop-in installs, or use `ReflexWarp.asi` when running alongside OptiScaler or ReShade on `dxgi.dll`.
- **One Automatic Low-Latency Mode**: Enabled by default (`Low latency: On / Off` in the menu). Keeps frames from piling up in the render queue so both button-click delay and camera turn delay drop automatically.
- **Full OptiScaler & Frame Generation Support (2x–6x)**: Works automatically with OptiScaler XeMFG (XMX / DP4a), OptiScaler FSR 3 / Nukem Frame Generation, native NVIDIA DLSS-G / Multi Frame Generation, and Smooth Motion — warping every real and generated output frame cleanly after Frame Generation.
- **Works on Any DirectX 11 or DirectX 12 GPU**: Supports NVIDIA GTX/RTX, AMD Radeon (RDNA 1/2/3/4, Polaris, Vega), and Intel Arc — pure SM 5.0 HLSL with zero NVIDIA-proprietary dependencies.
- **Optional Official NVIDIA Reflex 2 Auto-Hook (DX11 + DX12)**: If you place NVIDIA's `nvngx_latewarp.dll` next to a DirectX 11 or DirectX 12 game on an RTX GPU, ReflexWarp automatically detects and hooks it while keeping ReflexWarp's low-latency pacing active (and automatically switches to the Built-In engine when Frame Generation is on).

## Minimum Hardware Requirements

- **Built-In Engine (Default)**: Any DirectX 11 or DirectX 12 GPU with Feature Level 11.0+ (NVIDIA GTX 900/10-series or newer, AMD RX 400/500 / RDNA 1/2/3/4, Intel Arc / modern integrated graphics) on 64-bit Windows 10 or Windows 11.
- **Optional Official NVIDIA Reflex 2 DLL Mode**: NVIDIA GeForce RTX 20, 30, 40, or 50 series GPU, DirectX 11 or DirectX 12 game, and `nvngx_latewarp.dll`.

## Installation

### Option A — Standalone Proxy (No ReShade / No OptiScaler)
1. Download `ReflexWarp-Universal-v1.5.4.zip` from Releases.
2. Copy `Proxy\dxgi.dll` (and optionally `ReflexWarp.ini`) into the folder containing the game's main `.exe` (for Unreal Engine games, place it next to `*-Win64-Shipping.exe`), or run `Install_ReflexWarp.bat`.
3. Launch the game.

### Option B — Native ASI Plugin (Recommended With OptiScaler or ReShade)
1. Place `ASI\ReflexWarp.asi` and `ReflexWarp.ini` into your game's ASI plugin folder (or alongside OptiScaler if OptiScaler's ASI loader is enabled).
2. Change `MenuHotkey=HOME` (or `F11`) in `ReflexWarp.ini` if you want a separate menu key from OptiScaler's `INSERT`.
3. Keep `FrameGenCompat=0` (Auto). ReflexWarp automatically detects OptiScaler Frame Generation and attaches to the post-FG output SwapChain.
4. Keep OptiScaler's own experimental Reprojection feature disabled while using ReflexWarp so the two warps do not fight each other.
5. **Upgrading from an older version**: Delete old per-game `ReflexWarp_<GameExe>.ini` files (or let `Install_ReflexWarp.bat` delete them for you) so the new v1.5.3 defaults apply cleanly.

## New v1.5.3 INI Options (`[Artifacts]`)

| Key | Default | Description |
| --- | --- | --- |
| `DepthParallaxScatter` | `1` | `0` = Off, `1` = Auto (engages 3D Depth-Tested Forward Scatter only when 6-DOF translation parallax exceeds 2.0 px), `2` = Force |
| `BlueNoiseInpaint` | `1` | `1` = Shirley–Chiu concentric-disk antithetic blue-noise hole inpainting enabled, `0` = Pyramid fill only |
| `AdaptiveInpaintFps` | `144.0` | Live FPS threshold above which hole inpainting switches to compact radius & tap count (matching Reflex 2 144 Hz behavior) |

## In-Game Controls

| Key | Action |
| --- | --- |
| `INSERT` | Open or close the built-in Settings Menu (customizable via `MenuHotkey=` in `.ini`) |
| `Up` / `Down` | Select menu option |
| `Left` / `Right` | Change setting (auto-saves per game to `ReflexWarp_<GameExe>.ini`) |
| `F8` | Toggle Frame Warp On / Off |
| `F9` | Start / finish 360-degree sensitivity calibration (automatic on Streamline games) |
| `Ctrl+F10` | Cycle Debug View (`Off` / `History & Edges` / `Weapon & HUD Mask`) |

## Live RTX 3070 Benchmarks (v1.5.3)

All measurements were captured live on Windows 11 with an NVIDIA GeForce RTX 3070 using 3-round interleaved clean-process runs and 80-frame locked-P0 hardware GPU timestamp queries.

### 1. 6-DOF 3D Parallax & Visual Quality (1280x720 Crate + Pillar + Brick Wall, +0.22 m Strafe + 3.5 deg Yaw)

| Metric | Previous (v1.5.2 Pure-Rot) | Current (v1.5.3 3D Scatter + Blue-Noise) | Improvement |
| --- | --- | --- | --- |
| **6-DOF 3D Parallax PSNR** | 13.16 dB | **23.29 dB** | **+10.13 dB** |
| **Mean Absolute Error (MAE)** | 0.1094 | **0.0216** | **5.1x lower (-80.3%)** |
| **Foreground Bleed in 48,544-px 3D Hole** | 37,392 px (77.0%) | **0 px (0.0%)** | **-100% bleed eliminated** |
| **Foreground Pillar / Crate Alignment Error** | +58 px / +88 px | **0 px / 0 px** | **Exact match to 3D GT** |
| **Diff Translucent / Glow HUD Max Error** | Heuristic lock | **0.00235** | **Exact Reflex 2 formula** |
| **320x302 Sunlit Sky Hole Dark Halos / Gray** | 0 / 0 px | **0 / 0 px** | **Preserved** |

### 2. Isolated 1920x1080 Warp Shader GPU Cost (RTX 3070, 80-Frame P0 Median)

| Engine / Mode | 1080p GPU Time | Notes |
| --- | --- | --- |
| **v1.5.2 Pure-Rot WarpCS** | 0.205 ms | Baseline pure-rotation SM 5.0 shader |
| **v1.5.3 Pure-Rot (Blue-Noise OFF)** | **0.209 ms** | +0.004 ms (zero overhead via split PSO) |
| **v1.5.3 Pure-Rot (Blue-Noise ON)** | **0.225 ms** | +0.020 ms default fast path (DX11/DX12) |
| **NVIDIA Official `nvngx_latewarp.dll` v310.7.0** | 0.252 ms | Official DX12 CUDA PTX (RTX-only) |
| **v1.5.3 6-DOF 3D Scatter + BN (144+ FPS)** | **0.582 ms** | 0.186 ms scatter + 0.395 ms resolve (NVIDIA/AMD/Intel) |
| **v1.5.3 6-DOF 3D Scatter + BN (60 FPS)** | **0.693 ms** | 0.186 ms scatter + 0.507 ms resolve (NVIDIA/AMD/Intel) |

### 3. End-to-End 1920x1080 DX11 Latency & FPS (3-Round Interleaved Medians)

| Workload | Metric | Native (No Mod) | Chasm's (Warp Only) | Previous (v1.5.2) | Current (v1.5.3) | v1.5.3 vs Native |
| --- | --- | --- | --- | --- | --- | --- |
| **30 FPS Heavy** | Turn / Click Delay | 144.4 / 144.4 ms | 130.3 / 149.8 ms | 6.1 / 55.3 ms | **6.1 / 55.3 ms** | **-95.8% Turn / -61.7% Click** |
| **40 FPS Medium** | Turn / Click Delay | 107.8 / 107.8 ms | 95.1 / 110.5 ms | 5.9 / 42.4 ms | **6.2 / 43.7 ms** | **-94.2% Turn / -59.5% Click** |
| **60 FPS Light** | Turn / Click Delay | 72.8 / 72.8 ms | 61.8 / 73.1 ms | 6.0 / 30.2 ms | **5.8 / 29.9 ms** | **-92.0% Turn / -58.9% Click** |
| **30 FPS Heavy** | Avg / 1% Low FPS | 31.0 / 30.1 | 29.7 / 18.8 | 29.7 / 24.8 | **29.6 / 25.5** | -4.2% Avg (+0.7 FPS 1% Low vs v1.5.2) |
| **40 FPS Medium** | Avg / 1% Low FPS | 41.5 / 38.4 | 40.2 / 35.2 | 39.9 / 35.4 | **38.4 / 32.8** | -4.8% Avg |
| **60 FPS Light** | Avg / 1% Low FPS | 61.3 / 55.8 | 61.0 / 53.1 | 58.6 / 49.4 | **59.5 / 50.7** | -4.4% Avg (+1.3 FPS 1% Low vs v1.5.2) |

### 4. DX12 OptiScaler 3x Frame Generation (3-Round Interleaved Medians, Live RTX 3070)

| Configuration | Output FPS (Base FPS) | Frames Warped | Sleep Added | In-Game FPS Counter Error |
| --- | --- | --- | --- | --- |
| **Native 3x FG (No Mod)** | 163.6 FPS (54.5) | 0 / 540 (0%) | 0.00 ms | — |
| **Previous (ReflexWarp v1.5.2)** | 159.9 FPS (53.3) | 540 / 540 (100% post-FG) | 0.00 ms | 0.1% |
| **Current (ReflexWarp v1.5.3)** | **158.6 FPS (52.9)** | **540 / 540 (100% post-FG)** | **0.00 ms** | **0.4%** |

## Building From Source

Requires Visual Studio 2022 Build Tools (MSVC C++17 and Windows 10/11 SDK). No NuGet or external SDK packages are required:

```bat
build_v153.bat
```

This builds both `build\dxgi.dll` (standalone proxy) and `build\ReflexWarp.asi` (native ASI plugin) depending solely on the 5 stock Windows DLLs.

## Anti-Cheat Notice

ReflexWarp Universal hooks DirectX locally as a proxy DLL or ASI plugin. Use it in single-player and offline games only; do not place proxy DLLs or ASI plugins into multiplayer games protected by anti-cheat software.

## Credits & Inspiration

Inspired by NVIDIA Reflex 2 Frame Warp and community projects [chasmlol/reflex2-framewarp-reshade](https://github.com/chasmlol/reflex2-framewarp-reshade) and [JeanueOW/reflex2warp](https://github.com/JeanueOW/reflex2warp).
