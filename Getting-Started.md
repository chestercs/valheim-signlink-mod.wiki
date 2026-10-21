# Getting started

## Install

**With a mod manager (recommended):** find **SignLink** in r2modman or the Thunderstore Mod Manager and install it,
or press *Install with Mod Manager* on [its Thunderstore page](https://thunderstore.io/c/valheim/p/PetyusPolisz/SignLink/).
BepInExPack Valheim comes with it.

**With Vortex:** *Mod Manager Download* on [the Nexus Mods page](https://www.nexusmods.com/valheim/mods/4453).

**By hand:** install [BepInExPack Valheim](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/), then
unpack `SignLink-1.1.0-nexus.zip` (from Nexus Mods or [Releases](https://github.com/chestercs/valheim-signlink-mod/releases))
into the Valheim folder. The mod ends up in `BepInEx/plugins/SignLink/`.

Your pictures go into `SignLink/images` in the game's data folder, next to your worlds (on Windows
`%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\SignLink\images`); the *Open folder* button takes you there.
Folders inside it work too: the Picture list shows them (→ opens one, ← goes back up). A sign remembers its picture's
folder, so friends who want your GIF to move should put the file in the same folder of their own.

All settings are on the window's *Settings* tab (see [Settings](#settings)); the file is `BepInEx/config/PetyusPolisz.SignLink.cfg`.

**Uninstall:** remove it in the mod manager, or delete `BepInEx/plugins/SignLink/`. Your pictures stay as ordinary
signs. If you like, also delete the `SignLink` folder in the game's data folder (your images), `BepInEx/cache/SignLink/`
(thumbnails) and `BepInEx/config/PetyusPolisz.SignLink.cfg`.


## Your first picture

Build a sign where you want the picture, then press **Page Up** (or type `/signlink` in the chat). The window takes
you through three steps:

1. **1 Sign:** press *Select sign* and click your sign, or pick it from *Signs nearby*.
2. **2 Content:** choose an art piece or one of your pictures, or write a text. You see it on the sign straight away
   (only you, for now), and the *Summary* tells you how big it is and, on a server, whether it fits.
3. **3 Place:** set its size and place, stand it up, lay it down or tilt it. A highlight in the world shows where it
   goes: green where it will show, red where a wall or a floor would hide it. Press the button at the bottom and it's
   up for everyone. Until then nothing changes, and *Undo changes* throws your edits away.

Every slider also takes a typed number, **Shift + mouse wheel** moves it in fine steps, and the arrow keys nudge the
sign itself. You can walk around with the window open, and hold the **right mouse button** to look around.

<p align="center">
  <img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-steps.gif" width="100%" alt="The three steps: an empty sign, a picture picked, sized, and on the wall">
</p>

<table>
  <tr>
    <td width="33%"><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-1-sign.jpg" alt="Step 1: the Sign tab"><br><sub><b>1 Sign:</b> what the sign holds; Clear, Copy, Paste and Delete.</sub></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-2-content.jpg" alt="Step 2: the Content tab with a picture picked"><br><sub><b>2 Content:</b> the picture, its resolution, its light and the Summary.</sub></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-3-place.jpg" alt="Step 3: the Place tab with the highlight in the world"><br><sub><b>3 Place:</b> size, place and tilt, with the highlight in the world.</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-4-playing.jpg" alt="The Playing tab with the moving pictures nearby"><br><sub><b>Playing:</b> the moving pictures around you, each with Pause.</sub></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-5-settings.jpg" alt="The Settings tab with the language list open"><br><sub><b>Settings:</b> language, look, text size, hotkey and more.</sub></td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-themes.jpg" alt="The window in the Classic and the Nordic look, side by side"><br><sub><b>Two looks:</b> Classic and Nordic.</sub></td>
    <td><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-languages.jpg" alt="The window in Russian and in Chinese, side by side"><br><sub><b>Your language:</b> Русский and 简体中文 shown here.</sub></td>
  </tr>
</table>


## Settings

Everything is on the window's *Settings* tab, and changes take effect at once:

- **Window:** language, look (Classic or Nordic), text size, how see-through the window is, its size, and the key
  that opens it (Page Up; click it to choose another).
- **Sign options:** whether signs and the place a picture goes are outlined in the world while the window is open.
- **Pictures:** keep a PNG's see-through parts empty, and fine size steps for the Width.
- **Playback:** how far away moving pictures keep playing, and how much memory moving GIFs may use (256, 512 or
  1024 MB).
- **Reset to defaults** puts everything back.


Next: the **[[Player guide|Player-Guide]]** walks through every step and setting.
