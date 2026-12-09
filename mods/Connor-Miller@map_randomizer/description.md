# Map Randomizer

A door and warp randomizer for **Pokémon Crystal**. Doors, cave entrances, stairs and ladders are shuffled: 758 of Crystal's 962 warps, everything that pairs cleanly. The pairs stay **two-way**: if a door takes you somewhere, going back through it brings you home.

## Seeds you can always finish

A seed is only used if the mod's logic proves it can be **beaten** and can't **strand** you. A seed that fails either check is skipped. The logic accounts for:
- badges, HMs, key items and story events;
- one-way ledges and drops;
- puzzle rooms;
- trainers that block a path.

The logic was also checked by AI playthroughs in the real game: seven Johto seeds finished 13/13 across all three difficulties, and full-game seed 4242 finished 22/22, including Red.

## Options

All of these are set in **MODS**. Seed, scope and field moves are fixed when you start a new game.

- **SEED (0 = RANDOM):** a number, or 0 for a random one.
- **SCOPE:** `full` (the default: all 16 gyms, the Elite Four, Lance and Red) or `johto` (the 8 Johto gyms, the Elite Four and Lance).
- **FIELD MOVES:** `BADGE ONLY` (the default) lets you use CUT, SURF and the rest once you hold the HM and its badge; no Pokémon has to learn the move. `NEEDS LEARNER` keeps the original rule.
- **LEVEL SCALING** (on by default): wild, trainer and league levels follow your badge count, so any gym order is playable.
- **DIFFICULTY:** `EASY` (the default), `MEDIUM` or `HARD`, with scaling on. Medium keeps every opponent above the previous level cap; Hard keeps them within 2 levels of the cap and gives gym leaders, the Elite Four, Lance, Red and the rival 4-6 Pokémon.
- **LEVEL CAP** (off by default): no EXP past the next required opponent's ace. A reusable **Super Candy** in Key Items brings your team up to the cap.
- **NPC MARKERS:** a "!" over people who give an item or are needed to progress.

## Helpers

- **GOALS** in the start menu shows your progress (16 leaders, the Elite Four, Lance and Red, in any order). It also has a **DOORS** page listing every door you've found.
- **PERMAREPEL** (Key Items): a REPEL you switch on or off that never runs out.
- **RETURN WING** (Key Items) takes you to the Pokémon Center your next whiteout would use, so a dead end never costs a lost battle.
- A warning in a gym whose win would start the Rocket takeover and cut you off.

## Install

1. Download `map_randomizer-<version>.zip` from the [releases](https://github.com/Connor-Miller/map_randomizer/releases).
2. In gen1recomp, choose **Install mod** and pick the zip.
3. Enable the mod and pick a seed and scope.
4. Start a **new game** from your own imported Crystal ROM.

## Notes

- **Crystal only.** On Gold or Silver the mod leaves every warp as it is.
- **Not compatible with Gen1WildUI.** Don't run the two together. This mod works around its PACK and POKEMON BOX crashes, but its PARTY menu still crashes on current engine versions.
- Please report problems in [Issues](https://github.com/Connor-Miller/map_randomizer/issues).
- **Engine code.** The mod patches the engine's PACK menu and box names, so the mod manager shows **PATCHES ENGINE CODE**. The patches stop crashes when another mod adds an unlabelled item-menu row (a PIN, for example) or asks for a box name without the save data.
