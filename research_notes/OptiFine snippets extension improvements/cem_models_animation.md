# OptiFine Custom Entity Models (.jem, .jpm, animation expressions)

Scope and method: official docs read in full at commit 258ab0b (local clone `/home/user/sp614x/optifine/OptiFineDoc/doc/`). Links written `M:`, `P:`, `A:` point to exact lines of cem_model.txt, cem_part.txt and cem_animation.txt at that commit. "Checked" means a script was run on the shipped files on 2026-12-28. Nothing was tested in Minecraft or in VS Code. optifine.net, optifine.readthedocs.io, wynem.com and open-vsx.org were not reachable from this session, so OptiDocs and wynem content was read from their public git repositories instead.

## Q1. What are the .jem and .jpm properties, and what file locations and naming apply?

### Takeaway
A .jem lists models attached to named entity parts; only `models` and `part` are documented as required. A .jpm holds one part model, whose properties can also be written inline in the .jem. The format is small (4 root keys, 7 model-entry keys, 11 part keys, 10 box UV aliases), which suits snippets and a schema well.

### Cited Findings

**Location and naming**
- A .jem is named `<entity_name>.jem` and goes in `assets/minecraft/optifine/cem` or `assets/minecraft/optifine/cem/<entity_name>` — [M:5-6](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L5-L6)
- Part models can be inline or loaded from .jpm files — [M:8](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L8). The .jpm extension is "recommended, but not required", in `assets/minecraft/optifine/cem` — [P:7-8](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L7-L8)
- Random variants: `wolf.jem` is index 1, then `wolf2.jem`, `wolf3.jem`; chosen by entity id — [M:314-320](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L314-L320)
- `<model_name>.properties` beside the models controls selection, with `models.<n>=<list>` in place of `textures.<n>=`; otherwise identical to Random Entities — [M:322-326](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L322-L326). The matching rule number is available in animations as `rule_index` — [M:325](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L325)
- Shipped example: `trident.properties` with `models.1=2`, `name.1=regex:Quindent|quindent` — [Trident CIT example](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/Trident%20CIT/assets/minecraft/optifine/cem/trident.properties)
- Mooshroom mushrooms are customised by texture, not by a part: `textures/entity/cow/red_mushroom.png`, `brown_mushroom.png` — [M:10-13](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L10-L13)

**.jem root properties**

| Key | Type | Required | Default | Source |
|---|---|---|---|---|
| `texture` | texture path | no | not stated | [M:285](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L285) |
| `textureSize` | [width, height] px | no | not stated | [M:286](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L286) |
| `shadowSize` | number 0.0-1.0 | no | not stated | [M:287](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L287) |
| `models` | array of model entries | **yes** | - | [M:288](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L288), [M:280](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L280) |

**Model entry (item of `models`)**: these keys plus every part property below ([M:297](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L297))

| Key | Type | Required | Notes | Source |
|---|---|---|---|---|
| `part` | string | **yes** | entity part to attach to | [M:294](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L294), [M:280](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L280) |
| `id` | string | no | lets other models reference it as parent | [M:293](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L293) |
| `baseId` | string | no | parent model ID; all its properties are inherited | [M:291](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L291) |
| `model` | path to .jpm | no | loads the part definition | [M:292](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L292) |
| `attach` | boolean | no | true: attach to the part; false: replace it. Default not stated | [M:295](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L295) |
| `scale` | number | no | default **1.0** (the only documented default) | [M:296](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L296) |
| `animations` | array of objects | no | variable -> expression | [M:298-305](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L298-L305) |

**Part model (.jpm root, inline model entry, submodel)**

| Key | Type | Notes | Source |
|---|---|---|---|
| `texture` | texture path | | [P:41](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L41) |
| `textureSize` | [w, h] | pixels | [P:42](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L42) |
| `invertAxis` | string of axes | e.g. "xyz" | [P:43](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L43) |
| `translate` | [x, y, z] | pixels | [P:44](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L44) |
| `rotate` | [x, y, z] | **degrees** | [P:45](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L45) |
| `mirrorTexture` | string of axes | e.g. "uv" | [P:46](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L46) |
| `attachments` | object: name -> [tx, ty, tz] | | [P:47-50](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L47-L50) |
| `boxes` | array of boxes | | [P:51-66](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L51-L66) |
| `sprites` | array of sprites | 3D sprite, depth 1 | [P:67-75](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L67-L75) |
| `submodel` | one part model | moves with parent | [P:76-79](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L76-L79) |
| `submodels` | array of part models | moves with parent | [P:80-86](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L80-L86) |

- `id` is not listed in cem_part.txt, but animations look up children by ID ([A:28-30](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L28-L30)) and the examples set `id` on submodels ([pig.jem L19](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/pig.jem)). A schema must allow `id` on submodels.
- Attachment names: `left_handheld_item`, `right_handheld_item`, both for the same 18 models: allay, armor_stand, drowned, evoker, giant, husk, illusioner, piglin, piglin_brute, pillager, skeleton, stray, vex, vindicator, wither_skeleton, zombie, zombie_villager, zombified_piglin — [P:30-35](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L30-L35)

**Boxes**

