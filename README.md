# Gloamward — The Ninefold Descent

A browser-based, first-person, grid-based dungeon crawler with turn-based party combat. Open `index.html` in a modern browser with internet access; Three.js and fonts are loaded from CDNs.

## Nine Circle bosses

The keyed boss chamber on each generated floor summons one of nine Circle bosses, selected independently of the floor's descent order. Each has a distinct palette, persona, combat behavior, and special rules:

1. **Limbo — The Uncrowned:** drains focus.
2. **Lust — The Gale-Bound:** sweeping force and paralysis.
3. **Gluttony — The Maw Below:** regenerates and consumes supplies.
4. **Greed — The Gilded Miser:** alternates a gilded guard and coin-stealing attacks.
5. **Wrath — The Red Fury:** damage intensifies as its health falls.
6. **Heresy — The Burning Heresiarch:** Magic attacks and lingering burn.
7. **Violence — The Bloodroot Titan:** heavy Bash damage and bleeding.
8. **Fraud — The Many-Faced:** feints, Pierce strikes, and paralysis.
9. **Treachery — The Frozen Traitor:** guarded attacks and paralysis.

Circle identities are not tied to floor number. Floors are newly generated; the party is told whether to search a chest for the key or defeat a randomly selected key-carrier. A shop has a 5% initial chance; absent shops double the next floor's odds, while finding one resets the next floor's odds to 0% before the doubling sequence resumes.

## Damage, combat FX, and status

All attacks use one of **Slash**, **Bash**, **Pierce**, or **Magic** damage. Swords/axes slash, blunt weapons bash, pointed weapons pierce, and all offensive spells use Magic damage. Hit, miss, block, and critical outcomes get visible, color-coded impact effects; party and enemy actions use the same feedback system. Weapon mastery rises only through use by that character, to level 10.

Slimes commonly defend; skeletons resist Slash; bats can poison or paralyze; spiders and wraiths also have distinct status attacks. Party skills, spells, weapons, and consumables can cause or cure ailments. Healing, buff, debuff, and escape items have their own visual effects; smoke bombs escape ordinary encounters, while the Circle Gate Charm is intended for boss-escape attempts.

## Loot compendium

The in-game compendium (**L**) lists all generated supplies and spells. Loot includes Small Tonic, Healing Draught, Phoenix Elixir, Focus Tea, Antidote, Wake Salts, Burn Salve, Hemostatic Gel, Panacea, Revive Draught, Ironbark Oil, Fleetfoot Tonic, Sharpening Stone, Ward Sigil, Bitter Dust, Binding Rune, Venom Vial, Ash Flask, Smoke Bomb, and Circle Gate Charm. Spells include Ember Bolt, Moon Arrow, Radiant Pulse, Iron Ward, Mending Light, Venom Hex, Frost Bind, and Cinder Wave. Chests and enemy drops generate loot; shops sell rotating stock.

## Controls

- **W / ↑**, **S / ↓** move; **A / D** turn; **Q / E** strafe.
- **C** search a chest/shop or enter the keyed boss chamber.
- **F** attempt to disarm an identified trap.
- **L** open the item and boss compendium.

Character XP, level-up attribute allocation, luck bonus points, race portraits, ailments, traps, party combat actions, and the per-character weapon mastery system remain part of the game.
