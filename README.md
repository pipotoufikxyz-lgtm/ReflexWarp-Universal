# ReflexWarp Universal v2.6.0
<img width="1600" height="3455" alt="ReflexWarp-2 6 0-Results" src="https://github.com/user-attachments/assets/73bbdfd2-ac21-4b1f-8809-38243a51aa64" />
ReflexWarp turns every finished image to your newest mouse or controller position just
before it is shown, so the camera feels more direct. It works in 64-bit DX11 and DX12
games, needs no ReShade, and keeps the HUD, crosshair and weapon in place while the
scenery moves. It is an independent mod, not an NVIDIA product.

**New in v2.6.0:** the mod finds the field of view of a game by itself, so the outer part of the picture
follows a turn more exactly. Games that darken the edges of their picture look right in turns too. The first start stops
the game for a shorter time. Six faults are fixed. The most important one could hang the graphics driver when the
graphics card was very busy.

![v2.6.0 against v2.5.0](Guide/Results-2.6.0.png)

## Update or install

**Updating:** close the game and replace one file, `ReflexWarp.asi` or `dxgi.dll`,
whichever you already use. Keep your `ReflexWarp.ini`.

**New install:** use ONE of these:

| Version | Copy | Where |
| --- | --- | --- |
| ASI, best with ReShade, OptiScaler or MFG Unlocker | `ASI\ReflexWarp.asi` and `ReflexWarp.ini` | Your ASI loader folder, or next to the game's `.exe`. An ASI loader is not included. |
| Proxy, works on its own | `Proxy\dxgi.dll` and `ReflexWarp.ini` | Next to the game's `.exe`. Do not overwrite another mod's `dxgi.dll`. |

Start the game and press `Insert`. The menu should show v2.6.0. At the first start after an
update the graphics driver has to prepare the new version. The game goes on during that time, and the
warp begins after about 2.1 seconds in DX12 and 2.6 in DX11 (on the test computer).
To remove the mod, close the game and delete the files you copied.

## New in v2.6.0

### The picture

- **The field of view is found by itself.** The field of view is how wide the game shows the world. Many games
  do not tell it to a mod, and then the mod used 90 degrees. With a wrong number the middle of the picture was
  right in a turn, but the outer parts moved too far or not far enough. Now the mod compares the pictures of the
  game while you turn, finds the number and keeps it for the next start. In a drawn test scene with 120 degrees
  54.97% of the outer part was wrong in turns, now 18.52%; with 60 degrees 4.66% before, 2.97% now.
  If you have set another number than 90, yours counts. To let the mod search again, set it back to 90.
- **Games that darken the edges of their picture.** The dark edge belongs to the screen, not to the scenery. The mod
  used to move it along with the turn. Now it takes the darkness off, turns the picture and puts it back.
- **Looking up or down.** Many games do not tell a mod how far you look up or down. When you look down and turn, the
  picture also tilts, and the mod did not know by how much. Now it reads that from the pictures. In a drawn test scene
  22.18% of the outer part was wrong when looking 20 degrees down, now 8.31%. Looking 20 degrees up:
  18.40% before, 8.53% now.
- **About the same in recordings of two third person games**, with the right field of view set in both versions: in Silent
  Hill 2 8.34% of the outer part was wrong in turns, now 8.19%. In The Sinking City: 5.83% before,
  5.76% now.
- **The turn rate** (how far the camera turns when you move the mouse) is remembered for every game, so a later start
  begins with the right number.
- **After a stutter** the first image is closer to your hand. In the test with FSR Frame Generation the game stands
  still for 0.2 seconds in a steady turn. The first image after that was 250 pixels off, now
  165.

### The start