| Key | Type | Notes | Source |
|---|---|---|---|
| `coordinates` | [x, y, z, width, height, depth] | **required** | [P:26](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L26), [P:61](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L61) |
| `textureOffset` | [u, v] | box-format UV | [P:54](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L54) |
| `uvDown`, `uvUp` | [u1, v1, u2, v2] | no alias | [P:55-56](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L55-L56) |
| `uvNorth` / `uvFront` | same | alias pair | [P:57](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L57) |
| `uvSouth` / `uvBack` | same | alias pair | [P:58](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L58) |
| `uvWest` / `uvLeft` | same | alias pair | [P:59](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L59) |
| `uvEast` / `uvRight` | same | alias pair | [P:60](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L60) |
| `sizeAdd` | number | added to all dimensions | [P:62](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L62) |
| `sizesAdd` | [x, y, z] | per-axis increment, added to the docs 2024-12-02 | [P:63](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L63), [commit 1f5d7bc](https://github.com/sp614x/optifine/commit/1f5d7bc) |

- `textureOffset` or face UV is required, and the two "can not be mixed" — [P:10-12](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L10-L12), [P:25](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L25)
- Box UV layout, from the shipped picture: top row Top, Down; bottom row Left/West, Front/North, Right/East, Back/South — [cem_box.png](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/images/cem_box.png)

**Sprites**: `textureOffset`, `coordinates`, `sizeAdd` only; no face UV and no `sizesAdd` documented — [P:67-75](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L67-L75)

**Texture paths** — [P:15-22](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L15-L22)
- `texture` (no slash): current folder
- `./folder/texture`: relative to current folder
- `~/folder/texture`: relative to `assets/minecraft/optifine/`
- `folder/texture`: relative to `assets/minecraft/`
- `mod:folder/texture`: `assets/mod/folder/texture.png`
- `.png` is optional

**Secondary source**
- OptiDocs (community, CC0) also marks only `models` and `part` as required and gives `scale` default 1.0, `animations` default `[]` — [cem_models.rst](https://gitlab.com/whoatemybutter/optifinedocs/-/blob/5ccd983140a6d2c59d5ae4006be41a04f77d3a34/cem_models.rst)
- OptiDocs warns that every element must sit inside a part the entity already has, that a new top-level part makes the model fail to load, and that vanilla pivot points can only be moved through animation — [cem_limitations.rst](https://gitlab.com/whoatemybutter/optifinedocs/-/blob/5ccd983140a6d2c59d5ae4006be41a04f77d3a34/cem_limitations.rst)

### Inferences
- `attach` probably defaults to false: the examples omit it and rely on replacement (pig.jem gives `head` a new submodel and no `attach`). Not stated in the docs.
- Doc wording "Required elements: textureOffset ... coordinates" ([P:24-26](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L24-L26)) can only refer to boxes and sprites, not to the .jpm root.

### Gaps
- Docs do not state defaults for `texture`, `textureSize`, `shadowSize`, `attach`, `sizeAdd`, or what happens with unknown keys.
- Docs do not say how `model` paths resolve; the texture path rules are given for textures only.

## Q2. What are all animation variables, parameters, functions, operators and constants?

### Takeaway
The vocabulary is closed and small: 11 model variables, 7 render variables, 2 entity-variable prefixes, 3 constants (plus numbers), 3 time variables, 14 render parameters, 13 float and 23 boolean entity parameters, 14 operators and 32 functions. It is regular enough to extract by script, and suits hover text, completion and typo checking.

### Cited Findings

**Structure**
- `animations` is an array of objects mapping a variable to an expression; each expression is evaluated every time the model is rendered — [A:5-16](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L5-L16)
- The prose at [A:7](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L7) says `"animation"`, but the template and examples use `"animations"` ([A:9](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L9), [M:298](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L298)).

**Assignable model variables**: `<model>.<variable>` — [A:21-22](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L21-L22)
- Model selectors: `this`, `part`, `<part>`, `<id>`, `<part>:<sub_id>:...`, `<id>:<sub_id>:...` — [A:24-30](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L24-L30)
- First match wins on duplicates; the ID search is deep; intermediate parents may be skipped — [A:32-38](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L32-L38)
- `tx ty tz` translation, `rx ry rz` rotation, `sx sy sz` scale, `visible` (model and submodels), `visible_boxes` (this model only); the last two are boolean — [A:40-45](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L40-L45)

**Entity variables**: `var.<name>` (float), `varb.<name>` (boolean). Any name; default 0 or false; persist between frames; **not supported for block entities** — [A:47-53](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L47-L53)

**Render variables** — [A:55-59](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L55-L59)
- `render.shadow_size`, `render.shadow_opacity`, `render.shadow_offset_x`, `render.shadow_offset_z`
- `render.leash_offset_x`, `render.leash_offset_y`, `render.leash_offset_z`

**Constants**: number, `pi`, `true`, `false` — [A:65-69](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L65-L69)

**Time variables**: `time` (game ticks, 0-27720), `day_time` (0-24000), `day_count` — [A:73-75](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L73-L75)

**Render parameters (14)** — [A:77-88](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L77-L88)

| Name | Meaning |
|---|---|
| `limb_swing` | limb counter, rises while moving |
| `limb_speed` | 0 still to 1 sprinting |
| `age` | age in ticks |
| `head_pitch`, `head_yaw` | head x and y rotation |
| `player_pos_x/_y/_z` | player world position |
| `player_rot_x/_y` | world rotation, north is 0 |
| `frame_time` | seconds since last frame |
| `frame_counter` | 0 to 27719, then resets |
| `dimension` | Overworld 0, Nether -1, End 1 |
| `rule_index` | matching random-model rule, default 0 |

**Entity parameters, float (13)** — [A:90-100](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L90-L100): `health`, `hurt_time` (10 to 0), `death_time` (0 to 20), `anger_time`, `anger_time_start`, `max_health`, `pos_x`, `pos_y`, `pos_z`, `rot_x`, `rot_y`, `swing_progress` (0 to 1), `id`

**Entity parameters, boolean (23)** — [A:102-125](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L102-L125): `is_aggressive`, `is_alive`, `is_burning`, `is_child`, `is_glowing`, `is_hurt`, `is_in_hand`, `is_in_item_frame`, `is_in_ground` (trident), `is_in_gui`, `is_in_lava`, `is_in_water`, `is_invisible`, `is_on_ground`, `is_on_head`, `is_on_shoulder` (parrot), `is_ridden`, `is_riding`, `is_sitting` (cat/wolf/parrot), `is_sneaking` (cat/ocelot), `is_sprinting` (cat/ocelot), `is_tamed` (cat/wolf/parrot), `is_wet`

**Operators (14)**: `+ - * / %`, `! && ||`, `> >= < <= == !=` — [A:127-130](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L127-L130)

**Functions (32)** — [A:132-166](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L132-L166)
- Trigonometry: `sin(x)`, `cos(x)`, `asin(x)`, `acos(x)`, `tan(x)`, `atan(x)`, `atan2(y, x)`, `torad(deg)`, `todeg(rad)`
- Range and rounding: `min(x, y, ...)`, `max(x, y, ...)`, `clamp(x, min, max)`, `abs(x)`, `floor(x)`, `ceil(x)`, `round(x)`, `frac(x)`, `signum(x)`
- Arithmetic: `exp(x)`, `log(x)` (natural), `pow(x, y)`, `sqrt(x)`, `fmod(x, y)` (sign of the divisor), `lerp(k, x, y)`
- Random: `random(seed)`, seed optional
- Selection: `if(cond, val, [cond2, val2, ...], val_else)` for numbers, `ifb(...)` for booleans
- Debug: `print(id, n, x)`, `printb(id, n, x)` every n-th frame
- Boolean results: `between(x, min, max)`, `equals(x, y, epsilon)`, `in(x, val1, val2, ...)`

**Documented recipes**
- Walk: `"left_leg.rx": "sin(limb_swing*x)*limb_speed*y"` — [A:180-183](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L180-L183)
- Attack: `"head.rx": "sin(swing_progress*pi)*x"` — [A:185-188](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L185-L188)
- Hurt: `"head.rx": "-sin(hurt_time/pi)*x"` — [A:190-193](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L190-L193)
- Counter: `"var.counter": "if(is_in_water, min(20, var.counter + 0.1 * frame_time * 20), max(0, var.counter - 0.1 * frame_time * 20))"` — [A:195-198](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L195-L198)
- In the walk, attack and hurt recipes `x` and `y` are placeholders to replace, not variables — [A:181](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L181), [A:186](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L186), [A:191](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L191)

**Removed or changed names**

| Change | Date | Source |
|---|---|---|
| `move_forward`, `move_strafing` removed (were "currently broken"); `frame_counter`, `ifb` added | 2024-09-02 | [c0f3d77](https://github.com/sp614x/optifine/commit/c0f3d77) |
| `revenge_time` removed | 2022-07-11 | [f29beea](https://github.com/sp614x/optifine/commit/f29beea) |
| `is_in_air` removed | 2017-11-23 | [0167412](https://github.com/sp614x/optifine/commit/0167412) |
| `time` and `frame_counter` range changed from 720720 to 27720 | 2024-12-02 | [e79666c](https://github.com/sp614x/optifine/commit/e79666c) |

**Angle units: the docs contradict themselves**
- The docs never state the unit of `rx/ry/rz`. The example `clamp(-0.5 * part.rx, 0, 90)` ([A:173](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L173)) reads as degrees.
- The shipped examples treat rotation as radians: `torad(head_pitch)`, `torad(head_yaw)` ([villager.jem L51-52](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/villager.jem)) and `torad(var.counter * 360)` ([armor_stand.jem L33](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/armor_stand.jem)).
- The same examples show `head_pitch`/`head_yaw` need `torad`, while `rot_y`, `player_rot_x`, `player_rot_y` are used without it (`-rot_y + torad(180)`) — [creeper.jem L38-40](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/creeper.jem)

### Inferences
- Treat `rx/ry/rz`, `rot_*` and `player_rot_*` as radians, and `head_pitch`/`head_yaw` and the static `rotate` property as degrees. Hover text saying this would prevent a very likely beginner error.
- `player_rot_*` is described as "The *entities* current world rotation" ([A:84](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L84)); the name and creeper.jem indicate the player's rotation. Probably a copy-paste error.
- `var.counter + 1 * frame_time` is frame-rate independent because `frame_time` is in seconds; snippets should use this pattern.

### Gaps
- Operator precedence, whether scientific notation or `.5` is allowed, and behaviour on a parse error are not documented. Blockbench's CEM Template Loader rejects numbers without digits on both sides of the point and names starting with a digit or underscore ([source](https://github.com/JannisX11/blockbench-plugins/blob/f016d249902973928a63136ae43c352f826651b3/plugins/cem_template_loader/cem_template_loader.js)), but that is third-party behaviour.
- That tool also implements `smooth(id, val)`, which the official docs do not list. Do not ship it as documented OptiFine syntax.

## Q3. Which entity model and part names exist, how extractable are they, and which changed?

### Takeaway
The current docs list 242 literal model names plus 36 boat variant names, using 262 distinct part names plus `root`. A 40-line script parsed the tables with no leftovers. The list changes with almost every Minecraft version, so names should be generated, offered as suggestions, and never enforced.

### Cited Findings

**Counts (checked by script on [M:15-279](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L15-L279))**

| Section | Lines | Names |
|---|---|---|
| Entities | [M:15-165](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L15-L165) | 149 |
| Babies | [M:167-221](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L167-L221) | 53 |
| Boats and rafts | [M:223-229](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L223-L229) | 5 |
| Minecarts | [M:231-239](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L231-L239) | 7 |
| Block entities | [M:241-270](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L241-L270) | 28 |
| **Total** | | **242** |
| Variant patterns (4 x 9 woods) | [M:272-277](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L272-L277) | 36 |

- There are 105 distinct part sets across the 242 models. 23 entries name a fallback model, and 13 inherit another model's parts with `<x parts>`.
- All models except banner, conduit and decorated_pot also have a `root` part — [M:279](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L279)
- Parsing rules needed: `leg1 ... leg4` ranges; `<cow parts>` inheritance; `<fallback to X>` and `(fallback to X)` forms; `<variant>_` prefixes.
- Only loose ends found: `banner_base` and `banner_flag` fall back to `banner`, which has no row of its own — [M:243-244](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L243-L244)

**Likely errors in the source table**
- `armadillo_baby` lists `right_ear_cube` but not `left_ear_cube`, while the adult has both — [M:169](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L169), [M:18](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L18)
- Variant rows list 9 woods without bamboo and give no `<variant>_raft` pattern — [M:274-277](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L274-L277)

**Renames and removals (from the docs' git history)**

| Old | Current docs | Date | Source |
|---|---|---|---|
| `evocation_illager`, `evocation_fangs`, `vindication_illager` | `evoker`, `evoker_fangs`, `vindicator` | 2018-11-20 | [84cdcb6](https://github.com/sp614x/optifine/commit/84cdcb6) |
| `head_humanoid` | `head_player`, `head_zombie`, `head_wither_skeleton` | 2020-06-05 | [bbf6dd9](https://github.com/sp614x/optifine/commit/bbf6dd9) |
| `zombie_pigman` | `zombified_piglin` (added 2020-08) | removed 2024-12-02 | [e79666c](https://github.com/sp614x/optifine/commit/e79666c) |
| `chest_large`, `trapped_chest_large` | `chest_left`/`chest_right`, `trapped_chest_left`/`_right` | 2024-12-02 | [e79666c](https://github.com/sp614x/optifine/commit/e79666c) |
| dragon `spine` | `neck1`-`neck5`, `tail1`-`tail12` | 2024-12-02 | [e79666c](https://github.com/sp614x/optifine/commit/e79666c) |
| end_crystal `glass` | `outer_glass`, `inner_glass` | 2024-12-02 | [e79666c](https://github.com/sp614x/optifine/commit/e79666c) |
| boat `bottom_no_water` | separate `boat_patch` model, part `water_patch` | 2024-12-02 | [e79666c](https://github.com/sp614x/optifine/commit/e79666c) |
| arrow `body` | `back`, `cross_1`, `cross_2` | 2024-12-02 | [e79666c](https://github.com/sp614x/optifine/commit/e79666c) |
| `banner` (one model) | `banner_base`, `banner_flag` | 2025-02-03 | [e0164e3](https://github.com/sp614x/optifine/commit/e0164e3) |
| horse/camel saddle parts inside the animal model | `*_saddle` models | 2026-01 | [07ec2ca](https://github.com/sp614x/optifine/commit/07ec2ca), [83d482c](https://github.com/sp614x/optifine/commit/83d482c) |
| rabbit `left_foot`, `right_foot`, `nose` | dropped from the part list | 2026-12-09 | [6165e96](https://github.com/sp614x/optifine/commit/6165e96) |
| breeze wind parts | only in `breeze_wind` | 2026-12-09 | [6165e96](https://github.com/sp614x/optifine/commit/6165e96) |
| `bed`, `sign`, `wall_sign`, `hanging_sign` and sign variants | **no longer listed** | 2026-12-09 | [6165e96](https://github.com/sp614x/optifine/commit/6165e96) |
| Most `*_baby` models: "fallback to adult" | own part lists, often fewer parts | 2026-12-09 | [6165e96](https://github.com/sp614x/optifine/commit/6165e96) |
| `*_baby_saddle`, `*_baby_armor` | no longer listed | 2026-12-09 | [6165e96](https://github.com/sp614x/optifine/commit/6165e96) |

- The 2026-12-09 update is recent (under three weeks before this check), so most existing packs and tutorials still use the older lists.
- Entity Model Features, a separate mod that reads the same format, lists the same dragon, crystal, arrow and chest changes and keeps legacy fallbacks for old names — [EMF 1.21.2+ notes](https://github.com/Traben-0/Entity_Model_Features/blob/master/.github/1.21.2+%20%20changes.md)

**Cross-check with Blockbench's template data**
- CEM Template Loader loads `cem_template_models.json` (version 5.0.3, 224 models) from the wynem project — [plugin source](https://github.com/JannisX11/blockbench-plugins/blob/f016d249902973928a63136ae43c352f826651b3/plugins/cem_template_loader/cem_template_loader.js), [data](https://github.com/ewanhowell5195/wynem/blob/6e8ee63842d2722fcb1b8d48e4ba4f6a1084ccd7/public/assets/json/cem_template_models.json)
- Part sets differ from the official docs for 49 models. Examples: baby cows use `left_front_leg`/`left_hind_leg` there but `leg1 ... leg4` in the docs; horse saddles use `left_bit`, `left_rein`, `headpiece`, `noseband` there but `left_saddle_mouth`, `left_saddle_line`, `head_saddle`, `mouth_saddle_wrap` in the docs ([M:74](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L74)).
- It still lists `bed`, `sign`, `banner`, plus `sulfur_cube`, which the official docs do not mention.

### Inferences
- The official table is the safest data source; the template data is a useful second opinion but reflects a different version or target. Some of the 49 differences may simply be parts with no geometry.
- Generate a `cem-models.json` from cem_model.txt with a build script and record the docs commit. Keep a small hand-made table of old names for "renamed to ..." hints.
- Use warnings or suggestions, not errors, for unknown part names.

### Gaps
- The docs do not tag names with Minecraft versions; dates above are documentation commit dates, not release versions.
- Not verified in-game which old names OptiFine still accepts, or whether signs and beds stopped working or were just dropped from the docs. The commit title is only "Updated CEM models: breeze, rabbit, babys, bed, signs".

## Q4. Which snippets would help most?

### Takeaway
21 snippets cover the format: 10 structural (including attachments) and 11 for animations. All bodies below were expanded with their defaults, parsed as strict JSON, validated against the schema in Q5, and checked so that every function and parameter exists in the docs.

### Cited Findings
- The extension currently has 43 snippets in one file, with no `scope` and nothing for CEM — local file `/home/user/optifine-snippets/snippets/snippets.code-snippets`
- Conventions in the shipped examples (checked, 18 files): `invertAxis` is always `"xy"`; `mirrorTexture` is always `"u"`; `part` and `id` always appear together with the same value on top-level entries; animated groups are named submodels, not vanilla parts — e.g. [pig.jem](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/pig.jem), [spider.jem](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/spider.jem)
- Number values are accepted style in expressions: `"var.limit": 5` — [cow.jem L41](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/cow.jem)
- `"models": []` alone is a shipped file, `trident.jem` — [trident.jem](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/Trident%20CIT/assets/minecraft/optifine/cem/trident.jem)
- Not demonstrated in any shipped example, so based on the reference text only: `attach`, `model`, `baseId`, `scale`, `shadowSize`, `sprites`, `attachments`, `sizesAdd`, `render.*`, `varb.*`, `visible`.

**Source for each animation body**

| Prefix | Based on |
|---|---|
| `cem-anim-walk` | [A:183](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L183), legs in opposite phase as in [spider.jem L95-96](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/spider.jem) |
| `cem-anim-idle` | pattern of [zombie.jem L44](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/zombie.jem) (`sin(time / 4) * 4`); target and amounts are my choice |
| `cem-anim-look` | [villager.jem L51-52](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/villager.jem) |
| `cem-anim-attack`, `-hurt` | [A:188](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L188), [A:193](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L193) |
| `cem-anim-counter` | [A:198](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L198), simplified: `0.1 * frame_time * 20` equals `2 * frame_time` |
| `cem-anim-player-distance` | [cow.jem L38](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/cow.jem) |
| `cem-anim-cancel-rotation` | [piglin_brute.jem](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/piglin_brute.jem) |
| `cem-anim-if`, `-visible` | composed from [A:44-45](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L44-L45), [A:158](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_animation.txt#L158); no shipped example |

**Suggested priority**
1. `cem-jem`, `cem-model`, `cem-submodel`, `cem-box`, `cem-animations`, `cem-anim-walk`, `cem-anim-look`
2. `cem-box-uv`, `cem-jpm`, `cem-model-jpm`, `cem-anim-idle`, `cem-anim-counter`, `cem-anim-if`, `cem-attachments`
3. The rest

**Proposed snippet file** (prefixes and default numbers are suggestions)

```json
{
  "CEM model file": {
    "scope": "json,jsonc",
    "prefix": "cem-jem",
    "body": [
      "{",
      "  \"textureSize\": [${1:64}, ${2:32}],",
      "  \"models\": [",
      "    {",
      "      \"part\": \"${3:body}\",",
      "      \"id\": \"${4:body}\",",
      "      \"invertAxis\": \"xy\",",
      "      \"translate\": [${5:0}, ${6:0}, ${7:0}],",
      "      \"boxes\": [",
      "        {\"coordinates\": [${8:-4}, ${9:0}, ${10:-4}, ${11:8}, ${12:8}, ${13:8}], \"textureOffset\": [${14:0}, ${15:0}]}",
      "      ]",
      "    }$0",
      "  ]",
      "}"
    ],
    "description": "OptiFine CEM entity model (.jem) in optifine/cem/"
  },
  "CEM empty model": {
    "scope": "json,jsonc",
    "prefix": "cem-jem-empty",
    "body": [
      "{",
      "  \"models\": []",
      "}"
    ],
    "description": "Empty .jem (as in the official Trident CIT example)"
  },
  "CEM part file": {
    "scope": "json,jsonc",
    "prefix": "cem-jpm",
    "body": [
      "{",
      "  \"textureSize\": [${1:64}, ${2:32}],",
      "  \"invertAxis\": \"${3|xy,xyz,x,y,z|}\",",
      "  \"translate\": [${4:0}, ${5:0}, ${6:0}],",
      "  \"boxes\": [",
      "    {\"coordinates\": [${7:0}, ${8:0}, ${9:0}, ${10:1}, ${11:1}, ${12:1}], \"textureOffset\": [${13:0}, ${14:0}]}",
      "  ]",
      "}"
    ],
    "description": "OptiFine CEM part model (.jpm)"
  },
  "CEM model entry": {
    "scope": "json,jsonc",
    "prefix": "cem-model",
    "body": [
      "{",
      "  \"part\": \"${1:head}\",",
      "  \"id\": \"${2:head}\",",
      "  \"attach\": ${3|false,true|},",
      "  \"invertAxis\": \"xy\",",
      "  \"translate\": [${4:0}, ${5:0}, ${6:0}]$0",
      "}"
    ],
    "description": "Entry for \"models\": attach false replaces the vanilla part, true adds to it"
  },
  "CEM external part entry": {
    "scope": "json,jsonc",
    "prefix": "cem-model-jpm",
    "body": [
      "{",
      "  \"part\": \"${1:head}\",",
      "  \"id\": \"${2:head}\",",
      "  \"model\": \"${3:head.jpm}\"$0",
      "}"
    ],
    "description": "Entry for \"models\" that loads a .jpm"
  },
  "CEM submodel": {
    "scope": "json,jsonc",
    "prefix": "cem-submodel",
    "body": [
      "{",
      "  \"id\": \"${1:custom_part}\",",
      "  \"invertAxis\": \"xy\",",
      "  \"translate\": [${2:0}, ${3:0}, ${4:0}],",
      "  \"boxes\": [",
      "    $0",
      "  ]",
      "}"
    ],
    "description": "Entry for \"submodels\""
  },
  "CEM box": {
    "scope": "json,jsonc",
    "prefix": "cem-box",
    "body": [
      "{\"coordinates\": [${1:0}, ${2:0}, ${3:0}, ${4:1}, ${5:1}, ${6:1}], \"textureOffset\": [${7:0}, ${8:0}]}$0"
    ],
    "description": "Box with box-format UV"
  },
  "CEM box face UV": {
    "scope": "json,jsonc",
    "prefix": "cem-box-uv",
    "body": [
      "{",
      "  \"coordinates\": [${1:0}, ${2:0}, ${3:0}, ${4:1}, ${5:1}, ${6:1}],",
      "  \"uvNorth\": [${7:0}, ${8:0}, ${9:1}, ${10:1}],",
      "  \"uvSouth\": [${11:0}, ${12:0}, ${13:1}, ${14:1}],",
      "  \"uvWest\": [${15:0}, ${16:0}, ${17:1}, ${18:1}],",
      "  \"uvEast\": [${19:0}, ${20:0}, ${21:1}, ${22:1}],",
      "  \"uvUp\": [${23:0}, ${24:0}, ${25:1}, ${26:1}],",
      "  \"uvDown\": [${27:0}, ${28:0}, ${29:1}, ${30:1}]",
      "}$0"
    ],
    "description": "Box with one UV rectangle per face"
  },
  "CEM sprites": {
    "scope": "json,jsonc",
    "prefix": "cem-sprites",
    "body": [
      "\"sprites\": [",
      "  {\"textureOffset\": [${1:0}, ${2:0}], \"coordinates\": [${3:0}, ${4:0}, ${5:0}, ${6:16}, ${7:16}, ${8:1}], \"sizeAdd\": ${9:0.0}}",
      "]$0"
    ],
    "description": "3D sprite models (depth 1)"
  },
  "CEM attachments": {
    "scope": "json,jsonc",
    "prefix": "cem-attachments",
    "body": [
      "\"attachments\": {",
      "  \"${1|right_handheld_item,left_handheld_item|}\": [${2:0}, ${3:0}, ${4:0}]",
      "}$0"
    ],
    "description": "Attachment point for the held item"
  },
  "CEM animations": {
    "scope": "json,jsonc",
    "prefix": "cem-animations",
    "body": [
      "\"animations\": [",
      "  {",
      "    \"${1:this}.${2|rx,ry,rz,tx,ty,tz,sx,sy,sz|}\": \"${3:0}\"$0",
      "  }",
      "]"
    ],
    "description": "Animation block for an entry in \"models\""
  },
  "CEM walk": {
    "scope": "json,jsonc",
    "prefix": "cem-anim-walk",
    "body": [
      "\"${1:left_leg}.rx\": \"sin(limb_swing * ${3:0.5}) * limb_speed * ${4:1}\",",
      "\"${2:right_leg}.rx\": \"-sin(limb_swing * ${3:0.5}) * limb_speed * ${4:1}\"$0"
    ],
    "description": "Walk cycle"
  },
  "CEM idle": {
    "scope": "json,jsonc",
    "prefix": "cem-anim-idle",
    "body": [
      "\"${1:body}.${2|ty,tx,tz,rx,ry,rz|}\": \"sin(time / ${3:8}) * ${4:0.5}\"$0"
    ],
    "description": "Idle sway"
  },
  "CEM head look": {
    "scope": "json,jsonc",
    "prefix": "cem-anim-look",
    "body": [
      "\"${1:custom_head}.rx\": \"torad(head_pitch)\",",
      "\"${1:custom_head}.ry\": \"torad(head_yaw)\"$0"
    ],
    "description": "Follow the vanilla head look direction"
  },
  "CEM attack": {
    "scope": "json,jsonc",
    "prefix": "cem-anim-attack",
    "body": [
      "\"${1:head}.rx\": \"sin(swing_progress * pi) * ${2:1}\"$0"
    ],
    "description": "Attack"
  },
  "CEM hurt": {
    "scope": "json,jsonc",
    "prefix": "cem-anim-hurt",
    "body": [
      "\"${1:head}.rx\": \"-sin(hurt_time / pi) * ${2:1}\"$0"
    ],
    "description": "Hurt"
  },
  "CEM counter": {
    "scope": "json,jsonc",
    "prefix": "cem-anim-counter",
    "body": [
      "\"var.${1:counter}\": \"if(${2:is_in_water}, min(${3:20}, var.${1:counter} + ${4:2} * frame_time), max(0, var.${1:counter} - ${4:2} * frame_time))\"$0"
    ],
    "description": "Counter"
  },
  "CEM if": {
    "scope": "json,jsonc",
    "prefix": "cem-anim-if",
    "body": [
      "\"${1:this}.${2:rx}\": \"if(${3:is_in_water}, ${4:torad(45)}, ${5:0})\"$0"
    ],
    "description": "Conditional"
  },
  "CEM visible": {
    "scope": "json,jsonc",
    "prefix": "cem-anim-visible",
    "body": [
      "\"${1:this}.${2|visible,visible_boxes|}\": \"${3:!is_child}\"$0"
    ],
    "description": "Visibility"
  },
  "CEM distance": {
    "scope": "json,jsonc",
    "prefix": "cem-anim-player-distance",
    "body": [
      "\"var.${1:distance}\": \"sqrt(pow(pos_x - player_pos_x, 2) + pow(pos_y - player_pos_y, 2) + pow(pos_z - player_pos_z, 2))\"$0"
    ],
    "description": "Distance to player"
  },
  "CEM keep level": {
    "scope": "json,jsonc",
    "prefix": "cem-anim-cancel-rotation",
    "body": [
      "\"${1:cancel}.ry\": \"-rot_y\"$0"
    ],
    "description": "Cancel entity rotation"
  }
}
```

### Inferences
- Snippets need a language scope. `.jem`/`.jpm` should first be associated with JSON in `contributes.languages`; `json,jsonc` as scope then keeps them out of `.properties` files. They will still appear in every other JSON file, so a distinctive `cem-` prefix matters.
- `cem-model`, `cem-submodel` and `cem-box` insert an array item without a trailing comma; the user adds commas between items.
- `cem-anim-walk` drives `left_leg` and `right_leg` directly, as the docs do. On four-legged mobs the parts are often `leg1`-`leg4` ([M:44](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L44)), so the placeholders should be edited.
- OptiDocs says new top-level parts make a model fail ([source](https://gitlab.com/whoatemybutter/optifinedocs/-/blob/5ccd983140a6d2c59d5ae4006be41a04f77d3a34/cem_limitations.rst)), so `cem-submodel` is the right way to add custom geometry; its description should say so.

### Gaps
- Visual quality of the default walk and idle amplitudes was not tested in-game.

## Q5. How feasible is a JSON schema, and does one already exist?

### Takeaway
Very feasible. All 18 shipped .jem files are strict JSON, and a draft-07 schema of 96 lines accepts all of them plus 224 community template models. A public-domain (CC0) CEM schema existed in OptiDocs but was removed in January 2026, and it rejects 17 of the 18 official examples, so it should be used as a reference and not copied.

### Cited Findings

**Do the examples parse? (checked)**
- 18 of 18 .jem files parse with a strict JSON parser: no comments, no trailing commas, no byte-order mark, no duplicate keys, LF line endings. No .jpm file ships with the docs.
- The templates inside the reference docs are explicitly "not a valid JSON format" — [M:282](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L282), [P:37](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_part.txt#L37). They have `#` comments, an unquoted `models`, a missing comma after `texture` and an unclosed string ([M:285](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L285), [M:288](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L288), [M:302](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/cem_model.txt#L302)).

**What a schema must allow (observed in the examples)**
- `credit` at the root in 17 of 18 files, although undocumented — e.g. [pig.jem L2](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/pig.jem)
- Decimals in `coordinates` (at least 27 of 90 boxes) and `translate` — e.g. [trident2.jem L12](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/Trident%20CIT/assets/minecraft/optifine/cem/trident2.jem)
- Only some faces in face UV (one box has just `uvNorth`) — [creeper.jem L29](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/creeper.jem)
- Zero-size dimensions and reversed UV rectangles — [trident3.jem](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/Trident%20CIT/assets/minecraft/optifine/cem/trident3.jem)
- Number values as animation expressions — [cow.jem L41](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/CEM%20Animation%20Examples/assets/minecraft/optifine/cem/cow.jem)
- Empty `models` array — [trident.jem](https://github.com/sp614x/optifine/blob/258ab0ba91390af4501274a509c357ecb1c3cfc2/OptiFineDoc/doc/examples/Trident%20CIT/assets/minecraft/optifine/cem/trident.jem)
- Negative `sizeAdd` (in community templates: `-0.2` in allay) — [template data](https://github.com/ewanhowell5195/wynem/blob/6e8ee63842d2722fcb1b8d48e4ba4f6a1084ccd7/public/assets/json/cem_template_models.json)

**Existing schemas**
- OptiDocs shipped `cem_model`, `cem_part`, `cem_anim` and `common` schemas until commit da10ba5 (2026-01-30, "Remove schemas"); its changelog lists the removal under 2026 February 8 — [changelog](https://gitlab.com/whoatemybutter/optifinedocs/-/blob/5ccd983140a6d2c59d5ae4006be41a04f77d3a34/changelog.rst)
- They are recoverable from git history — [cem_model.schema.json before removal](https://gitlab.com/whoatemybutter/optifinedocs/-/blob/172940010d517e9f72df3783b90c1e36a8a6dbfa/schemas/cem_model.schema.json)
- OptiDocs is CC0, so reuse is allowed; OptiFine itself is proprietary — [license.rst](https://gitlab.com/whoatemybutter/optifinedocs/-/blob/5ccd983140a6d2c59d5ae4006be41a04f77d3a34/license.rst)
- Checked against the official examples: 17 of 18 fail (only the empty `trident.jem` passes). Causes: integer-only `coordinates`; `credit` forbidden; `coordinates` demanded on whole parts; face UV typed as strings; `mirrorTexture` must be 2 characters; `sizeAdd` minimum 0.
- It also declares draft 2020-12, while VS Code supports drafts 4 to 7 with only limited support for 2019-09 and 2020-12 — [VS Code JSON docs](https://github.com/microsoft/vscode-docs/blob/main/docs/languages/json.md)
- CEM Template Loader (Ewan Howell, v9.2.1) is not a JSON schema but holds structured data: `cem_template_models.json` and `cem_animation_doc.json`, a machine-readable version of the animation reference — [plugins.json](https://github.com/JannisX11/blockbench-plugins/blob/f016d249902973928a63136ae43c352f826651b3/plugins.json), [animation doc](https://github.com/ewanhowell5195/wynem/blob/6e8ee63842d2722fcb1b8d48e4ba4f6a1084ccd7/public/assets/json/cem_animation_doc.json)
- No licence file was found in the wynem, cemTemplateModels or blockbenchPlugins repositories, nor for this plugin in JannisX11/blockbench-plugins, where some other plugins do have their own LICENSE.MD (file lists checked).
- Web searches found no VS Code extension with .jem support. This is weak evidence, since the marketplaces could not be queried.

**VS Code support**
- Extensions can contribute schemas through `contributes.jsonValidation`, with the schema as a local file in the extension — [contribution points](https://github.com/microsoft/vscode-docs/blob/main/api/references/contribution-points.md)
- Schemas may carry `defaultSnippets`, a VS Code-specific addition — [VS Code JSON docs](https://github.com/microsoft/vscode-docs/blob/main/docs/languages/json.md)

**Test results for the proposed schema (checked)**
- Accepts 18/18 official examples and 224/224 community templates.
- Rejects: mixed box and face UV; a box without UV; a model without `part`; an animation key such as `head.rq`; `invertAxis: "xx"`.

**Proposed schema for .jem (draft-07)**

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "OptiFine CEM entity model (.jem)",
  "type": "object",
  "required": ["models"],
  "properties": {
    "credit": { "type": "string", "description": "Not in the OptiFine docs; written by Blockbench-style exporters." },
    "texture": { "$ref": "#/definitions/texture" },
    "textureSize": { "$ref": "#/definitions/vec2" },
    "shadowSize": { "type": "number", "minimum": 0, "maximum": 1 },
    "models": { "type": "array", "items": { "$ref": "#/definitions/model" } }
  },
  "definitions": {
    "vec2": { "type": "array", "items": { "type": "number" }, "minItems": 2, "maxItems": 2 },
    "vec3": { "type": "array", "items": { "type": "number" }, "minItems": 3, "maxItems": 3 },
    "vec4": { "type": "array", "items": { "type": "number" }, "minItems": 4, "maxItems": 4 },
    "vec6": { "type": "array", "items": { "type": "number" }, "minItems": 6, "maxItems": 6 },
    "texture": { "type": "string", "minLength": 1 },
    "partProps": {
      "properties": {
        "id": { "type": "string" },
        "texture": { "$ref": "#/definitions/texture" },
        "textureSize": { "$ref": "#/definitions/vec2" },
        "invertAxis": { "type": "string", "pattern": "^(?!.*(.).*\\1)[xyz]*$" },
        "translate": { "$ref": "#/definitions/vec3" },
        "rotate": { "$ref": "#/definitions/vec3" },
        "mirrorTexture": { "type": "string", "enum": ["u", "v", "uv", "vu", ""] },
        "attachments": {
          "type": "object",
          "properties": {
            "left_handheld_item": { "$ref": "#/definitions/vec3" },
            "right_handheld_item": { "$ref": "#/definitions/vec3" }
          },
          "additionalProperties": { "$ref": "#/definitions/vec3" }
        },
        "boxes": { "type": "array", "items": { "$ref": "#/definitions/box" } },
        "sprites": { "type": "array", "items": { "$ref": "#/definitions/sprite" } },
        "submodel": { "$ref": "#/definitions/partModel" },
        "submodels": { "type": "array", "items": { "$ref": "#/definitions/partModel" } }
      }
    },
    "partModel": { "type": "object", "allOf": [{ "$ref": "#/definitions/partProps" }] },
    "model": {
      "type": "object",
      "required": ["part"],
      "allOf": [{ "$ref": "#/definitions/partProps" }],
      "properties": {
        "part": { "type": "string" },
        "baseId": { "type": "string" },
        "model": { "type": "string" },
        "attach": { "type": "boolean" },
        "scale": { "type": "number", "default": 1.0 },
        "animations": { "type": "array", "items": { "$ref": "#/definitions/animation" } }
      }
    },
    "box": {
      "type": "object",
      "required": ["coordinates"],
      "properties": {
        "coordinates": { "$ref": "#/definitions/vec6" },
        "textureOffset": { "$ref": "#/definitions/vec2" },
        "sizeAdd": { "type": "number" },
        "sizesAdd": { "$ref": "#/definitions/vec3" }
      },
      "patternProperties": {
        "^uv(Down|Up|North|South|West|East|Front|Back|Left|Right)$": { "$ref": "#/definitions/vec4" }
      },
      "if": { "required": ["textureOffset"] },
      "then": { "propertyNames": { "not": { "pattern": "^uv[A-Z]" } } },
      "else": { "minProperties": 2, "anyOf": [
        { "required": ["uvDown"] }, { "required": ["uvUp"] },
        { "required": ["uvNorth"] }, { "required": ["uvSouth"] }, { "required": ["uvWest"] }, { "required": ["uvEast"] },
        { "required": ["uvFront"] }, { "required": ["uvBack"] }, { "required": ["uvLeft"] }, { "required": ["uvRight"] }
      ] }
    },
    "sprite": {
      "type": "object",
      "required": ["textureOffset", "coordinates"],
      "properties": {
        "textureOffset": { "$ref": "#/definitions/vec2" },
        "coordinates": { "$ref": "#/definitions/vec6" },
        "sizeAdd": { "type": "number" }
      }
    },
    "animation": {
      "type": "object",
      "patternProperties": {
        "^varb?\\.[A-Za-z_0-9]+$": { "$ref": "#/definitions/expression" },
        "^render\\.(shadow_(size|opacity|offset_[xz])|leash_offset_[xyz])$": { "$ref": "#/definitions/expression" },
        "^(?!varb?\\.|render\\.)[^.]+\\.([trs][xyz]|visible|visible_boxes)$": { "$ref": "#/definitions/expression" }
      },
      "additionalProperties": false
    },
    "expression": { "type": ["string", "number", "boolean"] }
  }
}
```

For .jpm, use a second small schema that references the `partModel` definition.

**Proposed package.json additions (not tested in VS Code)**

```json
"languages": [
  { "id": "json", "extensions": [".jem", ".jpm"] }
],
"jsonValidation": [
  { "fileMatch": "*.jem", "url": "./schemas/cem-model.schema.json" },
  { "fileMatch": "*.jpm", "url": "./schemas/cem-part.schema.json" }
]
```

### Inferences
- The schema gives structure checks, hover text and key completion with no extension code. It cannot check expression syntax, whether an `id` exists, or part names per entity.
- Part names can be added as suggestions with `anyOf: [{enum: [...262 names, "root"]}, {type: "string"}]`, which never raises errors. Suggestions for the specific entity in the file name need either one schema per model, or a code-based completion provider. The provider is the cleaner choice, because `creeper2.jem` and subfolders must also match.
- Expression checking (unknown function, unbalanced brackets, `if` with boolean results) needs code. The vocabulary in Q2 is enough for a simple linter.
- Suggested order: (1) language association and snippets, (2) schema, (3) generated part-name data and completion, (4) expression hover, completion and linting.
- With no licence found, do not bundle wynem or blockbench-plugins data without permission. Generate from the official docs, and write descriptions in your own words, since OptiFine is described as proprietary.
- Keep unknown keys allowed (as here) so that `credit` and keys used by other mods do not raise errors.

### Gaps
- Whether OptiFine itself tolerates comments or trailing commas is undocumented, so strict JSON is the safe target.
- The JSON language association and `fileMatch` behaviour were not tested in a running VS Code.
- Licence status outside the repository trees (for example on websites) was not checked.

