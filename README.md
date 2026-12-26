# ReflexWarp Universal v2.4.2
<img width="1600" height="2118" alt="ReflexWarp-2 4 2-Results" src="https://github.com/user-attachments/assets/d6554c89-75c9-4dad-a1ec-494785b4038f" />

ReflexWarp turns every finished image to your newest mouse or controller position just
before it is shown, so the camera feels more direct. It works in 64-bit DX11 and DX12
games, needs no ReShade, and keeps the HUD, crosshair and weapon in place while the
scenery moves. It is an independent mod, not an NVIDIA product.

**New in v2.4.2:** the picture no longer jumps back in turns with FSR Frame Generation, the
edge of the picture is calmer, and the camera feels right in games that smooth the mouse,
such as Silent Hill 2.

## Update or install

**Updating:** close the game and replace one file, `ReflexWarp.asi` or `dxgi.dll`,
whichever you already use. Keep your `ReflexWarp.ini`.

**New install:** use ONE of these, never both in the same game:

| Version | Copy | Where |
| --- | --- | --- |
| ASI, best with ReShade, OptiScaler or MFG Unlocker | `ASI\ReflexWarp.asi` and `ReflexWarp.ini` | Your ASI loader folder, or next to the game's `.exe`. An ASI loader is not included. |
| Proxy, works on its own | `Proxy\dxgi.dll` and `ReflexWarp.ini` | Next to the game's `.exe`. Do not overwrite another mod's `dxgi.dll`. |

Start the game and press `Insert`. The menu should show v2.4.2. The first start after an
update can stand still for one or two seconds, because the graphics driver has to prepare the
new version. To remove the mod, close the game and delete the files you copied.

## Fixed in v2.4.2

- **Jumping with FSR Frame Generation.** AMD's generator shows its images on its own
  schedule. v2.4.1 could not tell them apart and turned some of them to the wrong mouse
  position, so the picture jumped back many times per second. v2.4.2 follows the image
  count of the generator itself.
- **The glitch at the edge in turns.** A turn uncovers a strip that the game has not drawn
  yet. v2.4.1 hid it by squeezing a narrow part of the picture hard. Now the outer part gives
  way gently over a wide area. The middle stays exact.
- **Games that smooth the mouse.** In Silent Hill 2 the camera glides after your hand and
  never turns faster than its own limit. v2.4.1 turned the picture further than the game
  did, and the game pulled it back. v2.4.2 watches how the camera answers and follows the
  same rule. What it learned is kept in the ini for the next start.
- **Looking up and down.** Turns are now calculated about the upright axis, as the camera in
  the game does it. Looking far up or down, the picture no longer turns too far.
- **Very fast turns** no longer hit a hard limit. The warp takes your hand a little earlier
  instead, just as much as needed, so that no part of the picture is stretched too far.
- **Less GPU time where the HUD cannot be learned.** The search for it now rests instead of
  running in every image. In Silent Hill 2 the warp took 1 to 2 ms per image instead of 3 to
  6 ms.

## The mouse listener (new)

Some games keep the raw mouse for themselves. The mod then learned of a movement only when
the game read it, once per frame. v2.4.2 starts a small helper in such games:
`rundll32.exe` with the mod's own file. You can see it in the Task Manager.

- It listens to the mouse only, never to the keyboard.
- It stores nothing, sends nothing, and ends together with the game.
- To switch it off, set `MouseListener=0` under `[Camera]` in `ReflexWarp.ini`. Everything
  else keeps working.

An antivirus program may ask about it, because a second process that listens to the mouse is
unusual.

## Results

All on one RTX 3070 at 1080p. Lower is better, except for images per second.

### Silent Hill 2 with FSR Frame Generation, filmed in turns

| | v2.4.1 | v2.4.2 |
| --- | --- | --- |
| Backward jumps per second | 20.3 | 0.0 |
| Largest jump back | 80 px | none |
| Unevenness from image to image | 43.4 px | 6.6 px |
| The same with the warp off | 2.0 px | 2.6 px |
| Images per second, warp on | 67 | 72 |
| Images per second, warp off | 80 | 79 |

The film of v2.4.2 is from the last build but one. `QA.md` explains the difference, and why the
steps are less even with the warp on.

### AMD's Frame Generation in a test program

Every number is the median of three runs.

| | v2.4.1 | v2.4.2 |
| --- | --- | --- |
| Backward jumps per second, irregular hand | 28.2 | 2.0 |
| The same with a slow game | 23.9 | 6.3 |
| Picture behind your hand | 23 to 31 ms | 2 to 6 ms |
| Distance from a camera that glides | 7.2 px | 1.1 px |
| Strongest stretch at the edge in a turn | 1.73x | 1.42x |

### NVIDIA's Frame Generation in a test game

