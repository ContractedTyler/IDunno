# Gloamward — The Ninefold Descent

Open `index.html` in a modern browser. This build uses Canvas and Web Audio rather than external JavaScript modules.

## Party creator and combat

Each of the four characters has an independent allocation object and its own wired plus/minus controls. Allocate eight bonus points across STR, DEX, INT, VIT, WIS, and LUK; race and calling bonuses are added at start. The party HUD reflects each character's own attributes, HP, and level.

Movement is tile-based and cardinal only: W/S move forward/back and A/D turn by 90 degrees; Q/E strafe to the adjacent cardinal tile. The grid and renderer share the explicitly declared `dungeon`/`world` state, keeping generation, collision, and rendering in sync.

Combat now displays visible enemy sprite cards (up to four enemies per encounter) and runs as a full party round: each living hero acts once, then enemies take their turns. Enemy actions are ordered to handle defensive setup, status effects, and recovery before attacks. Individual enemies retain behavior such as slimes guarding, bats applying poison, and wraiths healing at low health. Select a foe sprite to target it; heroes can attack, use skills/spells/items, defend, dodge, or revive.

## Verification

The stat controls close over their specific character card, so one member's clicks cannot alter another member's allocation. Enemy sprite cards are rendered from the active encounter list, and round advancement waits until every living party member has acted before resolving enemy turns. I can't run a browser session in this repository editing environment; please smoke-test the new combat HUD and controls in a modern browser.