- **DX12:** the longest stop at the first start after an update was 171 ms, now 19 ms.
- **DX11 next to ReShade or OptiScaler:** at the first start the game stood still while the graphics driver prepared the
  mod: 0.90 s next to ReShade and 0.90 s next to OptiScaler. That is done beside the game now, and the longest stop
  is 0.04 and 0.03 s. In exchange the warp begins later: after 2.56 s instead of 0.94 s next to ReShade and
  after 2.70 s instead of 0.93 s next to OptiScaler. On a busy computer a longer stop is still possible, see
  "Known limits".
- **DX11 on a busy computer, without other mods:** when all cores of the processor were busy, the warp sometimes began very late at the first
  start. In the test that was after more than 9 seconds in 4 of 22 starts (the longest: 28.2 seconds).
  Now: 0 of 10 (the longest: 3.9 seconds).

### Less work for the graphics card

The mod itself needs 8 to 10% less time on the graphics card per image without Frame Generation and 2 to 4% less with 4x
Frame Generation (DX11 and DX12, 1080p and 4K). In DX12 in 1080p that is 2.41 ms instead of 2.62 ms.

### Fixed

- **The graphics driver could hang.** When the graphics card was very busy and the game changed its image output (another
  size or another window, for example), the mod could release things the card still worked with. v2.5.0 and older versions have
  this fault, so please update.
- **DX11 games with MSAA straight into their output:** the picture was not turned at all.
- **After HDR was switched off**, the small line with the frame rate stayed darker than it should be.
- **Some DX11 games got a wrong number back.** The mod did not put everything back that the game had set
  (a chosen part of a constant buffer).
- **Some DX11 games use conditional drawing.** If a game left it switched on, the graphics card skipped the
  work of the mod.
- **DX11 games that do not wait for a busy screen** show the same image again a moment later. The mod turned such an
  image twice, so it was ahead of your hand.

The last five were found with a new test for what games do (`build\check_games.bat`). Which real games had them is not known.

### What stayed the same

The keys, the way the mod protects the HUD and the mouse listener are the ones of v2.5.0. Your `ReflexWarp.ini` keeps
working, and no setting is new.

## If a game does not start

1. Try the other file: `ReflexWarp.asi` instead of `dxgi.dll`, or the other way round.
2. Take other mods and overlays out, and put them back one at a time.
3. Send `ReflexWarp.log` and the name of the game. The log has the rest: the last lines say where
   the game stopped, and two lines name the graphics card and the other mods (without folders).

| Line in the log | What it means |
| --- | --- |
| `Windows ..., graphics: ...` | Your version of Windows, the graphics card and its driver. |
| `Also in <game>: ...` | Files that do not come from Windows: parts of the game, other mods and overlays. |
| `Image output wanted by ...` | A program asks for an image output. If this is the last line, the game stopped inside that request. |
| `made: ...` | It worked. |
| `IMAGE OUTPUT FAILED: ...` | Windows refused. The lines below say what was asked for. |
| `Another program and this plugin call each other` | The circle was found and ended. This line is not an error. |
| `A second copy of ReflexWarp was loaded and stays idle: ...` | Both files are there. Delete one of them. |

## The mouse listener

Some games keep the raw mouse for themselves. The mod then starts a small helper:
`rundll32.exe` with the mod's own file. You can see it in the Task Manager.

