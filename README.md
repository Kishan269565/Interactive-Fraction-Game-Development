# Slice It! 🍕 — Interactive Fraction Circle Game

An interactive HTML/CSS/JavaScript mini-game that teaches fractions by having
players build them directly on a pie chart, made for the ConveGenius.AI
Product Intern assignment.

**[▶ Play the live version](https://kishan269565.github.io/Interactive-Fraction-Game-Development/)**

---

## What it does

Players are shown a target fraction (e.g. `2/6`) and must shade the matching
number of pie slices using two controls:

- **+ Piece** — shades the next unshaded slice
- **− Piece** — unshades the most recently shaded slice

Feedback is **immediate** — the moment the shaded count matches the target,
the player gets a success chime, a happy mascot, and a confetti burst. If it
doesn't match, they get instant visual + audio feedback telling them to keep
adjusting. There are 6 levels of increasing difficulty (denominators from 2
up to 8).

## Tech stack

- Plain **HTML, CSS, and vanilla JavaScript** — no frameworks, no build step
- Pie slices are generated live with **SVG** so any denominator can be drawn
  on the fly
- Sound effects are generated procedurally with the **Web Audio API** — no
  external audio files needed
- Fonts: [Baloo 2](https://fonts.google.com/specimen/Baloo+2) and
  [Nunito](https://fonts.google.com/specimen/Nunito) via Google Fonts

## Running it

No installation or build step required.

1. Clone or download this repo
2. Open `fraction-game.html` directly in any modern browser

Or just play the [live GitHub Pages version](https://kishan269565.github.io/Interactive-Fraction-Game-Development/) — nothing to install.

## Files

| File | Description |
|---|---|
| `fraction-game.html` | The complete game — self-contained, single file |
| `Slice-It-Design-Document.docx` | Design document covering mechanics, level progression, UI/UX, and accessibility notes |

## Design highlights

- **Level progression**: denominators and numerators increase gradually
  (1/2 → 1/4 → 3/4 → 2/6 → 5/8 → 3/5) so difficulty ramps smoothly
- **Accessibility**: respects `prefers-reduced-motion`, large tap targets,
  responsive down to small mobile widths
- **Performance**: no external frameworks or heavy assets — loads instantly
  even on low-end devices

## Author

Built as part of the ConveGenius.AI Product Intern assignment, Batch 2026.
