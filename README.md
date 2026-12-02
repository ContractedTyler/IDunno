# Gloamward — The Ninefold Descent

Open `index.html` in a modern browser. This compact build uses plain Canvas and Web Audio APIs rather than imported modules.

## Character creation and start

The title button opens a four-member creator synchronously. Each character has race, calling, weapon, gender, portrait, and **eight allocatable attribute points** (STR, DEX, INT, VIT, WIS, LUK). The plus and minus controls update the available-point count and enforce the eight-point budget. Clicking **Enter the depths** creates the party and starts a fresh run.

## Fixed null-element startup issue

All elements used during game initialization and start are checked at initialization, including the gold display that start/gameplay updates. The in-game gold element is now explicitly present in the HUD. Missing DOM elements surface a visible diagnostic rather than an unhelpful null-property error.

## Audio and controls

Audio starts from the title-button gesture where browser policy permits; use the audio toggle if needed. W/S move, A/D turn, Q/E strafe, and C searches. Combat begins when you approach an enemy.

## Verification

The creator stat buttons are generated for every member; their handler adjusts that member's allocation and remaining points. Startup performs a required-element check before enabling the UI. A real browser test is still needed for device-specific Web Audio autoplay behavior.
