# Pluh! Autodraw

Pluh! Autodraw draws images for you by moving the mouse, in drawing games (Roblox and others) and in apps like MS Paint. It can split a picture into color layers and switch colors in the game between layers on its own.

**Download:** get `Pluh-Autodraw.exe` from the [latest release](../../releases/latest). It is a single file for Windows 10/11 (64-bit), with nothing to install.

The source code of Pluh! Autodraw is not published. This repository holds the releases, the changelog and the license notice.

## Based on AutoDraw

Pluh! Autodraw is a fork of [AutoDraw](https://github.com/auto-draw/autodraw) by AlexDalas and Siydge, released under the MIT license.

| | |
|---|---|
| Forked from | [auto-draw/autodraw](https://github.com/auto-draw/autodraw) |
| Based on version | AutoDraw Open Beta **v2.2b** |
| Upstream commit | [`7825002`](https://github.com/auto-draw/autodraw/commit/7825002) ("Update README.md") |
| This version | Pluh! Autodraw **v1.0** |

Thanks to the AutoDraw authors for the original program. Pluh! Autodraw is not made or endorsed by them.

## What's new in v1.0

### Color drawing
- **Color layers:** splits the picture into 2 to 48 colors and draws them one after another.
- **Four ways to pick the colors:** Balanced (k-means), Keep small details (median cut), Exact colors (most common) and Basic palette.
- **Clean up:** merges near-identical colors and smooths texture into solid areas, so drawings take fewer strokes.
- **Layer list:** untick a layer to leave that color out.
- **Opacity:** each layer knows its average opacity, for games with an opacity slider.

### Game profiles
- A profile is a list of steps that runs in the game: click, type, press keys, wait. They run at the start, before each color layer, at the end, and around the fill tool.
- `{hex}`, `{#hex}`, `{opacity}` and other values are filled in per layer, so a profile can type the next color into the game's color box.
- **Pick** a position on screen instead of typing coordinates, and **Test steps** before drawing.
- **Layer steps** can be switched off for games without layers.
- **Move per layer** clicks the next row of a game's layer list for each new color. **Skip on the first color** draws the first color on the layer the game already has.
- **Speed presets:** save interval, click delay, algorithm and brush size into a profile.
- **Window match:** picks a profile automatically when its window title matches the active window.
- Ready-made profiles for Space Draw, Free Draw, Spray Paint, Blox Art Studio and MS Paint.
- Input that Roblox games accept: the cursor glides into place instead of jumping, clicks focus the game window first, and keys are sent as real key presses.

### Drawing
- **New algorithms:** Zigzag fill, Centerline (draws thick lines as one stroke down the middle), Stipple (dots), and Auto (picks per layer by line thickness). DFS and Edge-Following are still there.
- **Show stroke plan and time:** the canvas shows the stroke order and an estimated drawing time before you start.
- **Game brush size:** spaces strokes to match the game's brush, so fills take far fewer strokes.
- **Adaptive speed:** short hops between strokes are quick; straight lines go faster and tight curves slower.
- **Max pen speed:** for games that stamp the brush once per frame (like Spray Paint), so fast strokes stay joined instead of becoming separate circles.
- **Skip specks:** leaves out tiny stray dots. In color drawings they are merged into the surrounding color, so no white holes are left.
- **Use the game's fill tool:** draws only outlines, then clicks inside each shape with the fill tool.
- **Lift the pen every N seconds,** so one undo in the game removes only a little.
- **Shortest travel order** and **Straighten strokes** options.
- **Shading:** hatching or dithering for one-color games.

### Running a drawing
- **Pause and resume:** press the pause key (Backslash by default) to pause, change settings, and carry on from the same spot. A small panel shows Resume and Stop.
- **Resume after a stop or crash:** progress is saved while drawing, and a banner offers to continue from the last finished stroke.

### Images
- **Background removal by color key:** click the background to pick its color, with a tolerance slider and "connected only" option. Transparent PNGs are kept transparent.
- Drag and drop images onto the window, and paste PNGs from the clipboard.
- **Remembers your last image and every setting** between runs. On close you choose to keep them or reset everything.

## Changed
- New interface design for the main window.
- The "Skip white background" switch is replaced by the background color key.
- Luminance threshold sliders update the preview live.
- Fixed the preview opening twice.
- The program can run as a single .exe without its sample theme folder next to it.

## Removed
- The experimental Automation tab (replaced by game profiles).

## Default keys
| Action | Key |
|---|---|
| Start drawing | Left Shift (can be changed in settings) |
| Stop | Left Alt |
| Pause / resume | Backslash |

## Notes
- Windows may warn that the file is from an unknown publisher, because the .exe is not code-signed.
- Settings, profiles and saved sessions are stored in `%LOCALAPPDATA%\AutoDraw`, the same folder AutoDraw uses.
- Using auto-drawing tools may be against the rules of some games. Check before you use it.

## License
Pluh! Autodraw contains code from AutoDraw, used under the MIT license. The original copyright and license notice is in [LICENSE](LICENSE) and applies to that code. The program also uses Avalonia, SkiaSharp, SharpHook and Newtonsoft.Json, which are under the MIT license.
