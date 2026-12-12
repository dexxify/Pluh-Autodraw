<h1 align="center">
  <img src="images/banner.png" alt="Pluh! Autodraw. Takes your mouse and draws your picture, stroke by stroke." width="100%">
</h1>

<p align="center">
  <a href="https://github.com/dexxify/Pluh-Autodraw/releases/latest/download/Pluh-Autodraw.exe"><img src="images/download.png" alt="Download for Windows" height="46"></a>
  &nbsp;
  <a href="https://discord.gg/D8tUbwWE3g"><img src="images/discord.png" alt="Join the Discord" height="46"></a>
</p>

<p align="center">
  One file for Windows 10 and 11 (64-bit). Nothing to install.<br>
  <a href="#draw-your-first-picture">Draw your first picture</a> ·
  <a href="#what-it-can-do">What it can do</a> ·
  <a href="#games-it-knows">Games</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="#disclaimer">Disclaimer</a>
</p>

Pluh! Autodraw moves your mouse to draw a picture in Roblox drawing games and in MS Paint. It splits the picture into colors, draws them one after another, and can switch colors and layers in the game for you.

<p align="center">
  <img src="images/drawing.gif" alt="Animation: a catgirl portrait drawn color by color, from the lightest color to the black outlines" width="420"><br>
  <sub>The program's own plan for this picture: 5,459 strokes in 14 colors. Sped up.</sub>
</p>

## Draw your first picture

1. **Open an image.** Use the Open image button, drop a file on the window, or paste with Ctrl+V.
2. **Choose the colors.** One color draws with whatever you have selected in the game. Color layers splits the picture into 2 to 48 colors.
3. **Choose the game** in the Game tab, if yours is in the list. Pick a brush or pen in the game yourself.
4. **Press Begin Drawing** and drag the preview to where the drawing should go.
5. **Press Left Shift** to start. Keep your hands off the mouse until it is done.

| Key | What it does |
|---|---|
| <kbd>Left Shift</kbd> | Start drawing |
| <kbd>Backslash</kbd> | Pause, and carry on from the same spot |
| <kbd>Left Alt</kbd> | Stop |

You can change the keys in Settings.

## What it can do

<picture>
  <source media="(prefers-color-scheme: light)" srcset="images/app-light.png">
  <img src="images/app-dark.png" alt="The main window: the picture on the left, the settings on the right, and the estimated drawing time above the Begin Drawing button" width="100%">
</picture>

### Colors that stay true

Small bright spots keep their color, like the red eyes here. Point at a color in the list to see where it is in the picture, and untick the ones you don't want drawn.

<img src="images/color-layers.png" alt="The layer list. The pointer is on a pink, and the pink inner hair is marked yellow in the picture" width="100%">

### Remove the background with one click

Transparent PNGs work as they are. For other pictures, point at the background: everything that would go is marked before you click.

<img src="images/pick-background.png" alt="Picking a background color: a magnifier shows the color code, and the area that would be removed is marked yellow" width="100%">

### Know what you get before you start

The Strokes view shows every line the mouse will draw. The time above Begin Drawing covers the whole job, including the clicks in the game that change colors and layers, and it updates as you change the settings.

<img src="images/stroke-plan.png" alt="The Strokes view: the portrait made of separate pen strokes, with thin grey lines where the pen is up" width="100%">

### Watch the time run down

While it draws, a small panel next to the picture shows how long is left, which color it is on and which stroke.

<p align="center">
  <img src="images/time-left.png" alt="A half-finished portrait with a small dark panel at its corner: 0:57 left, layer 13 of 14, stroke 336 of 838" width="480">
</p>

### Pick how the pen moves

Green is the path of the pen, grey is what gets filled. Auto picks between Zigzag fill and DFS for each color.

<img src="images/algorithms.png" alt="The same eyes drawn four ways: DFS, Zigzag fill, Centerline and Stipple dots" width="100%">

### And when things go wrong

- **Paused or stopped by accident?** Drawings can continue from the last finished stroke, even after a crash.
- **Fast strokes break into dots?** Max pen speed keeps them joined in games that stamp the brush once per frame.
- **Stray dots everywhere?** Skip specks joins them to the color around them.
- **Closing for today?** The program can keep your image and every setting for next time.

## Games it knows

<img align="right" src="images/game-profile.png" alt="The Game tab with the Free Draw profile selected" width="300">

A game profile clicks and types in the game between colors. Five come with the program.

**Enter each color and give it its own layer:**
- Free Draw
- Spray Paint
- Space Draw
- Blox Art Studio

**Enters each color, all on one canvas:**
- MS Paint

They are made for a maximized window at 1920 x 1080. Each profile's notes say what to have open in the game.

**Your game is not here?** Press New in the Game tab and add the steps yourself: click, type, press a key, wait. You can pick positions straight from the screen and test the steps before drawing.

<br clear="both">

## Good to know

- **Windows may warn you** that the file is from an unknown publisher, because the .exe is not code-signed. Each [release](https://github.com/dexxify/Pluh-Autodraw/releases) lists a SHA-256 checksum, so you can check that your download is the real one.
- **Your settings** are stored in `%LOCALAPPDATA%\AutoDraw`, the same folder AutoDraw uses.
- **The source code is not published.** This repository holds the releases, the changelog and the license notice.

## Disclaimer

> [!WARNING]
> **You use Pluh! Autodraw at your own risk.** Some games don't allow auto-drawing, and using it there can get you kicked or banned. Check the rules of a game before you draw in it.
>
> I am not responsible for bans, kicks, warnings, lost accounts, lost items, lost drawings or anything else that happens because you used this program.

## What's new in v1.1.1

- Time left for the whole drawing, shown while it draws.
- An accurate drawing time that learns the real speed of your PC.

### What's new in v1.1

- A redesigned window with dark and light themes and new icons.
- A better color split: bright colors stay bright, edges are clean, thin lines stay whole.
- Transparent backgrounds by default, shown as a checkerboard.
- A clear highlight while picking a background color, and after.

### What's new in v1.0

Color layers, game profiles, new drawing algorithms, pause and resume, and more. The full list for every version is in the [changelog](CHANGELOG.md).

## Contact

Questions, bugs or a game you want added: join the [Discord server](https://discord.gg/D8tUbwWE3g) or message **@pluhion** on Discord.

## Credits

Pluh! Autodraw is a fork of [AutoDraw](https://github.com/auto-draw/autodraw) Open Beta v2.2b by AlexDalas and Siydge (commit [`7825002`](https://github.com/auto-draw/autodraw/commit/7825002)), used under the MIT license. Thank you for the original program. They did not make or endorse this version.

The original copyright and license notice is in [LICENSE](LICENSE) and applies to their code. The program also uses Avalonia, SkiaSharp, SharpHook and Newtonsoft.Json, which are under the MIT license.

The catgirl is not our artwork and is not covered by that license. If you drew her, message @pluhion on Discord and we will credit you or take her down.
