# Gloamward — The Ninefold Descent

A browser-based, first-person grid dungeon crawler. Open `index.html` in a modern browser with internet access for the Three.js renderer and fonts.

## Interface and portraits

The character creator and party HUD use four side-by-side columns with larger text and horizontal scrolling on narrow screens. Portraits are inline SVG illustrations for each of the seven races, with distinct male and female compositions. Non-binary characters can select Practical or Regal portrait styling. Racial features are drawn over hair layers so elf ears, tiefling horns, avian beaks, and orc tusks remain visible.

Decorative sconces flicker at the left and right screen margins. A flickering point light also illuminates the 3D dungeon.

## Audio

The game attempts to start its ominous synthesized title score at page load and retries on first interaction. Browser autoplay rules may keep audio silent until a click or keypress; this is enforced by browsers, not the game. The score uses deep sub-bass, resonant bell strikes and dissonant drones, with adaptive exploration, battle and boss motifs, plus synthesized action effects. Toggle audio at the lower right.

## Playing

Click **Descend into the depths**, create four characters, then click **Enter the depths**. Move with **W/S**, turn with **A/D**, strafe with **Q/E**, search with **C**, and disarm a sensed trap with **F**. Combat offers attacks, skills, spells, tonics, defense, dodge and revival. The party HUD displays health, focus, XP, level and weapon mastery. Wiping ends the run and provides a summary before returning to the title screen.

## Testing

Reviewed menu-state guards, character creation handlers, portrait layer ordering, and audio initialization/retry wiring. I could not run a real browser in this repository editing environment. Audible autoplay is subject to browser policy, and the first user gesture is the reliable way to enable synthesized audio.
