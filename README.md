# 🎄 Merry Tetrimas

A Christmas-themed Tetris in **a single HTML file**. No server, no build step, no
dependencies, no external requests — open it and play.

## ▶ [PLAY NOW](https://rahlquist.github.io/christmas-tetris/)

Prefer it local? Click [**index.html**](index.html) in this repo → *Raw* → save the
file → double-click it. That's the whole install procedure.

## What you get

- **Guideline Tetris**: 7-bag randomizer, SRS rotation with wall kicks, ghost piece,
  hold, 3-piece preview queue, lock delay with move-reset, DAS auto-shift, combos,
  back-to-back tetrises, gravity through level 20
- 🎁 **Golden gift pieces** (~10% of spawns) — clearing them pays +500 per cell,
  with confetti and a sparkle chime
- **Generative chiptune** "Jingle Bells" (bell timbre + bass, loops) and 11 synthesized
  sound effects — pure Web Audio, zero audio files. The board jingles: every locked
  piece rings a pentatonic bell note pitched by where it lands. Press `M` to mute
- **Winter scene**: snowfall on two depth layers, aurora, twinkling stars, moon,
  a cabin with a flickering window, and a candy-cane board frame with chasing lights
- Festive line-clear popups ("SNOW DAY!" … "★ WHITE CHRISTMAS ★"), screen shake,
  persistent high score

## Controls

| Key | Action |
| --- | --- |
| ← / → | Move (hold to auto-shift) |
| ↓ | Soft drop |
| ↑ or X | Rotate clockwise |
| Z | Rotate counter-clockwise |
| Space | Hard drop |
| C or Shift | Hold piece |
| P or Esc | Pause |
| M | Mute / unmute |
| R | Restart |
| Enter | Start (from menu / game over) |

## Build stats

For the completionists — how this thing actually came together:

| Metric | Value |
| --- | --- |
| Request → playable | ~17 minutes, one session |
| Shipped artifact | 1 file, 1,181 lines, 40.7 KiB |
| External dependencies | 0 (no fonts, no images, no audio files, no network calls) |
| Headless logic tests | 39 — all passing |
| Real bugs caught by tests | 1 (back-to-back multiplier applied after combo capture, corrupting the scoring event) |
| Model API calls (snapshot at publication) | 54 |
| Tokens in / out (snapshot) | ~431K / ~144K, plus ~4.7M cache reads and ~103K reasoning tokens |
| Verification | Real-browser smoke test (menu → play → clears → gift bonus → game over), zero runtime errors; every screen screenshot-checked |

Everything above is reproducible from this repo: the game logic is pure and testable
outside the DOM, and the whole app is one file you can read top to bottom.

## License

[MIT](LICENSE) © 2026 rahlquist
