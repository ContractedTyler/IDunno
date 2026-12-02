# Gloamward — The Ninefold Descent

A browser-based, first-person, grid dungeon crawler. Open `index.html` in a modern browser with internet access (Three.js is loaded from a CDN). Start at the title screen, choose **Descend into the depths**, build four party members, and begin the run.

## Start and run flow

The title button opens the character creator; **Enter the depths** starts a fresh run. The game synthesizes music and effects locally with Web Audio, so no sound assets need downloading. Browsers require a user gesture before audio can play: the first title-screen click unlocks the eerie title theme. Use the lower-right audio toggle to mute or resume.

Music adapts between the title's deep bell/drone, dungeon exploration, combat, a level-up fanfare, nine individual Circle boss themes, and the game-over lament. Sound effects cover attacks by damage type, hits, blocks, dodges, traps, disarming, chests, items, healing, and death.

A party wipe ends the encounter and run. The game-over screen summarizes floor reached, duration, steps, encounters, kills, chests, disarmed traps, items, gold, and each hero's final level and weapon mastery. **Return to title** clears the party and run state so a new party can be created.

## Controls

- **W / ↑**, **S / ↓** move; **A / D** turn; **Q / E** strafe.
- **C** search a chest, merchant tile, or keyed Circle chamber.
- **F** attempt to disarm a detected trap.
- Select battle actions from the combat panel. Spend level-up points from each character's card.

## Testing

The title-to-creator-to-run and game-over-to-title transitions are wired to explicit button handlers, and keyboard movement is gated while menus are open. I could not launch a browser or run an automated browser test from the GitHub file-editing environment; please smoke-test in a modern browser with internet access, including enabling audio on the first click.
