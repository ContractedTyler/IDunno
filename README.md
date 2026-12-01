# Gloamward — The Sundered Depths

A browser-based, first-person 3D grid dungeon crawler with turn-based party combat. No build step is required; open `index.html` in a modern browser with an internet connection (Three.js and fonts are loaded from CDNs).

## Play

- Create four wayfarers. Pick a heritage and calling, then allocate eight bonus attribute points to each character.
- Move one tile at a time: **W / ↑** forward, **S / ↓** back, **A / D** turn, **Q / E** strafe.
- Walk into a foe to start a turn-based encounter. Select a party member and use their normal attack, calling skill, spell, tonic, defend, or dodge action.
- Explore the map, collect gold and experience, and step onto the green rune to descend to the next depth.

## Character systems

Heritages adjust attributes; callings add their own attribute bonuses, resource pools, skills, and spells. Strength and dexterity influence physical damage and accuracy; intelligence and wisdom improve focus and magical output; vitality increases maximum health. Characters gain levels from victories, and party members can recover or spend resources and items during exploration and combat.

## Technology

Vanilla HTML/CSS/JavaScript and Three.js. The dungeon, first-person camera, party creator, minimap, combat interface, progression, and game state are implemented in `index.html`.
