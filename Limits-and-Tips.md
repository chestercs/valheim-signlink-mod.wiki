# Limits and tips

SignLink stays inside what the game itself can do. It is honest about it (the measured numbers are in
[what a sign can hold](What-a-Sign-Can-Hold) and [how sign text renders](https://github.com/chestercs/valheim-signlink-mod/blob/main/docs/sign-rendering.md)):

- **A sign's pixel budget is fixed.** A sign shows at most 50 000 pixels. Bigger pictures use stacked copies of the
  sign, and in multiplayer the size limits above decide how much detail fits.
- **Big pictures take a moment to appear** when a player walks up: roughly 13 µs per pixel on every player's
  computer, after the download (at most about 150 KB/s on a server).
- **GIFs move only where the file is.** The frames are not saved in the world, so a GIF moves on the computers that
  have it in their `images` folder; everyone else sees its first frame.
- **How big a GIF can be.** A GIF reads with up to 5 000 frames and 1 500 million pixels in all (about 720 frames of
  1920 x 1080). To move, its frames are shrunk to at most twice the sign's pixels (and 1024 a side; SignLink 1.0.2); every moving GIF
  shares the GIF memory (256 MB; 512 or 1024 in Settings › Playback on a PC with the RAM), the same GIF on many signs
  counting once. A GIF whose frames at that size pass about four fifths of it (200 MB of 256) plays fewer of them (every second, third ...,
  at the same speed); one too big to move goes on as a still picture. The Moving row on 2 Content says which before
  you put it on. A GIF beside you takes the room of GIFs idle far away or paused, and one that waits for room starts
  the moment room frees.
- **The vanilla sign editor cuts long text.** A player without SignLink who presses E on a picture sign and then
  Enter cuts it to 50 characters. Escape leaves it alone. Such a player's game also slows down while the crosshair
  rests on a picture sign's board up close (the game reads the whole picture for its hover hint: about 150 ms a
  frame for a 222 KB picture). With SignLink, E opens SignLink instead, and looking at a
  picture sign shows one short line instead of its whole text. Tip: hide the
  sign in a wall or the ground with only its picture out (3 Place slides the picture along the sign): there is no
  sign to aim at, and players without SignLink do not see its post or its raw text.
- **A sign is still a building piece.** It needs support like any other: a sign left floating breaks. A ceiling
  picture's sign has to touch the beam or floor it hangs from.
- **A picture lies on its sign's face.** Whatever stands in front of that face, such as the beams of a log wall,
  shows through it. The red part of the highlight shows this before you place anything; build the sign clear of
  them.
- **Signs take the scene's light by default.** In the shade a label is dark; set it to *Glowing* to read it day and
  night.
- **Keyboard and mouse only.** No controller support.
- **Client-side only.** A dedicated server does not need it.
