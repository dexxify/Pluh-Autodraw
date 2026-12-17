# Changelog

## v1.2.1

- Fixed a crash when starting a drawing.
- Errors are now shown and saved in crash.txt, so they can be reported.

## v1.2.0

- **New themes.** Ten new looks with drawn characters, cats, snow and rain. Click one and it is on. They are downloaded from GitHub when you pick them, so the app stays small.
- **Updates in the app.** It tells you when a new version is out and installs it with one click.
- **Placing the picture** now shows your start and stop keys, and has an X to cancel.
- The mouse wheel over a closed list scrolls the page and no longer changes the choice.
- A new interval set while paused counts as soon as you resume, also in the middle of a stroke.
- Softer look with short, smooth movements. They are off when Windows animations are off.
- The theme code editor is gone. Themes made with it no longer load.

## v1.1.5

- The start key is Right Alt by default.

## v1.1.4

- The drawing time shows up much faster after you change something.
- The Strokes view is drawn on all processor cores.

## v1.1.3

- Number boxes such as the interval no longer put a 0 back when you clear them.
- A fresh start now draws at the speed shown in the boxes.

## v1.1.2

- A new logo and app icon.
- The file name now includes the version.
- Newer .NET runtime (8.0.34) with the latest security fixes.

## v1.1.1

- **Time left while drawing.** The panel next to the drawing now counts down to the end of the whole drawing. It follows the strokes as they are drawn and waits while you pause.
- **The drawing time is accurate.** It used to count only the waits from your speed settings, so fast drawings showed a few seconds and took far longer. Now it counts every mouse move, the start delay, and everything a game profile clicks and types to change colors and layers.
- Each drawing is timed, and the next estimate uses the real speed of your PC.
- The panel has a dark background, so you can read it on any game. It also says when the program is changing colors.
- All colors are planned before the first stroke, several at once.

## v1.1

### Colors
- Small, bright colors now survive the color split. Red eyes stay red instead of turning a dull pink, and a gold bracelet stays gold.
- Each layer uses the color most of its pixels really have, not the average of the whole area.
- Colors are compared the way the eye sees them.
- Cleaner edges: the blurry pixels between two areas no longer become muddy strips of their own, and thin lines stay whole.
- Colors you untick stay unticked when you change another setting.

### Interface
- Redesigned from scratch, with dark and light themes and a new icon set.
- The canvas has three views: Original, Result and Strokes. It has its own zoom, and an actual-size and a fit button.
- Images are processed as soon as you open them or change a setting. The Process button is gone.
- The estimated drawing time is always visible above Begin Drawing.
- Settings are grouped into four tabs: Image, Strokes, Speed and Game. Longer explanations are behind the "?" buttons.
- Point at a color in the layer list to see where it is in the picture. All and None buttons tick or untick every color.

### Background
- The background now starts on Transparent only. Nothing is removed from your picture until you ask for it.
- Transparent areas show a checkerboard, with a dark version for pale pictures.
- Picking a background color shows a magnifier with the color code and marks everything that would be removed before you click.
- After you pick, a ring marks the spot and a dashed line marks the removed area.

### Fixes
- Very long numbers in a number box no longer crash the program.
- Number boxes no longer keep showing letters after removing them.
- Enter and Esc answer dialogs right away, without clicking them first.

## v1.0

The first release, based on AutoDraw Open Beta v2.2b.

### Color drawing
- **Color layers:** splits the picture into 2 to 48 colors and draws them one after another.
- **Four ways to pick the colors:** Balanced, Keep small details, Exact colors and Basic palette.
- **Clean up:** merges nearly identical colors and smooths texture into solid areas, so drawings take fewer strokes.
- **Layer list:** untick a color to leave it out.
- **Opacity:** each layer knows its average opacity, for games with an opacity slider.

### Game profiles
- A profile is a list of steps that runs in the game: click, type, press keys, wait. Steps run at the start, before each color, at the end, and around the fill tool.
- `{hex}`, `{#hex}`, `{opacity}` and other values are filled in for each color, so a profile can type the next color into the game's color box.
- **Pick** a position on screen instead of typing coordinates, and **Test steps** before drawing.
- **Layer steps** can be switched off for games without layers.
- **Move per layer** clicks the next row of a game's layer list for each new color. **Skip on the first color** draws the first color on the layer the game already has.
- **Speed presets:** save interval, click delay, algorithm and brush size into a profile.
- **Window match:** picks a profile by itself when its window title matches the active window.
- Ready-made profiles for Space Draw, Free Draw, Spray Paint, Blox Art Studio and MS Paint.
- Input that Roblox games accept: the cursor glides into place instead of jumping, clicks focus the game window first, and keys are sent as real key presses.

### Drawing
- **New algorithms:** Zigzag fill, Centerline (draws thick lines as one stroke down the middle), Stipple (dots) and Auto (picks one per layer by line thickness). DFS and Edge-Following are still there.
- **Stroke plan:** shows the strokes and an estimated drawing time before you start.
- **Game brush size:** spaces strokes to match the game's brush, so fills take far fewer strokes.
- **Adaptive speed:** straight lines go faster and tight curves slower.
- **Max pen speed:** for games that stamp the brush once per frame, so fast strokes stay joined instead of becoming separate circles.
- **Skip specks:** leaves out tiny stray dots. In color drawings they join the color around them, so no white holes are left.
- **Use the game's fill tool:** draws only outlines, then clicks inside each shape with the fill tool.
- **Lift the pen every N seconds,** so one undo in the game removes only a little.
- **Shortest travel order** and **Straighten strokes.**
- **Shading:** hatching or dithering for one-color games.

### Running a drawing
- **Pause and resume:** pause, change settings, and carry on from the same spot.
- **Resume after a stop or crash:** progress is saved while drawing, and a banner offers to continue from the last finished stroke.

### Images
- **Background removal by color,** with a tolerance slider. Transparent PNGs stay transparent.
- Drag and drop images onto the window, and paste PNGs from the clipboard.
- **Remembers your last image and every setting** between runs. On closing you choose to keep them or reset everything.

### Changed from AutoDraw
- The "Skip white background" switch is replaced by the background color.
- Luminance threshold sliders update the preview live.
- Fixed the preview opening twice.
- The program runs as a single .exe without its sample theme folder next to it.
- The experimental Automation tab is removed. Game profiles replace it.
