# Gloamward — The Ninefold Descent

A browser-based, first-person dungeon crawler. Open `index.html` in a modern browser with internet access (Three.js is loaded from a CDN).

## Visual updates

- Four party cards now sit in a horizontally scrolling row of columns, with larger labels and controls for easier reading.
- Seven ancestries have original inline SVG portraits with distinct racial features. Male and female presentations use separate hairstyles/details; non-binary characters can choose between Practical and Regal portrait styles. Hair and race features are drawn in deliberate layers to keep ears, horns, beaks, and tusks visible.
- Animated torch sconces flicker in the clear side margins of wider screens; the dungeon's camera torch also flickers.

## Music and browser autoplay

The score has been reshaped toward a darker, slower, lower-register sound: sub-bass drones, dissonant overtones, and resonant synthetic bell strikes for the title; exploration, battle, level-up, game-over, and nine individual boss themes remain adaptive. The game attempts to initialize the title score on page load. Modern browsers commonly block audible autoplay until a user gesture, so it retries on the first pointer or keyboard interaction and has a visible audio toggle.

## Start and controls

Choose **Descend into the depths**, build four heroes, then press **Enter the depths**. Move with **W/S**, turn with **A/D**, strafe with **Q/E**, search with **C**, and disarm a detected trap with **F**. Party wipes show a run summary and return to the title for a fresh company.

## Core systems

The character creator includes seven races, four callings, individual attributes and weapons. The randomly generated dungeon includes hidden traps, a floor key, enemy encounters, a locked Circle boss, and chance-based merchants. Nine bosses are selected independently of the floor order. Combat includes Slash, Bash, Pierce, and Magic damage, weapon mastery, individual combat XP, level-up stat points, status conditions, and turn-based party actions.

## Testing

The title-to-creator and creator-to-run controls are explicit buttons; movement is disabled behind title/creator/game-over overlays. The game is implemented as a browser ES module and was reviewed for the title overlay and party-creation flow. This environment does not provide a browser runtime, so I could not run an end-to-end visual/autoplay test; audible autoplay remains subject to each browser's user-gesture policy.
