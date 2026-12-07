<p align="center"><img src="docs/banner.svg" alt="Byte Diet: the game that deletes itself" width="100%"></p>

# Byte Diet

**A one-button browser game where you play a tiny web page, and every hit from the bloated web deletes a real piece of the game's own source code.**

[![Play](https://img.shields.io/badge/play-in%20browser-39ff88?style=flat-square)](https://aivietnam-aio-felixdoit.github.io/byte-diet/)
[![Video](https://img.shields.io/badge/demo-1:32%20video-e8432e?style=flat-square&logo=youtube&logoColor=white)](https://youtu.be/pCdeWcanDG4)
[![Size](https://img.shields.io/badge/index.html-10,246%20bytes-1b1b1b?style=flat-square)](index.html)
[![Dependencies](https://img.shields.io/badge/dependencies-0-7cc6a0?style=flat-square)](index.html)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

- 🎮 **[Play it in the browser](https://aivietnam-aio-felixdoit.github.io/byte-diet/)**: one file, no install, works on desktop and mobile
- 🎬 **[1:32 demo video](https://youtu.be/pCdeWcanDG4)**: shows a full run, from the first deletion down to 0 bytes
- 💾 **[Download `index.html`](https://raw.githubusercontent.com/AIVIETNAM-AIO-felixdoit/byte-diet/main/index.html)**: double-click it and it runs offline
- 🏆 Built from scratch during **Minimalist Hack (100KB Jam)** on Devpost, December 2026

<p align="center"><a href="https://youtu.be/pCdeWcanDG4"><img src="https://img.youtube.com/vi/pCdeWcanDG4/maxresdefault.jpg" alt="Watch the Byte Diet demo video" width="720"></a></p>

## The idea
Websites ship 50 MB to show a button and some text. Byte Diet turns that around: **you** are the small page, the bloat is the enemy, and your health is your own file size.

Most "lives" in games are just a number. In Byte Diet you lose real code. When audio goes, the sound is gone because the audio function no longer exists.

## What happens when you get hit

| Hit | What gets deleted | What you notice |
|---|---|---|
| 1 | `audio` | No more sound. The panel prints `rm -f audio.js (-608 bytes)` |
| 2 | `particles` | The 0s and 1s stop flying when you jump or get hit |
| 3 | `parallax` | The skyline of bloated websites disappears |
| 4 | `doublejump` | You can only jump once. The game gets harder |
| 5 | `colors` | Everything turns gray, so the bloat is harder to spot |
| 6 | `stylesheet` | The `<style>` tag is removed and the page drops to raw HTML |
| 7 | (nothing left) | 0 bytes. Game over |

The **live source** panel on the right shows each function's real code. When one is deleted, its code turns red and disappears, and the SIZE counter drops by that function's byte count.

## Tracks (all three, from one file)

| Track | How Byte Diet meets it |
|---|---|
| **The 100KB Club** | `index.html` is **10,246 bytes**. The whole repo is far under 102,400 bytes, see [size check](#size-check) |
| **One-Button Wonder** | One input does everything: Space, Enter, click or tap starts the game, jumps, double jumps and restarts |
| **Offline Survival** | One standalone HTML file with zero network requests. Turn off Wi-Fi and it plays the same |

## How it works

```mermaid
flowchart LR
  A[Page loads] --> B["size = Blob(outerHTML).size"]
  B --> C["Source panel prints M[k].toString()"]
  C --> D[Bloat hits the player]
  D --> E["delete M[k]"]
  E --> F[Strike code in panel, size -= bytes]
  F --> G{Anything left in M?}
  G -- yes --> D
  G -- no --> H[0 bytes, game over]
```

Everything is in [index.html](index.html):

- **Deletable features** live in one object `M`. The game calls them as `M.audio && M.audio(...)`, so after `delete M.audio` the feature is gone for the rest of the run.
- **Self-measuring.** On load the page runs `new Blob([document.documentElement.outerHTML]).size`, which gives 10,214 bytes, slightly less than the file on disk because the browser rebuilds the HTML from the DOM.
- **Real source panel.** It prints `M[k].toString()` for every feature, so what you see is the actual running code, not a screenshot.
- **The last stage** calls `.remove()` on the `<style>` element, and the browser falls back to its default styles.
- **Sound** comes from Web Audio oscillators and **graphics** from `<canvas>`. There are no image, audio or font files.
- The best distance is saved in `localStorage`.

## Run it

```bash
git clone https://github.com/AIVIETNAM-AIO-felixdoit/byte-diet
cd byte-diet
# open index.html in any modern browser, no server or build step needed
```

Controls: **Space / Enter / click / tap**. That's all.

## Size check

```bash
wc -c index.html                 # 10246 index.html
git ls-files | xargs wc -c       # total for the whole repo
```

No minifier was used. The code is readable on purpose, because the game shows it to you.

## Limitations
- There is only one level layout generator and no difficulty settings.
- Sound needs one interaction first, because browsers block audio before the user does something.
- Tested only in Chrome (headless), with a bot that plays a full run from the first hit to 0 bytes. Not yet tested on Safari, Firefox or a real phone.

## Credits & license
All code, sound and graphics are original and were made during the jam. No third-party libraries or assets are used. The demo video has its own synthesized music and is not part of the repo.

MIT, see [LICENSE](LICENSE).
