## Desc

Optifine Snippets is a simple snippets extension for resource pack developers. It contains snippets for common OptiFine `.properties` files, starter templates for whole files, and `pack.mcmeta`.

![Typing a snippet in VS Code](gif.gif)

## Usage
Type part of a snippet, press enter, and the snippet unfolds. Press tab to move to the next value.

In VS Code 1.109 and newer, snippets only appear in the files they belong to, so save your file in its OptiFine folder first (for example `assets/minecraft/optifine/ctm/`). Older versions show every snippet in every file.

If no suggestions appear while you type, press `Ctrl+Space`.

## File templates
| Snippet | Creates | Folder |
|:--------|:--------|:-------|
| `optifine-sky` | custom sky layer | `optifine/sky/` |
| `optifine-ctm` | connected texture with 47 tiles | `optifine/ctm/` |
| `optifine-ctm-compact` | connected texture with 5 tiles | `optifine/ctm/` |
| `optifine-ctm-random` | random block textures | `optifine/ctm/` |
| `optifine-cit` | new texture for a renamed item | `optifine/cit/` |
| `optifine-random` | random entity rule with a fallback | `optifine/random/` |
| `optifine-jem` | custom entity model | any `.jem` file |
| `pack.mcmeta` | `pack.mcmeta` for Minecraft 1.21.9 and newer | `pack.mcmeta` |

## Property snippets
| File | Snippets |
|:-----|:---------|
| Random entities | `textures.` `skins.` `weights.` `biomes.` `heights.` `name.` `professions.` `colors.` `baby.` `health.` `moonPhase.` `dayTime.` `weather.` `nbt.` `sizes.` `blocks.` |
| Connected textures (CTM) | `method=` `matchTiles=` `weight=` |
| Custom items (CIT) | `weight=`, and `useGlint` in `cit.properties` |
| `color.properties` | `potion.` `egg.` `map.` `sheep.` `collar.` `dye.` `text.` `text.code.` `screen.` |
| Colormaps | `format=` `blocks=` `source=` `color=` `yVariance=` `yOffset=` |
| `background.properties` | `blur1=` `blur2=` `blur3=` `overlay` `weight=` |
| `block.properties` | `layer.solid` `layer.cutout` `layer.translucent` |
| `emissive.properties` | `suffix.emissive` |

The property names follow the [official OptiFine documentation](https://github.com/sp614x/optifine/tree/master/OptiFineDoc/doc).

## Bugs
Please report any bugs on the github repo at
[Optifine Snippets VS-Code Extension](https://github.com/CoderEgloo/optifine-snippets)

---
# **Enjoy!**
