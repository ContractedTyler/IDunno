# Gloamward — The Ninefold Descent

Open `index.html` in a modern browser. This build uses plain Canvas and Web Audio rather than external JavaScript modules.

## Character creation

The title button opens a four-member creator. Every character receives eight spendable bonus points across STR, DEX, INT, VIT, WIS, and LUK. The plus/minus controls update remaining points immediately and enforce the budget; base attributes include race and calling bonuses and cap at 30. Press **Enter the depths** to create the party and begin.

## Startup fix

The previous start failure came from assigning to `world` without declaring it in strict mode. The dungeon grid is now declared as `dungeon` at module scope and consistently used for generation, rendering, collision checks, and minimap display. The HUD gold node is explicitly present and checked. Creator stat controls are actual per-character buttons with direct listeners, so their values can be adjusted before starting.

## Controls and audio

W/S move, A/D turn, Q/E strafe, and C searches. Walking near an enemy starts a turn-based encounter. Audio is synthesized locally and starts from a user gesture, subject to browser autoplay restrictions; use the audio toggle if needed.

## Verification

The undefined strict-mode `world` assignment has been eliminated, dungeon storage has one declared name, and required DOM nodes are checked before game initialization. This repository editing environment does not provide an interactive browser runtime, so the final visual/audio test must be done in a modern browser.
