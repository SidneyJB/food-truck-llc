# Weather + ancient architecture

**Kind:** fullscreen raymarched SDF
**Fidelity:** cinematic-realistic night. Commit or cut — no half-stylized.
**Length:** 24 s looping camera, 60 fps target
**Engine:** one `index.html`, WebGL2, zero dependencies, zero assets

## Feeling

Night in a sandstone canyon. Rain. A flash flood around the ankles of two seated statues. Ahead, a temple carved out of the cliff, not built on it. The only warm light is the doorway. Lightning is the key light: for a frame the columns, the broken pediment, and the circular window in it read as architecture, then the canyon goes dark again.

Not a lighthouse. No sea, no tower, no rotating beam.

## Hero elements (modelled, not stand-in primitives)

1. **The facade** — podium, four fluted engaged columns with base and capital, entablature, broken triangular pediment, circular window in the tympanum, doorway cut deep into the cliff.
2. **The guardians** — two seated statues flanking the door. Seat, torso, head, headdress, forearms on the knees. Not ovals.
3. **The canyon** — stratified sandstone walls, processional stairs half underwater, one fallen column in the flood.

## Visual signature (finish or cut)

1. Lightning as architecture reveal — two-beat flash, hard shadows, fog that lights up, then gone.
2. Wet stone + muddy flood — dark water, foam at the steps, specular only where the rock is soaked. Sandstone stays rust.

## Light

- Moon: cool, weak, upper right, often lost in rain.
- Lightning: white-blue, from above, brief.
- Doorway: warm area light, the only saturated colour.
- Ambient: desaturated. Do not tint the stone with sky colour.

## Camera

24 s loop through the canyon toward the facade. HUD off on `?hud=0`. Frozen time on `?t=`. Gray studio of the facade on `?gray=1`.

## Drop list if slow

1. Rain streaks
2. Water reflection
3. Soft shadows
4. Statue detail
Never the facade silhouette or the lightning.
