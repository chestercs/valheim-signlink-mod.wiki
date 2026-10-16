# Multiplayer

A picture is data that every player near it has to download, and the buildings around it wait behind it. SignLink
keeps a shared world playable:

- **At most 300 KB on one sign** and **600 KB for all SignLink signs within 100 m**, everyone's together. A bar in
  the window shows how full the area is, and the window tells you the cost and the download wait before you place
  anything.
- Every sign stays well under the 512 KiB a sign can carry over the network.
- **Wards are respected.** Building and editing follow the game's own rules.
- Single player has none of these limits.

Why these numbers, and what the game itself allows, is in [what a sign can hold](What-a-Sign-Can-Hold).

### What 300 KB looks like

Big pictures in single player stack several copies of the sign for more detail. In multiplayer one sign has to do it,
so the same picture gets fewer, bigger pixels. Each sheet below shows the same scene from the same camera, one shot
after the other: single player on the left, the 300 KB multiplayer version on the right, the whole scene on top and a
close-up below.

<p align="center">
  <img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/cmp-framed-painting.jpg" width="100%" alt="The Starry Night in a frame at night: 640 px on 11 signs (4324 KB) on the left, 160 px on 1 sign (262 KB) on the right">
  <br><sub><b>Framed painting, 4 m, glowing, at night.</b> Single player: 640 px, 11 signs, 4324 KB. Multiplayer: 160 px, 1 sign, 262 KB.</sub>
</p>

From a few steps away the two are hard to tell apart; up close, the multiplayer one is a mosaic. Small pictures cost
far less than 300 KB and look exactly the same in both: the labels, glyph art, the pixel-art cat and the window
screenshots above are all multiplayer-sized already.

<details>
<summary><b>More comparisons</b>: floor, ceiling, easel, transparency, light</summary>
<br>

<img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/cmp-floor-mural.jpg" width="100%" alt="The Great Wave on the floor: 640 px on 10 signs against 160 px on 1 sign">
<sub><b>Floor mural, 6 m.</b> Single player: 640 px, 10 signs, 3678 KB. Multiplayer: 160 px, 1 sign, 222 KB.</sub>
<br><br>

<img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/cmp-ceiling-up.jpg" width="100%" alt="The Creation of Adam on a ceiling: 576 px on 6 signs against 192 px on 1 sign">
<sub><b>Ceiling fresco, 3.6 m.</b> Single player: 576 px, 6 signs, 2006 KB. Multiplayer: 192 px, 1 sign, 217 KB.</sub>
<br><br>

<img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/cmp-easel-tilt.jpg" width="100%" alt="A Valkyrie painting tilted on an easel: 448 px on 9 signs against 112 px on 1 sign">
<sub><b>Tilted on an easel, 1.4 m.</b> Single player: 448 px, 9 signs, 3229 KB. Multiplayer: 112 px, 1 sign, 197 KB.</sub>
<br><br>

<img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/cmp-transparency-b.jpg" width="100%" alt="A shield emblem with a halo on stone, nearly identical on both sides">
<sub><b>Transparency, 2.6 m.</b> Single player: 206 px, 302 KB. Multiplayer: 204 px, 297 KB. A picture near the limit loses
next to nothing.</sub>
<br><br>

<img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/cmp-glow-vs-lit.jpg" width="100%" alt="The framed painting glowing and lit by the scene, by day and by night, single player against multiplayer">
<sub><b>Glowing or lit by the scene, by day and by night.</b> Single player: 640 px, 4324 KB. Multiplayer: 160 px, 262 KB.
Lit by the scene, the one-sign picture comes out a little brighter than the stack of eleven.</sub>

</details>

How the multiplayer versions were made: the same width as the original, and the most detail that keeps the sign under
294 KB, which is what the window's *Max (multiplayer)* button aims for. Pixel sizes come in fixed steps, so the next step up often no
longer fits: the Valkyrie at 149 px would be 349 KB, so it is 112 px at 197 KB.

The area limit matters more than the sign limit. Two pictures this size fill the 600 KB of one spot, so on a server,
plan a gallery as a few big pieces and many small ones.

<p align="center">
  <a href="Art-Library"><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/art/animals.gif" width="49%" alt="Animated pixel animals of Valheim: boar, deer, neck, lox, wolf and more"></a>
  <a href="Art-Library"><img src="https://raw.githubusercontent.com/chestercs/valheim-signlink-mod/main/docs/media/art/scenes.gif" width="49%" alt="Animated pixel scenes from Valheim"></a>
</p>
<p align="center">
  <b>204 ready-made art pieces come with the mod, and 150 of them are animated.</b><br>
  🎞️ <a href="Art-Library"><b>See them all in the art showcase</b></a>
</p>
