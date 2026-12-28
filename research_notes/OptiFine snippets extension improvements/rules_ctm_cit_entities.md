# OptiFine rule-based formats (CTM, CIT, random entities, natural, better grass, emissive): snippet audit

Conventions: docs are at commit 258ab0b (2026-12-09); each link shows file:line. "Snippets" means `/home/user/optifine-snippets/snippets/snippets.code-snippets`. Commit links are to the docs' own git history, used only for old names and dates. Nothing was tested in Minecraft or VS Code; "broken" means "contradicts the documented syntax".

## 1. For each existing snippet: is the name, value list and description correct?

### Takeaway
Of 43 snippets, 26 fall in this area. Two there insert text the docs do not support (`biome.N`, `layer.cutout_mipped`), three set CIT properties the docs list as not implemented (`method`, `cap`, `fade`), and several descriptions are wrong (`textures.`, `name.`, `nbt.`, `weight`, all `layer.*`). Outside the area, `souce=`, `blur` and `overlay.N` are also broken.
**Correction to a working assumption:** `layer.solid/cutout/translucent` are NOT shader-only. The docs define them in the resource-pack file `/assets/minecraft/optifine/block.properties` [block.properties:9-27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L9-L27); the same syntax also exists for shader packs [shaders.txt:675-692](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/shaders.txt#L675-L692). Keep them and drop "(shaderpack)".

### Cited Findings

**A. Broken or unsupported output (fix first)**

| Snippet (line) | Inserts now | Problem per docs | Fix |
|---|---|---|---|
| `biome.` [snippets:47-54](../../snippets/snippets.code-snippets#L47-L54) | `biome.${1:N}=` | Property is `biomes.<n>` [random_entities.properties:88-91](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L88-L91). `biome.<n>` never appears in the docs history (searched all revisions). | `biomes.${1:1}=${2:plains forest}`, prefix `biomes.` |
| `layer.cutout_mipped` [snippets:181-188](../../snippets/snippets.code-snippets#L181-L188) | `layer.cutout_mipped=${1:block}` | Not in the current layer list: solid, cutout, translucent only [block.properties:14-27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L14-L27). Removed in the 1.21.11 docs update of 2026-01-20; `cutout` now means "with mipmaps" [commit 07ec2ca](https://github.com/sp614x/optifine/commit/07ec2ca). | Remove, or label "before the 1.21.11 docs; now `cutout`" |
| `method=` [snippets:190-197](../../snippets/snippets.code-snippets#L190-L197) | `method=${1\|average,layered,cycle\|}` | These are cit.properties values [cit.properties:22-34](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit.properties#L22-L34), and that file lists `method`, `cap`, `fade` under "Not implemented" [cit.properties:5-8](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit.properties#L5-L8); todo.txt repeats it [todo.txt:7-10](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/todo.txt#L7-L10). The implemented `method=` is CTM's, with 15 entirely different values [ctm.properties:62-82](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L62-L82). | Replace the choices with the CTM methods |
| `cap=` [snippets:199-206](../../snippets/snippets.code-snippets#L199-L206) | `cap=${1:count}` | Not implemented [cit.properties:7](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit.properties#L7) | Remove or mark "not implemented by OptiFine" |
| `fade=` [snippets:208-215](../../snippets/snippets.code-snippets#L208-L215) | `fade=${1:seconds}` | Not implemented [cit.properties:8](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit.properties#L8); documented default would be 0.5 s [cit.properties:41-45](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit.properties#L41-L45) | Same |
| `source=` [snippets:334-341](../../snippets/snippets.code-snippets#L334-L341) | `souce=${1:image}` | Typo in the inserted text. Correct name: `source` [colormap.properties:62](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L62) | `source=${1:image}` |
| `blur` [snippets:226-233](../../snippets/snippets.code-snippets#L226-L233) | `blur${1\|1,2,3\|}=${2\|1-64,1-3,1-3\|}` | Inserts the literal text `1-64` or `1-3`. The docs give ranges for a single level: blur1 1-64, blur2 1-3, blur3 1-3 [background.properties:34-39](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L34-L39). It also allows blur2 with the blur1 range. | Three lines: `blur1=${1:1}`, `blur2=${2\|1,2,3\|}`, `blur3=${3\|1,2,3\|}` |
| `overlay.N` [snippets:235-242](../../snippets/snippets.code-snippets#L235-L242) | `overlay.${1:N}.top=` | Documented names have no dot before the number: `overlay1.top`, `overlay1.bottom`, `overlay2.top`, `overlay2.bottom`; colour is ARGB (8 hex digits) [background.properties:41-49](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L41-L49) | `overlay${1\|1,2\|}.${2\|top,bottom\|}=${3:80FFFFFF}` |

**B. Name correct, description or values wrong, incomplete or misleading**

| Snippet (line) | Quoted text | Verdict per docs |
|---|---|---|
| `skins.` [snippets:23-30](../../snippets/snippets.code-snippets#L23-L30) | description `""` | Valid but legacy: "Alternatively the Random Mobs property `skins.<n>` can be used" [random_entities.properties:80-81](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L80-L81). Say "legacy alias of `textures.<n>`". |
| `textures.` [snippets:39-46](../../snippets/snippets.code-snippets#L39-L46) | "declaring custom item textures" | Wrong feature. It is the required list of random-entity texture indices; index 1 is the vanilla texture [random_entities.properties:77-79](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L77-L79). Custom items use `texture=` / `texture.<name>=` [cit_single.properties:52-60](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L52-L60) [cit_single.properties:259-275](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L259-L275). |
| `weights.` [snippets:31-38](../../snippets/snippets.code-snippets#L31-L38) | "setting texture ratio" | OK. Add: count should match the number of textures; no required total [random_entities.properties:83-86](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L83-L86). |
| `heights.` [snippets:56-63](../../snippets/snippets.code-snippets#L56-L63) | "customizing spawn height" | Misleading: it is a match condition and does not change spawning. The coordinates tested are those at spawn (single player) or when first seen (multiplayer) [random_entities.properties:51-54](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L51-L54). Negative ranges need brackets since 1.18 [random_entities.properties:93-96](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L93-L96), e.g. `(-3)-(-1)` [properties_files.txt:174-183](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L174-L183). |
| `name.` [snippets:64-71](../../snippets/snippets.code-snippets#L64-L71) | "customizing texture name" | Wrong. It matches the entity's name; supports `!`, `pattern:`, `ipattern:`, `regex:`, `iregex:` [random_entities.properties:98-120](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L98-L120). |
| `professions.` [snippets:73-80](../../snippets/snippets.code-snippets#L73-L80) | "texture based on villager profession" | OK but omits the values and level syntax `farmer librarian:1,3-4` [random_entities.properties:122-136](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L122-L136). |
| `colors.` [snippets:82-89](../../snippets/snippets.code-snippets#L82-L89) | "texture based on collar/shulker color" | Incomplete: wolf/cat collars or sheep/llama/shulker box colours; space-separated list from 16 colours [random_entities.properties:138-144](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L138-L144). No value choices offered. |
| `baby.` [snippets:91-98](../../snippets/snippets.code-snippets#L91-L98) | `true,false`; "mob age" | Values correct; mobs only [random_entities.properties:146-148](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L146-L148). |
| `health.` [snippets:100-107](../../snippets/snippets.code-snippets#L100-L107) | "setting texture based on mob health" | OK. Omits ranges and percent (`0-50%`); mobs only [random_entities.properties:150-157](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L150-L157). |
| `moonPhase.` [snippets:109-116](../../snippets/snippets.code-snippets#L109-L116) | "texture based on in-game moon cycle" | OK. Range 0-7, lists allowed [random_entities.properties:159-165](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L159-L165). |
| `dayTime.` [snippets:118-125](../../snippets/snippets.code-snippets#L118-L125) | "texture based on in-game time" | OK. Ticks 0-24000, lists of ranges allowed [random_entities.properties:167-172](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L167-L172). |
| `weather.` [snippets:127-134](../../snippets/snippets.code-snippets#L127-L134) | `clear,rain,thunder` | Values correct, but the single choice hides that several may be combined, space-separated [random_entities.properties:174-177](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L174-L177). |
| `nbt.` [snippets:136-143](../../snippets/snippets.code-snippets#L136-L143) | "texture based on mob size (slimes, mamgma cubes, phantoms)" | Wrong and misspelled ("mamgma"). `nbt.<n>.<tag>` is a general NBT check, limited to client-side data [random_entities.properties:189-192](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L189-L192). Mob size has its own property, `sizes.<n>` [random_entities.properties:179-187](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L179-L187), which has no snippet. Prefix is the literal `nbt.N.TAG`. |
| `blocks.` [snippets:145-152](../../snippets/snippets.code-snippets#L145-L152) | "texture based on block that entity is standing on" | Half the meaning: for block entities it checks the block itself [random_entities.properties:194-198](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L194-L198). |
| `layer.solid`, `.cutout`, `.translucent` [snippets:154-179](../../snippets/snippets.code-snippets#L154-L179) | "... (shaderpack)" | Names valid; the label is wrong because this is also a resource-pack file [block.properties:9](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L9). `cutout` = alpha, no blending, mipmaps [block.properties:14-17](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L14-L17). Placeholder `block` should show a space-separated list; full opaque cubes cannot be put on a custom layer [block.properties:19-20](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L19-L20). |
| `useGlint` [snippets:217-224](../../snippets/snippets.code-snippets#L217-L224) | `true,false`; description `""` | Correct, and the only implemented property in cit.properties. Default true; false stops the default glint rendering completely [cit.properties:47-53](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit.properties#L47-L53). Prefix lacks the `=` used by its siblings. |
| `matchTiles=` [snippets:370-377](../../snippets/snippets.code-snippets#L370-L377) | "connected textures (ctm.properties)" | Correct. Can be omitted if the file is named `<tile>.properties` [ctm.properties:50-55](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L50-L55). |
| `weight=` [snippets:379-386](../../snippets/snippets.code-snippets#L379-L386) | "connected textures weight ratio (ctm.properties)" | Wrong meaning for CTM: it is an integer priority (highest wins, default 0), not a ratio [ctm.properties:57-60](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L57-L60). The random ratio is `weights=` [ctm.properties:242-250](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L242-L250). `weight` is also valid in CIT [cit_single.properties:293-296](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L293-L296); in background.properties it does mean random weighting [background.properties:29-32](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/background.properties#L29-L32). |
| `suffix.emissive` [snippets:15-22](../../snippets/snippets.code-snippets#L15-L22) | `suffix.emissive=_e`, description `""` | Correct [emissive.properties:19](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/emissive.properties#L19). Make `_e` an editable placeholder: the suffix is custom [emissive.properties:12](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/emissive.properties#L12). |
| `blocks=` [snippets:325-332](../../snippets/snippets.code-snippets#L325-L332) | "custom colormap (colormap.properties)" | Correct for colormaps [colormap.properties:54](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/colormap.properties#L54). CTM uses `matchBlocks` / `connectBlocks` instead [ctm.properties:48](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L48) [ctm.properties:114-116](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L114-L116). |

**C. README claims affected**
- README says the extension contains "snippets for all Optifine .properties files". In this area natural.properties and bettergrass.properties have no snippets, and CIT item files have none beyond an accidental `weight=`.
- README lists the prefix `biome.` ("biome associated textures"), which is the wrong property name [random_entities.properties:91](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L91).

### Inferences
- Name collisions explain many of these errors: `method`, `weight`, `layer`, `name`, `blocks`, `texture` mean different things in different files. Each description should start with the target file, or prefixes should be namespaced (`ctm:method`, `cit:weight`).
- `method=` is the most damaging error: it offers only unimplemented values under the name of the one property every CTM file requires.
- The file is not strict JSON (trailing comma at line 386, confirmed with a parser). VS Code snippet files are normally read as JSON with comments, so this is probably harmless, but strict tooling will fail.

### Gaps
- No in-game test, so whether OptiFine tolerates undocumented spellings (`biome.N`, `layer.cutout_mipped`) is unknown.

## 2. Which documented properties and allowed values have no snippet?

### Takeaway
Random entities are nearly covered (13 of 17 properties usable; missing `biomes`, `sizes`, `seedOffset`, `seedSource`). CTM has 2 of 23 usable (`matchTiles`, `weight`), CIT 1 of 19 (`weight`, labelled for CTM), and natural and better grass have none.

### Cited Findings

**ctm.properties** (location: `optifine/ctm/` and any subfolder [ctm.properties:12-16](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L12-L16))

| Property | Allowed values | Default / requirement | Doc | Snippet? |
|---|---|---|---|---|
| `matchTiles` | tile names, `mod:name`, or full path of a CTM output tile | inferred from `<name>.properties` | [ctm.properties:29-41](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L29-L41) | yes |
| `matchBlocks` | `<ns:>name<:prop=v1,v2:...>` list | inferred from `block_<name>.properties` | [ctm.properties:42-55](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L42-L55) | NO |
| `weight` | integer | 0, highest wins | [ctm.properties:57-60](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L57-L60) | yes, wrong description |
| `method` | `ctm`, `ctm_compact`, `horizontal`, `vertical`, `horizontal+vertical`, `vertical+horizontal`, `top`, `random`, `repeat`, `fixed`, `overlay`, `overlay_ctm`, `overlay_random`, `overlay_repeat`, `overlay_fixed` | required | [ctm.properties:62-82](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L62-L82) | wrong values |
| `tiles` | `0`, `8-11`, `name`, `name.png`, `<skip>`, `<default>`, `full/path/name.png` | required; `<default>` not allowed for overlay methods | [ctm.properties:84-100](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L84-L100) | NO |
| `connect` | `block`, `tile`, `state` | block for block-based files, tile for tile-based | [ctm.properties:102-108](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L102-L108) | NO |
| `connectTiles` | tile list | `overlay` only | [ctm.properties:110-112](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L110-L112) | NO |
| `connectBlocks` | block list | `overlay` only | [ctm.properties:114-116](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L114-L116) | NO |
| `faces` | `north south east west top bottom sides all` (combinable) | ignored on non-standard blocks | [ctm.properties:118-129](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L118-L129) | NO |
| `biomes` | biome list | - | [ctm.properties:131-137](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L131-L137) | NO |
| `heights` | ranges; negative ranges in brackets | - | [ctm.properties:131-138](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L131-L138) | NO (only `heights.N`) |
| `ctm.<ctm_index>` | index 0-46 = position in `tiles` (not tile name) | `ctm_compact` only | [ctm.properties:140-146](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L140-L146) | NO |
| `tintIndex` | integer | -1 (disabled); `overlay` only | [ctm.properties:148-151](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L148-L151) | NO |
| `tintBlock` | block | `overlay` only | [ctm.properties:153-156](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L153-L156) | NO |
| `layer` | `cutout`, `translucent` | `cutout`; `overlay` only | [ctm.properties:158-164](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L158-L164) | NO |
| `name` | name-match syntax | nameable tile entities only (beacon, furnace, hopper...) | [ctm.properties:166-171](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L166-L171) | NO (only `name.N`) |
| `innerSeams` | `true`, `false` | sample shows `false`; `ctm`, `ctm_compact` | [ctm.properties:185-187](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L185-L187) [ctm.properties:196-198](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L196-L198) | NO |
| `weights` | same-size list | `random` | [ctm.properties:242-250](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L242-L250) | NO (only `weights.N`) |
| `randomLoops` | 0-9 | 0; `random` | [ctm.properties:251-256](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L251-L256) | NO |
| `symmetry` | random: `none`, `opposite`, `all`; repeat: `none`, `opposite` | none | [ctm.properties:257-263](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L257-L263) [ctm.properties:301-308](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L301-L308) | NO |
| `linked` | `true`, `false` | false; plants, double plants, doors | [ctm.properties:264-288](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L264-L288) | NO |
| `width`, `height` | pattern size | required for `repeat` | [ctm.properties:294-300](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L294-L300) | NO |

- `renderPass` is the one property the CTM file lists as not implemented [ctm.properties:5-6](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L5-L6). todo.txt also lists `innerSeams` [todo.txt:3-5](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/todo.txt#L3-L5), but that entry looks stale: ctm.properties carried the same note until 2018-01-22, when it was removed [commit c064259](https://github.com/sp614x/optifine/commit/c064259). An `innerSeams` snippet is justified.

**cit_single.properties** (location: `optifine/cit/` and subfolders [cit_single.properties:10-13](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L10-L13))

| Property | Allowed values | Default / requirement | Doc | Snippet? |
|---|---|---|---|---|
| `type` | `item`, `enchantment`, `armor`, `elytra` | item | [cit_single.properties:27-46](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L27-L46) | NO |
| `items` | item names | required except for `enchantment` | [cit_single.properties:48-50](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L48-L50) | NO |
| `texture` | name or path | properties filename + `.png` | [cit_single.properties:52-60](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L52-L60) | NO |
| `texture.<name>` | per-state/per-layer texture | falls back to `texture`; armor calls replacements required | [cit_single.properties:259-275](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L259-L275) [cit_single.properties:356-367](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L356-L367) | NO |
| `model` | `item/mymodel` or `./mymodel` | optional | [cit_single.properties:62-67](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L62-L67) | NO |
| `model.<name>` | per-state model | optional | [cit_single.properties:284-291](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L284-L291) | NO |
| `damage` | 0-65535, ranges, percent `0-50%` | optional | [cit_single.properties:69-80](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L69-L80) | NO |
| `damageMask` | bitmask | optional | [cit_single.properties:82-97](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L82-L97) | NO |
| `stackSize` | 0-65535, ranges | optional | [cit_single.properties:99-101](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L99-L101) | NO |
| `enchantments` | short or full names | optional | [cit_single.properties:103-108](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L103-L108) | NO |
| `enchantmentLevels` | 0-255; `8-10`, open-ended `3-` | optional | [cit_single.properties:110-111](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L110-L111) [cit_single.properties:122-126](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L122-L126) | NO |
| `hand` | `any`, `main`, `off` | any; GUI counts as main | [cit_single.properties:113-117](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L113-L117) | NO |
| `components.<name>` | value-match syntax (below) | all rules must match | [cit_single.properties:128-141](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L128-L141) | NO |
| `weight` | integer | 0 | [cit_single.properties:293-296](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L293-L296) [cit_single.properties:329-338](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L329-L338) [cit_single.properties:369-372](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L369-L372) | accidental |
| `blend` | blend method | add; `enchantment` only | [cit_single.properties:310-312](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L310-L312) | NO |
| `speed` | number | 0 (no scrolling); `enchantment` | [cit_single.properties:314-316](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L314-L316) | NO |
| `rotation` | 0-360 | 0; `enchantment` | [cit_single.properties:318-321](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L318-L321) | NO |
| `layer` | integer | 0 (bottommost); `enchantment` | [cit_single.properties:323-327](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L323-L327) | NO |
| `duration` | seconds | 1; cycling enchantments only | [cit_single.properties:340-343](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L340-L343) | NO |

- `blend` values: replace, alpha, overlay (synonym color), add, subtract, multiply, dodge, burn, screen [properties_files.txt:142-156](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L142-L156).
- Match-value syntax (components, NBT): exact, leading `!` (not), `pattern:`, `ipattern:`, `regex:`, `iregex:`, `range:`, `exists:true|false`, `raw:` (can precede other prefixes) [cit_single.properties:143-159](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L143-L159). Lists use an index or `*`; list size is `count`; integers may be `#ff99cc` hex [cit_single.properties:143-149](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L143-L149). Backslashes are doubled, and quadrupled for a literal backslash in a regex/wildcard [cit_single.properties:223-232](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L223-L232).
- Potions can also be replaced with only PNG files in `optifine/cit/potion/normal|splash|linger`, no properties file [cit_single.properties:378-391](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L378-L391).
- `duration` depends on `method=cycle`, which is listed as not implemented [cit.properties:5-8](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit.properties#L5-L8).

**random_entities.properties** (location: `optifine/random/`, parallel to the vanilla texture path [random_entities.properties:11-22](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L11-L22))

| Property | Allowed values | Notes | Doc | Snippet? |
|---|---|---|---|---|
| `textures.<n>` | index list/ranges | required; n starts at 1 | [random_entities.properties:72-79](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L72-L79) | yes, wrong description |
| `weights.<n>` | same-size list | - | [random_entities.properties:83-86](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L83-L86) | yes |
| `biomes.<n>` | biome list | - | [random_entities.properties:88-91](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L88-L91) | BROKEN (`biome.`) |
| `heights.<n>` | ranges | replaces minHeight/maxHeight | [random_entities.properties:93-96](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L93-L96) | yes |
| `name.<n>` | name-match syntax | - | [random_entities.properties:98-120](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L98-L120) | yes, wrong description |
| `professions.<n>` | none, armorer, butcher, cartographer, cleric, farmer, fisherman, fletcher, leatherworker, librarian, mason, nitwit, shepherd, toolsmith, weaponsmith; `:levels` | - | [random_entities.properties:122-136](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L122-L136) | yes, no values |
| `colors.<n>` | white orange magenta light_blue yellow lime pink gray light_gray cyan purple blue brown green red black | - | [random_entities.properties:138-144](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L138-L144) | yes, no values |
| `baby.<n>` | true/false | mobs | [random_entities.properties:146-148](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L146-L148) | yes |
| `health.<n>` | ranges or percent | mobs | [random_entities.properties:150-157](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L150-L157) | yes |
| `moonPhase.<n>` | 0-7 | - | [random_entities.properties:159-165](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L159-L165) | yes |
| `dayTime.<n>` | 0-24000 | - | [random_entities.properties:167-172](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L167-L172) | yes |
| `weather.<n>` | clear rain thunder, combinable | - | [random_entities.properties:174-177](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L174-L177) | yes, single value |
| `sizes.<n>` | 0-255 slime/magma cube, 0-64 phantom | natural slimes 0, 1, 3 | [random_entities.properties:179-187](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L179-L187) | NO |
| `nbt.<n>.<tag>` | value-match syntax | client-side NBT only | [random_entities.properties:189-192](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L189-L192) | yes, wrong description |
| `blocks.<n>` | block list + properties | - | [random_entities.properties:194-198](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L194-L198) | yes |
| `seedOffset.<n>` | number | new, 2026-12-09 [commit 16fe1fe](https://github.com/sp614x/optifine/commit/16fe1fe) | [random_entities.properties:200-202](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L200-L202) | NO |
| `seedSource.<n>` | `entity`, `vehicle` | new, 2026-12-09 [commit 16fe1fe](https://github.com/sp614x/optifine/commit/16fe1fe) | [random_entities.properties:204-206](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L204-L206) | NO |

**natural.properties** (location `/assets/minecraft/optifine/natural.properties` [natural.properties:2](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/natural.properties#L2)): no snippet.
- Format `<texture_name> = <value>` [natural.properties:4-5](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/natural.properties#L4-L5). Values: `4` rotate, 4 variants; `2` rotate, 2 variants; `F` flip horizontally; `4F` 8 variants; `2F` 4 variants [natural.properties:7-12](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/natural.properties#L7-L12). Example `obsidian = 4F` [natural.properties:14-15](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/natural.properties#L14-L15).

**bettergrass.properties** (location `/assets/minecraft/optifine/bettergrass.properties` [bettergrass.properties:2](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/bettergrass.properties#L2)): no snippet.
- Booleans, shown as true: `grass`, `dirt_path`, `mycelium`, `podzol`, `crimson_nylium`, `warped_nylium` [bettergrass.properties:6-11](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/bettergrass.properties#L6-L11); `grass.snow`, `mycelium.snow`, `podzol.snow` [bettergrass.properties:15-17](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/bettergrass.properties#L15-L17). `grass.multilayer=false` allows a transparent grass texture as a side overlay [bettergrass.properties:19-23](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/bettergrass.properties#L19-L23).
- Textures: `texture.grass`, `.grass_side`, `.dirt_path`, `.dirt_path_side`, `.mycelium`, `.podzol`, `.crimson_nylium`, `.warped_nylium`, `.snow`, with values such as `block/grass_block_top` [bettergrass.properties:28-36](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/bettergrass.properties#L28-L36).

**emissive.properties** (location `assets/minecraft/optifine` [emissive.properties:5](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/emissive.properties#L5)): fully covered by one snippet.
- Only property: `suffix.emissive` [emissive.properties:19](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/emissive.properties#L19). Overlays also work for items, mobs and block entities [emissive.properties:18](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/emissive.properties#L18). Armor-trim files add a material suffix, e.g. `coast_amethyst_e.png` [emissive.properties:21-26](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/emissive.properties#L21-L26).

**block.properties**: `layer.solid`, `layer.cutout`, `layer.translucent` only [block.properties:25-27](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/block.properties#L25-L27); all covered.

**Shared syntax worth showing in placeholders/descriptions**
- Paths: relative to `assets/minecraft`; `~/` = `assets/minecraft/optifine`; `./` or bare filename = the properties file's folder; `namespace:` prefix allowed; always forward slashes [properties_files.txt:34-77](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L34-L77).
- Lists are space-separated, ranges `1-3`, mixed `1-3 6 8 10-15`; negatives in ranges bracketed `(-10)-15` [properties_files.txt:163-183](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L163-L183).
- Block with state: `minecraft:oak_stairs:facing=east,west:half=bottom` [properties_files.txt:97-115](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L97-L115). Names are case-sensitive [properties_files.txt:19](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L19).

### Inferences
- Highest-value single-line additions: CTM `method=` (15 values), `tiles=`, `matchBlocks=`, `connect=`, `faces=`; CIT `type=`, `items=`, `texture=`, `components.`; random entity `biomes.`, `sizes.`.
- A choice list allows one pick. For combinable properties (`faces`, `weather`, `colors`, `professions`) use an editable placeholder and list values in the description.
- Counts above treat `width`/`height` separately and exclude legacy aliases and `nbt.` in CIT.

### Gaps
- Default for `innerSeams` is not stated outright, only shown as `false` in the sample. Defaults for `faces`, `seedOffset`, `seedSource` and most better grass keys are not explicitly stated.

## 3. Which full-file templates would help most, and what would each contain?

### Takeaway
Best value: a CTM template per method with tile counts filled in, four CIT templates (item, enchantment, armor, elytra), and a random-entity rule plus fallback. Tile counts are documented for most methods, but not for `horizontal+vertical`, `vertical+horizontal`, or explicitly for the `overlay_*` variants.

### Cited Findings

**CTM tile counts**

| Method | Tiles | Range to prefill | Source |
|---|---|---|---|
| `ctm` | 47 | `0-46` | [ctm.properties:64](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L64) [ctm.properties:183-184](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L183-L184); [ctm_template.png](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/images/ctm_template.png) numbers 0-46 |
| `ctm_compact` | 5 (+ extras for `ctm.<i>`) | `0-4` | [ctm.properties:65](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L65) [ctm.properties:194-209](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L194-L209); [ctm_compact_template.png](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/images/ctm_compact_template.png) |
| `horizontal` | 4 | `0-3` | [ctm.properties:215-217](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L215-L217); [horizontal_template.png](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/images/horizontal_template.png) (0 left end, 1 middle, 2 right end, 3 unconnected) |
| `vertical` | 4 | `0-3` | [ctm.properties:223-225](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L223-L225); [vertical_template.png](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/images/vertical_template.png) |
| `top` | 1 | `0` | [ctm.properties:231-233](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L231-L233) |
| `random` | any | `0-3` | [ctm.properties:239-241](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L239-L241) |
| `repeat` | exactly width x height | `0-3` for 2x2 | [ctm.properties:294-300](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L294-L300) |
| `fixed` | 1 | `0` | [ctm.properties:314-316](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L314-L316) |
| `overlay` | 17 | `0-16` | [ctm.properties:74](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L74); [overlay_template.png](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/images/overlay_template.png) numbers 0-16 |
| `overlay_ctm`, `overlay_random`, `overlay_repeat`, `overlay_fixed` | described only as "variant of" the base method | 47 / any / w x h / 1 (inferred) | [ctm.properties:75-78](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L75-L78) |
| `horizontal+vertical`, `vertical+horizontal` | not stated | - | [ctm.properties:68-69](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L68-L69) |

**Proposed templates (every key is documented; values are examples)**

1. CTM full (`ctm`) [ctm.properties:182-187](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L182-L187)
```properties
matchBlocks=glass
method=ctm
tiles=0-46
connect=block
innerSeams=false
```
2. CTM compact: same with `method=ctm_compact`, `tiles=0-4`, optional `ctm.46=5` when a sixth tile is added [ctm.properties:204-209](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L204-L209). Not compatible with overlay methods [ctm.properties:81](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L81).
3. CTM horizontal / vertical: `method=horizontal|vertical`, `tiles=0-3`, `faces=sides`.
4. CTM random [ctm.properties:239-288](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L239-L288)
```properties
matchTiles=stone
method=random
tiles=0-3
weights=10 5 5 1
symmetry=none
randomLoops=0
```
   Add `linked=true` for doors/double plants; needs matching files with the same tile count and weights [ctm.properties:271-288](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L271-L288).
5. CTM repeat [ctm.properties:294-308](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L294-L308)
```properties
matchTiles=stone_bricks
method=repeat
width=2
height=2
tiles=0-3
symmetry=none
```
6. CTM fixed by biome/height: `method=fixed`, `tiles=0`, `biomes=...`, `heights=...` [ctm.properties:131-138](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L131-L138).
7. CTM overlay [ctm.properties:110-164](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L110-L164)
```properties
matchBlocks=dirt sand
method=overlay
tiles=0-16
connectBlocks=grass_block
faces=top
layer=cutout
tintIndex=0
tintBlock=grass_block
```
   `<default>` is not allowed here; `<skip>` is [ctm.properties:98-99](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L98-L99).
8. CIT renamed item [cit_single.properties:46-60](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L46-L60) [cit_single.properties:128-141](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L128-L141)
```properties
type=item
items=diamond_sword
texture=excalibur
components.custom_name=ipattern:*excalibur*
```
9. CIT enchantment glint [cit_single.properties:302-338](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L302-L338)
```properties
type=enchantment
items=diamond_sword
enchantments=sharpness
enchantmentLevels=1-5
texture=my_glint
blend=add
speed=1
rotation=0
layer=0
weight=0
```
   Omit `duration`, because cycling is not implemented.
10. CIT armor [cit_single.properties:349-372](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L349-L372)
```properties
type=armor
items=diamond_helmet diamond_chestplate diamond_leggings diamond_boots
texture.diamond_layer_1=my_diamond_armor_1
texture.diamond_layer_2=my_diamond_armor_2
```
    Leather needs four: `leather_layer_1`, `leather_layer_1_overlay`, `leather_layer_2`, `leather_layer_2_overlay` [cit_single.properties:361-365](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L361-L365).
11. CIT elytra [cit_single.properties:40-43](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L40-L43): `type=elytra`, `items=elytra`, `texture=my_elytra`, plus a condition such as `components.custom_name=`.
12. CIT bow states: `texture.bow_standby`, `texture.bow_pulling_0`, `_1`, `_2` [cit_single.properties:259-267](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L259-L267).
13. Random entity rule + fallback (modelled on the docs example [random_entities.properties:212-225](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L212-L225))
```properties
textures.1=2-4
weights.1=10 10 3
biomes.1=desert badlands
heights.1=(-64)-55

# Fallback if nothing else matches
textures.2=1-4
```
    First match wins; with no match, the default texture is used [random_entities.properties:52-54](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L52-L54).
14. Random entity by name: `textures.1=2`, `name.1=ipattern:*bronzed*`, as in the official example pack [chicken.properties:7-8](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/examples/Random%20Entity%20Textures/assets/minecraft/optifine/random/entity/chicken.properties#L7-L8). By NBT: `nbt.1.carriedBlockState.Name=minecraft:grass_block` [enderman.properties:1-2](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/examples/Random%20Entity%20Textures/assets/minecraft/optifine/random/entity/enderman/enderman.properties#L1-L2).
15. Better grass full file with the documented sample values [bettergrass.properties:4-36](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/bettergrass.properties#L4-L36), and a natural line `${1:obsidian} = ${2|4,2,F,4F,2F|}` [natural.properties:4-12](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/natural.properties#L4-L12).

### Inferences
- In rule templates, reuse one tab stop for the rule number (`textures.${1:1}=...`, `weights.${1:1}=...`) so all lines change together. Existing one-line snippets make users retype N each time.
- The docs' escaped form `components.minecraft\:custom_name` needs four backslashes in the snippet JSON (`minecraft\\\\:custom_name`): JSON halves them, then the snippet syntax halves them again. The short form `components.custom_name` avoids this and is documented as equivalent [cit_single.properties:133-134](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L133-L134).
- Tile counts for `overlay_*` variants are inferred from "variant of method X".

### Gaps
- Tile counts for the two combined horizontal/vertical methods are undocumented in this repo.
- `elytra` has no type-specific section, so any `texture.<name>` keys for it are undocumented.
- The CIT armor names use the older `*_layer_1` pattern; the docs do not say whether they still match current Minecraft armor asset names. Verify in game before shipping the armor template.
- The official "Trident CIT" example does not use `optifine/cit` at all: it uses vanilla item definitions plus OptiFine CEM/random entities, and needs 1.21.5+ [examples/README.md:72-84](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/examples/README.md?plain=1#L72-L84). The docs do not say this replaces CIT.

## 4. Which properties are renamed, deprecated or version-dependent?

### Takeaway
Main ones to note in descriptions: `skins` -> `textures`, `collarColors` -> `colors`, `minHeight/maxHeight` -> `heights`, `enchantmentIDs` -> `enchantments`, CIT `nbt.` -> `components.`, and `cutout_mipped` -> `cutout`. In random entities `nbt.<n>.<tag>` is still current; only CIT moved to components.

### Cited Findings

| Old | Current | Status in docs | When (docs history) |
|---|---|---|---|
| `skins.<n>` | `textures.<n>` | still usable [random_entities.properties:80](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L80) | 2017-12-21 [commit 5e56d32](https://github.com/sp614x/optifine/commit/5e56d32) |
| `optifine/mob` folder | `optifine/random` | still supported [random_entities.properties:8-9](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L8-L9) | same |
| `collarColors.<n>` | `colors.<n>` | "also recognized" [random_entities.properties:143](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L143) | 2022-03-23 [commit cdf4126](https://github.com/sp614x/optifine/commit/cdf4126) |
| `minHeight` / `maxHeight` | `heights` | CTM: "also recognized" [ctm.properties:135](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L135); random entities: "Replaces legacy" [random_entities.properties:94](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L94) | - |
| `enchantmentIDs` (numeric) | `enchantments` (names) | name "also recognized" [cit_single.properties:107](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L107) | 2018-10-11 [commit 1665646](https://github.com/sp614x/optifine/commit/1665646) |
| `nbt.display.Name` (CIT) | `components.minecraft\:custom_name` | "Some legacy NBT checks are still recognized" [cit_single.properties:137-139](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L137-L139) | 2024-09-17 [commit 7998bcb](https://github.com/sp614x/optifine/commit/7998bcb) |
| `nbt.display.Lore` (CIT) | `components.minecraft\:lore` | same [cit_single.properties:139](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L139) | same |
| `cutout_mipped` (CTM `layer`, block.properties) | `cutout` | removed; default was `cutout_mipped`, now `cutout` | 2026-01-20, "1.21.11 docs" [commit 07ec2ca](https://github.com/sp614x/optifine/commit/07ec2ca) |
| `connect=material` | none (`block`, `tile`, `state`) | removed [ctm.properties:104-108](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/ctm.properties#L104-L108) | 2023-07-13 [commit d56cfdd](https://github.com/sp614x/optifine/commit/d56cfdd) |
| `assets/minecraft/mcpatcher/` | `assets/minecraft/optifine/` | rename for 1.13 [README.md:1-7](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/README.md?plain=1#L1-L7) | 1.13 |
| numeric block/item IDs, metadata | names + block properties | removed in 1.13 [properties_files.txt:85-98](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L85-L98) [properties_files.txt:123](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/properties_files.txt#L123) | 1.13 |
| `grass_path` | `dirt_path` (better grass, natural) | current keys [bettergrass.properties:7](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/bettergrass.properties#L7) [natural.properties:24-25](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/natural.properties#L24-L25) | 2021-12-03 [commit fd63b9c](https://github.com/sp614x/optifine/commit/fd63b9c) |

- Added later: negative heights since 1.18 [random_entities.properties:95](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/random_entities.properties#L95); `sizes.<n>` 2022-03-23 [commit b678da9](https://github.com/sp614x/optifine/commit/b678da9); `nbt.<n>` and `blocks.<n>` 2022-09-19 [commit 7cec232](https://github.com/sp614x/optifine/commit/7cec232); `range:`, `exists:`, `raw:` 2022-09-19 [commit 8086e4c](https://github.com/sp614x/optifine/commit/8086e4c); nylium better grass 2022-03-22 [commit 4f52275](https://github.com/sp614x/optifine/commit/4f52275); `seedOffset`/`seedSource` 2026-12-09 [commit 16fe1fe](https://github.com/sp614x/optifine/commit/16fe1fe).
- The CIT docs are internally mixed: `components.` is the documented property [cit_single.properties:141](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L141), but nearly all value examples still use `nbt.display.*` [cit_single.properties:161-232](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L161-L232), one example still uses `enchantmentIDs=33` [cit_single.properties:120-121](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L120-L121), and potion rules use pre-1.13 damage/bitmask values [cit_single.properties:84-97](https://github.com/sp614x/optifine/blob/258ab0b/OptiFineDoc/doc/cit_single.properties#L84-L97).

### Inferences
- Default to `components.` in CIT snippets and offer `nbt.` as a separate "legacy" snippet for older versions. Do not mark the random-entity `nbt.` snippet as legacy.
- `damageMask` and the damage-based potion examples are mainly useful for old versions, since item metadata went away with the 1.13 flattening. Low priority.
- `seedOffset`/`seedSource` were documented only weeks ago; note that they need a recent OptiFine build.

### Gaps
- The docs give no exact OptiFine build numbers. Dates above are documentation commit dates, not release dates.
- The docs do not state the Minecraft version at which CIT `nbt.` stopped working generally, nor list every legacy NBT check still mapped.
- Whether random entities still accept `minHeight.<n>`/`maxHeight.<n>` is not stated.
