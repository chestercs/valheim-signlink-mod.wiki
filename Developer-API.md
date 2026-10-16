# Developer API

SignLink has an optional HTTP API built in, for people who like to script their worlds. It is **off by default**;
players never need it. Switch it on in *Settings* and every request needs the password the window shows.

**What it is for:**

- **A browser page for pictures.** With the API on, `http://127.0.0.1:8417/` opens an import page served by the mod
  itself: pick the sign under your crosshair, drop a picture, set its size and pose, place it. With network access on,
  a phone on your home network can do it too.
- **Your own tools.** Write any text of any length to a sign, read signs back, list the signs around you, place a
  picture with all the window's options (size, pose, place, light, transparency), give a sign a pose, clone and delete
  stacks.
- **Animation.** Play text frames over several signs on one clock, or store them on the signs so every SignLink player
  plays them, after restarts too (players without the mod see the first frame). Or stream raw RGB frames as a
  "screen" over a sign: smooth video for SignLink players, the still underneath for everyone else.
- **Art pipelines.** This repository's own sign-art toolkit talks to the game through it: the art is designed and
  checked outside the game, then written live.

**Ideas to build on it.** Anything that can send an HTTP request can put something on a sign: a small script, a
home server, a Discord bot. A few ideas, none of them built in:

- 🕰️ **A real clock** on the wall of the great hall, or a countdown to the next game night.
- 📊 **A server board:** who is online, the day count, the last boss down, from the server's log.
- 💬 **A Discord wall:** the newest messages of a channel, or announcements, on a sign in the base.
- 🎥 **Stream overlays in the world:** viewers' chat, a poll's results or the latest follower on a sign behind you.
- 🖼️ **A photo frame:** a slideshow from a folder, a new picture every few minutes.
- 🌦️ **Real weather** or the news headlines on a notice board in the village.
- 🏆 **A scoreboard:** deaths, kills or crafted items per player, kept by a script that reads the logs.
- 🧬 **Generative art:** the Game of Life, a plasma effect or a fractal running on a stack of signs.
- 🎵 **A music visualiser** as a screen over a sign (smooth for SignLink players, a still for everyone else).
- 🗓️ **A group board:** the week's plans or a shared to-do list, edited from a phone.

Players without SignLink see a changed sign within about 2 s, the game's own pace; SignLink players can follow faster.
Every write obeys the same limits as the window.

**Why it is safe to leave in:**

- It listens on this computer only. Network access answers local networks only (home, Tailscale), never the internet.
- A password on every request; five wrong ones in a minute lock that address out for a minute.
- No cross-site access from web pages, strict limits on request sizes and timings, and a host check against DNS
  rebinding.
- It touches signs and nothing else, and it obeys the same rules as the window: wards, the multiplayer size limits,
  the 400 KB cap per sign.

📖 **[The API reference](API-Reference)**: every route with its parameters, answers and `curl` and Python examples. The
same as an OpenAPI 3.1 spec, [`docs/openapi.yaml`](https://github.com/chestercs/valheim-signlink-mod/blob/main/docs/openapi.yaml), to open in Swagger Editor, Postman or Insomnia
or to generate a client from. The full security model is in [`mod/README.md`](https://github.com/chestercs/valheim-signlink-mod/blob/main/mod/README.md#security).


The full list of routes is on the **[[API reference|API-Reference]]** page.
