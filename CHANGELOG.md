# Changelog

## v1.0.0 — The Polish Update

Everything feels better, and everything looks better.

### Looks

- Rendered a proper wooden slingshot with rubber bands and a leather pouch.
- New aim preview: an arcing dotted trajectory that actually matches the physics
  (models gravity and air drag instead of drawing a nearly straight line).
- Procedural, per-size textures for every material — wood grain, stone speckle,
  glossy ice, and printed TNT crates — replacing flat colored rectangles.
- Animated drifting clouds, parallax sky/ground scrolling, and a soft vignette.
- Particle effects everywhere: launch feathers, impact dust, wood splinters,
  green pig poofs, and fireball-plus-smoke explosions.
- Floating "+5,000" score popups, "LEVEL N" intro banners, and a results screen
  with animated 1–3 star ratings and score count-up.
- New in-game HUD: score, level, bird queue, mute and menu buttons.
- Menu polish: floating logo, alive buttons, fade transitions between screens,
  version chip.

### Feels

- Cinematic camera that pans after the bird and eases back to the slingshot.
- Screen shake scaled by impact force (and a big one for explosions).
- **TNT crates**: knock them hard and they detonate with radial knockback,
  chaining into other crates and popping nearby pigs.
- Full sound design: synthesized thuds, cracks, clinks, whooshes, pops, oinks
  and booms via WebAudio — no extra downloads. Buttons click. `M` mutes.
- Touch and pen support (Pointer Events), larger grab radius, full-window aim.
- Birds spin in flight; 4 birds per level (up from 3); blue birds split on tap.
- Persistent best score, sound, pig style and icon settings (localStorage).

### Fixes

- **Win condition no longer dead-locks**: a level now clears even if the last pig
  pops after the bird has settled (e.g. from late toppling or TNT chains).
- **Font actually loads**: the CSS referenced `FEASFBRG.ttf` but the file was
  committed as `FEASFBRG.TTF` — case-sensitive hosts (GitHub Pages) 404'd it.
- **"Chrome" pig option no longer broken**: it referenced a texture that was
  never committed; the chrome look is now derived from the pig art at runtime.
- Bird/pig sprites are sized from their real image dimensions (the blue bird
  was drawn at ~1/3 of its collider size).
- Restarting (`R` / Retry) correctly refunds the current level's score.
- Guarded against a NaN slingshot vector when aiming exactly at the anchor.
- The ground physics body now spans the full level width — structures and pigs
  at the far right no longer fall through the world.
- Shots can no longer hang forever on a slowly rolling bird (7 s timeout).
- Graceful resize: canvas, physics and the level rebuild responsively.

## v0.1.0

The very first release of Angry Birds: Rebuilt.
