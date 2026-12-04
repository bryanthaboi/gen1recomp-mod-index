# Day & Night

Adds a time of day to the outdoor maps of **Emerald, Ruby and Sapphire**, following the game's own clock.

| Period  | Hours       | Look                       |
|---------|-------------|----------------------------|
| Morning | 4:00–11:00  | soft warm tint             |
| Day     | 11:00–18:00 | the game's normal colours  |
| Evening | 18:00–21:00 | orange                     |
| Night   | 21:00–4:00  | dark blue                  |

The hours are the Gen 5/6 ones used by pokeemerald-expansion.

- **Gradual changes:** in the last hour of each period the tint moves toward the next one in four 15-minute steps.
- **Lights after dark:** in the evening and at night these light up in every town and city:
  - house windows;
  - the glass doors of Poké Marts, Pokémon Centers and Gyms;
  - the Battle Tents on Emerald, and the Contest Halls in the same spots on Ruby/Sapphire;
  - Rustboro's street lamps;
  - the Battle Frontier (Emerald only).
- **Outdoors only:** indoor maps, text boxes and menus keep their normal colours.
- **TIME OF DAY option:** CLOCK (the default) follows the game's clock. MORNING, DAY, EVENING or NIGHT locks that period.

Lights exist only in towns and cities. Routes, caves and the sea get the tint without lights.

The mod contains no game graphics. Its light maps only record which pixels light up, and they were baked from the pret decomp data (pokeemerald-expansion and pokeruby). The bake scripts are in the repository.

Tested on gen1recomp 0.4.8 (macOS) with Emerald, Ruby and Sapphire.
