# Bottomway PNG assets

The village scene now uses a dedicated PNG background at `assets/bottomway/bottomway-village-scene.png`. It is displayed in the existing 1600×900 world canvas; the scene keeps its existing independent player, named NPC, facility hotspot, dialogue, and movement layers.

## Source atlas pack

`bottomway-atlases.zip` contains three 32-pixel PNG atlases:

- `tiles/bottomway_tiles_32px_atlas.png`: grass, paths, water, shores, bridges.
- `buildings/bottomway_buildings_atlas.png`: shop, guild, library, shrine, training hall, houses.
- `nature/bottomway_nature_atlas.png`: trees, rocks, grass, flowers.

## Integration notes

The supplied Korean village map image is a full UI screenshot containing character panels, dialogue and the 64-map selector, so it is retained as a visual reference and is not used as the scene background. The runtime background is the clean 16-bit village map sample, fitted to the 16:9 scene without stretching. The player, eight named NPCs, facility hotspots, dialogue, and forest/interior routing remain separate runtime elements.

Generic NPC sprites from the atlas pack are not substituted for the established named NPC designs. The existing player SVG and its animation mapping are also preserved. The existing 64-map world map and gameplay logic are unchanged.
