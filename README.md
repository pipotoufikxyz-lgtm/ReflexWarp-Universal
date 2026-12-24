# ReflexWarp Universal v2.4.1


<img width="2400" height="4372" alt="Measured-Results" src="https://github.com/user-attachments/assets/8b11eaec-40c3-4951-a926-3be22a71e8b9" />

ReflexWarp turns every finished image to your newest mouse or controller position just
before it is shown, so the camera feels more direct. It works in 64-bit DX11 and DX12
games, needs no ReShade, and keeps the HUD, crosshair and weapon in place while the
scenery moves. It is an independent mod, not an NVIDIA product.

**v2.4.1 replaces v2.4.0.** In v2.4.0, see-through HUD panels that appeared or came back
could be torn for about half a second at 60 fps. If you have v2.4.0, please update.

**New since v2.3.1:** it now also works properly in games that share no camera or interface
data. The turn rate is measured from the picture, menus pause the warp, and the interface
is learned from the picture.

## Update or install

**Updating:** close the game and replace one file, `ReflexWarp.asi` or `dxgi.dll`,
whichever you already use. Keep your `ReflexWarp.ini`.

**New install:** use ONE of these, never both in the same game:

| Version | Copy | Where |
| --- | --- | --- |
| ASI, best with ReShade, OptiScaler or MFG Unlocker | `ASI\ReflexWarp.asi` and `ReflexWarp.ini` | Your ASI loader folder, or next to the game's `.exe`. An ASI loader is not included. |
| Proxy, works on its own | `Proxy\dxgi.dll` and `ReflexWarp.ini` | Next to the game's `.exe`. Do not overwrite another mod's `dxgi.dll`. |

Start the game and press `Insert`. The menu should show v2.4.1. To remove the mod, close
the game and delete the files you copied.

## Fixed in v2.4.1

- **See-through panels that come back.** v2.4.0 kept trusting what it had learned while a new
  panel was still unknown to it. Now the older detection takes over again as soon as a larger
  unknown area appears, or when the learned interface suddenly grows.

| Interface wrong while turning, average | v2.3.1 | v2.4.0 | v2.4.1 |
| --- | --- | --- | --- |
| 12 long camera paths, panels switch on and off | 10.99% | 16.70% | 10.99% |
| 25 short camera paths | 9.27% | 14.46% | 9.25% |

## New since v2.3.1

- **The right turn rate by itself.** Without camera data, older versions used the number
  from the ini. In The Sinking City Remastered that was about 6 times too low, so the
  warp did almost nothing and broke text on the screen. Now the turn is measured from the
  picture while you play. The menu shows it as "Live".
- **Learned sensitivity no longer gets lost.** With camera data, v2.3.1 went back to the
  ini after a short rest of the hand. Every new turn started with the wrong number.
- **Less judder with camera data.** The moment at which the camera is read jumped back
  and forth when a game skipped a marker.
- **Menus stay still without camera data.** The OptiScaler menu in the Silent Hill 2
  video was torn apart. The warp now notices that the picture does not follow the mouse
  and pauses after 7 to 9 images.
- **The interface is learned from the picture** when a game hands over none. See the
  table below. Switch it off with `LearnInterface=0` under `[WeaponHUD]`.
- **The log can be read while the game runs.**

## Results

All on one RTX 3070. Lower is better.

### Frame Generation 4x, a game that shares no interface data

NVIDIA's real Frame Generation in a test game. Wrong pixels after the warp:

| | v2.3.1 | v2.4.1 |
| --- | --- | --- |
| Crosshair | 9.1% | 1.3% |
| Compass | 7.4% | 0.1% |
| Health bar | 4.8% | 0.0% |
| Text | 0.5% | 0.3% |
| GPU time per image, 1080p | 0.60 ms | 0.62 ms |

Games that do share their interface data look the same as with v2.3.1. Smoothness and
input delay are unchanged.

### The Sinking City Remastered, recorded and replayed

| | Share of the figure torn in turns |
| --- | --- |
| Learned interface without the new safety rule | 7.4 to 7.9% |
| Finished version | 0.03% |

