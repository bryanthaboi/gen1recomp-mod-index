# Gleaming Crystal

Based on [Polished Crystal](https://github.com/Rangi42/polishedcrystal) by Rangi42 and its contributors, made with Rangi42's OK. A mod for gen1recomp. Based on the Pokemon Gen 1 Recompilation Project by BOIS CLUB GAMES, LLC (https://github.com/bryanthaboi/gen1recomp).

**Gleaming Crystal as I test it, in 3D.** This cart plays all of Polished Crystal 3.2.3, read from your own ROM, with GleamingUI, my interface, and my extras: two extra rivals, new places and facilities, a house of your own, a phone-style Pokégear, Hard and Ultra difficulties with an improved AI, and many options. It is not a new game: the content is Polished Crystal's.

I made it with the help of AI (Claude, by Anthropic). The design and every decision are mine. More in the [README](https://github.com/gpicart/gleaming-crystal#use-of-ai).

## What the cart pins

It is a **sealed+** cart: a fixed set of mods, each at one exact build, and nothing else runs on it.

- **[Gmarc's Gen 2 Voxel Mod](https://github.com/gmarcmods/gmarcs_gen2_voxel_mod)** v1.0.19, by Gmarc, pinned as he published it and downloaded from his own Release: the 3D view of the overworld and of battles. I adapted Gleaming Crystal to it so that Polished's maps, buildings and trees are built right in 3D. **It starts on**; you can switch it off in the launcher, and the game then plays in 2D. The 3D makes the game slower to open (about 9 seconds on my PC).
- **[Gleaming Crystal](https://github.com/gpicart/gleaming-crystal)** itself, at the cart's version.

The cart gives the game its own save folder, apart from plain Crystal's. If you already have a newer Voxel Mod installed, the cart asks to install v1.0.19 in its place: gen1recomp keeps one copy of each mod. A newer Voxel Mod reaches the cart with a new release of Gleaming Crystal, once I have tested it.

Want other mods beside it? Install the Gleaming Crystal mod alone instead.

## Before you start

You need gen1recomp v0.4.7 or newer, Pokemon Crystal 1.1 imported by the launcher, and the Polished Crystal 3.2.3 ROM (the regular `polishedcrystal-3.2.3.gbc`), which the game asks for on its first boot. The full steps are in [docs/install.md](https://github.com/gpicart/gleaming-crystal/blob/main/docs/install.md).

## Credits

- **Polished Crystal** is by Rangi42 and many contributors ([CREDITS.md](https://github.com/Rangi42/polishedcrystal/blob/v3.2.3/CREDITS.md)), built on [pokecrystal](https://github.com/pret/pokecrystal) by pret.
- **gen1recomp** is by BOIS CLUB GAMES, LLC.
- **Gen 2 Voxel Mod** is by [Gmarc](https://github.com/gmarcmods/gmarcs_gen2_voxel_mod), pinned here as published; this cart ships none of its files.
- **Gleaming Crystal**, GleamingUI and my extras are by me (gpicart). License: GPLv3 with the additional terms in [LICENSE.md](https://github.com/gpicart/gleaming-crystal/blob/main/LICENSE.md).

Report problems with the cart to me, [on the repository](https://github.com/gpicart/gleaming-crystal/issues), not to Gmarc or the Polished Crystal or gen1recomp developers.
