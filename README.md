# BYTE DIET: the game that deletes itself

**You are a tiny web page. The modern web is bloated. Every time the bloat hits you, the game deletes a piece of its own source code for real.**

▶ **Play:** https://aivietnam-aio-felixdoit.github.io/byte-diet/ (or download `index.html` and open it, it works offline)

## Tracks
Built for **Minimalist Hack (100KB Jam)**. One file fits all three tracks:

| Track | How |
|---|---|
| **The 100KB Club** | The whole project is one `index.html`, about **10 KB** (limit 102,400 bytes). No libraries, no images, no fonts, no audio files. |
| **One-Button Wonder** | The only input is one button: Space / Enter / click / tap. It is used to start, to jump, to double jump and to restart. |
| **Offline Survival** | A single standalone file with zero network requests. Sound comes from Web Audio oscillators and the graphics from canvas. |

## How to play
1. Open `index.html` in any modern browser, on desktop or mobile.
2. Press any of the inputs to jump over `node_modules`, `4K hero.png`, `cookie banner`, `tracker.js` and other bloat.
3. Each hit runs a real deletion. The module's function is removed from the running page, its source turns red in the live source panel and disappears, and the size counter drops by its actual byte count.
4. You lose things in this order: **audio → particles → skyline → double jump → colors → the whole `<style>` tag**. After that, one more hit and you are at 0 bytes.

## How it works
- At load the page measures itself with `new Blob([document.documentElement.outerHTML]).size`.
- The deletable features live in one object `M`. The side panel prints `M[k].toString()`, so it shows real code, not a picture of code.
- A hit runs `delete M[k]`. The game checks `M.audio && M.audio(...)` and similar every frame, so the feature is gone for good. The last stage removes the `<style>` element from the DOM and the page falls back to raw browser defaults.
- The best distance is kept in `localStorage`.

## File size
```
index.html   ~10 KB  (the whole project)
```
Check it yourself: `wc -c index.html`

## License
MIT
