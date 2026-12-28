# Change Log

## [0.1.0]

### Added

- File templates: `optifine-sky`, `optifine-ctm`, `optifine-ctm-compact`, `optifine-ctm-random`, `optifine-cit`, `optifine-random` and `optifine-jem`.
- Snippets for `sizes.N`, `text.code.N`, `blur2` and `blur3`.
- Missing potion effects and map colors.

### Changed

- In VS Code 1.109 and newer, each snippet only appears in the files it belongs to.
- `pack.mcmeta` now uses `min_format` and `max_format` (Minecraft 1.21.9 and newer).
- `method=` now lists the connected texture (CTM) methods.
- Every snippet has a description that names its file, and example values instead of placeholders.

### Fixed

- `source=` inserted `souce=`.
- `biome.N` is now `biomes.N`.
- `overlay.N.top` is now `overlayN.top`.
- `blur` inserted a range instead of a number.
- `format=` is now offered when typing `format=`.
- `map.obsidian` is now `map.podzol`.

### Removed

- `cap=` and `fade=`, which OptiFine does not implement.
- `layer.cutout_mipped`, use `layer.cutout`.

## [0.0.1]

- Initial release
