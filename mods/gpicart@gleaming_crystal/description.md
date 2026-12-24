# Gleaming Crystal

Based on [Polished Crystal](https://github.com/Rangi42/polishedcrystal) by Rangi42 and its contributors, made with Rangi42's OK. A mod for gen1recomp. Based on the Pokemon Gen 1 Recompilation Project by BOIS CLUB GAMES, LLC (https://github.com/bryanthaboi/gen1recomp).

Gleaming Crystal plays all of Polished Crystal 3.2.3 on gen1recomp's Crystal engine, read from your own Polished Crystal ROM, with a new interface I made, **GleamingUI**, and changes of mine: two extra rivals, new places and facilities, a house of your own, a phone-style Pokégear, Hard and Ultra difficulties with an improved AI, and many options. It is not a new game: the maps, story, Pokemon, graphics, text and music are Polished Crystal's.

I made it with the help of AI (Claude, by Anthropic). The design and every decision are mine. More in the [README](https://github.com/gpicart/gleaming-crystal#use-of-ai).

## This listing is the mod alone

This entry is the mod by itself, for whoever wants to choose the mods beside it. **To play it as I test it, install the Gleaming Crystal cart instead**: it pins this mod and Gmarc's Gen 2 Voxel Mod at tested versions, with the 3D on, and gives the game its own save folder.

## Install

You need gen1recomp v0.4.7 or newer, Pokemon Crystal 1.1 imported by the launcher, and the Polished Crystal 3.2.3 ROM (the regular `polishedcrystal-3.2.3.gbc`). The full steps are in [docs/install.md](https://github.com/gpicart/gleaming-crystal/blob/main/docs/install.md).

## Compatibility

- Engine `>=0.4.7`, tested on v0.4.7 to v0.4.10. The mod changes the engine from the inside, so a newer engine may break it: it still loads, and says so in the log.
- Profile `total_conversion`, with `engine_internals`.
- Tested beside **Gmarc's Gen 2 Voxel Mod** v1.0.19 (3D). Most other mods expect plain Crystal's maps and species and may not work: start a new save to try one.
- Without the cart, the mod shares plain Crystal's save folder.

## Credits

- **Polished Crystal** is by Rangi42 and many contributors ([CREDITS.md](https://github.com/Rangi42/polishedcrystal/blob/v3.2.3/CREDITS.md)), built on [pokecrystal](https://github.com/pret/pokecrystal) by pret.
- **gen1recomp** is by BOIS CLUB GAMES, LLC.
- **Gen 2 Voxel Mod** is by [Gmarc](https://github.com/gmarcmods/gmarcs_gen2_voxel_mod).
- **Gleaming Crystal**, GleamingUI and my extras are by me (gpicart). License: GPLv3 with the additional terms in [LICENSE.md](https://github.com/gpicart/gleaming-crystal/blob/main/LICENSE.md).

Report problems to me, [on the repository](https://github.com/gpicart/gleaming-crystal/issues), not to the Polished Crystal, gen1recomp or Gen 2 Voxel Mod developers.