In this game learning was a mistake: the dark coat of the character looked like
interface. ReflexWarp notices that and uses the older detection instead.

### Finding the turn rate, in test scenes

| Test | Set | Real | Found |
| --- | --- | --- | --- |
| Far too low | 0.022 | 0.187 | 0.184 |
| Third person at night | 0.022 | 0.150 | 0.150 |
| Twice too high | 0.100 | 0.050 | 0.050 |
| Already right | 0.060 | 0.060 | 0.060 |

It took 25 to 27 images of turning. A real game is harder: in a recording of The Sinking
City it took 46 images. After that the number was between 0.08 and 0.14, typically 0.12,
instead of about 0.144.

`Guide\Measured-Results.png` shows every measured version up to v2.4.1. `Guide` also has
pictures of the HUD, the Silent Hill 2 menu and The Sinking City. The pictures from the real
game were taken with v2.4.0.

## Known limits

- **Third person games mostly keep the older interface detection.** In the recordings of
  Crimson Desert and The Sinking City the learning switches itself off. HUD parts can
  still move or break there. The hard rectangular block through the character in the
  Crimson Desert video is not proven fixed either.
- **Over the shoulder cameras circle the character.** Near and far things then turn by
  different amounts, and the measured rate follows what is in view. In The Sinking City it
  was mostly a little too low and once fell to 0.06, less than half of the real number. The
  warp is weaker in such moments.
- **The first second of turning** in a game without camera data still uses the
  number from the ini. A new sensitivity, for example while aiming, was noticed after
  about 60 images of turning.
- **Real games can need more GPU time.** In The Sinking City the counter on the screen showed
  about 2.9 ms per image at 1080p, much more than in the test game.
- **Dark see-through messages** such as the one of MFG Unlocker can show faint spots with
  Frame Generation (8% of its area changed, 0% with v2.3.1). The text stays readable.
- **A see-through panel that appears** can still break for the first few images. In the test
  scene it took up to four real images until the older detection had taken over.
- **While walking**, scenery can be slightly worse with learning: 1.22% wrong pixels
  instead of 1.01% at 1x.
- **After closing a menu with Frame Generation**, it stays for the generated images until
  the next real one.
- **Fast turns uncover the edge of the picture.** That strip is filled in from older
  images and can look soft or streaky. This is not better than before.
- **Sideways movement is not corrected** while Frame Generation is on, only turning.
- **Not tested:** RTX 40 and 50, AMD and Intel cards. Crimson Desert and Silent Hill 2
  were only checked with your recordings, not in the games. Vulkan is not supported.
- **Do not use it in games with anti-cheat.**

If something looks wrong, send `ReflexWarp.log`, the game name and your graphics card.

## Using it with Frame Generation

1. Leave `FrameGenCompat=0`. Only force a number if the menu shows the wrong one.
2. **MFG Unlocker:** give each mod its own file name, for example MFG Unlocker as
   `version.dll` and ReflexWarp as `ReflexWarp.asi`.
3. **OptiScaler:** it also opens with `Insert`. Set `MenuHotkey=HOME` in
   `ReflexWarp.ini`. If it stays at 1x, close RivaTuner (RTSS).
4. Use full screen or borderless full screen, and only one frame warp at a time.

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
| 2.4.1 | See-through panels that appear or come back are no longer torn |
| 2.4.0 | Games without camera or interface data: turn rate, menus, learned interface |
| 2.3.1 | Clean crosshair and interface edges with NVIDIA Frame Generation |
| 2.3.0 | Frame Generation 2x to 6x, MFG Unlocker and OptiScaler: judder, recognition and HUD |
| 2.2.0 | Sharper picture while moving, 21% less GPU time than 2.1.0 |
| 2.1.0 | Blocks caused by an unrelated depth buffer (Avatar), scenery behind the HUD |
| 2.0.0 | Scenery near the screen edges, easier menu |
| 1.0 to 1.5 | First versions, see `Guide\Measured-Results.png` |

## Building from source

Run `build_v241.bat` with the Visual Studio 2022 Build Tools installed. After editing
`src\rw_shaders.h`, run `build\bake_shaders.bat` first. `QA.md` explains how it was
tested.
