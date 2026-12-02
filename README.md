# Sum Link

A mental-math chain puzzle. Link neighbouring number tiles so they add up to the
target. Longer chains score more and buy back time. Minus tiles arrive at level 3,
so the same board starts teaching subtraction.

**Play:** https://sabbir1107.github.io/sum-link/

---

## What it teaches

The game is a drill disguised as an arcade run. Every solve is one act of mental
arithmetic under time pressure, and the board pushes the player through a
progression:

| Level | What changes | Skill being practised |
|---|---|---|
| 1 | Tiles 1–5, chains up to 3 | Single-digit addition |
| 2 | Tiles 1–6, chains up to 4 | Adding three numbers in your head |
| 3 | Minus tiles appear | Subtraction, signed arithmetic |
| 4 | Bigger targets | Decomposing a number into parts |
| 5+ | Tiles 1–9, chains up to 6 | Planning several steps ahead |

Targets are never random guesses: each one is generated from a real path on the
current board, so **every target is always solvable**. After six seconds of
hesitation the first tile of a valid answer starts pulsing, which teaches the
pattern without words or a tutorial screen.

## Controls

- **Touch / mouse** — tap a tile, then tap or drag across neighbours (including
  diagonals) to extend the chain. Tap a tile already in the chain to trim back to
  it. The chain resolves by itself the moment it hits the target.
- **Keyboard** — arrow keys move the cursor, `Space` adds a tile, `Backspace`
  removes the last one, `P` pauses, `M` mutes.

Selecting a single tile never costs anything, so exploring is free. Time is only
lost when a chain of two or more overshoots the target.

## Technical notes

Built for the YouTube Playables certification requirements:

- **One file, no dependencies.** `index.html` contains the markup, styles and
  game. Nothing is fetched at runtime — no CDN, no web fonts, no frameworks.
- **No external network calls.** No analytics, no telemetry, no remote config.
- **Payload** is well under the 30 MB initial-payload limit (~55 KB).
- **Aspect ratios:** portrait 9:16, square 1:1 and landscape 16:9 are all handled
  by a layout that recomputes on resize and orientation change. Portrait is the
  primary target; landscape moves the HUD into a side panel.
- **Pause and mute are obeyed immediately** via `visibilitychange`, `blur` and,
  when the host provides it, `ytgame.system.onPause` / `onResume` /
  `onAudioEnabledChange`.
- **Lifecycle:** `ytgame.game.firstFrameReady()` fires on the first rendered
  frame and `ytgame.game.gameReady()` once the board is interactive. Both calls
  are optional-guarded, so the same file runs standalone on GitHub Pages.
- **Saving:** progress goes through `ytgame.game.saveData()` when available and
  falls back to `localStorage`. Every storage access is wrapped, so a blocked
  store degrades to a working game with no saved best score.
- **Audio** is synthesised with the Web Audio API — no audio files to ship, and
  nothing plays before the first user gesture.
- **Content:** general audience. No ads, no purchases, no external links, no
  third-party IP, no text input, no personal data collected.

## Running it locally

```bash
python3 -m http.server 8777
```

Then open `http://localhost:8777`. Opening `index.html` directly from the file
system works too.

## Packaging for Playables submission

```bash
zip -r sum-link.zip index.html
```

The archive holds a single `index.html` at its root.

## Licence

MIT — see [LICENSE](LICENSE).
