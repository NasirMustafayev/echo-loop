# Echo Loop

A calm, riso-print puzzle game where you cooperate with your own echoes.

[![Play in your browser](https://img.shields.io/badge/PLAY-in%20your%20browser-1246d6?style=for-the-badge)](https://nasirmustafayev.github.io/echo-loop/)

![Echo Loop: record a loop, the echo replays and holds the door, the level completes](docs/demo.gif)

<table>
  <tr>
    <td><img src="docs/screenshots/02-two-echoes.webp" width="220" alt="Level 3: two echoes stand on two plates and hold a door open"></td>
    <td><img src="docs/screenshots/04-portals.webp" width="220" alt="Level 32: an echo comes out of a portal and presses a plate"></td>
    <td><img src="docs/screenshots/06-dark-theme.webp" width="220" alt="Level 3 in the dark theme"></td>
  </tr>
</table>

More screenshots are in [docs/screenshots](docs/screenshots).

## How to play

You roll a ball for one loop of up to 10 seconds. Tap **Loop now** (or press Enter or Space) to end the loop early; the loop also ends by itself at 10 seconds. Your recorded path then replays as a colored echo, in the next loop, at the same time as you. Echoes stand on plates and hold doors open while you walk through, so the puzzle is working out which echo needs to do what. Touching a spiky star sends you back to the start and does not save an echo. Pushing against a shut door shows which plates it is waiting for. The goal is the green target.

Stars are based on the number of loops: three stars if you reach the target in par loops or fewer, two for par plus one, otherwise one. Your best result per level is saved in the browser. Undo (or Z) steps back once: first the loop you are in, then the last echo. Reset (or R) restarts the level and clears its echoes.

Every board also hides three ink drops. A drop is yours once you save the loop or reach the target; a crash loses the ones you just picked up. Stars and drops add up to ink, and ink unlocks new balls.

Controls: drag anywhere on the board (the ball moves relative to your finger and never jumps), or use WASD or the arrow keys.

## Features

- 100 levels in 10 worlds of 10: Basics, Clockwork, Orbit, Portals, Reverse, Order, Parity, Synthesis, Labyrinth, Blackout.
- Mechanics: plates and doors, doors that need several plates, doors that close while pressed, gates that open on a beat, doors that open only when plates are stepped on in order, toggle switches where odd and even visits matter, plates that only echoes can press, weighted plates, portals, and hazards that orbit or slide.
- A pop-up paper board drawn in real perspective: walls with height, doors that sink, plates that press down, a ball that rolls.
- Daily loop: one generated board a day, the same for everyone, with a streak and a shareable result.
- Endless: generated boards that get harder. A crash or a loop over par costs a spare; all three drops win one back.
- Ten balls to unlock with ink.
- Your echoes play the music: a loop is 16 beats long, every echo adds a voice, and its height on the board picks the note.
- The win card prints your solution, every loop drawn in its own ink.
- Three languages: English, Azerbaijani, Russian.
- Light and dark theme.
- Works offline and can be installed as an app (service worker and web app manifest).
- Sound from the Web Audio API and vibration feedback through `navigator.vibrate` where the device supports it.
- Progress, unlocks, streak, language, theme and tips setting are stored in `localStorage`.

## How it's built

The whole game is one `index.html` of about 2,400 lines: vanilla JavaScript drawing to a single `<canvas>`, with no framework and no build step. The simulation runs at a fixed 60 Hz and is deterministic; rendering interpolates between ticks. An echo is just the array of positions recorded during a loop, played back by tick, and plates, doors, switches and sequence locks are all recomputed from the positions of you and your echoes on each tick. The 3D look is plain canvas too: the floor maps to itself, so hitboxes are exactly what you see, and anything with height is projected away from a camera that follows the ball. The 100 levels are hand-written data objects (walls, doors, plates, hazards, portals, par), with a few small helpers such as `build()` to assemble them; some carry a reference solution as data. Daily and endless boards come from a seeded generator (`genLevel`) that places every plate at or below the row that needs it and keeps hazards away from places you have to wait. `sw.js` is a network-first service worker that falls back to a cached copy, so updates show up on the next load and the game still opens offline. A GitHub Actions check fails if a file listed in the service worker's cache list is missing.

What I'd do next: split `index.html` into modules (levels, translations, audio, rendering).

## Run locally

```bash
python3 -m http.server
```

Then open http://localhost:8000. No install needed. The service worker only registers on `https` or `localhost`.

## Project structure

```
index.html              game, styles, levels, translations, audio
sw.js                   offline cache (network first)
manifest.webmanifest    installable app metadata
fonts/  icons/          self-hosted fonts, app icons
docs/                   screenshots, demo GIF, social card
.github/workflows/      checks that the offline cache list is valid
```

## Credits

Fonts: [IBM Plex Mono](https://github.com/IBM/plex) and [Unbounded](https://github.com/googlefonts/unbounded), both under the SIL Open Font License 1.1 (see [fonts/LICENSE-FONTS.txt](fonts/LICENSE-FONTS.txt)).

Built with Claude Code assistance.

## License

Copyright (c) 2026 Nasir Mustafayev. All rights reserved. No license is granted to copy, modify, redistribute or reuse the code, levels, artwork or other original content in this repository. The bundled fonts keep their own license (SIL OFL 1.1, see above).
