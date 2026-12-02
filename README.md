# Gloamward — The Ninefold Descent

A no-build, first-person dungeon crawler. Open `index.html` in a modern browser. Rendering, controls, and audio use built-in Canvas and Web Audio APIs, without external JavaScript modules.

## Start flow and sound

The title screen is rendered immediately. Clicking **Descend into the depths** synchronously reveals the party creator and initializes/resumes the synthesized score from that same user gesture. Browser autoplay policies can prevent sound before the first interaction; the audio toggle retries the AudioContext. **Enter the depths** starts a four-character party and generates the dungeon. Any start error appears visibly on-screen and is logged to the browser console.

The score has a low, dissonant drone, irregular bell tones, and heartbeat-like bass. Music changes for the title, exploration, battles, and game over. Combat and search actions produce synthesized effects.

## Controls

- **W/S** move, **A/D** turn, **Q/E** strafe.
- Walking close to an enemy begins combat. Choose Attack, Defend, Dodge, or Tonic.
- **C** searches when no enemy is nearby.

The creator provides four party slots, seven races (Human, Elf, Tiefling, Avian, Orc, Canine, Frog), gender and non-binary portrait presentation, four callings, and eight weapon choices. A party wipe shows a game-over summary and lets the player return to the title.

## Verification

The title and party buttons are wired with direct DOM listeners in a non-module script. Initialization and start errors are reported visibly. Audio is resumed from the title-button gesture to respect browser autoplay restrictions. A real browser playback test is still needed to verify device-specific audio policy and rendering.
