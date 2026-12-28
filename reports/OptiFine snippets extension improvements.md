# Fix ten snippets, then add templates

**Fix the snippets first; you do not need to write a program yet.** OptiFine's official documentation defines about 20 resource-pack file formats, and this extension covers only some of them. Of its 43 snippets, **10 can insert text the docs do not support**: five are always wrong (for example `souce=` instead of `source=`), three set options OptiFine lists as "not implemented", and two are wrong for some choices. Whole areas have no snippets at all: sky, custom GUIs, animations and entity models. The download is also about 6.7 MB, almost all of it one GIF; excluding the GIF cuts it to about 14 KB. My recommendation is **Option A now** (correct snippets, file targeting, a few whole-file templates), then **the small first half of Option B** (automatic checking of `.jem` and `.jpm` model files). Leave Option C, a real program, until users ask for it. I checked the property names and values here against the docs at commit 258ab0b (9 December 2026), but **nothing was tested in Minecraft or in a running VS Code**.

## Ten snippets insert text the docs do not support

"Line" is the line number in [snippets.code-snippets](https://github.com/CoderEgloo/optifine-snippets/blob/HEAD/snippets/snippets.code-snippets). Property names are case-sensitive and must match exactly ([properties_files.txt:19](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L19)).

| Snippet (line) | Inserts now | Should insert | Why |
|---|---|---|---|
| `source=` (337) | `souce=...` | `source=...` | Typing error ([colormap.properties:62](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L62)) |
| `biome.` (50) | `biome.N=` | `biomes.N=` | The property is plural ([random_entities.properties:91](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L91)) |
| `overlay.N` (238) | `overlay.1.top=` | `overlay1.top=` | No dot before the number. The color has 8 hex digits, transparency first ([background.properties:41-49](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L41-L49)) |
| `blur` (229) | `blur1=1-64` | `blur1=1` | `1-64` is the allowed range, not a value ([background.properties:37-39](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L37-L39)) |
| `layer.cutout_mipped` (184) | `layer.cutout_mipped=` | Delete; use `layer.cutout=` | Only solid, cutout and translucent exist, and `cutout` already includes mipmaps ([block.properties:14-27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L14-L27)) |
| `method=` (193) | `average`, `layered` or `cycle` | One of the 15 CTM methods | The current values are "not implemented" ([cit.properties:5-8](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit.properties#L5-L8)). `method` is required in CTM files, with other values ([ctm.properties:62-82](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L62-L82)) |
| `cap=` (202) | `cap=count` | Delete | Not implemented ([cit.properties:5-8](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit.properties#L5-L8)) |
| `fade=` (211) | `fade=seconds` | Delete | Not implemented ([cit.properties:5-8](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit.properties#L5-L8)) |
| `text.` (301) | `text.code=` for one choice | `text.code.0=` to `text.code.31=` | The number is missing ([color.properties:255-287](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L255-L287)) |
| `map.` (265) | `map.obsidian=` for one choice | `map.podzol=` | `obsidian` is not listed. Seven names are also missing ([color.properties:110-174](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L110-L174)) |

There are three smaller faults of the same kind:

- **`format.` (318):** the shortcut ends in a dot but inserts `format=`. A simulation of VS Code's matching rules suggests that typing `format=` never offers it.
- **`potion.` (247):** seven effects are missing: darkness, infested, oozing, raid_omen, trial_omen, weaving and wind_charged ([color.properties:47-87](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L47-L87)).
- **Placeholders that are not values:** `hex-color`, `tile list`, `block` and `version-num` stay in the file if the user tabs past them. Use a real example such as `ffffff`.

**Keep `layer.solid`, `layer.cutout` and `layer.translucent`.** They are labelled "(shaderpack)", but the docs define them for the resource-pack file `assets/minecraft/optifine/block.properties` ([block.properties:9-27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L9-L27)). Only the label is wrong.

### Seven descriptions would mislead a user

| Snippet | Says now | What it really does |
|---|---|---|
| `textures.` | "declaring custom item textures" | Lists which random-entity textures a rule may use; 1 is the vanilla texture ([random_entities.properties:77-79](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L77-L79)) |
| `name.` | "customizing texture name" | Matches the entity's name ([random_entities.properties:98-120](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L98-L120)) |
| `nbt.` | "texture based on mob size" | Matches any NBT tag the client can see ([random_entities.properties:189-192](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L189-L192)). Size has its own property, `sizes.N` ([random_entities.properties:179-187](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L179-L187)) |
| `weight=` | "weight ratio" | In CTM it is a priority: the highest wins ([ctm.properties:57-60](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L57-L60)). The random ratio is `weights=` ([ctm.properties:242-250](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L242-L250)) |
| `heights.` (and `biome.`) | "customizing spawn height" / "spawn biome" | A condition on where the entity was when it spawned or was first seen; it does not change spawning ([random_entities.properties:51-54](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L51-L54)) |
| `blocks.` | "block that entity is standing on" | Also matches the block itself for block entities such as chests ([random_entities.properties:194-198](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L194-L198)) |
| `layer.*` | "(shaderpack)" | Resource-pack render layers, see above |

Six descriptions are empty: `suffix.emissive`, `skins.`, `method=`, `cap=`, `fade=` and `useGlint`. Four contain spelling mistakes: "panaroma" (twice), "varinace" and "mamgma". Because names like `weight` and `method` mean different things in different files, **start every description with the file it belongs to**, for example "CTM: ...".

## Paste these corrections first

In `snippets/snippets.code-snippets`, delete the entries `cap`, `fade` and `layer.cutout_mipped`. Then replace the entries that share a name with the ones below, and add those that are new (`blur2 and blur3`, `text.code`, `sizes.`). The block is a complete JSON object, so copy the entries without the outermost `{` and `}`, and make sure a comma separates every two entries.

```json
{
  "Pack.mcmeta-Data": {
    "prefix": "pack.mcmeta",
    "body": [
      "{",
      "  \"pack\": {",
      "    \"description\": \"${1:My resource pack}\",",
      "    \"min_format\": ${2:69},",
      "    \"max_format\": ${3:104}",
      "  }",
      "}"
    ],
    "description": "pack.mcmeta for Minecraft 1.21.9 (format 69) and newer"
  },
  "textures.": {
    "prefix": "textures.",
    "body": ["textures.${1:1}=${2:2-4}"],
    "description": "Random entities: textures this rule may use (1 = vanilla texture). Old name: skins.N"
  },
  "biome.": {
    "prefix": "biomes.",
    "body": ["biomes.${1:1}=${2:plains forest}"],
    "description": "Random entities: only in these biomes (space-separated list)"
  },
  "heights.": {
    "prefix": "heights.",
    "body": ["heights.${1:1}=${2:0-55}"],
    "description": "Random entities: only at these heights. Negative range: (-64)-0"
  },
  "name.": {
    "prefix": "name.",
    "body": ["name.${1:1}=${2:ipattern:*example*}"],
    "description": "Random entities: only if the entity has this name"
  },
  "nbt.": {
    "prefix": "nbt.",
    "body": ["nbt.${1:1}.${2:carriedBlockState.Name}=${3:minecraft:grass_block}"],
    "description": "Random entities: only if this NBT tag matches (client-side data only)"
  },
  "sizes.": {
    "prefix": "sizes.",
    "body": ["sizes.${1:1}=${2:0 1 3}"],
    "description": "Random entities: slime, magma cube (0-255) or phantom (0-64) size"
  },
  "blocks.": {
    "prefix": "blocks.",
    "body": ["blocks.${1:1}=${2:grass_block}"],
    "description": "Random entities: block the entity stands on, or the block entity itself"
  },
  "layer.solid": {
    "prefix": "layer.solid",
    "body": ["layer.solid=${1:oak_leaves}"],
    "description": "block.properties: no transparency (space-separated list of blocks)"
  },
  "layer.cutout": {
    "prefix": "layer.cutout",
    "body": ["layer.cutout=${1:oak_door}"],
    "description": "block.properties: fully clear or fully solid pixels. Old name: cutout_mipped"
  },
  "layer.translucent": {
    "prefix": "layer.translucent",
    "body": ["layer.translucent=${1:glass_pane}"],
    "description": "block.properties: half-transparent pixels. Not for full solid cubes such as stone"
  },
  "method": {
    "prefix": "method=",
    "body": ["method=${1|ctm,ctm_compact,horizontal,vertical,horizontal+vertical,vertical+horizontal,top,random,repeat,fixed,overlay,overlay_ctm,overlay_random,overlay_repeat,overlay_fixed|}"],
    "description": "CTM: how the replacement texture is chosen (required)"
  },
  "weight": {
    "prefix": "weight=",
    "body": ["weight=${1:0}"],
    "description": "CTM and CIT: priority, highest wins (default 0). Panorama: random weight (default 1)"
  },
  "blur": {
    "prefix": "blur1=",
    "body": ["blur1=${1:1}"],
    "description": "background.properties: panorama blur level, 1 to 64"
  },
  "blur2 and blur3": {
    "prefix": ["blur2=", "blur3="],
    "body": ["blur${1|2,3|}=${2|1,2,3|}"],
    "description": "background.properties: panorama blur level, 1 to 3"
  },
  "overlay": {
    "prefix": "overlay",
    "body": ["overlay${1|1,2|}.${2|top,bottom|}=${3:80FFFFFF}"],
    "description": "background.properties: panorama overlay color, ARGB (first two digits = opacity)"
  },
  "potion": {
    "prefix": "potion.",
    "body": ["potion.${1|absorption,bad_omen,blindness,conduit_power,darkness,dolphins_grace,fire_resistance,glowing,haste,health_boost,hero_of_the_village,hunger,infested,instant_damage,instant_health,invisibility,jump_boost,levitation,luck,mining_fatigue,nausea,night_vision,oozing,poison,raid_omen,regeneration,resistance,saturation,slowness,slow_falling,speed,strength,trial_omen,unluck,water_breathing,weakness,weaving,wind_charged,wither,water|}=${2:385dc6}"],
    "description": "color.properties: potion color (water = plain water bottle)"
  },
  "map": {
    "prefix": "map.",
    "body": ["map.${1|air,grass,sand,cloth,tnt,ice,iron,foliage,clay,dirt,stone,water,wood,quartz,gold,diamond,lapis,emerald,podzol,netherrack,white,orange,magenta,light_blue,yellow,lime,pink,gray,light_gray,cyan,purple,blue,brown,green,red,black,white_terracotta,orange_terracotta,magenta_terracotta,light_blue_terracotta,yellow_terracotta,lime_terracotta,pink_terracotta,gray_terracotta,light_gray_terracotta,cyan_terracotta,purple_terracotta,blue_terracotta,brown_terracotta,green_terracotta,red_terracotta,black_terracotta,crimson_nylium,crimson_stem,crimson_hyphae,warped_nylium,warped_stem,warped_hyphae,warped_wart_block,deepslate,raw_iron,glow_lichen|}=${2:7fb238}"],
    "description": "color.properties: block color on maps"
  },
  "text": {
    "prefix": "text.",
    "body": ["text.${1|xpbar,boss,sign|}=${2:80ff20}"],
    "description": "color.properties: XP level, boss bar or sign text color"
  },
  "text.code": {
    "prefix": "text.code.",
    "body": ["text.code.${1:0}=${2:000000}"],
    "description": "color.properties: chat color code, 0 to 31"
  },
  "format": {
    "prefix": "format=",
    "body": ["format=${1|vanilla,grid,fixed|}"],
    "description": "Colormap: format of the color map"
  },
  "source": {
    "prefix": "source=",
    "body": ["source=${1:./texture.png}"],
    "description": "Colormap and sky: image to use"
  }
}
```

Some rules accept several values separated by spaces. The existing `weather.` snippet offers a pick-list, which allows only one, so add "several allowed, for example `clear rain`" to its description ([random_entities.properties:174-177](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L174-L177)).

## Sky, CTM, CIT and model files are the biggest gaps

The README says the extension has snippets for "all Optifine .properties files". It does not. The "Covered today" counts are documented properties that have a usable snippet. The complete property tables, with allowed values and defaults, are in `research_notes/OptiFine snippets extension improvements/`.

| Priority | File | Covered today | Add |
|---|---|---|---|
| 1 | CTM (connected textures), `optifine/ctm/` | 2 of 23 | `method`, `tiles`, `matchBlocks`, `connect`, `faces`, plus templates ([ctm.properties:26-316](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L26-L316)) |
| 1 | CIT (custom items), `optifine/cit/` | 1 of 19, by accident (`weight=`) | `type`, `items`, `texture`, `model`, `components.`, `enchantments`, `damage` ([cit_single.properties:23-141](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L23-L141)) |
| 1 | Sky, `optifine/sky/world0/` | No dedicated snippets | Whole-layer template ([sky.properties:46-144](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L46-L144)) |
| 1 | Entity models, `optifine/cem/*.jem` | None | File, model part, box and animation snippets ([cem_model.txt:279-311](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cem_model.txt#L279-L311)) |
| 2 | Random entities, `optifine/random/` | 13 of 17 | `biomes.` fix, `sizes.`, `seedOffset.`, `seedSource.` ([random_entities.properties:179-206](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L179-L206)) |
| 2 | Custom GUIs, `optifine/gui/container/` | No dedicated snippets | `container`, `texture`, conditions ([custom_guis.properties:16-40](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L16-L40)) |
| 2 | Animations, `optifine/anim/` | None | `from`, `to`, `x`, `y`, `w`, `h`, `duration` ([custom_animations.txt:25-35](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L25-L35)) |
| 2 | `color.properties` | Most groups | `particle.*`, `fog.*`, `sky.end`, `lilypad`, `clouds`, `xporb.time`, `palette.format` ([color.properties:24-40](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L24-L40), [color.properties:304-314](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L304-L314)) |
| 3 | Natural textures, better grass, loading screen, fonts | None | One template each ([natural.properties:4-15](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/natural.properties#L4-L15), [bettergrass.properties:4-36](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/bettergrass.properties#L4-L36), [loading.properties:21-45](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/loading.properties#L21-L45), [hd_fonts.txt:22-63](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/hd_fonts.txt#L22-L63)) |
| Skip | `dynamic_lights.properties` | None | Meant for mods, not packs ([dynamic_lights.properties:9-10](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/dynamic_lights.properties#L9-L10)) |

One trap: rule snippets such as `heights.` insert a numbered key (`heights.1=`), which is right for random entities. Sky, GUI and CTM files use the plain key (`heights=`), so they need their own versions ([sky.properties:137-138](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L137-L138)).

### Old names belong in descriptions, not in the inserted text

| Current name | Old name | Status of the old name |
|---|---|---|
| `textures.N` | `skins.N` | Still usable ([random_entities.properties:80-81](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L80-L81)) |
| `colors.N` | `collarColors.N` | Still recognized ([random_entities.properties:143](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L143)) |
| `heights` | `minHeight`, `maxHeight` | Still recognized in CTM ([ctm.properties:135](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L135)) |
| `enchantments` | `enchantmentIDs` | Still recognized ([cit_single.properties:107](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L107)) |
| `components.custom_name` (CIT) | `nbt.display.Name` | Some old NBT checks still work ([cit_single.properties:137-139](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L137-L139)). In random entities, `nbt.` is still the current name |
| `cutout` | `cutout_mipped` | Removed from the docs in January 2026 ([commit 07ec2ca](https://github.com/sp614x/optifine/commit/07ec2ca)) |
| `optifine/` folder | `mcpatcher/` folder | Renamed for Minecraft 1.13 ([README.md:1-7](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/README.md?plain=1#L1-L7)) |

## Ready-to-paste templates for the most useful files

Save this block as a new file, `snippets/templates.code-snippets`, and add it to `package.json` as shown in the packaging section. `include` makes each template appear only in the right folder. It works from VS Code 1.109 ([release notes](https://code.visualstudio.com/updates/v1_109)); from the source code, older versions should ignore it and show the snippet everywhere, as happens today.

```json
{
  "Sky layer": {
    "prefix": "optifine-sky",
    "include": "**/optifine/sky/**/*.properties",
    "body": [
      "source=${1:./$TM_FILENAME_BASE.png}",
      "startFadeIn=${2:18:00}",
      "endFadeIn=${3:19:00}",
      "endFadeOut=${4:6:00}",
      "blend=${5|add,subtract,multiply,dodge,burn,screen,replace,overlay,alpha|}",
      "rotate=${6|true,false|}",
      "speed=${7:1.0}",
      "axis=${8:0.0 0.0 1.0}",
      "weather=${9:clear}",
      "transition=${10:1}",
      "# Optional: biomes, heights, days, daysLoop",
      "$0"
    ],
    "description": "Sky: one layer (weather can list clear, rain and thunder)"
  },
  "CTM full": {
    "prefix": "optifine-ctm",
    "include": "**/optifine/ctm/**/*.properties",
    "body": [
      "matchBlocks=${1:glass}",
      "method=ctm",
      "tiles=${2:0-46}",
      "connect=${3|block,tile,state|}",
      "innerSeams=${4|false,true|}",
      "$0"
    ],
    "description": "CTM: standard connected texture, needs 47 tiles"
  },
  "CTM compact": {
    "prefix": "optifine-ctm-compact",
    "include": "**/optifine/ctm/**/*.properties",
    "body": [
      "matchBlocks=${1:glass}",
      "method=ctm_compact",
      "tiles=${2:0-4}",
      "connect=${3|block,tile,state|}",
      "innerSeams=${4|false,true|}",
      "$0"
    ],
    "description": "CTM: compact connected texture, needs only 5 tiles"
  },
  "CTM random": {
    "prefix": "optifine-ctm-random",
    "include": "**/optifine/ctm/**/*.properties",
    "body": [
      "matchTiles=${1:stone}",
      "method=random",
      "tiles=${2:0-3}",
      "weights=${3:10 5 5 1}",
      "symmetry=${4|none,opposite,all|}",
      "$0"
    ],
    "description": "CTM: random textures, one weight per tile"
  },
  "CIT renamed item": {
    "prefix": "optifine-cit",
    "include": "**/optifine/cit/**/*.properties",
    "body": [
      "type=item",
      "items=${1:diamond_sword}",
      "texture=${2:./$TM_FILENAME_BASE.png}",
      "components.custom_name=${3:ipattern:*excalibur*}",
      "# Optional: damage, stackSize, enchantments, enchantmentLevels, hand, weight",
      "$0"
    ],
    "description": "CIT: new texture for a renamed item. Old name of the rule: nbt.display.Name"
  },
  "Random entity rules": {
    "prefix": "optifine-random",
    "include": ["**/optifine/random/**/*.properties", "**/optifine/mob/**/*.properties"],
    "body": [
      "textures.${1:1}=${2:2-4}",
      "weights.${1:1}=${3:10 10 3}",
      "biomes.${1:1}=${4:desert badlands}",
      "heights.${1:1}=${5:(-64)-55}",
      "",
      "# Fallback if no rule above matches",
      "textures.${6:2}=${7:1-4}",
      "$0"
    ],
    "description": "Random entities: one rule plus a fallback"
  },
  "Entity model": {
    "prefix": "optifine-jem",
    "include": "*.jem",
    "body": [
      "{",
      "  \"textureSize\": [${1:64}, ${2:32}],",
      "  \"models\": [",
      "    {",
      "      \"part\": \"${3:body}\",",
      "      \"id\": \"${4:body}\",",
      "      \"attach\": ${5|false,true|},",
      "      \"invertAxis\": \"xy\",",
      "      \"translate\": [${6:0}, ${7:0}, ${8:0}],",
      "      \"boxes\": [",
      "        {\"coordinates\": [${9:-4}, ${10:0}, ${11:-4}, ${12:8}, ${13:8}, ${14:8}], \"textureOffset\": [${15:0}, ${16:0}]}",
      "      ]",
      "    }$0",
      "  ]",
      "}"
    ],
    "description": "Entity model: starter .jem file with one box"
  }
}
```

Notes on using them:

- **Sky:** the texture defaults to the name of the properties file. Number the files without gaps: OptiFine stops loading at the first missing one, and the docs number from `sky0` ([sky.properties:21-27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L21-L27)). The times shown are my example of a night layer.
- **CTM:** the full method needs 47 images (`0.png` to `46.png`) and the compact one needs 5, in the same folder as the properties file ([ctm.properties:64-65](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L64-L65), [ctm.properties:86-95](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L86-L95)).
- **CIT:** this is a renamed-item rule. `ipattern:` ignores upper and lower case, and `*` matches any text ([cit_single.properties:151-153](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L151-L153)).
- **Random entity:** the first matching rule wins. The number of weights should match the number of textures ([random_entities.properties:51-54](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L51-L54), [random_entities.properties:83-86](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L83-L86)). Negative heights in a range need brackets.
- **`.jem`:** `attach` set to `false` replaces the vanilla part, and `true` adds to it ([cem_model.txt:295](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cem_model.txt#L295)). Part names differ per mob, so check the list in [cem_model.txt:15-279](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cem_model.txt#L15-L279).

The same notes folder has more: 21 model and animation snippets in `cem_models_animation.md`, GUI, animation and color templates in `colors_gui_sky.md`, and more CTM and CIT templates in `rules_ctm_cit_entities.md`.

### pack.mcmeta is out of date too

The current snippet writes only `pack_format`. Since Minecraft 1.21.9 (resource format 69), packs give a range with `min_format` and `max_format`, as OptiFine's own examples do ([example](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/examples/Emissive%20Textures/pack.mcmeta)). The replacement above uses 69 to 104, where 104 is Minecraft 26.4.1, released 17 December 2026 ([version data](https://raw.githubusercontent.com/misode/mcmeta/summary/version.json)). A pack that also supports 1.21.8 or older still needs the older fields as well ([schema](https://raw.githubusercontent.com/SchemaStore/schemastore/master/src/schemas/json/minecraft-pack-mcmeta.json)); that version is in `colors_gui_sky.md`.

## Packaging: remove 6.7 MB and target the right files

I built the package on a scratch copy with the official tool, `vsce`. **As the folder stands, it is 6.76 MB and would also publish `research_notes/` and `reports/`. With the ignore file below it is 14.32 KB.** Replace `.vscodeignore` with:

```
.vscode/**
.vscode-test/**
.github/**
.gitignore
gif.gif
**/*.vsix
research_notes/**
reports/**
scripts/**
node_modules/**
vsc-extension-quickstart.md
```

The README picture still works, because `vsce` rewrites it to a GitHub link. Keep `gif.gif` in the repository for that reason. The other fixes are quick:

- **Every snippet appears in every language.** No snippet has a `scope` or `include`, so `color=` or `text.` can be suggested in Python or JavaScript ([VS Code docs](https://code.visualstudio.com/docs/editing/userdefinedsnippets)). Add `include` to each one, using the folders in the gap table. Prefer it to `scope: "properties"`, because other extensions, such as [Red Hat's Java support](https://github.com/redhat-developer/vscode-java/blob/main/package.json), give `.properties` files a different language name.
- **The version numbers disagree:** `0.0.1` in `package.json`, `1.0` in the changelog. Use `0.1.0` in both.
- **The Marketplace has little to search on:** add `keywords`, `license` and `bugs`.
- **The README needs correcting:** remove "all", change `biome.` to `biomes.`, and list the real shortcuts (`map.` and `collar.`, not `map.block` and `collar.color`).
- **The built `.vsix` file is stored in git.** Delete it and attach future builds to a GitHub Release.
- **The snippet file has a trailing comma** after its last entry. VS Code accepts it, but ordinary JSON tools do not. Remove it.

Updated `package.json`:

```json
{
  "name": "optifine-snippets",
  "displayName": "OptiFine Snippets",
  "publisher": "Egloo",
  "description": "Snippets for OptiFine resource packs: CTM, CIT, sky, random entities, custom colors and entity models",
  "version": "0.1.0",
  "license": "MIT",
  "icon": "logo.png",
  "repository": {
    "type": "git",
    "url": "https://github.com/CoderEgloo/optifine-snippets"
  },
  "bugs": {
    "url": "https://github.com/CoderEgloo/optifine-snippets/issues"
  },
  "engines": {
    "vscode": "^1.81.0"
  },
  "categories": [
    "Snippets"
  ],
  "keywords": [
    "optifine",
    "minecraft",
    "resource pack",
    "ctm",
    "cit",
    "cem",
    "connected textures"
  ],
  "contributes": {
    "snippets": [
      {
        "path": "./snippets/snippets.code-snippets"
      },
      {
        "path": "./snippets/templates.code-snippets"
      }
    ]
  }
}
```

I kept `^1.81.0` so that people on older versions can still install it. Raise it to `^1.109.0` only if you want to guarantee the file targeting.

If you publish with an Azure DevOps token, note that **global tokens stop working on 27 January 2027**. Microsoft recommends publishing from GitHub Actions instead ([publishing guide](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)).

## Three options, and how far to go

All time figures are **my rough estimates** for one hobby developer, not measured or sourced.

| | A. Snippets only | B. Snippets plus no-code extras | C. Full language support |
|---|---|---|---|
| In plain words | A box of text templates | Templates plus a rulebook that VS Code uses to check model files | A small program that reads the file and helps as you type |
| The user gets | Fast typing, pick-lists, starter files | Red underlines and suggestions in `.jem` and `.jpm`; optionally colored text in `.properties` | Typo warnings, explanations on hover, color squares, suggestions that fit the file |
| It cannot | Spot mistakes | Check `.properties` files | Test the pack in the game |
| You need to know | JSON | JSON, JSON Schema | TypeScript, Node.js, testing |
| First effort (estimate) | 1-2 days | 3-7 more days | 2-4 or more weeks on top |
| Upkeep | Update lists when OptiFine's docs change | The same, plus the rulebook | The same, plus bug reports, library updates and VS Code changes |
| Main risk | Very low | Low | Medium: wrong warnings annoy users |

**Option A: do this now.** You only edit JSON, which you already do. Every current user benefits, and the corrected lists are needed for B and C anyway.

**Option B: do the first half next.** It has two separate parts:

- **B1, checking model files (recommended).** A `.jem` file is JSON, and VS Code can check JSON against a *schema*: a file that lists the allowed keys and value types ([docs](https://code.visualstudio.com/api/references/contribution-points#contributes.jsonValidation)). You tell VS Code that `.jem` and `.jpm` are JSON and point it to the schema. A draft for `.jem` is in `cem_models_animation.md`; I re-ran it, and it accepts all 18 of OptiFine's example models. A small second one for `.jpm` still has to be written. I found no other extension that does this, but I could not search the Marketplace directly.
- **B2, a separate "OptiFine" language with colors (skip for now).** VS Code allows one language per file, so your extension would take these files over from whatever handles them now. The benefit is mostly cosmetic.

**Option C: wait.** Only a program can check `.properties` files, because schemas work only on JSON. It is the most helpful option and by far the most work. There is also competition: [MCRH](https://github.com/Little100/minecraft-resourcepack-helper) already offers completion, hover help and warnings for OptiFine files, although its lists are thin in places. If you go there later, start with color squares for hex values and hover explanations. They are small, visible and cannot raise false warnings.

**The case for going straight to C** is that a competitor already has it. I still advise against it: MCRH contributes no snippets, so accurate and complete ones still stand out, and C built on today's lists would repeat their mistakes.

## Action plan

| Step | What to do | Effort (estimate) |
|---|---|---|
| 1 | Paste the corrections, delete the three dead snippets | 1 hour |
| 2 | Create the templates file, replace `.vscodeignore` and `package.json` (which points to it), correct the README and changelog | 1 hour |
| 3 | Add `include` to the older snippets | 2-3 hours |
| 4 | Press F5 in VS Code and try every snippet; try the templates in a real pack | 2-3 hours |
| 5 | Publish 0.1.0 | 1 hour |
| 6 | Add the priority 2 snippets, then priority 3, using the tables in the notes | 1 day |
| 7 | Add a small automatic check: valid JSON, no empty descriptions, and the shortcut matches the inserted key. That last rule would have caught `souce=` and `format.` | Half a day |
| 8 | Option B1: the `.jem` and `.jpm` schemas | 2-4 days |
| 9 | Decide on Option C from user feedback | - |

## What was not verified

**What was checked.** I compared the printed properties with the docs, parsed every JSON block, ran each snippet body through VS Code's snippet parser (as shipped in the Monaco editor), and tested the `include` patterns with Monaco's file-pattern code. The 6.76 MB and 14.32 KB sizes come from real builds; with these corrections and templates added, the package was 16.4 KB.

**What was not.** No snippet was tried in Minecraft or in a VS Code window. In particular:

- **OptiFine may accept undocumented names.** `biome.N`, `map.obsidian` or `layer.cutout_mipped` could still work in some versions. "Wrong" here means "not in the docs".
- **CIT on recent Minecraft.** The docs still use older armor texture names such as `diamond_layer_1` ([cit_single.properties:356-366](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L356-L366)). Test an armor template before publishing one.
- **The docs contradict themselves in places.** `colormap.properties` says `source` is for "fixed or vanilla" formats ([colormap.properties:57](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L57)), while another page says "vanilla and grid" ([biome_palettes.txt:89](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes.txt#L89)). The second fits better, because `fixed` needs no image. `innerSeams` is listed as not implemented in [todo.txt:3-5](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/todo.txt#L3-L5) but documented as working in [ctm.properties:185-187](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L185-L187).
- **Model animation angles.** The docs never state the unit. The official examples use radians, for example `torad(head_pitch)`.
- **The Marketplace and Open VSX could not be opened.** The extension's own listing, install counts and the full list of competitors are unconfirmed.
- **Minecraft format numbers** come from community data, because Mojang's own pages could not be opened.

## Conclusion

The extension's main weakness is accuracy rather than technology. One checked list of property names, allowed values and descriptions would fix today's errors, and the same list could later feed a schema (B) or a program (C). OptiFine's docs changed as recently as this month, so whichever option you choose, plan to compare that list with the docs from time to time.
