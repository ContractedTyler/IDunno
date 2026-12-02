# Gloamward — The Ninefold Descent

Open `index.html` in a modern browser. This build uses plain Canvas and Web Audio rather than external JavaScript modules.

## Character creation

The title button opens a four-member creator. Every character independently receives eight spendable bonus points across STR, DEX, INT, VIT, WIS, and LUK. Each character card owns its allocation object and its own button handlers; clicking +/− updates only that card's values and remaining-points label. Race and calling bonuses are applied when the run begins; attributes cap at 30.

## World/start errors

The dungeon has a single declared state (`dungeon`), with `world` deliberately aliased to the current dungeon grid every time a floor is generated. Rendering, collision checks, and minimap use that same grid, preventing the previous undeclared-world reference. Startup checks required page elements before rendering.

## Controls and audio

W/S move, A/D turn, Q/E strafe, and C searches. Walking near an enemy starts a turn-based encounter. Audio is synthesized locally and starts from a user gesture, subject to browser autoplay restrictions; use the audio toggle if needed.

## Verification

Allocation controls capture the specific card in their event handlers, avoiding a shared loop variable. Grid state is initialized at declaration and reset with a synchronized `world = dungeon` alias. This repository editing environment does not provide an interactive browser runtime; please test the final click/visual flow in a modern browser.
