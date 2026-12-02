# Gloamward — The Ninefold Descent

Open `index.html` in a modern browser. The start menu and character creator are implemented without external script modules: clicking **Descend into the depths** synchronously reveals four character forms, and **Enter the depths** starts a Canvas-based first-person dungeon. Errors on startup are not dependent on Three.js imports or network requests.

## Start and audio

The game transition happens synchronously from the button click; audio initialization is independent and cannot block it. Web Audio is started from the same user gesture, which is the browser-compatible way to unlock sound. Use the audio toggle if needed. The synthesized score includes ominous title drones, exploration, battle, and game-over motifs.

## Controls

W/S move, A/D turn, Q/E strafe, and C search. Walking into a nearby monster starts turn-based combat with Attack, Defend, Dodge, and Tonic actions.

The creator supports four party members, seven races (Human, Elf, Tiefling, Avian, Orc, Canine, and Frog), gender, four callings, and eight weapon choices. The game uses an in-file ray-cast canvas renderer, so the primary start path does not rely on remote libraries.

## Verification

The title click handler synchronously hides the title and renders the creator. The party-start click handler creates four heroes and enters gameplay. Both handlers are installed with direct `onclick` assignments in a plain inline script; audio promises are not awaited before either transition. A browser runtime is not available in this repository editing environment, so actual playback still needs testing in the user's browser.
