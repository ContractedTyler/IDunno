# Gloamward — The Sundered Depths

A browser-based, first-person 3D grid dungeon crawler with turn-based party combat. Open `index.html` in a modern browser with an internet connection; Three.js and fonts are loaded from CDNs.

## Play

- Create four wayfarers. Select a name, gender, race, calling, favored weapon, and allocate eight bonus attribute points per character.
- Racial portraits are generated in the creator and change with selected ancestry and gender. Seven races have their own attribute profile and racial talent; Avian characters can use Raking Talons.
- Move one tile at a time: **W / ↑** forward, **S / ↓** back, **A / D** turn, **Q / E** strafe.
- Walk into a foe to start turn-based combat. Each character has attacks, calling skills and spells, a racial action, tonics, defense, and dodge.
- Random traps are placed only on floor tiles whose removal still leaves a route from the entrance to the stairs. Traps are hidden until a party member has enough trap-sense and approaches. Move next to a revealed trap and press **F** to disarm it; a failed attempt springs it.
- Step onto the green rune to descend to the next depth.

## Weapon mastery

Characters track use independently for Sword, Dagger, Spear, Staff, Bow, Tonfas, Shield, and Axe. Only attacks made with an equipped weapon advance that weapon's usage. Mastery thresholds are 3, 8, and 15 uses: damage rises at level 2, level 3 grants weapon-specific perks (including dual-wield follow-ups for daggers and axes), and level 4 improves critical-hit odds. The party panel displays the equipped weapon, mastery level, and number of uses.

## Technology

Vanilla HTML/CSS/JavaScript and Three.js. The first-person dungeon, party creator, generated portraits, traps, weapon progression, minimap, combat, and depth progression live in `index.html`.
