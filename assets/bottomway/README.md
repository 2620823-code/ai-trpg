# Bottomway PNG assets

This directory stages the art pipeline for the Bottomway village. The game currently renders its live village scene from the existing scene assets and keeps the player, named NPCs, facility hotspots, and dialogue as separate interactive layers.

## Source asset pack

The prepared PNG pack contains three 32-pixel tile atlases:

- bottomway_tiles_32px_atlas.png: grass, paths, water, shores, bridges.
- bottomway_buildings_atlas.png: shop, guild, library, shrine, training hall, houses.
- bottomway_nature_atlas.png: trees, rocks, grass, flowers.

See asset-manifest.json for the intended categories and integration constraints.

## Important scene constraints

The supplied Korean village map image is a full UI screenshot, not a clean background: it includes the character panel, dialogue panel, and 64-map selector. It must not be assigned to the scene background. Crop-removing those UI panels would also discard substantial playable map area, so it is retained as a visual reference only.

The existing game scene has independent layers for the player, the eight named village NPCs, facility hotspots, and dialogue. Keep these layers independent when replacing or rebuilding terrain. Generic pack NPCs are placeholders and must not replace the established named NPC designs. Preserve the existing player SVG until its direction/frame mapping has been verified.

The current commit intentionally does not change the active runtime scene or the existing 64-map world map. The atlases are staged as source art for a subsequent tile-coordinate/collision pass rather than being wired into gameplay with guessed coordinates.
