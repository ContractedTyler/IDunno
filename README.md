# Gloamward — The Ninefold Descent

A no-build, first-person dungeon crawler. Open `index.html` in a modern browser. Rendering, controls, and audio use built-in Canvas and Web Audio APIs, with no external JavaScript modules.

## Start flow

The title screen is rendered immediately. Clicking **Descend into the depths** synchronously hides the title and opens the party creator; audio initialization runs separately and cannot delay the menu transition. **Enter the depths** creates the four-person party and starts the dungeon. Startup exceptions are shown on-screen and logged.

## Audio

The title, exploration, battle, and game-over score is synthesized locally. Browser autoplay policies can prevent audio before a user gesture; clicking the title button creates/resumes the audio context from that interaction. The audio toggle retries initialization.

## Controls

- **W/S** move, **A/D** turn, **Q/E** strafe.
- Walking close to an enemy begins turn-based combat. Choose Attack, Defend, Dodge, or Tonic.
- **C** searches when no enemy is nearby.

The creator provides four party slots, seven races (Human, Elf, Tiefling, Avian, Orc, Canine, Frog), gender and non-binary portrait presentation, four callings, and eight weapon choices. The first-person canvas ray-casts a compact grid dungeon. A party wipe presents a summary and return-to-title button.

## Verification

The game-start path no longer awaits audio before switching screens. Both UI transitions use direct, non-module click listeners, and external imports/fetches are not required. I have reviewed the start flow in code; this environment does not provide an interactive browser runtime for an end-to-end click/audio playback test.
