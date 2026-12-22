# ReflexWarp Universal v2.3.0

<img width="2400" height="3396" alt="ReflexWarp-All-Versions-Results-Dark" src="https://github.com/user-attachments/assets/d70809a2-b7f4-4f07-ad5b-eaba47a8f4a8" />


ReflexWarp turns every finished image to your newest mouse or controller position
just before it is shown, so the camera feels more direct. It works in 64-bit DX11 and
DX12 games, needs no ReShade, and keeps the HUD, crosshair and weapon in place while the
scenery moves. It is an independent mod, not an NVIDIA product.

**New in v2.3.0:** Frame Generation now works properly, from 2x to 6x, including
[MFG Unlocker](https://github.com/dashdogy/MFG-Unlocker) and OptiScaler.

## Update or install

**Updating:** close the game and replace one file, `ReflexWarp.asi` or `dxgi.dll`,
whichever you already use. Keep your `ReflexWarp.ini`. If you once set
`FrameGenCompat` to a number, set it back to `0`.

**New install:** use ONE of these, never both in the same game:

| Version | Copy | Where |
| --- | --- | --- |
| ASI, best with ReShade, OptiScaler or MFG Unlocker | `ASI\ReflexWarp.asi` and `ReflexWarp.ini` | Your ASI loader folder, or next to the game's `.exe`. An ASI loader is not included. |
| Proxy, works on its own | `Proxy\dxgi.dll` and `ReflexWarp.ini` | Next to the game's `.exe`. Do not overwrite another mod's `dxgi.dll`. |

Start the game and press `Insert`. The menu should show v2.3.0. To remove the mod,
close the game and delete the files you copied.

## What is new in v2.3.0

- **Judder with Frame Generation is fixed.** Older versions guessed which images were
  generated, and guessed wrong when the driver sends several at once. v2.3.0 reads what
  the driver announces, so each image gets the camera movement that belongs to it.
- **Generated frames are recognised.** 2x to 6x is followed exactly with NVIDIA Frame
  Generation, also when the multiplier changes while you play.
- **The HUD no longer warps when the game shares its interface data.** Games with DLSS
  Frame Generation usually hand over their interface separately. v2.3.0 uses that exact
  layer for every image.
- **Menus stay still.** The warp pauses when the mouse no longer turns the camera. The
  MFG Unlocker menu and message are kept in place too.
- **OptiScaler is fixed.** v2.2.0 turned images about 19 ms too far. The camera and the
  interface now match the right image.
- **Controllers with Frame Generation are fixed.** They had the same judder.
- **It costs less with 4x Frame Generation.** On an RTX 3070, 0.46 ms per image instead
  of 0.83 ms at 1080p, and 0.74 ms instead of 1.27 ms at 1440p.
- **Without Frame Generation the picture is unchanged.** 2,400 images on 25 camera paths
  measure exactly the same as v2.2.0.

**One thing got worse:** the crosshair with NVIDIA Frame Generation. See Known limits.

## Using it with Frame Generation

1. Leave `FrameGenCompat=0`. Only force a number if the menu shows the wrong one.
2. **MFG Unlocker:** give each mod its own file name, for example MFG Unlocker as
   `version.dll` and ReflexWarp as `ReflexWarp.asi`.
3. **OptiScaler:** it also opens with `Insert`. Set `MenuHotkey=HOME` in
   `ReflexWarp.ini`.
4. Use full screen or borderless full screen.
5. **To check NVIDIA Frame Generation,** open `ReflexWarp.log` after playing. It should
   contain "named by the driver".

Use only one frame warp. If the game's own Frame Warp, Reflex2Warp or the option in
[MFG Unlock 1.13.0](https://github.com/mavismmg/MFGAdaUnlock-RenoDx/releases/tag/1.13.0)
is on, turn one of them off.

## Controls

| Key | What it does |
| --- | --- |
| `Insert` | Opens the menu. Change it with `MenuHotkey` in the ini. |
| `F8` | Warp on or off, for a direct comparison. |
| `F9` | Sensitivity calibration: press, turn exactly 360 degrees, press again. |
| `Ctrl + F10` | Test colours. |
| `Ctrl + Shift + F10` | Back to normal colours. |

| If you see | Try this in the menu |
| --- | --- |
| Blocky edges around objects | Output, Warp engine, Rotation only |
| Green, orange or cyan tint | Output, Debug overlay, Off |
| HUD parts that move | Image, HUD and crosshair, Adaptive |
| Turns that overshoot or lag behind | Camera, match the field of view, then calibrate with `F9` |

## Results from v1.1 to v2.3.0

![Measured results from v1.1 to v2.3.0](Guide/Measured-Results.png)

Everything was measured on one RTX 3070, in test programs and replays of recorded
footage. Lower is better. Versions are only joined when they ran the same test.

### Frame Generation, v2.2.0 against v2.3.0

"Step error" is how uneven the movement is from image to image. "Frozen" images did not
move and "doubled" images jumped.

| Test | Step error without ReflexWarp | v2.2.0: step error, frozen, doubled | v2.3.0: step error, frozen, doubled | Input delay without / with v2.3.0 |
| --- | --- | --- | --- | --- |
| Mouse 2x | 2.6% | 92%, 49%, 46% | 4.6%, 0%, 0% | 12.3 / 10.3 ms |
| Mouse 3x | 3.0% | 122%, 53%, 33% | 2.7 to 3.6%, 0%, 0% | 15.6 / 13.4 ms |
| Mouse 4x | 3.0% | 138%, 35%, 25% | 4.1%, 0%, 0% | 17.4 / 15.1 ms |
| Mouse 6x | 5.4% | 130%, 14%, 17% | 4.7%, 0%, 0% | 18.9 / 16.8 ms |
| Mouse 4x, uneven game frames | 8.2% | 146%, 47%, 25% | 8.8%, 0%, 0% | 19.3 / 17.0 ms |
| Mouse 4x, busy GPU | 2.1% | 110%, 23%, 25% | 3.9%, 0%, 0% | 17.0 / 15.1 ms |
| Controller 3x | 2.0% | 121%, 58%, 33% | 2.7 to 2.8%, 0%, 0% | 15.8 / 13.4 ms |
| Controller 4x | 2.0% | 140%, 38%, 25% | 2.3%, 0%, 0% | 17.3 / 15.1 ms |
| OptiScaler 2x | 2.4% | 9%, 0%, 0%, turned 19 ms too far | 4.9%, 0%, 0% | 15.2 / 1.1 ms |

### Wrong interface pixels at 4x, v2.2.0 -> v2.3.0

| What the game gives Frame Generation | Compass | Health bar | Text | Crosshair |
| --- | --- | --- | --- | --- |
| Interface layer and picture without HUD | 17.2% -> 0.1% | 13.8% -> 0.0% | 3.0% -> 0.3% | 2.1% -> 6.8% |
| Interface transparency and picture without HUD | 17.1% -> 0.0% | 13.9% -> 0.0% | 3.1% -> 0.2% | 2.6% -> 5.0% |
| Only a picture without HUD | 17.2% -> 0.1% | 13.7% -> 0.0% | 3.0% -> 0.1% | 3.0% -> 5.9% |
| Only a picture without HUD, colours changed later | 18.0% -> 8.8% | 14.3% -> 4.5% | 15.0% -> 2.3% | 20.0% -> 28.3% |
| Nothing, two runs | 17.1% -> 7.5% | 0.0% and 14.1% -> 4.9% | 3.1% -> 0.8% | 6.2% -> 8.5% |

Wrong scenery pixels fell from 4.9% to 1.6% in a normal turn, and from 11.1% to 2.1% in
a very fast one (180 degrees per second). `Guide` has pictures of both. The full
tables, including disturbed runs and the reason, are in `benchmarks`. `QA.md` explains
how it was tested.

## Known limits

- **The crosshair is less clean than in v2.2.0 with NVIDIA Frame Generation.** About 8 to
  11% of its pixels are already wrong before the warp. v2.2.0 brought that down further
  than v2.3.0 does (see the table). With OptiScaler the crosshair is clean.
- **Games that give Frame Generation no usable interface data** (the last two rows of the
  table). The HUD is then recognised by its looks. That is usually
  better than before, but parts can still move and scenery next to it can bend. In one
  of two runs the health bar was worse than in v2.2.0.
- **The delay you save depends on the pacing.** About 2 ms when the graphics card spaces
  the images, about 14 to 22 ms when the processor does.
- **Uneven frame rates with processor pacing** still give 17 to 18% step error, with up
  to 0.7% doubled and 0.5% frozen images.
- **Fast turns uncover the edge of the picture.** That strip is filled in from older
  images and can look soft.
- **Sideways movement is not corrected** while Frame Generation is on, only turning.
- **Frame Generation can pause for about six images** when another window covers the
  game. This also happens without ReflexWarp.
- **OptiScaler 0.9.5 with RivaTuner (RTSS)** produced no generated images on the test PC,
  also without ReflexWarp. Close RTSS if you stay at 1x.
- **Not tested:** RTX 40 and 50, AMD and Intel cards, and real games with this version.
  Vulkan is not supported.
- **Do not use it in games with anti-cheat.**

If something looks wrong, send `ReflexWarp.log`, the game name and your graphics card.

## Version history

| Version | Main change |
| --- | --- |
| 2.3.0 | Frame Generation 2x to 6x, MFG Unlocker and OptiScaler: judder, recognition and HUD |
| 2.2.0 | Sharper picture while moving, 21% less GPU time than 2.1.0 |
| 2.1.0 | Blocks caused by an unrelated depth buffer (Avatar), scenery behind the HUD |
| 2.0.0 | Scenery near the screen edges, easier menu |
| 1.5.10 | Stretched edges in fast turns, maps and icons, aiming after looking up or down |
| 1.5.9 | Button rows and icons, less scenery mistaken for HUD |
| 1.5.8 | Short health and stamina bars |
| 1.5.7 | Characters breaking up in fast turns, compass and status panels |
| 1.5.6 | Cleaner sideways movement, less repeated HUD work |
| 1.5.5 | Later input reading in DX12, camera cuts and zoom |
| 1.5.4 | Mouse input in games that take it over, controller camera shake |
| 1.5.3 | Depth-based correction for sideways movement |
| 1.5.2 | Dark halos and grey patches around the HUD |
| 1.5.1 | Speckles on third-person characters, correct FPS counter with Frame Generation |
| 1.5.0 | Much lower camera delay, false 60 FPS lock with Frame Generation |
| 1.4.0 | One automatic low latency mode |
| 1.3.0 | Swapped HUD data in DX12, HDR menu, 5x and 6x detection |
| 1.2.2 | ASI version for use next to ReShade and OptiScaler |
| 1.2.1 | Reads camera data from NVIDIA Streamline |
| 1.2 | First Frame Generation support |
| 1.1 | Sharper warp, longer edge history, menu in the game |
| 1.0 | First version for DX11 and DX12, mouse and controller |

## Building from source

Run `build_v230.bat` with the Visual Studio 2022 Build Tools installed. After editing
`src\rw_shaders.h`, run `build\bake_shaders.bat` first. The Frame Generation test game
is in `tests\mfg-lab`.
