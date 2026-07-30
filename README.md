# Angry Birds: Rebuilt

A fan-made, browser-based rebuild of the classic Angry Birds slingshot gameplay —
one HTML file, [Matter.js](https://brm.io/matter-js/) physics, zero build step.

![Angry Birds Rebuilt](logo1.png)

## Play

Serve the folder (or open it on GitHub Pages) and click through the splash screen:

```bash
# any static server works
npx serve .
# or
python3 -m http.server 8000
```

> Opening `index.html` directly from disk also works in most browsers.

## Controls

| Input | Action |
| --- | --- |
| Drag the bird (mouse / touch) | Aim with the dotted trajectory preview |
| Release | Launch |
| Tap / click mid-flight (blue bird) | Split into three |
| `R` | Restart level |
| `M` | Mute / unmute |

## Features

- **Classic gameplay loop** — sling birds, topple wood / ice / stone structures, pop every pig.
- **TNT crates** with chain reactions, shockwave knockback and screen flash.
- **Juicy feedback** — camera that follows the bird, screen shake, dust, feathers and pig poofs, floating score popups.
- **Synthesized sound effects** via WebAudio (impacts, cracks, booms, pops) alongside the classic theme and stingers.
- **Scoring & stars** — 5,000 per pig, 10,000 per unlaunched bird, 1–3 stars per level, persistent best score.
- **Settings** — pre-chrome / chrome pig art, classic / 2013+ game icon, sound toggle. Everything persists.
- **Responsive** — pointer controls (mouse, touch, pen), resize handling, Retina-crisp rendering.

## Releases

See [Releases](../../releases) for downloads and notes.

- **v1.0.0 — The Polish Update** — camera follow, screen shake, particles, procedural
  block textures, TNT, synthesized SFX, HUD & star ratings, plus a batch of fixes.
- **v0.1.0** — the first playable build.

## Project layout

| File | Purpose |
| --- | --- |
| `index.html` | The whole game (markup, styles, logic) |
| `*.webp` / `*.png` | Art: birds, pigs, backgrounds, logo, splash |
| `*.mp3` | Music and stingers |
| `FEASFBRG.ttf` | The Angry Birds display font |
| `CHANGELOG.md` | Versioned release notes |

*Fan project for educational purposes. Angry Birds is a trademark of Rovio Entertainment.*
