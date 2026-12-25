# Hidden Item Sparkles

Marks every hidden item you haven't picked up yet with a small blinking sparkle on its tile, so you can see where the Itemfinder would beep without walking into every bush.

![The sparkle blinking on a hidden item in Pokémon Yellow](https://raw.githubusercontent.com/depende3000/hidden_item_sparkles/main/.github/assets/demo.gif)

## What it changes

- Draws a sparkle on each uncollected hidden item. It disappears once you pick the item up.
- Optionally marks hidden Game Corner coins too.
- Items on a connected map visible across a route edge are marked as well.
- In the classic color modes (OG YELLOW, SGB, …) the sparkle is black and white, so the game colors it with the map's palette like any other sprite. In ADVANCED it is gold.
- Purely visual: it reads the game's own hidden-item list and the save's "already collected" list, and changes nothing in the game or the save.

## Controls and options

- **H** hides or shows the sparkles while walking around (until the game restarts).
- **SHOW HIDDEN ITEMS** and **HIDDEN COINS TOO** in the mod's options.

## Install

1. Download `hidden_item_sparkles-<version>.zip` from the [releases page](https://github.com/depende3000/hidden_item_sparkles/releases).
2. In the launcher, MODS → **Import mod .zip**.
3. Enable it. It works on an existing save.

With `github` set in the manifest, the launcher's **Update** and **Versions** buttons take over from here.

## Compatibility

- Pokémon Red, Blue and Yellow. Mod API 2, engine `>=0.1.37 <2.0.0`; tested on 0.4.10 with and without Dramaless Shape 2.0.4.
- Works in the 2D view, the TILT view (the sparkle lies on the tilted ground) and 3D world mods such as Dramaless Shape, through the engine's `ctx.drawFx` field-effects hook. In 3D it is drawn over the scene, so it stays visible behind trees and walls; a 3D mod that does not call `drawFx` will not show it.
- `engine_internals`: wraps the overworld's world draw and the pipelines' `drawFx` hook for the markers, and the key handler for **H**. No network, no file access.
- Link play is unaffected. No known conflicts.

## Credits

By depende3000. MIT license.
