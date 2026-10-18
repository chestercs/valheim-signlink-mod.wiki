# Getting started

## Install

**With a mod manager (recommended):** find **SignLink** in r2modman or the Thunderstore Mod Manager and install it,
or press *Install with Mod Manager* on [its Thunderstore page](https://thunderstore.io/c/valheim/p/PetyusPolisz/SignLink/).
BepInExPack Valheim comes with it as a dependency.

**With Vortex:** *Mod Manager Download* on [the Nexus Mods page](https://www.nexusmods.com/valheim/mods/4453).

**By hand:** install [BepInExPack Valheim](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/), then
unpack `SignLink-1.0.3-nexus.zip` (from Nexus Mods or [Releases](https://github.com/chestercs/valheim-signlink-mod/releases))
into the Valheim folder: the mod goes to `BepInEx/plugins/SignLink/`.

Put your pictures into `SignLink/images` in the game's own data folder, next to your worlds (on Windows `%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\SignLink\images`). The *Open folder* button in the window opens it. Folders inside
it work too: copy a whole folder in, and the Picture list shows it (→ opens a folder, ← goes back up). A sign remembers
its picture's folder, so friends want the file in the same folder of their own images folder.

All settings are in the window's *Settings* tab (the file is `BepInEx/config/PetyusPolisz.SignLink.cfg`). The full
player guide, every setting and its default, is in [`mod/package/README.md`](Player-Guide).

**Uninstall:** remove it in the mod manager, or delete `BepInEx/plugins/SignLink.dll`. The pictures stay as ordinary
signs. Optional: delete the `SignLink` folder in the game's data folder (your images), `BepInEx/cache/SignLink/`
(thumbnails) and `BepInEx/config/PetyusPolisz.SignLink.cfg`.


## Your first picture

Build a sign where the picture should go, then press **PageUp** (or type `/signlink` in the chat). The window walks
you through three steps:

1. **Sign:** click a sign, use *Pick in view*, or choose one from *Signs nearby*.
2. **Content:** pick a built-in piece, pick a picture, or write a text. A live preview shows it on the sign, for you
   only, together with what it costs.
3. **Place:** two groups, *Content* (its place and size) and *Sign* (how the sign stands, tilts and turns, and fine
   steps to move it). A highlight in the world shows where it will go: green where it will show, red where a wall or
   a floor would hide it. Then press the button at the bottom: it says what changes, *Update content*, *Update sign*
   or both. Nothing goes on the sign before that, and *Undo changes* drops everything not applied yet.

Fine-tuning is built in: every slider takes a typed value, **Shift + mouse wheel** moves a slider by a fine step, and
the arrow keys nudge the sign itself. You can walk, run and jump with the window open. The full walkthrough, every
setting and its default are in the [player guide](Player-Guide).

<p align="center">
  <img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-steps.gif" width="100%" alt="The three steps: pick a sign, pick a picture, place it">
</p>

<table>
  <tr>
    <td width="33%"><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-1-sign.jpg" alt="Step 1: the Sign tab"><br><sub><b>1 Sign:</b> what the sign holds, what it costs, whether it fits a server.</sub></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-2-content.jpg" alt="Step 2: the Content tab with a picture picked"><br><sub><b>2 Content:</b> the picture, its resolution (Max for a server), light and cost.</sub></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/window-3-place.jpg" alt="Step 3: the Place tab with the highlight in the world"><br><sub><b>3 Place:</b> the Content and Sign groups; a tilt shown in the world, green where it shows and red where it hides, before the button puts it on.</sub></td>
  </tr>
</table>


Next: the **[[Player guide|Player-Guide]]** walks through every step and setting.