- It listens to the mouse only, never to the keyboard.
- It stores nothing, sends nothing, and ends together with the game.
- Windows 11 [holds the mouse back](https://blogs.windows.com/windowsdeveloper/2023/05/26/delivering-delightful-performance-for-more-than-one-billion-users-worldwide/)
  for programs in the background. Since v2.4.3 the helper asks for every movement. If Windows does
  not go along with that, the log says `Windows holds some of them back`.
- To switch it off, set `MouseListener=0` under `[Camera]` in `ReflexWarp.ini`. Everything
  else keeps working. Try that if a game stutters with a mouse that sends 4,000 or 8,000
  movements per second.

An antivirus program may ask about it, because a second process that listens to the mouse is
unusual.

## Results

All on one RTX 3070. v2.5.0 and v2.6.0 were measured with the same tools, in turns where time matters.
Lower is better.

| | v2.5.0 | v2.6.0 |
| --- | --- | --- |
| Wrong pixels, whole picture | 9.60% | 9.60% |
| Wrong pixels, centre | 5.51% | 5.51% |
| Wrong pixels, outer strip | 12.49% | 12.49% |
| Wrong pixels, HUD | 12.09% | 12.09% |
| Longest stop of a first start, DX12 | 171 ms | 19 ms |
| Longest stop of a first start, DX11 | 22 ms | 12 ms |
| The warp begins at a first start, DX12 | 2.0 s | 2.1 s |
| The warp begins at a first start, DX11 | 2.6 s | 2.6 s |
| Work for the graphics card per image, 1080p, DX12 | 2.62 ms | 2.41 ms |
| The same with 4x Frame Generation | 1.42 ms | 1.39 ms |
| The same in 4K | 4.98 ms | 4.86 ms |
| First image after a stop of 0.2 s, FSR Frame Generation | 250 px off | 165 px off |
| FSR Frame Generation, irregular hand: steps back and forth per second | 0.0 | 0.0 |
| The same with a slow game | 0.0 | 0.1 |
| Failed starts next to OptiScaler and Streamline | 0 of 20 | 0 of 20 |

"Wrong pixels" compares the warped picture with the picture the game would have drawn from the new
direction (4,960 images of a test scene with a field of view of 90 degrees, so the new search for it does not
show here). `Guide\Results-2.6.0.png` shows the same as a graph,
`QA.md` how it was measured, and `Guide\Measured-Results.png` every version up to v2.4.1. The work for the graphics card is
counted in another way than for v2.5.0, so do not compare it with the numbers of that release.

## Known limits

- **The outer part of the picture gives way on purpose.** In a turn it follows your hand less
  than the middle. HUD parts there stay where they are. The strongest stretch is
  1.76 times (measured with v2.5.0).
- **DX11 with OptiScaler in a game with NVIDIA's Streamline:** there the first start after an update can still
  freeze while the driver prepares the mod.
- **DX11 next to ReShade or OptiScaler:** at a first start the warp begins later than with v2.5.0 (see "The start").
- **On a busy computer** the first start next to ReShade or OptiScaler can still stop for seconds: up to 10.2 s in 1 of 12 busy
  starts (v2.5.0: up to 5.0 s in 3 of 12). The warp began after 16.9 s at the latest
  (v2.5.0: 4.2 s). It ends by itself. The cause was not found.
- **Closing a game right after its first start** takes some seconds when all cores of the processor are busy, in single
  cases up to about 30, with v2.5.0 and v2.6.0 alike. In the test without other mods it was 4.8 seconds in the middle
  (1.6 to 20.0), with v2.5.0 4.9 (1.5 to 11.7), and 0.5 without the mod (0.0 to 6.6).
- **Very fast movement stays a little behind your hand**, because the turn is limited to protect
  the edge of the picture. In the tests of v2.4.2 that was about 50 ms in a fast turn at 36 images per second, and
  about 6 ms in violent swings with FSR Frame Generation. At 60 images per second a fast turn had no delay.
- **The warp costs some speed.** In Silent Hill 2 with FSR Frame Generation there were 72
  images per second with the warp on and 79 with it off (measured with v2.4.2).
- **Frame Generation can draw a faint vertical line near the edge in turns.** In Silent Hill 2
  it is there with the warp off as well. The warp only moves it further in.
- **FSR Frame Generation is less even in very fast, irregular movement.** The generator then shows
  some real images twice. The mod turns them to the right place, but it cannot draw the missing image.
- **Games that smooth the mouse keep their own delay.** The mod follows the camera of the
  game. It cannot remove the smoothing that the game adds itself.
- **Third person games mostly keep the older interface detection**, as in v2.5.0. In the recordings of
  Crimson Desert and The Sinking City the learning switches itself off. HUD parts can
  still move or break there. The hard rectangular block through the character in the
  Crimson Desert video is not proven fixed either.
- **Over the shoulder cameras circle the character.** Near and far things then turn by
  different amounts, and the measured rate follows what is in view. The warp is weaker in
  such moments.
- **The very first start of a game:** the mod needs the first seconds of turning until it knows how far the camera
  turns, and longer until it knows the field of view. Until then it uses the numbers of the ini. Later starts begin with
  the numbers that were found. A new sensitivity, for example while aiming, was noticed after about 60 images
  of turning.
- **Parts of the scenery can be taken for the HUD.** They then stand still for a moment while the rest turns. That
  happened often on a test wall of hard black and white bars, with v2.4.3 and v2.5.0 too. How often it happens in real games
  is not known.
- **A see-through panel that appears** can break for up to four real images. For about ten
  more, slightly more of it is wrong than without learning (about 2.5% instead of 1.4% of the
  HUD pixels).
- **Dark see-through messages** such as the one of MFG Unlocker can show faint spots with
  Frame Generation. The text stays readable.
- **After closing a menu with Frame Generation**, it stays for the generated images until
  the next real one.
- **Sideways movement is not corrected** while Frame Generation is on, only turning.
- **V-Sync adds a delay.** Finished images wait for the screen.
- **Not tested:** v2.6.0 only ran in test programs and with recordings of games so far, not in a real game. Also not
  tested: RTX 40 and 50 with NVIDIA's own Frame Generation in a real game, AMD and Intel cards, a controller with the new
  search for the field of view, and the mouse listener with a mouse that sends more than 125 movements per second.
  Vulkan is not supported.
- **Do not use it in games with anti-cheat.**

## Using it with other mods

1. Leave `FrameGenCompat=0`. Only force a number if the menu shows the wrong one.
2. **ReShade:** keep ReShade as `dxgi.dll` and use `ReflexWarp.asi`. If you have no ASI loader,
   rename ReShade to `dxgi_chain.dll` and put `Proxy\dxgi.dll` next to it. Leave `ReShade.ini` in
   the folder: under another name ReShade only starts if that file is there.
3. **MFG Unlocker:** give each mod its own file name, for example MFG Unlocker as
   `version.dll` and ReflexWarp as `ReflexWarp.asi`.
4. **OptiScaler:** if a game still stops at the start, use `Proxy\dxgi.dll` of this mod and rename OptiScaler
   to `OptiScaler.asi` (needs an ASI loader). It also opens with `Insert`. Set `MenuHotkey=HOME` in
   `ReflexWarp.ini`. If its Frame Generation stays at 1x or stops after a change of the window,
   close RivaTuner (RTSS). That happens without this mod as well.
5. Use full screen or borderless full screen, and only one frame warp at a time.
6. **Silent Hill 2:** if FSR Frame Generation stays off although the menu says On, add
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
| Edges that swim in turns after some minutes of play | Camera, set the field of view of the game |

## Version history

| Version | Main change |
| --- | --- |
| 2.6.0 | Field of view found by itself, games that darken the edges of their picture, looking up or down, keeps the turn rate for the next start, shorter stop at the first start, six faults fixed, one could hang the graphics driver |
| 2.5.0 | No long freeze at the first start, fewer crashes and freezes at the start next to OptiScaler and Streamline, gentler outer strip in turns, DX12 windows that close right after an image, fewer steps back and forth with FSR Frame Generation, a small second window no longer takes the warp away when an image takes longer than 1.2 seconds |
| 2.4.3 | Games that stopped at the start or when their window changed, ReShade and other mods next to this one, steadier turns with a fast mouse on Windows 11 |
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

Run `build_v260.bat` with the Visual Studio 2022 Build Tools installed. After editing
`src\rw_shaders.h`, run `build\bake_shaders.bat` first. `QA.md` explains how it was
tested.
