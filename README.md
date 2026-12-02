# Gloamward — The Ninefold Descent

A browser-based, first-person grid dungeon crawler. Open `index.html` in a modern browser with internet access for the Three.js renderer and fonts.

## Ancestries and portraits

Dwarves and halflings have been removed and replaced with **Canines** and **Frogs**. Human, Elf, Tiefling, Avian, Orc, Canine, and Frog have independent stat and trap-sense profiles. Their portraits use separate, race-specific vector compositions rather than one human face with interchangeable accessories: the avian has a feathered crest and hooked beak, Tiefling has clearly defined swept horns and luminous eyes, Canines have a muzzle and upright ears, and Frogs have broad amphibian heads and protruding eyes. Male and female portrait illustrations vary in hair, face, and presentation. Non-binary characters can explicitly choose masculine or feminine portrait presentation. Racial features are drawn distinctly from hair so they remain legible.

The party HUD and character creator display four horizontally aligned columns with larger text. On narrower screens the creator scrolls horizontally. Flickering torch sconces decorate the side margins, and the 3D torchlight flickers in the dungeon.

## Darker soundtrack

The synthesized title score uses a lower, more dissonant bass drone, irregular heartbeat-like percussion, detuned string tones, and ominous bell clusters. Exploration, battle, level-up, game-over, and individual Circle boss themes are generated with Web Audio. Browsers can block audible autoplay until a user gesture; the game attempts playback on page load and resumes at the first click or keypress.

## Start and controls

Choose **Descend into the depths**, build four heroes, then choose **Enter the depths**. Move with **W/S**, turn with **A/D**, strafe with **Q/E**, search with **C**, and disarm a sensed trap with **F**. Combat offers attacks, skills, spells, tonics, defense, dodge, and revival. A party wipe shows a run summary before returning to the title screen.

## Testing note

The ancestry selector, character attribute builder, portrait presentation selector, and title-to-creator button are wired in `index.html`. The GitHub editing environment does not provide a browser runtime for visual/audio playback tests. Web Audio autoplay depends on the browser's user-gesture policy.
