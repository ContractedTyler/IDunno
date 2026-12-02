# Gloamward — The Sundered Depths

A browser-based, first-person 3D dungeon crawler with grid movement, turn-based party combat, and no build step. Open `index.html` in a modern browser with an internet connection (Three.js and fonts are loaded from CDNs).

## Party progression

Each hero has an individual experience bar and earns experience for participating in combat. A hero who is dead when combat ends gets no experience; revive them before the encounter ends for them to qualify. Every level awards a stat point (luck can grant an extra point at 1% per three luck, capped at 30%); allocate points from the hero's party card. Attributes cap at 30 and character level caps at 99. Weapon mastery is tracked separately for each hero and weapon, advances only through that weapon's use, and caps at level 10.

## Enemies and conditions

Encounter dungeon creatures including slimes, skeletons, bats, spiders, wraiths, and floor bosses. Slimes often defend, skeletons resist physical damage, bats attack in flurries and may poison or paralyze, and other foes have their own combat behaviors. Party weapon mastery, calling skills, spells, and racial actions can inflict poison, paralysis, burn, or bleed. Tonic, Antidote, Wake Salts, Burn Salve, and Revive Draught items address healing, ailments, and revival; shops sell supplies when encountered.

## Floor exploration

Every floor is newly generated, with connected rooms, a guaranteed route to its locked boss chamber, random traps, a key, and a chance of a shop. At the start of each floor, the party is told whether to search chests for the key or hunt enemies for the key-carrier. A shop starts at 5% chance; each floor without one doubles the next floor's odds (up to 100%). Finding a shop resets the *following* floor's chance to 0%; from there it rises by the same doubling rule. Search chests and use **C** to shop/open them, press **F** beside sensed traps to disarm, and reach the boss room with the key to descend.

## Controls

- **W / ↑** forward, **S / ↓** back, **A / D** turn, **Q / E** strafe.
- **C** search a chest, enter a shop, or unlock the boss encounter.
- **F** attempt to disarm an identified trap.

## Technology

Vanilla HTML/CSS/JavaScript and Three.js. The party creator, generated portraits, dungeon generation, combat, progression, ailments, traps, shops, and weapon mastery are implemented in `index.html`.
