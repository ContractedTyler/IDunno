# Gloamward — The Ninefold Descent

Open `index.html` in a modern browser. This no-build version uses Canvas and Web Audio without external module imports.

## Character creation

Each of four party members has their own eight-point pool across STR, DEX, INT, VIT, WIS, and LUK. The allocation controls close over each individual character card. `activeHero` is explicitly initialized, and the party HUD updates from the hero list after the run is created.

## World and movement

The dungeon grid is declared before initialization and `world` is kept aliased to the current generated dungeon. The renderer, collision detection, and minimap all read this grid. W/S move exactly one cardinal tile; A/D rotate exactly 90 degrees; Q/E strafe one cardinal tile. Diagonal positions and movement are not used.

## Party combat

Walking adjacent to an enemy starts a team encounter with up to four nearby foes. Enemy sprites are visible in both the canvas dungeon and combat target cards. Every living hero takes one action before the enemy phase. Party actions include attacks, skills, spells, healing, defense, dodging, and reviving. Enemies resolve their defensive/status behavior before attacking; slimes guard and wraiths heal when weakened.

## Verification

The previous `ActiveHero is undefined` error is prevented by declaring `activeHero=0` alongside game state. Character allocation state is stored on each creator card and passed into that same hero's stats. `world` is initialized and reset together with `dungeon`. A browser runtime is not available here, so please reload `main` and smoke-test the title, creator, and combat interactions.
