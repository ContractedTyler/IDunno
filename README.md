# Gloamward — The Ninefold Descent

A no-build, browser-based first-person dungeon crawler. Open `index.html` in a modern browser. The renderer and sound are implemented with Canvas and Web Audio APIs, with no external JavaScript modules required.

## Start flow

The title screen is visible on load. **Descend into the depths** opens the character creator; **Enter the depths** creates the four-person party and begins the game. The title and audio controls are ordinary DOM buttons wired by a non-module script, so the interface remains usable even if an external library/CDN is unavailable.

## Audio

The game attempts to initialize its ominous synthesized soundtrack on page load and retries on first pointer or keyboard interaction. Browsers often block audible autoplay until a user gesture, so click the audio toggle if necessary. Low drones, discordant bell tones, and heartbeat-like impacts vary between title, exploration, and battle. Combat actions also synthesize short effects locally.

## Controls

- **W/S** move, **A/D** turn, **Q/E** strafe.
- **C** search when no enemy is close; walking near an enemy starts turn-based combat.
- Choose Attack, Defend, Dodge, or Tonic in the combat panel.

The character creator offers seven ancestries—Human, Elf, Tiefling, Avian, Orc, Canine, and Frog—with race-specific portraits, gender selection, calling, and weapon choices. The first-person canvas ray-casts a small grid dungeon without external graphics dependencies.

## Reliability note

The title/creator handlers and game script no longer depend on a Three.js ES-module import. If Web Audio autoplay is blocked by the browser, the first interaction resumes the music; this restriction is enforced by browser policy.
