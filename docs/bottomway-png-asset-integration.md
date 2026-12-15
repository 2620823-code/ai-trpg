# Bottomway PNG asset integration plan

This branch stages the approved PNG-based art direction without replacing live map logic yet.

## Source package
The five source atlases supplied by the project owner are prepared in the companion asset bundle:
- environment atlas: grass, flowers, water, waterfall, trees, shrubs, rocks, logs, fences
- building/terrain atlas: village buildings, shop fronts, church-like structures, terrain pieces and props
- NPC atlas: the existing named NPC designs
- player action atlas: movement and environmental interaction poses
- monster atlas: the current monster sprite families

## Non-negotiable compatibility rules
1. Keep all existing 64 overworld maps unchanged.
2. Keep Bottomway as a separate village region.
3. Preserve NPC IDs and interactions: `cheorkol`, `denby`, `hamel`, `billy`, `fonta`, `gale`, `bell`, `yon`.
4. Preserve current player sprite scale, movement, collision and animation timing.
5. Keep the existing four monster encounter definitions and combat behavior.
6. Do not swap the live village background until PNG placement, hotspot alignment, NPC depth sorting and collision have been checked.

## Current implementation facts
- `index.html` currently points `#sceneBgImage` at `./assets/bottomway-town.avif`.
- `src/app.js` shows this image only in the village region and retains the SVG scene for forest/interiors.
- Facility hotspots and NPC actors are rendered separately from the background.
- A background-only replacement must therefore retain the 1600×900 world coordinate system and keep all interactive layers intact.

## Next implementation step
Add the original PNG atlases under `assets/source/`, extract individual transparent PNG objects, then build a 1600×900 Bottomway background and compare it in-browser before changing the active `sceneBgImage` source.
