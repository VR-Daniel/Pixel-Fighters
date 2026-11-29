# Pixel Fighters

**▶ Play it here: [vr-daniel.github.io/Pixel-Fighters](https://vr-daniel.github.io/Pixel-Fighters)**

Pixel Fighters is a mini game I made because I didn't feel like working. The idea was just to put my friends into street fights, but it ended up being a lot of fun, so I kept adding (and hope to keep adding) a ton of features.

The game is 99% AI and 1% human ambition. The code was written by Claude, the music by Gemini and the visuals by ChatGPT. There isn't much merit here beyond being fun.

## What's inside

- **16 fighters** and **10 stages** for now (more may be added over time).
- **1P vs CPU** or **2P** on the same computer.
- **Game modes:** Classic and No Limit (Campaign coming soon).
- Spirit animal special attacks, fury mode, and stage music and ambient sounds.
- Keyboard and gamepad support.

## Running it locally

The game runs in the browser, but it needs to be served by a local web server (opening `index.html` directly from your folder won't load the fighters). From the game folder:

```
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).