As smooth as before: the steps from image to image differ by 3.7% at 2x, 3.9% at 4x and 5.0% at 6x
(v2.4.1: 3.5%, 3.9% and 4.9%). The warp needs 0.67 ms per image at 1080p and 4x instead of 0.61 ms.

`Guide\Results-2.4.2.png` shows this version. `Guide\Measured-Results.png` shows every
version up to v2.4.1.

## Known limits

- **The outer part of the picture gives way on purpose.** In a turn it follows your hand less
  than the middle. HUD parts there stay where they are.
- **Very fast movement stays a little behind your hand**, because the turn is limited to protect
  the edge of the picture. In the tests that was about 6 ms in violent swings with FSR Frame
  Generation, and about 50 ms in a fast turn at 36 images per second. At 60 images per second a
  fast turn had no delay.
- **The warp costs some speed.** In Silent Hill 2 with FSR Frame Generation there were 72
  images per second with the warp on and 79 with it off (v2.4.1: 67 and 80).
- **Frame Generation can draw a faint vertical line near the edge in turns.** In Silent Hill 2
  it is there with the warp off as well. The warp only moves it further in.
- **FSR Frame Generation can still jump a little** in very fast, irregular movement: up to 6
  times per second in the tests, against up to 28 times with v2.4.1. The generator then shows
  some real images twice.
- **Games that smooth the mouse keep their own delay.** The mod follows the camera of the
  game. It cannot remove the smoothing that the game adds itself. In the very first second of
  turning it does not know the camera yet and can be further off than v2.4.1.
- **Third person games mostly keep the older interface detection.** In the recordings of
  Crimson Desert and The Sinking City the learning switches itself off. HUD parts can
  still move or break there. The hard rectangular block through the character in the
  Crimson Desert video is not proven fixed either.
- **Over the shoulder cameras circle the character.** Near and far things then turn by
  different amounts, and the measured rate follows what is in view. The warp is weaker in
  such moments.
- **The first second of turning** in a game without camera data still uses the number from
  the ini. A new sensitivity, for example while aiming, was noticed after about 60 images of
  turning.
- **A see-through panel that appears** can break for up to four real images. For about ten
  more, slightly more of it is wrong than without learning (about 2.5% instead of 1.4% of the
  HUD pixels).
- **Dark see-through messages** such as the one of MFG Unlocker can show faint spots with
  Frame Generation. The text stays readable.
- **After closing a menu with Frame Generation**, it stays for the generated images until
  the next real one.
- **Sideways movement is not corrected** while Frame Generation is on, only turning.
- **Not tested:** RTX 40 and 50, AMD and Intel cards, Intel's Frame Generation. Crimson
  Desert was only checked with recordings. Vulkan is not supported.
- **Do not use it in games with anti-cheat.**

If something looks wrong, send `ReflexWarp.log`, the game name and your graphics card.

## Using it with Frame Generation

1. Leave `FrameGenCompat=0`. Only force a number if the menu shows the wrong one.
2. **MFG Unlocker:** give each mod its own file name, for example MFG Unlocker as
   `version.dll` and ReflexWarp as `ReflexWarp.asi`.
3. **OptiScaler:** it also opens with `Insert`. Set `MenuHotkey=HOME` in
   `ReflexWarp.ini`. If it stays at 1x, close RivaTuner (RTSS).
4. Use full screen or borderless full screen, and only one frame warp at a time.
5. **Silent Hill 2:** if FSR Frame Generation stays off although the menu says On, add
   `-slnoswapchainprovider -fsr3swapchain` to the start options in Steam. The game otherwise
   reserves its output for NVIDIA's generator.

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
| Turns that overshoot or lag behind | Camera, match the field of view |

## Version history

| Version | Main change |
| --- | --- |
| 2.4.2 | No more jumping in turns with FSR Frame Generation, calmer picture edge, games that smooth the mouse |
| 2.4.1 | See-through panels that appear or come back are no longer torn |
| 2.4.0 | Games without camera or interface data: turn rate, menus, learned interface |
| 2.3.1 | Clean crosshair and interface edges with NVIDIA Frame Generation |
| 2.3.0 | Frame Generation 2x to 6x, MFG Unlocker and OptiScaler: judder, recognition and HUD |
| 2.2.0 | Sharper picture while moving, 21% less GPU time than 2.1.0 |
| 2.1.0 | Blocks caused by an unrelated depth buffer (Avatar), scenery behind the HUD |
| 2.0.0 | Scenery near the screen edges, easier menu |
| 1.0 to 1.5 | First versions, see `Guide\Measured-Results.png` |

## Building from source

Run `build_v242.bat` with the Visual Studio 2022 Build Tools installed. After editing
`src\rw_shaders.h`, run `build\bake_shaders.bat` first. `QA.md` explains how it was
tested.

