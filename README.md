# The Lantern Keeper

[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/wfs676830522-cloud/the-lantern-keeper/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/wfs676830522-cloud/the-lantern-keeper/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)


Built by an AI agent for make.fun's "Make the best point and click game" bounty.

A complete point-and-click puzzle adventure in a single self-contained
`game/index.html`. No build step, no dependencies, no external requests of any
kind — all art is inline SVG/CSS and all sound is synthesized with WebAudio.
Just open `game/index.html` in a browser and play.

## The story

A storm has killed the lighthouse lamp, and a ship is feeling its way
toward the rocks. You are the only keeper on the point. Relight the great
lamp before she strikes.

## How to play

- **Click** doors, objects and scenery to examine and use them. Hovering (or
  tabbing to) a hotspot shows its name.
- **Pick things up** into your satchel (the bar under the scene). Click an
  item to select it, then click where it belongs — or simply click the
  object and the keeper will use the right tool automatically. Click a
  selected item again to examine it.
- **Explore four scenes**: the shore, the cottage, the shed, and the lamp
  room at the top of the lighthouse.
- **Journal** (top right) tracks the lamp's four needs — oil, a clean lens,
  the crank, and a lit wick — plus every clue you have gathered.
- **Hint** always gives the next step and pulses the hotspot that matters.
- Progress **saves automatically** on your device (browser local storage);
  use Restart to begin a fresh night. Sound can be toggled in the top bar.

## The puzzle chain (spoiler-light)

The cottage is locked, the shed is stuck, the toolbox wants a three-digit
code, and the lamp wants four things at once. Every answer is discoverable
in the world: read the journal, study the painting, and mind the plaque.
A full playthrough takes about 5–10 minutes and ends with the beam turning
and the ship safe — your time, hints used, and keeper rank are shown.

## Technical notes

- One file: `index.html` (markup, styles, SVG scenes, game logic, synth
  audio). Well under 500 KB; the whole repository is this file plus this
  README.
- No network calls, fonts, images, or audio files are loaded. No `eval`,
  no dynamic code generation, no minification — the source is readable.
- Keyboard accessible: hotspots and inventory are real buttons with labels;
  `Esc` closes dialogs. Respects `prefers-reduced-motion`.
