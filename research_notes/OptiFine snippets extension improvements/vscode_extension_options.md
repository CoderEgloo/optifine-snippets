# OptiFine Snippets as an extension product: audit, snippet mechanics, and options A / B / C

Scope: resource packs only. State as of 28 December 2026. VS Code `main` was at 1.152.0 when read ([package.json](https://github.com/microsoft/vscode/blob/main/package.json)).

How things were checked:
- "Source" = read directly from microsoft/vscode or microsoft/vscode-docs on GitHub.
- "Tested" = run locally on a scratch copy: `@vscode/vsce` 4.1.1 for packaging, and the snippet parser shipped in `monaco-editor` 0.58.0 for snippet bodies.
- "Simulated" = my own small port of the range logic in VS Code's snippet completion provider. No real VS Code window was launched, so UI behaviour should be confirmed by pressing F5.

Not reachable from this session: marketplace.visualstudio.com, open-vsx.org, optifine.readthedocs.io. Marketplace facts below come from search-result excerpts and are marked so.

## 1. Repo audit: what is broken or poor practice?

### Takeaway
The extension loads and its 43 snippets parse, but there are two outright snippet bugs, every snippet shows in every language, and 99.8% of the download is one GIF. All are small fixes that need no code.

### Cited Findings

**Bugs (fix first)**
- The `source` snippet inserts `souce=` instead of `source=`, so the inserted line is wrong — [snippets.code-snippets](https://github.com/CoderEgloo/optifine-snippets/blob/HEAD/snippets/snippets.code-snippets)
- The `format` snippet has prefix `format.` but inserts `format=`. Simulated: typing `format=` never offers it — same file; matching logic in [snippetCompletionProvider.ts](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/snippets/browser/snippetCompletionProvider.ts)
- `blur` offers one shared choice list `1-64,1-3,1-3` for three different keys. It shows ranges as if they were values, and `1-3` twice. Picking one inserts literal `blur1=1-64` — tested on [snippets.code-snippets](https://github.com/CoderEgloo/optifine-snippets/blob/HEAD/snippets/snippets.code-snippets)
- `blocks=` inserts the prose `blocks + optional properties` as the value; `matchTiles=` inserts `tile list`. If the user tabs past them, invalid values stay in the file — same file
- Text errors: "panaroma", "varinace", "mamgma"; descriptions say `color.properties` and `colormap.properties` generically — same file

**No language targeting**
- `contributes.snippets` has no `language`, and 0 of 43 entries have `scope`. VS Code treats a snippet with no scopes as "always accept", for every language — [package.json](https://github.com/CoderEgloo/optifine-snippets/blob/HEAD/package.json); [snippetsFile.ts `_scopeSelect`](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/snippets/browser/snippetsFile.ts); the docs say the same: with no `scope`, the snippet "is available in **all** languages" — [Snippets docs](https://code.visualstudio.com/docs/editing/userdefinedsnippets)
- Effect: prefixes such as `color=`, `text.`, `name.`, `source=` can be suggested in Python, JavaScript, Markdown and so on.

**Metadata and text**
- 6 of 43 descriptions are empty: `Emissive.properties`, `skins.`, `method`, `cap`, `fade`, `useGlint`. VS Code falls back to the snippet name — [snippetCompletionProvider.ts](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/snippets/browser/snippetCompletionProvider.ts)
- The file has a trailing comma after the last entry, so it is not strict JSON (tested: `JSON.parse` fails at line 388). VS Code still loads it: the official snippets schema sets `allowTrailingCommas: true` — [snippets.contribution.ts](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/snippets/browser/snippets.contribution.ts). Cosmetic for users, but it breaks ordinary JSON tools in CI.
- Version is `0.0.1` in package.json, but CHANGELOG lists `[1.0]`, with no date — [CHANGELOG.md](https://github.com/CoderEgloo/optifine-snippets/blob/HEAD/CHANGELOG.md)
- No `keywords`, `license`, `bugs`, `homepage` or `galleryBanner`. Keywords become Marketplace tags (max 30), and name/description text is used for search — [Extension Manifest](https://code.visualstudio.com/api/references/extension-manifest)
- The icon is 128x128, which meets the minimum; 256x256 is advised for high-density screens — [Extension Manifest](https://code.visualstudio.com/api/references/extension-manifest)
- LICENSE.txt is MIT wording, slightly customised (it defines the software as “Optifine Snippets”), but package.json declares no `license` — [LICENSE.txt](https://github.com/CoderEgloo/optifine-snippets/blob/HEAD/LICENSE.txt)
- README says it covers "all Optifine .properties files" (43 snippets do not), has a heading "Desc", alt text "alt text", and lists `map.block` and `collar.color`, which are not real prefixes (`map.` and `collar.` are) — [README.md](https://github.com/CoderEgloo/optifine-snippets/blob/HEAD/README.md)
- Four `layer.*` snippets are labelled "(shaderpack)" in the file itself, so they are out of the chosen resource-pack scope — [snippets.code-snippets](https://github.com/CoderEgloo/optifine-snippets/blob/HEAD/snippets/snippets.code-snippets)
- The `pack.mcmeta` snippet only writes `pack_format` + `description`. The SchemaStore schema for the file now also accepts `min_format`/`max_format`, says `pack_format` is optional only when formats at or below resource-pack 65 are not supported, and marks `supported_formats` deprecated — [minecraft-pack-mcmeta.json](https://www.schemastore.org/minecraft-pack-mcmeta.json)

**Packaging**
- `gif.gif` is 7,062,227 bytes; the committed `.vsix` is 7,035,422 bytes. The actual snippets are 7.5 KB — [repo](https://github.com/CoderEgloo/optifine-snippets)
- Tested with vsce 4.1.1: packaging today gives a 6.71 MB file and a "large file" warning. Adding `gif.gif` to `.vscodeignore` gives **14.32 KB**.
- The README image still works without bundling: vsce rewrites relative links to the GitHub repo (tested output: `https://github.com/CoderEgloo/optifine-snippets/raw/HEAD/gif.gif`), as documented — [Publishing Extensions](https://code.visualstudio.com/api/working-with-extensions/publishing-extension). The GIF must stay in the public repo.
- The built `.vsix` is committed to git, and there is no `.gitignore`. vsce does not include it in new packages (tested), but it adds 7 MB to every clone. It is identical in snippets to the source tree.
- `.vscodeignore` has only 4 lines. New folders such as `research_notes/`, `reports/`, `.github/`, tests and `src/` would be shipped unless added — [.vscodeignore](https://github.com/CoderEgloo/optifine-snippets/blob/HEAD/.vscodeignore)
- `vsc-extension-quickstart.md` is an unmodified generator leftover. It is excluded from the package; safe to delete — [file](https://github.com/CoderEgloo/optifine-snippets/blob/HEAD/vsc-extension-quickstart.md)
- `.vscode/launch.json` is fine: a standard "press F5 to try the extension" setup — [launch.json](https://github.com/CoderEgloo/optifine-snippets/blob/HEAD/.vscode/launch.json)
- Repo history is two commits, both on 30 August 2023 — [commits](https://github.com/CoderEgloo/optifine-snippets/commits)

### Inferences
- Suggested `.vscodeignore` (gif and vsix lines tested; the rest are additions):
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
test/**
src/**
node_modules/**
vsc-extension-quickstart.md
```
- Re-recording the GIF as a short, small one (or a PNG) would also make the Marketplace page load faster.
- Removing the `.vsix` and GIF from the latest commit does not shrink old git history; that needs a history rewrite, which is optional.
- Next version: `0.1.0` or `1.0.0`; pick one and make the changelog match.

### Gaps
- Whether the extension is currently listed on the Marketplace, with what install count, is unconfirmed. The site was unreachable and searches for the name and publisher returned no listing.
- Correctness of key names and value lists against OptiFine docs belongs to other notes.

## 2. Snippet mechanics: what does VS Code support?

### Takeaway
A `.code-snippets` file without `language` is valid; targeting then comes from `scope` or, since 1.109, from `include`/`exclude` file patterns. Path-based `include` is the best fit here because more than one extension claims `.properties` files.

### Cited Findings

**`language` vs `scope`**
- `language` may be omitted only if the path ends in `.code-snippets`; otherwise VS Code logs an error — [snippetsService.ts](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/snippets/browser/snippetsService.ts). The 1.20 release notes tell extension authors to do exactly this — [v1.20](https://code.visualstudio.com/updates/v1_20)
- If `language` IS given, it wins: `defaultScopes` replaces any per-snippet `scope` — [snippetsFile.ts](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/snippets/browser/snippetsFile.ts). So use one or the other.

**Which language is a `.properties` file?**
- Built in: id `properties` (label "Properties"), which also covers `.conf`, `.cfg`, `.gitconfig`, `.editorconfig` and others. Highlighting reuses the INI grammar — [ini/package.json](https://github.com/microsoft/vscode/blob/main/extensions/ini/package.json); [identifiers](https://code.visualstudio.com/docs/languages/identifiers)
- Red Hat's Java extension also claims `.properties`, as `java-properties` — [vscode-java package.json](https://github.com/redhat-developer/vscode-java/blob/main/package.json)
- The competitor MCRH claims every `.properties` file as `mcrh-optifine` — [MCRH package.json](https://github.com/Little100/minecraft-resourcepack-helper/blob/HEAD/package.json)
- Therefore `scope: "properties"` alone would make snippets disappear for people with those installed (inference from the matching rules in section 3).

**File patterns (`include` / `exclude`)**
- Added in **VS Code 1.109**. A pattern containing `/` is matched against the full path; otherwise against the file name. `exclude` wins over `include` — [v1.109](https://code.visualstudio.com/updates/v1_109); [docs](https://code.visualstudio.com/docs/editing/userdefinedsnippets)
- Confirmed by comparing tagged source: absent in 1.108.0, present in 1.109.0 — [1.108.0](https://github.com/microsoft/vscode/blob/1.108.0/src/vs/workbench/contrib/snippets/browser/snippetsFile.ts), [1.109.0](https://github.com/microsoft/vscode/blob/1.109.0/src/vs/workbench/contrib/snippets/browser/snippetsFile.ts)
- The same loader and filter handle extension snippets, not only user ones — [snippetsService.ts line 335](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/snippets/browser/snippetsService.ts)
- The 1.108 loader has no code reading these keys, so older versions would simply show the snippet unfiltered (inference). The current manifest allows `^1.81.0`; set `^1.109.0` to guarantee filtering.

**Other features**

| Feature | Supported? | Since | Evidence |
|---|---|---|---|
| Several prefixes: `"prefix": ["a","b"]` | Yes | 1.28 | [v1.28](https://code.visualstudio.com/updates/v1_28) |
| `isFileTemplate` (whole-file snippet) | Yes, through the "Fill File with Snippet" command | In source from 1.70.0, absent in 1.69.0 | [1.70.0 source](https://github.com/microsoft/vscode/blob/1.70.0/src/vs/workbench/contrib/snippets/browser/snippetsFile.ts); [docs](https://code.visualstudio.com/docs/editing/userdefinedsnippets) |
| Choice inside a placeholder: `${1:pre ${2\|a,b\|}}` | Yes | n/a | Tested; [grammar](https://code.visualstudio.com/docs/editing/userdefinedsnippets) |
| Placeholder inside a choice: `${1\|a ${2:n},b\|}` | No, inserted as literal text | n/a | Tested; grammar allows only text in choices |
| Choice on the final stop `${0\|a,b\|}` | No, printed literally | n/a | Tested |
| Escaping `,` and `\|` in choices | Yes: `\\,` and `\\\|` in JSON | Present in 1.81 source | Tested; [1.81.0 parser](https://github.com/microsoft/vscode/blob/1.81.0/src/vs/editor/contrib/snippet/browser/snippetParser.ts) |
| Space after comma in a choice | Kept as part of the value | n/a | Tested: `a, b` gives ` b` |
| `$TM_FILENAME_BASE` etc. | Yes | n/a | [docs](https://code.visualstudio.com/docs/editing/userdefinedsnippets) |

- "Fill File with Snippet" replaces the whole document and sets the file's language to the snippet's scope. With two scopes the snippet is listed twice — [fileTemplateSnippets.ts](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/snippets/browser/commands/fileTemplateSnippets.ts)

**Prefixes containing `.` and `=`**
- By default `.` and `=` are word separators — [wordHelper.ts](https://github.com/microsoft/vscode/blob/main/src/vs/editor/common/core/wordHelper.ts). The snippet provider compensates: it looks backward for text matching the prefix and replaces that range — [snippetCompletionProvider.ts](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/snippets/browser/snippetCompletionProvider.ts)
- Simulated (`|` is the cursor; "insert" is VS Code's default accept mode — [editorOptions.ts](https://github.com/microsoft/vscode/blob/main/src/vs/editor/common/config/editorOptions.ts)):

| Typed | Result in default "insert" mode | OK? |
|---|---|---|
| `weath\|` or `weather.\|` | `weather.N=clear` | Yes |
| `meth\|` or `method=\|` | `method=average` | Yes |
| `weather.1\|` | not offered | Harmless |
| `meth\|od=` | `method=averageod=` | **Duplicated** |
| `method\|=vertical` | `method=average=vertical` | **Duplicated** |
| `weather\|.1=rain` | `weather.N=clear.1=rain` | **Duplicated** |

- So: safe when typing a new line, unsafe when re-triggering inside an existing key. This is ordinary VS Code behaviour, not specific to this extension.
- Suggestions open automatically only while on a word that is not a number. Right after a bare `.` or `=` they do not newly open; Ctrl+Space is needed if the list was closed — [suggestModel.ts `shouldAutoTrigger`](https://github.com/microsoft/vscode/blob/main/src/vs/editor/contrib/suggest/browser/suggestModel.ts)

**JSON-type files**
- Snippets work in any registered language, JSON included. Built-in VS Code does not map `.mcmeta`, `.jem` or `.jpm` to JSON — [json/package.json](https://github.com/microsoft/vscode/blob/main/extensions/json/package.json). They open as plain text, unless an extension maps them.
- Competing mappings for `.mcmeta`: Spyglass uses its own language id `mcmeta` — [Spyglass](https://github.com/SpyglassMC/Spyglass/blob/main/packages/vscode-extension/package.json); stone926's helper maps it to `json` — [package.json](https://github.com/stone926/minecraft-resourcepack-helper/blob/main/package.json). Use `include: "pack.mcmeta"` rather than `scope: "json"`.

### Inferences
- Best targeting: no `language`, no `scope`, only `include`. It works whichever extension owns `.properties`. Cost: snippets do not appear in unsaved "Untitled" files or files outside an `optifine` folder. A fallback is `scope: "properties,java-properties"` for users on older versions.
- Prefix style: use the bare key first, e.g. `["weather", "ctm-weather"]`. Dropping the trailing `.`/`=` makes the list easier to read; the duplication risk on existing lines is the same either way.
- Replace fake default values with empty stops and put guidance in the description.

### Gaps
- Actual popup behaviour was not observed in a running VS Code.
- Default `include` matching on Windows paths was not tested.

## 3. What do the declarative (no-code) contributions allow, and where do they conflict?

### Takeaway
Languages, grammars and JSON schemas can be added purely with JSON files. JSON schemas for `.jem`/`.jpm`/`.mcmeta` give the most benefit; a whole new `optifine-properties` language gives colours but takes the files away from whatever already handles them.

### Cited Findings
- **`contributes.languages`** can define a new language or enrich an existing one. It links files by `extensions`, `filenames`, `filenamePatterns` (glob), `firstLine`, and can add an icon and a `language-configuration.json` — [Contribution Points](https://code.visualstudio.com/api/references/contribution-points#contributes.languages)
- **`filenamePatterns`** match the full path if the pattern contains `/`; otherwise the file name — [languagesAssociations.ts](https://github.com/microsoft/vscode/blob/main/src/vs/editor/common/services/languagesAssociations.ts)
- **`resourcePath` is not a language or snippet contribution.** It is a `when`-clause key used for menus, commands and shortcuts — [When clause contexts](https://code.visualstudio.com/api/references/when-clause-contexts)
- **Priority when several languages claim a file:** user's `files.associations` setting, then exact file name, then longest matching pattern, then longest extension. On a tie the last registered wins — [languagesAssociations.ts](https://github.com/microsoft/vscode/blob/main/src/vs/editor/common/services/languagesAssociations.ts)
- **`contributes.grammars`** adds TextMate colouring for a language — [Contribution Points](https://code.visualstudio.com/api/references/contribution-points#contributes.grammars). An *injection grammar* (`injectTo`) can add rules to an existing grammar without a new language — [Syntax Highlight Guide](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide#injection-grammars)
- The built-in INI grammar already colours `#` and `;` comments, keys before `=`, sections and quoted strings. It has no rules for numbers, booleans, ranges or unquoted values — [ini.tmLanguage.json](https://github.com/microsoft/vscode/blob/main/extensions/ini/syntaxes/ini.tmLanguage.json)
- **`contributes.jsonValidation`** links a file pattern (string or array; `!` excludes) to a schema: a URL or a `./` file inside the extension — [Contribution Points](https://code.visualstudio.com/api/references/contribution-points#contributes.jsonValidation); [source](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/api/common/jsonValidationExtensionPoint.ts)
- Schema checking runs only on languages the JSON feature handles (`json`, `jsonc`, `snippets`, or ids declared via `jsonLanguageParticipants`) — [languageParticipants.ts](https://github.com/microsoft/vscode/blob/main/extensions/json-language-features/client/src/languageParticipants.ts). So `.jem`/`.jpm`/`.mcmeta` must first be mapped to `json`.
- JSON schemas cannot validate `.properties` files (follows from the point above).
- SchemaStore already offers schemas for `pack.mcmeta` and `**/assets/*/textures/**/*.png.mcmeta`. Its Minecraft entries contain nothing for OptiFine, `.jem` or `.jpm` — [catalog.json](https://github.com/SchemaStore/schemastore/blob/master/src/api/json/catalog.json)

### Inferences
**Conflict if a new `optifine-properties` language is added**
- With a path pattern such as `**/optifine/**/*.properties`, it beats all three `.properties` *extension* claims (built-in, Java, MCRH), because patterns outrank extensions. Files elsewhere are untouched. MCRH's exact *file names* (`color.properties`, `emissive.properties`, ...) would still beat the pattern.
- For the captured files: snippets and settings scoped to `properties` (including `"[properties]"` settings) stop applying, and the language label changes. VS Code gives a file one language at a time.
- You must supply your own comment and bracket rules, because nothing is inherited. The built-in ones are short — [properties.language-configuration.json](https://github.com/microsoft/vscode/blob/main/extensions/ini/properties.language-configuration.json)
- Never claim the bare `.properties` extension: that would affect every Java project the user opens.
- An injection grammar into `source.ini` avoids the takeover but would colour every INI, `.gitconfig` and `.editorconfig` file, so its rules must be narrow. It also misses Red Hat's grammar, which uses `source.java-properties` — [vscode-java](https://github.com/redhat-developer/vscode-java/blob/main/package.json)

### Gaps
- How clashes between two extensions that both provide schemas for `pack.mcmeta` appear to users was not tested. Leaving `pack.mcmeta` to SchemaStore avoids the question.

## 4. Options A, B and C

### Takeaway
A is a cheap must-do. B adds real value for CEM model files at modest cost. C is the only level that can understand `.properties` files (errors, hover help, colour picker), but it turns the project into a program to maintain, and two active competitors already work there.

### Cited Findings
- TextMate snippets/grammars/language configuration are "declarative" features; completions, hovers, diagnostics and colour pickers need code through the `vscode.languages.*` API — [Language Extensions Overview](https://code.visualstudio.com/api/language-extensions/overview); [Programmatic Language Features](https://code.visualstudio.com/api/language-extensions/programmatic-language-features)
- A colour provider implements `provideDocumentColors` and `provideColorPresentations`, registered with `registerColorProvider`. No separate language server is required ("Direct Implementation") — [Programmatic Language Features](https://code.visualstudio.com/api/language-extensions/programmatic-language-features)
- Activation: since 1.74, languages the extension itself contributes need no `onLanguage` entry; for a built-in language you list it yourself — [Activation Events](https://code.visualstudio.com/api/references/activation-events)
- Code extensions should be bundled, for example with esbuild; only bundled ones run in vscode.dev — [Bundling Extensions](https://code.visualstudio.com/api/working-with-extensions/bundling-extension)

### Inferences

**Comparison (effort figures are my estimates for a hobby maintainer, not sourced)**

| | A. Snippets only | B. A + declarative extras | C. B + TypeScript |
|---|---|---|---|
| In plain words | A box of text templates | Templates, colouring, and an automatic form-checker for JSON files | A small program that reads your file and helps as you type |
| User gets | Fast typing, pick-lists, whole-file starters | Coloured values, red squiggles and suggestions in `.jem`/`.jpm`, `#` comment toggling | Suggestions for the exact file type, explanations on hover, typo warnings, colour squares for hex values |
| Cannot do | Spot mistakes; know what is already in the file | Check `.properties` content; show docs or colour squares there | Little; limited by time |
| Skills | Editing JSON | JSON, regular expressions, JSON Schema | TypeScript, Node.js, tests |
| First effort | About 1-2 days | About 3-7 more days | About 2-4+ weeks |
| Upkeep | Update value lists per game version | Same, plus schemas | Same, plus dependency updates, bug reports, VS Code API changes |
| Risk | Very low | Low; language takeover (section 3) | Medium; wrong warnings annoy users |

**Option A: package.json**
```json
{
  "name": "optifine-snippets",
  "displayName": "OptiFine Snippets",
  "description": "Snippets for OptiFine resource packs: CTM, CIT, random entities, custom colors, emissive textures and pack.mcmeta",
  "version": "0.1.0",
  "publisher": "Egloo",
  "license": "MIT",
  "icon": "logo.png",
  "repository": { "type": "git", "url": "https://github.com/CoderEgloo/optifine-snippets" },
  "bugs": { "url": "https://github.com/CoderEgloo/optifine-snippets/issues" },
  "engines": { "vscode": "^1.109.0" },
  "categories": ["Snippets"],
  "keywords": ["optifine", "minecraft", "resource pack", "ctm", "cit", "cem", "properties", "connected textures"],
  "contributes": {
    "snippets": [
      { "path": "./snippets/ctm.code-snippets" },
      { "path": "./snippets/cit.code-snippets" },
      { "path": "./snippets/colors.code-snippets" },
      { "path": "./snippets/pack.code-snippets" }
    ]
  }
}
```
Snippet entry with file targeting, two prefixes and a clean choice list:
```json
"Random entity: weather": {
  "prefix": ["weather", "entity-weather"],
  "include": ["**/optifine/random/**/*.properties", "**/optifine/mob/**/*.properties"],
  "body": ["weather.${1:1}=${2|clear,rain,thunder|}"],
  "description": "Use this rule only in the given weather"
}
```
(Folder names must be checked against the OptiFine notes.) Whole-file starter:
```json
"CTM file": {
  "isFileTemplate": true,
  "prefix": "ctm-file",
  "include": "**/optifine/ctm/**/*.properties",
  "body": ["matchTiles=${1:$TM_FILENAME_BASE}", "method=${2|ctm,horizontal,vertical,random,repeat,fixed|}", "tiles=${3:0-46}", "$0"],
  "description": "Starter connected-textures file"
}
```

**Option B: added under `contributes`**
```json
"languages": [
  { "id": "json", "extensions": [".jem", ".jpm"] },
  {
    "id": "optifine-properties",
    "aliases": ["OptiFine Properties"],
    "filenamePatterns": ["**/optifine/**/*.properties"],
    "configuration": "./language-configuration.json"
  }
],
"grammars": [
  { "language": "optifine-properties", "scopeName": "source.optifine-properties", "path": "./syntaxes/optifine-properties.tmLanguage.json" }
],
"jsonValidation": [
  { "fileMatch": ["*.jem"], "url": "./schemas/jem.schema.json" },
  { "fileMatch": ["*.jpm"], "url": "./schemas/jpm.schema.json" }
]
```
`language-configuration.json` minimum: `{ "comments": { "lineComment": "#" } }`
- Do B in two steps: B1 = JSON mapping + `.jem`/`.jpm` schemas (new value, no takeover); B2 = custom language + grammar (mostly cosmetic, causes the takeover).
- If B2 is adopted, `include` patterns keep the snippets working under the new language id; `scope: "properties"` would not.
- Omit `.mcmeta` mapping, or accept that it overlaps with Spyglass and stone926.

**Option C: added on top**
```json
"main": "./dist/extension.js",
"browser": "./dist/extension.js",
"activationEvents": ["onLanguage:properties", "onLanguage:java-properties"],
"scripts": {
  "build": "esbuild src/extension.ts --bundle --external:vscode --format=cjs --outfile=dist/extension.js",
  "vscode:prepublish": "npm run build -- --minify",
  "test": "vscode-test"
}
```
- C does not need its own language. A document selector can use a path alone, which avoids the takeover:
```ts
const files: vscode.DocumentSelector = { pattern: '**/optifine/**/*.properties' };
vscode.languages.registerCompletionItemProvider(files, provider, '.', '=');
vscode.languages.registerHoverProvider(files, hoverProvider);
vscode.languages.registerColorProvider(files, colorProvider);
const problems = vscode.languages.createDiagnosticCollection('optifine');
```
- C also fixes two snippet limits: suggestions can open after `.` or `=` (trigger characters), and code can set the exact range to replace, which removes the duplicated text from section 2.
- Good order inside C: (1) colour squares for hex values, small and very visible; (2) hover docs; (3) context-aware completion; (4) diagnostics last, as warnings only, with an off switch.
- Keep one data file (key, file type, allowed values, description, old names) and generate snippets, hovers and README tables from it. This is worth doing even at level A and makes moving to C cheap.
- A language server is unnecessary at this size; it helps mainly when supporting several editors.

**Recommendation**
- Do A now. Then B1, which fills a gap no competitor was found to cover. Then a small slice of C (colour squares + hover). Skip B2 unless users ask for colouring.

### Gaps
- Code fragments above were written from the docs and source but not run in VS Code. The browser build in particular is untested.
- The `optifine/ctm`, `random`, `mob` paths and value lists in the examples are illustrative and need checking against the OptiFine notes.

## 5. Competing extensions and the remaining gap

### Takeaway
There is now real competition: MCRH (November 2026) has OptiFine `.properties` completion, hover and warnings, and stone926's helper (August 2026) has CIT path support. No extension was found that offers CEM (`.jem`/`.jpm`) schemas, or a light, English-first, resource-pack-only OptiFine snippet set.

### Cited Findings

| Extension | Covers | OptiFine resource-pack support | Freshness |
|---|---|---|---|
| [MCRH](https://marketplace.visualstudio.com/items?itemName=100-mcrh.mcrh) ([source](https://github.com/Little100/minecraft-resourcepack-helper)), GPL-3.0 | Large workbench: pixel art, 3D preview, CTM tools, pack diagnosis | Completion, hover and diagnostics for `.properties`; own grammar; **no snippets** contributed | v1.0.0-beta1, last commit 22 Nov 2026 |
| [Minecraft Resourcepack Helper, stone926](https://marketplace.visualstudio.com/items?itemName=stone926.minecraft-resourcepack-helper) ([source](https://github.com/stone926/minecraft-resourcepack-helper)), Unlicense | Vanilla JSON: go-to-definition, schemas, model preview | CIT only: `texture`/`model` path completion, missing-file warnings, preview; framed around CIT Resewn | v2.3.5, 16 Aug 2026; needs VS Code 1.125+ |
| [Minecraft Assets Helper, hans000](https://marketplace.visualstudio.com/items?itemName=hans000.minecraft-assets-helper) ([source](https://github.com/hans000/minecraft-assets-helper)) | Vanilla JSON schemas and completion | None seen in manifest or README | Last commit Jan 2023 |
| [Minecraft JSON Schemas, Levertion](https://marketplace.visualstudio.com/items?itemName=Levertion.mcjson) | Data pack and `pack.mcmeta` schemas | None seen | Listing says 1.13; about 83,000 installs, updated about 3,000 days ago (search excerpt) |
| [mcmeta, xTeal](https://marketplace.visualstudio.com/items?itemName=xTeal.mcmeta) | Opens `.mcmeta` as JSON | None | About 32,900 installs (search excerpt) |
| [Spyglass](https://github.com/SpyglassMC/Spyglass) | Data pack language tools | None seen in language list | Last commit 27 Dec 2026 |
| [Optifine Shader](https://marketplace.visualstudio.com/items?itemName=NRTnarathip.optifine-shader), [Shaders DevTools](https://marketplace.visualstudio.com/items?itemName=HyperCol.minecraft-shaders-devtools), [Minecraft GLSL Shaders](https://marketplace.visualstudio.com/items?itemName=strum355.vscode-mc-shader) | Shader packs | Out of scope | About 5,400 and 2,800 installs for the first two (search excerpt); [mcshader-lsp](https://github.com/Strum355/mcshader-lsp) last commit Feb 2023 |

- MCRH detail: its schema has 14 file types, but some are thin. "random-entities" lists only `textures`, `weights`, `biomes`, `heights`; "color" is generic `color.*` entries — [schema.ts](https://github.com/Little100/minecraft-resourcepack-helper/blob/HEAD/src/core/optifine/schema.ts). This repo already has snippets for `professions.`, `colors.`, `baby.`, `health.`, `moonPhase.`, `weather.`, `potion.`, `map.`, `egg.` and more, which that schema does not list by name.
- MCRH inserts plain default text with no tab stops, and its README is in Chinese (interface in Chinese and English) — [optifineCompletion.ts](https://github.com/Little100/minecraft-resourcepack-helper/blob/HEAD/src/ui/optifineCompletion.ts); [README](https://github.com/Little100/minecraft-resourcepack-helper)

### Inferences
- The gap: accurate and complete coverage of the OptiFine docs, in English, small, with old key names noted; plus CEM JSON schemas.
- "Works alongside" is a good position: snippets that use `include` keep working when MCRH or stone926 is installed.
- MCRH is GPL-3.0: do not copy its code or data into this MIT project. Work from the OptiFine docs instead.
- Installs of the simplest tools (a `.mcmeta` file association alone: about 32,900) suggest small helpers do find users.

### Gaps
- Could not open the Marketplace or Open VSX. There may be other extensions, and install counts and dates from search excerpts may be stale. MCRH install count unknown. **Nothing is known about Open VSX coverage.**
- "No CEM competitor" means none found in about six searches plus the manifests above, not proof of absence.

## 6. Automated checks and publishing

### Takeaway
One small script plus `vsce package` in GitHub Actions covers level A. Note one deadline: global access tokens, the usual way to publish, are retired on 27 January 2027.

### Cited Findings
- Global Personal Access Tokens in Azure DevOps are **retired on 27 January 2027**. Microsoft recommends Trusted Publishing from GitHub Actions: no stored secret, `vsce publish --oidc`, vsce 4.0.0+ and Node.js 22+ — [Publishing Extensions](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)
- The older CI page still shows the `VSCE_PAT` secret method — [Continuous Integration](https://code.visualstudio.com/api/working-with-extensions/continuous-integration). Prefer the publishing page.
- Tests that launch VS Code on Linux CI need `xvfb-run` — [Continuous Integration](https://code.visualstudio.com/api/working-with-extensions/continuous-integration)
- Current npm versions (28 Dec 2026): [`@vscode/vsce`](https://www.npmjs.com/package/@vscode/vsce) 4.1.1, [`ovsx`](https://www.npmjs.com/package/ovsx) 1.5.0 (publishes to Open VSX), [`@vscode/test-electron`](https://www.npmjs.com/package/@vscode/test-electron) 4.0.0, [`@vscode/test-cli`](https://www.npmjs.com/package/@vscode/test-cli) 0.0.16, [`vscode-tmgrammar-test`](https://www.npmjs.com/package/vscode-tmgrammar-test) 0.1.3 (last registry change Feb 2024), [`vscode-textmate`](https://www.npmjs.com/package/vscode-textmate) 9.4.1

### Inferences

| Check | Level | What it catches |
|---|---|---|
| Strict JSON parse of snippet files | A | Trailing commas, broken syntax |
| Snippet lint script (about 60 lines of Node) | A | Empty descriptions, missing `include`, duplicate prefixes, duplicate or space-padded choices. "Key typed in the prefix must equal the key inserted" would have caught both `souce=` and `format.` |
| Parse bodies with the real snippet parser (worked here via bundled `monaco-editor`) | A | Choices that print literally |
| Compare keys and values with a checked-in reference file built from OptiFine docs | A | Outdated or misspelled keys. Refresh by hand or on a monthly job that opens an issue; do not fail normal builds on a website change |
| Version equals top changelog entry | A | 0.0.1 vs 1.0 mismatch |
| `vsce package` + size limit (for example 200 KB) | A | Shipping the 7 MB GIF again |
| Validate sample `.jem`/`.jpm` files with a schema library (e.g. Ajv) | B | Schema errors |
| Grammar snapshot tests | B2 | Colouring regressions |
| Unit tests of parser and diagnostics without VS Code; a few `@vscode/test-cli` tests in a real one | C | Logic and API errors |

Starter workflow, level A (`scripts/check-snippets.mjs` has to be written; `package-lock.json` must exist for `npm ci`):
```yaml
name: CI
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with: { node-version: 22 }
      - run: npm ci
      - run: node scripts/check-snippets.mjs
      - run: npx vsce package --out optifine-snippets.vsix
      - run: test $(stat -c%s optifine-snippets.vsix) -lt 200000
      - uses: actions/upload-artifact@v4
        with: { name: vsix, path: optifine-snippets.vsix }
```
- Attach the `.vsix` to a GitHub Release instead of committing it.
- `@vscode/test-electron` is overkill for level A.

### Gaps
- Workflow file not executed.
- Open VSX publishing steps were not checked (site unreachable).
