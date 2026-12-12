<p align="center">
  <img src="images/banner.png" alt="Pluh! Autodraw. Auto draw any picture in Roblox. Three anime characters drawn by the program." width="100%">
</p>

<h3 align="center">Free Roblox auto draw bot for Windows: your mouse draws any image in Free Draw, Spray Paint and more</h3>

<p align="center">
  <a href="https://github.com/dexxify/Pluh-Autodraw/releases/download/v1.2.0/Pluh-Autodraw-v1.2.0.exe"><img src="images/download.png" alt="Download for Windows" height="46"></a>
  &nbsp;
  <a href="https://discord.gg/D8tUbwWE3g"><img src="images/discord.png" alt="Join the Discord" height="46"></a>
</p>

<p align="center">
  One file for Windows 10 and 11. Nothing to install.<br>
  <a href="https://dexxify.github.io/Pluh-Autodraw/">Website</a> ·
  <a href="#draw-your-first-picture">How to start</a> ·
  <a href="#where-it-works">Where it works</a> ·
  <a href="https://www.virustotal.com/gui/file/5557d948413eea862cfc2a2c824be5b4e5587490735ab30fe93ba08149c68d7b">VirusTotal scan</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="#disclaimer">Disclaimer</a>
</p>

<p align="center">
  <img src="images/drawing.gif" alt="Animation: three anime portraits drawn color by color at the same time" width="100%"><br>
  <sub>The program's own strokes for these three pictures, sped up.</sub>
</p>

## Draw your first picture

**In the app**

1. **Open an image.** Drop it on the window, or paste it.
2. **Pick the colors.** One color, or 2 to 48 color layers.
3. **Choose your game** in the Game tab. Skip this if it isn't in the list.
4. **Press Begin Drawing**, then drag the preview into place.

**In Roblox**

5. **Click into Roblox** on an empty spot. It has to be the active window, or nothing gets drawn.
6. **Press <kbd>Right Alt</kbd>**, let go of the mouse, and it draws.

<kbd>Backslash</kbd> pauses and <kbd>Left Alt</kbd> stops, so don't use Alt+Tab to get into Roblox. You can change the keys in Settings.

## What it can do

<picture>
  <source media="(prefers-color-scheme: light)" srcset="images/app-light.png">
  <img src="images/app-dark.png" alt="The main window: the picture on the left, the settings on the right, and the drawing time above the Begin Drawing button" width="100%">
</picture>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="images/color-layers.png" alt="The layer list: pointing at a pink marks the pink hair in the picture" width="100%"><br>
      <b>Colors that stay true</b><br>
      Small bright spots survive. Point at a color to find it in the picture, untick it to skip it.
    </td>
    <td width="50%" valign="top">
      <img src="images/pick-background.png" alt="Picking a background color: everything that would go is marked yellow" width="100%"><br>
      <b>Background gone in one click</b><br>
      See what goes before you click. Transparent PNGs work as they are.
    </td>
  </tr>
</table>

<img src="images/algorithms.png" alt="The same eyes drawn four ways: DFS, Zigzag fill, Centerline and Stipple dots" width="100%">

<img align="right" src="images/time-left.png" alt="A half-finished portrait with a small panel at its corner: 0:57 left, layer 13 of 14, stroke 336 of 838" width="320">

**Four ways to move the pen.** Auto picks a good one for each color.

**The real time, up front.** It includes the color and layer changes, and counts down while it draws.

**Pause, stop, continue.** Even after a crash, it carries on from the last finished stroke.

**Every line, before you start.** The Strokes view shows what the mouse will do.

<br clear="both">

<img src="images/themes.webp" alt="The app in four themes: Rainy Night, Kiki, Storybook and Ginger Cat" width="100%">

**Twelve looks.** Some have rain, snow or petals that move. One click to change.

## Where it works

**Made for Roblox drawing games.** These have a ready-made setup that changes colors and layers for you:

| Free Draw | Spray Paint | Space Draw | Blox Art Studio |
|---|---|---|---|

**Any other game works too**, as long as you draw in it with the mouse. Use one color right away, or make your own setup in the Game tab.

The ready-made setups expect Roblox maximized at 1920 x 1080.

## Good to know

- **Windows may warn you** about an unknown publisher, because the program is not code-signed.
- **Check it yourself:** the release notes have a VirusTotal scan and a SHA-256 checksum.
- **Updates:** the app tells you when a new version is out and installs it with one click.
- **The source code is not published.** Your settings are in `%LOCALAPPDATA%\AutoDraw`.

## Disclaimer

> [!WARNING]
> **You use Pluh! Autodraw at your own risk.** Some games don't allow auto-drawing and may kick or ban you. Check the rules first.
>
> I am not responsible for bans, kicks, lost accounts, lost items, lost drawings or anything else that happens because you used this program.

<a name="whats-new-in-v10"></a>

## Contact and credits

Questions, bugs or a game you want added: [Discord server](https://discord.gg/D8tUbwWE3g), or **@pluhion** on Discord. New in each version: [changelog](CHANGELOG.md).

**Art:** the blue-haired character is by [TheVoidful](https://thevoidful.newgrounds.com) on Newgrounds. I don't know who made the other two. None of it is my work or covered by the license. If one is yours, message @pluhion and I will credit you or take it down. The theme pictures are by David Revoy ([credits](themes/CREDITS.md)).

**Program:** a fork of [AutoDraw](https://github.com/auto-draw/autodraw) v2.2b by AlexDalas and Siydge, who did not make or endorse this version. Their [license](LICENSE) applies to their code. The libraries it contains are in the [third-party notices](THIRD-PARTY-NOTICES.md). [Privacy and legal](https://dexxify.github.io/Pluh-Autodraw/privacy.html)
