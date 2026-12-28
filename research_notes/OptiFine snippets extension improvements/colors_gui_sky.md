# Colors, GUI, sky and other global/visual formats: snippets vs. OptiFine docs

Conventions. Doc references are links to commit 258ab0b, read in full from the local clone. `S:n` = line n of `/home/user/optifine-snippets/snippets/snippets.code-snippets` ([repo](https://github.com/CoderEgloo/optifine-snippets)). "Inference" marks anything the docs do not state. Choice lists were compared by script, not by eye. Nothing was tested in game.

## 1. Are the existing snippets in this area correct?

### Takeaway
Three snippets emit text that does not match the docs whatever the user picks or types: `source=` (emits `souce=`), `overlay.N` (emits `overlay.1.top`, documented key is `overlay1.top`) and `layer.cutout_mipped` (undocumented layer). Two more emit bad output for some choices: `blur` (inserts literal ranges such as `1-64`) and `text.` (`text.code=` lacks its index). The `potion.` and `map.` lists are out of date (7 names missing from each; `map.obsidian` is not documented). The sheep, collar, dye, egg, screen, format, blocks, color, yVariance and yOffset snippets emit valid keys.

### Cited Findings

**Errors in emitted text**

| Snippet | Emits now | Docs say | Fix |
|---|---|---|---|
| source (S:334-341) | `"souce=${1:image}"` (S:337) | `source=<image>` [colormap.properties:62](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L62) | `source=${1:image}`. Highest-priority fix: property names must match exactly [properties_files.txt:19](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L19) |
| overlay (S:235-242) | `"overlay.${1:N}.${2\|top,bottom\|}=${3:hex-color}"` (S:238) | `overlay1.top`, `overlay1.bottom`, `overlay2.top`, `overlay2.bottom` [background.properties:46-49](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L46-L49); only 2 overlays [background.properties:42](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L42); color is **ARGB**, 8 digits [background.properties:44](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L44) | `overlay${1\|1,2\|}.${2\|top,bottom\|}=${3:80FFFFFF}` |
| blur (S:226-233) | `"blur${1\|1,2,3\|}=${2\|1-64,1-3,1-3\|}"` (S:229): inserts the literal text `1-64` or `1-3`; `1-3` is listed twice; the range is not tied to the blur number | `blur1=<1-64>`, `blur2=<1-3>`, `blur3=<1-3>` [background.properties:37-39](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L37-L39); the value is one level | Two snippets: `blur1=${1:1}` (description: 1 to 64) and `blur${1\|2,3\|}=${2\|1,2,3\|}` |
| text (S:298-305) | choice `code` gives `text.code=<hex>` (S:301) | `text.code.0` to `text.code.31` [color.properties:255-287](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L255-L287) | Keep `text.${1\|xpbar,boss,sign\|}=`; add `text.code.${1:0}=` (0-15 text colors listed first, 16-31 darker set) |
| layer.cutout_mipped (S:181-188) | `layer.cutout_mipped=` (S:184) | Only solid, cutout, translucent [block.properties:25-27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L25-L27); same three in [shaders.txt:679-681](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/shaders.txt#L679-L681). The string `cutout_mipped` occurs nowhere in the doc folder (grep) | Remove, or mark undocumented. `cutout` is itself documented as "cutout with mipmaps" [block.properties:16](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L16) |

**Choice-list comparison (scripted)**

| Snippet | Snippet count | Doc count | Missing | Extra | Duplicates |
|---|---|---|---|---|---|
| potion (S:247) | 33 | 40 | darkness, infested, oozing, raid_omen, trial_omen, weaving, wind_charged [color.properties:47-87](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L47-L87) | none | none |
| map (S:265) | 56 | 62 | podzol, crimson_nylium, crimson_stem, crimson_hyphae, deepslate, raw_iron, glow_lichen [color.properties:110-174](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L110-L174) | **obsidian** | none |
| sheep (S:274) | 16 | 16 | none [color.properties:182-197](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L182-L197) | none | none |
| collar (S:283) | 16 | 16 | none [color.properties:205-220](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L205-L220) | none | none |
| dye (S:292) | 16 | 16 | none [color.properties:229-244](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L229-L244) | none | none |
| text (S:301) | 4 | 3 names + 32 codes | code.0-code.31 [color.properties:249-287](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L249-L287) | bare `code` | none |
| egg (S:256) | 2 | 2 | none [color.properties:98-99](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L98-L99) | none | none |
| screen (S:310) | 4 | 5 | `screen.loading.blend` [color.properties:304](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L304) | none | none |
| format (S:319) | 3 | 3 | none [colormap.properties:34](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L34) | none | none |
| blur value (S:229) | 3 | ranges, not values | n/a | literal `1-64`, `1-3` | `1-3` twice |

Corrected lists, doc order, ready to paste:
- potion: `absorption,bad_omen,blindness,conduit_power,darkness,dolphins_grace,fire_resistance,glowing,haste,health_boost,hero_of_the_village,hunger,infested,instant_damage,instant_health,invisibility,jump_boost,levitation,luck,mining_fatigue,nausea,night_vision,oozing,poison,raid_omen,regeneration,resistance,saturation,slowness,slow_falling,speed,strength,trial_omen,unluck,water_breathing,weakness,weaving,wind_charged,wither,water` [color.properties:47-87](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L47-L87)
- map, changes only: add `podzol,crimson_nylium,crimson_stem,crimson_hyphae,deepslate,raw_iron,glow_lichen`; drop `obsidian` [color.properties:110-174](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L110-L174)

**Correct keys with weak or misleading placeholder/description**

| Snippet | Issue | Doc |
|---|---|---|
| egg (S:253-260) | Key correct. The placeholder does not warn that a namespaced entity needs an escaped colon: `egg.spots.minecraft\:creeper` | [color.properties:92-96](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L92-L96) |
| screen (S:307-314) | Output valid for all four choices, but `=` is part of the choice text and the no-suffix background option shows only as `=`. Description "setting custom screen" should say "resource loading screen colors" | [color.properties:290-299](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L290-L299) |
| potion | Description fine. `potion.water` is the plain water bottle, not an effect | [color.properties:86-87](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L86-L87) |
| collar | Applies to wolves and cats | [color.properties:200](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L200) |
| dye | Base color for banners, beacon beam, tropical fish and collars | [color.properties:223-224](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L223-L224) |
| format (S:316-323) | Correct for colormap.properties; description "custom colormap" does not explain values. `format=` also exists in texture.properties with a different value, `lab-pbr/1.3` | [colormap.properties:23-34](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L23-L34), [texture.properties:10](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/texture.properties#L10) |
| blocks (S:325-332) | Correct. Placeholder could show the syntax `name:prop=v1,v2`. Description is the same as for `format` and does not say that the block defaults to the file name | [colormap.properties:45-54](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L45-L54) |
| source (S:334-341) | Description covers colormap only; sky layers use `source=` too | [sky.properties:49](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L49) |
| color (S:343-350) | Description "fixed rgb color" is only half the meaning: for vanilla/grid it is the color of held or dropped blocks | [colormap.properties:67-75](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L67-L75) |
| yVariance (S:352-359) | Typo in description: "y-varinace". Omits "grid only, default 0" | [colormap.properties:78-84](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L78-L84) |
| yOffset (S:361-368) | Omits "grid only, default 0" and the 1.18+ use of `-64` | [colormap.properties:87-94](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L87-L94), [color.properties:352-353](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L352-L353) |
| blur, overlay | Typo "panaroma" twice (S:231, S:240); neither description names background.properties | [background.properties:3-4](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L3-L4) |
| weight (S:379-386) | Described as CTM only; background.properties uses `weight=` too (default 1) | [background.properties:29-32](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L29-L32) |
| layer.solid, layer.cutout, layer.translucent (S:154-179) | Descriptions say "(shaderpack)". This is wrong for a resource-pack extension: `assets/minecraft/optifine/block.properties` is a resource-pack file with these exact keys. Keep them; change descriptions. Full opaque cubes (stone, dirt, ores) cannot be moved to another layer | [block.properties:9-27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L9-L27); shader version [shaders.txt:674-692](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/shaders.txt#L674-L692) |
| pack.mcmeta (S:2-14) | Structure is valid old-style JSON; lacks `min_format`/`max_format` (section 5) | [SchemaStore schema](https://raw.githubusercontent.com/SchemaStore/schemastore/master/src/schemas/json/minecraft-pack-mcmeta.json) |

- All 43 snippets have no `scope`; so none is limited to a file type. — [snippets file](https://github.com/CoderEgloo/optifine-snippets)
- README claims "snippets for all Optifine .properties files"; section 2 shows that this is not so. — [README](https://github.com/CoderEgloo/optifine-snippets)

### Inferences
- No shader-only snippet needs deleting for scope reasons. The only one to drop is `layer.cutout_mipped`.
- `map.obsidian` probably is an old name for `map.podzol`: both would name the same vanilla map color. The current docs list no `obsidian` alias, so replace it by `podzol`.
- A `sheep`/`collar`/`dye`/`map` color list is repeated in four places; generating the file from one data source would stop drift.

### Gaps
- Whether OptiFine still silently accepts `map.obsidian` or `layer.cutout_mipped` is not documented and was not tested.

## 2. Which documented properties have no snippet?

### Takeaway
Of the 11 property-file formats checked, only color.properties, colormap.properties, background.properties and block.properties have dedicated snippets. sky.properties, custom_guis.properties, custom animations, loading.properties, HD fonts, dynamic_lights.properties and texture.properties have none. Custom lightmaps are images only and need none.

### Cited Findings

Status: **Y** = correct snippet, **B** = broken or incomplete, **N** = none. "n/s" = the docs state no default.

**color.properties** (`assets/minecraft/optifine/color.properties`). Colors are 6-digit hex; the values shown are the vanilla defaults [color.properties:9-14](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L9-L14)

| Property | Allowed values | Default | Doc | Status |
|---|---|---|---|---|
| particle.water | hex | 334cff | [color.properties:24](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L24) | N |
| particle.portal | hex | ff4ce5 | [color.properties:27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L27) | N |
| fog.nether | hex | 330707 | [color.properties:32](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L32) | N |
| fog.end | hex | 181318 | [color.properties:33](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L33) | N |
| sky.end | hex | 282828 | [color.properties:34](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L34) | N |
| lilypad | hex | 208030 | [color.properties:40](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L40) | N |
| `potion.<effect>` | 40 names, hex | per effect | [color.properties:47-87](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L47-L87) | B |
| `egg.shell.<entity>`, `egg.spots.<entity>` | short or full name (`\:` escaped), hex | n/s | [color.properties:98-99](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L98-L99) | Y |
| `map.<name>` | 62 names, hex | per name | [color.properties:110-174](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L110-L174) | B |
| `sheep.<color>` | 16 dyes, hex | per color | [color.properties:182-197](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L182-L197) | Y |
| `collar.<color>` | 16 dyes, hex | per color | [color.properties:205-220](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L205-L220) | Y |
| `dye.<color>` | 16 dyes, hex | per color | [color.properties:229-244](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L229-L244) | Y |
| text.xpbar | hex | 80ff20 | [color.properties:250](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L250) | Y |
| text.boss | hex | ff00ff | [color.properties:252](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L252) | Y |
| text.sign | hex | 000000 | [color.properties:254](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L254) | Y |
| `text.code.<0-31>` | hex | per code | [color.properties:256-287](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L256-L287) | B |
| screen.loading | hex | ffffff | [color.properties:293](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L293) | Y |
| screen.loading.bar | hex | ffffff | [color.properties:295](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L295) | Y |
| screen.loading.outline | hex | 000000 | [color.properties:297](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L297) | Y |
| screen.loading.progress | hex | e22837 | [color.properties:299](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L299) | Y |
| screen.loading.blend | `off` or `src dst srcA dstA`, each one of ZERO, ONE, SRC_COLOR, ONE_MINUS_SRC_COLOR, DST_COLOR, ONE_MINUS_DST_COLOR, SRC_ALPHA, ONE_MINUS_SRC_ALPHA, DST_ALPHA, ONE_MINUS_DST_ALPHA, SRC_ALPHA_SATURATE | n/s | [color.properties:300-304](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L300-L304) | N |
| clouds | fast, fancy, off | n/s | [color.properties:310](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L310) | N |
| xporb.time | milliseconds | 628 | [color.properties:312-314](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L312-L314) | N |
| palette.format | vanilla, grid | vanilla [colormap.properties:32-33](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L32-L33) | [color.properties:355-359](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L355-L359) | N |
| palette.yVariance | number | 0 [biome_palettes_grid.txt:80](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes_grid.txt#L80) | [biome_palettes_grid.txt:82-85](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes_grid.txt#L82-L85) | N |
| `palette.block.<colormap image>` | list of blocks + properties | none | [biome_palettes.txt:121-129](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes.txt#L121-L129) | N |

- `palette.yVariance` and `palette.block.` are documented only in the biome palette pages, not in color.properties itself, so they are easy to miss. [biome_palettes_grid.txt:85](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes_grid.txt#L85), [biome_palettes.txt:122](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes.txt#L122)
- Limits of `palette.block.`: only source and blocks can be set, and with several packs only the first color.properties is read. [biome_palettes.txt:131-133](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes.txt#L131-L133)

**colormap.properties** (`optifine/colormap/blocks/<name>.properties`); all properties optional [biome_palettes.txt:49-50](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes.txt#L49-L50)

| Property | Allowed values | Default | Doc | Status |
|---|---|---|---|---|
| format | fixed, vanilla, grid | vanilla, or `palette.format` | [colormap.properties:23-34](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L23-L34) | Y |
| blocks | block list + properties | file name | [colormap.properties:37-54](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L37-L54) | Y |
| source | image path | png of same name | [colormap.properties:57-62](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L57-L62) | B (`souce`) |
| color | hex | fixed: ffffff; vanilla: pixel 127,127; grid: pixel 1,64 | [colormap.properties:65-75](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L65-L75) | Y |
| yVariance | number (grid only) | 0 | [colormap.properties:78-84](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L78-L84) | Y |
| yOffset | number (grid only), can be negative [color.properties:353](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L353) | 0 | [colormap.properties:87-94](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L87-L94) | Y |

**Fixed-name colormap and lightmap images** (no properties needed; useful as a comment block or docs, not as key snippets)
- `~/colormap/`: redstone (16x1), pumpkinstem and melonstem (8x1), lavadrop (Nx1), myceliumparticle, xporb, durability (any size), swampgrass, swampfoliage, pine, birch, water, underwater, underlava, fog0, sky0 (256x256). [color.properties:322-338](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L322-L338)
- fog0, sky0 and underwater can each have a properties file; `blocks` is ignored there. [biome_palettes.txt:216-223](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes.txt#L216-L223)
- `~/lightmap/world0.png`, `world-1.png`, `world1.png`; overworld also `world0_rain.png`, `world0_thunder.png`; any width, 32 or 64 px high (64 adds night vision). No properties. [custom_lightmaps.txt:28-41](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_lightmaps.txt#L28-L41)

**custom_guis.properties** (`optifine/gui/container/**/<name>.properties` [custom_guis.properties:4-8](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L4-L8)): no dedicated snippets

| Property | Allowed values | Default | Doc |
|---|---|---|---|
| container (required) | anvil, beacon, brewing_stand, chest, crafting, dispenser, enchantment, furnace, hopper, horse, villager, shulker_box, creative, inventory | none | [custom_guis.properties:16-20](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L16-L20) |
| texture | texture path | none; at least one `texture` or `texture.<path>` required | [custom_guis.properties:22-39](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L22-L39) |
| `texture.<path>` | path relative to `textures/gui`; needed for creative | none | [custom_guis.properties:25-40](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L25-L40) |
| name | text; prefixes `pattern:`, `ipattern:`, `regex:`, `iregex:`; `!` negates | any (optional) | [custom_guis.properties:42-99](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L42-L99) |
| biomes | biome list | any (optional) | [custom_guis.properties:101-104](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L101-L104) |
| heights | height ranges; negatives in brackets | any (optional) | [custom_guis.properties:106-108](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L106-L108) |
| large, trapped, christmas, ender | true, false (chest) | any (optional) | [custom_guis.properties:113-123](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L113-L123) |
| levels | beacon levels | any (optional) | [custom_guis.properties:128-129](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L128-L129) |
| professions | none, armorer, butcher, cartographer, cleric, farmer, fisherman, fletcher, leatherworker, librarian, mason, nitwit, shepherd, toolsmith, weaponsmith; optional `:levels` | any (optional) | [custom_guis.properties:134-148](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L134-L148) |
| variants | horse, donkey, mule, llama; or dispenser, dropper | any (optional) | [custom_guis.properties:153-156](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L153-L156) |
| colors | 16 dyes (shulker box or llama carpet) | any (optional) | [custom_guis.properties:161-164](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L161-L164) |

The "any" defaults are inferred from "(optional)"; the docs do not spell them out.

**sky.properties** (`optifine/sky/world<n>/sky<n>.properties`): no dedicated snippets

| Property | Allowed values | Default | Doc |
|---|---|---|---|
| source | texture path | `sky<n>.png` in same folder | [sky.properties:46-49](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L46-L49) |
| startFadeIn, endFadeIn, endFadeOut | hh:mm, 24 h | none: layer always rendered | [sky.properties:51-67](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L51-L67) |
| blend | add, subtract, multiply, dodge, burn, screen, replace, overlay, alpha | add | [sky.properties:69-86](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L69-L86) |
| rotate | true, false | true | [sky.properties:88-91](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L88-L91) |
| speed | number, multiple of one turn per day | 1.0 | [sky.properties:93-99](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L93-L99) |
| axis | `x y z`, not 0 0 0 | 0.0 0.0 1.0 | [sky.properties:101-114](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L101-L114) |
| days | number list from 0 to daysLoop-1 | n/s | [sky.properties:116-119](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L116-L119) |
| daysLoop | integer | 8 | [sky.properties:121-123](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L121-L123) |
| weather | clear, rain, thunder; several, separated by spaces | clear | [sky.properties:125-130](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L125-L130) |
| biomes | biome list | n/s | [sky.properties:132-137](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L132-L137) |
| heights | height ranges | n/s | [sky.properties:132-138](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L132-L138) |
| transition | seconds | 1 | [sky.properties:140-144](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L140-L144) |

- There is no need for `startFadeOut`; it is derived from the other three. [sky.properties:62-63](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L62-L63)
- `sun.properties` and `moon_phases.properties` in the same folder override sun and moon. [sky.properties:29-35](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L29-L35)
- world0 = overworld, world1 = End; the Nether has no standard sky. [sky.properties:37-39](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L37-L39)

**background.properties** (`optifine/gui/background.properties`, or inside `background1`, `background2`... folders [background.properties:9-27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L9-L27))

| Property | Allowed values | Default | Doc | Status |
|---|---|---|---|---|
| weight | number | 1 | [background.properties:29-32](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L29-L32) | Y (labelled CTM) |
| blur1 | 1-64 | n/s | [background.properties:37](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L37) | B |
| blur2, blur3 | 1-3 | n/s | [background.properties:38-39](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L38-L39) | B |
| overlay1.top | ARGB hex | 80FFFFFF | [background.properties:46](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L46) | B |
| overlay1.bottom | ARGB hex | 00FFFFFF | [background.properties:47](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L47) | B |
| overlay2.top | ARGB hex | 00000000 | [background.properties:48](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L48) | B |
| overlay2.bottom | ARGB hex | 80000000 | [background.properties:49](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L49) | B |

**loading.properties** (`optifine/gui/loading/loading.properties`): no snippets

| Property | Allowed values | Default | Doc |
|---|---|---|---|
| scaleMode | fixed, full, stretch | fixed | [loading.properties:21-27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/loading.properties#L21-L27) |
| scale | number | 2 for fixed, 1 for full/stretch | [loading.properties:29-35](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/loading.properties#L29-L35) |
| center | true, false | false | [loading.properties:37-40](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/loading.properties#L37-L40) |
| `dim<dim>.scaleMode`, `dim<dim>.scale`, `dim<dim>.center` | as above; dim -1 Nether, 0 overworld, 1 End, or modded | as above (inferred) | [loading.properties:42-45](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/loading.properties#L42-L45), ids [loading.properties:14-17](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/loading.properties#L14-L17) |

Background images are `background<dim>.png` in the same folder. [loading.properties:12-13](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/loading.properties#L12-L13)

**Custom animations** (`optifine/anim/**/<any>.properties` [custom_animations.txt:22-23](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L22-L23)): no snippets

| Property | Allowed values | Default | Doc |
|---|---|---|---|
| from | path to animation strip | required | [custom_animations.txt:26](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L26) |
| to | path to texture to animate | required | [custom_animations.txt:27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L27) |
| x, y, w, h | pixels; multiples of 16 advised [custom_animations.txt:44](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L44) | required | [custom_animations.txt:28-31](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L28-L31) |
| duration | ticks | 1 [custom_animations.txt:57](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L57) | [custom_animations.txt:33](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L33) |
| interpolate | true, false | n/s | [custom_animations.txt:34](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L34) |
| skip | interpolation ticks to skip | n/s | [custom_animations.txt:35](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L35) |
| tile.X | tile number, from 0 | top to bottom in order [custom_animations.txt:39](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L39) | [custom_animations.txt:52-56](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L52-L56) |
| duration.X | ticks | `duration`, else 1 | [custom_animations.txt:53-57](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L53-L57) |

"Required" is inferred: the block marks only the last three as optional. Not for block or item textures, which use Mojang's mcmeta. [custom_animations.txt:14](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L14)

**HD fonts** (`optifine/font/ascii.properties`, `ascii_sga.properties` [hd_fonts.txt:22-23](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/hd_fonts.txt#L22-L23)): no snippets

| Property | Allowed values | Default | Doc |
|---|---|---|---|
| `width.<0-255>` | 0-8, decimals allowed | space (32) is 4.0; others n/s | [hd_fonts.txt:33-46](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/hd_fonts.txt#L33-L46) |
| blend | true, false | n/s | [hd_fonts.txt:54](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/hd_fonts.txt#L54) |
| offsetBold | number | 1.0 for 8x fonts, 0.5 for higher | [hd_fonts.txt:59-63](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/hd_fonts.txt#L59-L63) |

**dynamic_lights.properties, texture.properties, block.properties**

| File | Property | Allowed values | Default | Doc | Status |
|---|---|---|---|---|---|
| `assets/<mod_id>/optifine/dynamic_lights.properties` | entities | `name:0-15`, space separated | n/s | [dynamic_lights.properties:12-17](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/dynamic_lights.properties#L12-L17) | N |
| same | items | `name:0-15`, space separated | n/s | [dynamic_lights.properties:19-24](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/dynamic_lights.properties#L19-L24) | N |
| `optifine/texture.properties` | format | `lab-pbr/1.3` (only value shown) | n/s | [texture.properties:6-10](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/texture.properties#L6-L10) | N |
| same | alpha.cutout | 1-255 | n/s (sample: 16) | [texture.properties:12-15](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/texture.properties#L12-L15) | N |
| `optifine/block.properties` | layer.solid, layer.cutout, layer.translucent | block list | n/s | [block.properties:25-27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L25-L27) | Y, wrong description |

- dynamic_lights.properties is meant for **mods**, located by mod id; low priority for resource packs. [dynamic_lights.properties:9-10](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/dynamic_lights.properties#L9-L10)
- `format` in texture.properties is for normal and specular **shader** textures, though the file is in a resource pack. [texture.properties:7](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/texture.properties#L7)

### Inferences
- The existing indexed snippets `biome.`, `heights.`, `name.`, `professions.`, `colors.` and `weather.` (S:47-134) emit `key.N=`. Sky and GUI files use the **unindexed** keys (`biomes=`, `heights=`, `name=`, `professions=`, `colors=`, `weather=`). A user writing those files today gets a wrong key.
- Priority: sky, custom GUI, animation, then color.properties gaps, loading, fonts; texture.properties and dynamic lights last.
- For space-separated lists (`weather`, `variants`), a single-choice placeholder gives only one value; mention in the description that more can be added.

### Gaps
- Defaults marked n/s are absent from the docs.
- The docs conflict on `source`: [colormap.properties:57](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L57) says "format=fixed or vanilla only"; [biome_palettes.txt:89](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes.txt#L89) says "vanilla and grid colormaps only". The second fits "fixed ... no image required" [colormap.properties:23](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L23).

## 3. Which full-file templates would help most?

### Takeaway
Sky layer, custom GUI and custom animation give the most value, because nothing exists for them and each needs several keys to work together. Next are colormap, color.properties starter, panorama and loading screen.

### Cited Findings
The bodies below use VS Code snippet syntax and only documented keys. Prefix names are suggestions.

**`optifine-sky-layer`**: keys and defaults from [sky.properties:46-144](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/sky.properties#L46-L144)
```
# assets/minecraft/optifine/sky/world0/sky1.properties
source=${1:./sky1.png}
startFadeIn=${2:18:00}
endFadeIn=${3:19:00}
endFadeOut=${4:6:00}
blend=${5|add,subtract,multiply,dodge,burn,screen,replace,overlay,alpha|}
rotate=${6|true,false|}
speed=${7:1.0}
axis=${8:0.0 0.0 1.0}
weather=${9|clear,rain,thunder|}
#biomes=
#heights=
#days=
#daysLoop=8
transition=${10:1}
$0
```
**`optifine-gui`**: [custom_guis.properties:16-108](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L16-L108). Optional companions for chest (large, trapped, christmas, ender), beacon (levels), villager (professions), horse/dispenser (variants), shulker/llama (colors) [custom_guis.properties:110-164](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L110-L164)
```
# assets/minecraft/optifine/gui/container/<name>.properties
container=${1|anvil,beacon,brewing_stand,chest,crafting,dispenser,enchantment,furnace,hopper,horse,villager,shulker_box,creative,inventory|}
texture=${2:my_gui}
#name=
#biomes=
#heights=
$0
```
Creative needs its own variant, because it has no default texture: `texture.container/creative_inventory/tab_inventory`, `.../tabs`, `.../tab_items`, `.../tab_item_search`. [custom_guis.properties:27-36](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L27-L36)

**`optifine-anim`**: [custom_animations.txt:25-35](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L25-L35), frames [custom_animations.txt:51-57](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_animations.txt#L51-L57)
```
# assets/minecraft/optifine/anim/<name>.properties
from=${1:./animation.png}
to=${2:textures/entity/creeper/creeper.png}
x=${3:0}
y=${4:0}
w=${5:16}
h=${6:16}
duration=${7:1}
interpolate=${8|false,true|}
#skip=
#tile.0=0
#duration.0=1
$0
```
**`optifine-colormap`** (grid): [colormap.properties:34-94](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L34-L94). A second one-key variant, `format=fixed` + `color=ffffff`, removes vanilla biome tint [colormap.properties:23-25](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L23-L25)
```
# assets/minecraft/optifine/colormap/blocks/<name>.properties
format=grid
blocks=${1:oak_leaves}
source=${2:./oak.png}
#color=
yVariance=${3:0}
yOffset=${4:0}
$0
```
**`optifine-color`** starter, vanilla defaults: [color.properties:24-40](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L24-L40), [color.properties:250-254](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L250-L254), [color.properties:293-314](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L293-L314), [color.properties:355-359](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L355-L359)
```
# assets/minecraft/optifine/color.properties
particle.water=${1:334cff}
particle.portal=${2:ff4ce5}
fog.nether=${3:330707}
fog.end=${4:181318}
sky.end=${5:282828}
lilypad=${6:208030}
text.xpbar=${7:80ff20}
text.boss=${8:ff00ff}
text.sign=${9:000000}
screen.loading=${10:ffffff}
screen.loading.bar=${11:ffffff}
screen.loading.outline=${12:000000}
screen.loading.progress=${13:e22837}
#clouds=fancy
#xporb.time=628
palette.format=${14|vanilla,grid|}
$0
```
**`optifine-background`**: `weight=1`, `blur1=`, `blur2=`, `blur3=`, and the four overlay keys with documented defaults. [background.properties:29-49](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L29-L49)

**`optifine-loading`**: `scaleMode=`, `scale=2`, `center=`, then a `dim-1.` / `dim0.` / `dim1.` block. [loading.properties:21-45](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/loading.properties#L21-L45)

### Inferences
- The fade times in the sky template (night layer) are illustrative, not from the docs. They obey the documented order: fade in, stay, fade out.
- Color values as placeholders holding the vanilla default are better than `hex-color`: they show the format and are valid if left unchanged. Users only need the properties that they change [color.properties:9-10](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L9-L10).
- `$` and `}` need escaping in VS Code snippets, and commas or pipes in choices; none of the bodies above contains an unescaped one. A `\` in JSON (for `egg.spots.minecraft\:creeper`) is safest written as `\\\\`, which VS Code emits as one backslash.

### Gaps
- Templates were not loaded in VS Code or in OptiFine.

## 4. Which names are renamed, deprecated or version-dependent?

### Takeaway
The snippets already use modern dye names. Things to note in descriptions are the old aliases, the 1.13 folder and ID changes, and 1.18 negative heights.

### Cited Findings

| Old / variant | Current | Doc |
|---|---|---|
| map.snow, map.adobe, map.silver, map.lightBlue | map.white, map.orange, map.light_gray, map.light_blue (listed as aliases) | [color.properties:103-107](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L103-L107) |
| sheep/collar/dye `.silver`, `.lightBlue` | `.light_gray`, `.light_blue` (aliases) | [color.properties:178-180](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L178-L180), [color.properties:201-203](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L201-L203), [color.properties:225-227](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L225-L227) |
| `assets/minecraft/mcpatcher` | `assets/minecraft/optifine` (1.13) | [README.md:5-6](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/README.md#L5-L6) |
| numeric block/item IDs | names only since 1.13 | [README.md:7](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/README.md#L7), [properties_files.txt:85-90](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L85-L90) |
| old biome names | many renamed in 1.13 | [properties_files.txt:139-140](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L139-L140) |
| heights 0 and above only | negatives since 1.18, in brackets in ranges: `(-3)-(-1)` | [properties_files.txt:174-183](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L174-L183) |
| colormaps up to 256 px high | may be taller since 1.18; use `yOffset=-64` for negative Y | [color.properties:352-353](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L352-L353) |
| `overlay` blend | `color` is a synonym | [properties_files.txt:150](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L150) |
| line, renderpass, compass .properties | MCPatcher features **not implemented**; do not add snippets | [todo.txt:16-19](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/todo.txt#L16-L19) |

- The docs are inconsistent on the colormap folder: `optifine/colormap/blocks` in [colormap.properties:12](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L12), [biome_palettes.txt:117](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes.txt#L117) and [biome_palettes_grid.txt:107](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes_grid.txt#L107), but `colormap/custom` in [colormap.properties:53](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L53) and [color.properties:349](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/color.properties#L349).

### Inferences
- Use `colormap/blocks` in templates: three explicit instructions name it; `custom` looks like a leftover from MCPatcher.
- Some doc examples keep pre-1.13 block names (`fence`, `wooden_door` [block.properties:23](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L23); `reeds` [biome_palettes.txt:206-211](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/biome_palettes.txt#L206-L211)). Do not copy them as placeholders.
- The creative GUI paths in [custom_guis.properties:33-36](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/custom_guis.properties#L33-L36) may be older than recent vanilla GUI texture reorganisations; check them against a current client before shipping that template.
- The 7 missing potion names belong to effects added in 1.19 and 1.20.5/1.21 (from general knowledge; the docs give no versions).

### Gaps
- The local clone holds one commit, so dates of additions could not be traced.

## 5. pack.mcmeta: what is the current vanilla format (December 2026)?

### Takeaway
The latest release is Java 26.4.1 (17 Dec 2026), resource pack format **104.0**. Since 1.21.9 (format 69) packs declare `min_format` and `max_format`; `pack_format` is optional unless the pack also supports old versions, and `supported_formats` is deprecated. The snippet emits only `pack_format` and should be updated.

### Cited Findings
- 26.4.1: resource pack version 104, minor 0; data pack 129.0; released 2026-12-17. — [misode/mcmeta version.json](https://raw.githubusercontent.com/misode/mcmeta/summary/version.json) (community mirror of game version metadata, not Mojang itself)
- Resource pack format by release — [misode/mcmeta data.json](https://raw.githubusercontent.com/misode/mcmeta/summary/versions/data.json):

| Release | Format | Release | Format |
|---|---|---|---|
| 26.4, 26.4.1 | 104.0 | 1.21.5 | 55 |
| 26.3 | 97.1 | 1.21.4 | 46 |
| 26.2 | 88.0 | 1.21.2, 1.21.3 | 42 |
| 26.1 to 26.1.2 | 84.0 | 1.21, 1.21.1 | 34 |
| 1.21.11 | 75.0 | 1.20.5, 1.20.6 | 32 |
| 1.21.9, 1.21.10 | 69.0 | 1.20.3, 1.20.4 | 22 |
| 1.21.7, 1.21.8 | 64 | 1.20.2 | 18 |
| 1.21.6 | 63 | 1.20, 1.20.1 | 15 |

- `min_format`/`max_format`: an integer, or `[major]`, or `[major, minor]`. `pack_format`: optional when no format of 65 or below (resource packs) is supported, otherwise required. `supported_formats`: "DEPRECATED", required when supporting resource formats below 65, must be absent otherwise. `description` is always required, plus either `pack_format` or both min and max. — [SchemaStore pack.mcmeta schema](https://raw.githubusercontent.com/SchemaStore/schemastore/master/src/schemas/json/minecraft-pack-mcmeta.json)
- OptiFine's own example packs use `"min_format": 69, "max_format": 69` with no `pack_format`. — [Emissive Textures example](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/examples/Emissive%20Textures/pack.mcmeta#L1-L7) (the other three examples are the same)
- A search-result summary of Mojang's 1.21.9 changelog also says that the range fields replaced `supported_formats` and `pack_format` became optional. The page itself could not be opened. — [Minecraft 1.21.9 changelog](https://www.minecraft.net/en-us/article/minecraft-java-edition-1-21-9)

### Inferences
Two templates are suggested. The first is for 1.21.9 and later:
```
{
  "pack": {
    "description": "${1:pack description}",
    "min_format": ${2:69},
    "max_format": ${3:104}
  }
}
```
The second is for packs that also support 1.21.8 or older (example range 1.21 to 26.4.1):
```
{
  "pack": {
    "description": "${1:pack description}",
    "pack_format": ${2:34},
    "supported_formats": { "min_inclusive": ${2:34}, "max_inclusive": ${3:104} },
    "min_format": ${2:34},
    "max_format": ${3:104}
  }
}
```
- The number goes stale with each game release, so keep it as an editable placeholder and put the version table in the description or README.
- `version-num` as placeholder (S:7) is invalid JSON if left as is; a numeric default is safer.

### Gaps
- Mojang's changelogs and minecraft.wiki are blocked by this session's network settings, so no first-party page was read. The numbers come from misode/mcmeta, the rules from SchemaStore.
- Sources differ on a bare integer in `max_format`: the schema says it means `[major, 0]`; the search summary of the changelog says any minor version. Use `[97, 1]` form where the minor matters.
- The exact boundary (64 or 65) for needing the old fields is worded inconsistently in the schema ("65 or below" and "below 65"). No release uses 65, so this has no practical effect.
- Which Minecraft versions have an official OptiFine build in December 2026 was not confirmed; search results were third-party and inconsistent.
