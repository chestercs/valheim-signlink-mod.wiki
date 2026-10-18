# FAQ

**Do my friends need SignLink to see my pictures?**
No. A SignLink picture is ordinary sign text saved in the world, so every player sees it, with or without the mod.
Only the player who makes or edits pictures needs it. Animated pieces move for SignLink players; everyone else sees
their first frame.

**Does the server need anything?**
No. SignLink is client-side only: no server plugin, no config sync. A dedicated server does not need it.

**What happens if I uninstall it?**
The pictures stay as normal signs. Your images folder, thumbnails and settings can be deleted by hand if you like
(see [[Getting started|Getting-Started]]).

**Why does my picture look coarser on a server than in single player?**
On a server every player who walks up downloads the signs around them first, so SignLink keeps a shared world
playable: at most 300 KB on one sign and 600 KB for all SignLink signs within 100 m. A big picture then gets fewer,
bigger pixels. The *Max (multiplayer)* button picks the most detail that fits. See [[Multiplayer]] for side-by-side
comparisons.

**Where do my own pictures go?**
Into `SignLink/images` in the game's own data folder, next to your worlds (on Windows `%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\SignLink\images`) (PNG, JPG or GIF); until 1.0.2 it was `BepInEx/config/SignLink/images`, and 1.0.3 moves them over by itself. The *Open folder* button in the window opens it. Folders
inside it are fine: the list shows them, → opens one, ← goes back up, and a sign remembers its picture's folder. Six
public-domain paintings and a moving GIF are there to start with.

**My GIF moves for me but not for my friend. Why?**
A GIF's frames are not saved in the world: it moves on every computer that has the GIF file in its images folder (in
the same folder of it as yours).
Give your friends the file; everyone else sees its first frame. The built-in animated art pieces are different: their
frames are saved on the sign and move for every SignLink player.

**A friend without the mod pressed E on my picture and it broke.**
The game's own sign editor cuts long text to 50 characters when Enter is pressed (Escape leaves it alone). Protect
the sign with a ward, or hide the sign in a wall or the ground with only its picture out (3 Place slides the picture
along the sign). With SignLink, E opens SignLink instead.

**My GIF does not go on, or does not move.**
A GIF reads with up to 5 000 frames and 1 500 million pixels in all (about 720 frames of 1920 x 1080), and to move its
frames, shrunk to at most twice the sign's pixels (and 1024 a side), must fit in the GIF memory (256 MB; 512 or 1024 in
Settings › Playback; the same GIF on many signs counts once). A long one plays every second, third ... frame at the
same speed; one too big to move goes on as a still picture. The *Moving* row on 2 Content says which before you put it
on. A shorter or smaller GIF (fewer frames, or scaled down) moves.

**Big pictures make the game hitch for a moment when I walk up. Is that SignLink?**
No, it is the game building the text of a large sign, and it happens the same way without the mod. The download
itself does not stop the game. Smaller pictures and fewer of them in one place help.

**Can I put a picture on the floor or the ceiling?**
Yes: on 3 Place lay the sign face up for a floor or face down for a ceiling, and tilt or turn it as you like. A sign
is still a building piece and needs support, so a ceiling picture's sign has to touch the beam or floor it hangs
from.

**Does it work with a controller?**
No, keyboard and mouse only.

**Does SignLink open a port or talk to the internet?**
No. Since 1.0.3 it has no web server at all, and it never connects anywhere: everything goes through the game's own
sign texts.

**Can I use the art pieces in my own mod or pack?**
Yes. The code is MIT and the art library is CC BY 4.0: credit "SignLink by ChesTeRcs" when you share the pieces
themselves. Playing with them, screenshots and videos need no credit. See [[Credits and licence|Credits-and-Licence]].

**Where do I report a bug or suggest an idea?**
On [GitHub Issues](https://github.com/chestercs/valheim-signlink-mod/issues/new/choose): the bug report form asks for
the versions and the log, which makes it much faster to find. You can also comment on
[Nexus Mods](https://www.nexusmods.com/valheim/mods/4453).
