# Phase 1.1 · Portuguese Naruto Online client

**Start with `entry.swf` and `resource.cfg`.** The acquisition contains a Flash/ActionScript 3 client distributed across 289 build directories. The manifest selects files from all 289. Reading only the highest build would omit most of the client.

## How to find a file

The source is the separate Git repository at `/home/syl/Projects/actual_projects/naruto-online/original-game`, commit `8df5eb2a4b643778dcc6f229f27d4153d05dbced` (2026-12-04). Its one commit gives no earlier client revisions to compare. This was an offline, read-only inspection of Git-tracked payloads. Acquisition JSON was excluded from the findings.

Paths below are relative to `client/assets/PT_NarutoAlpha<version>Build<number>/`. Each loose path occurs under exactly one build. From the source repository, substitute any path in this lookup.

```sh
git ls-files -- 'client/assets/*/flash/core/LoginConfig.xml'
```

Git lists **57,428 payload files** (7,763,398,073 bytes). Build `6.00Build300` holds 46,900. Both root files are in `PT_NarutoAlpha9.39Build301/`. XML line numbers below refer to inflated text. Observations are static. Runtime interpretations and open questions are identified separately.

| Logical location | Files | Verified contents and useful starting points |
|---|---:|---|
| `entry.swf`, `resource.cfg` | 2 | Executable movie and versioned resource index |
| `flash/` | 877 | Core libraries, feature plugins, UI movies, dependency XML and two packages. Start in `core/`, `login/`, `server/` and `startup/`. |
| `config/` | 2,375 | Tables, translations and three packages. `newplot/10001.xml` places actors on a map. `role/npc/` contains NPC XML. `rumorPlot/` includes conditions and triggers. |
| `assets/` | 54,174 | Maps and layers in `scene/`, story images in `rumorPlot/plotimg/`, icons in `bag/`, character art in `user/`, effects and roles in `battle/`, audio in `sound/`. |

## What identifies the executable

- **Entry candidate.** `entry.swf` starts with `CWS 11` (hex, SWF version 17). Zlib expansion gives a 94,855-byte movie including its header. The AS3 flag, DoABC tag 82 and SymbolClass tag 76 mapping ID 0 to `entry` identify executable AVM2 code. ABC strings include `ExternalInterface`, `parameters`, `FileAssetManager`, `resource.cfg`, `getArchiveUrl` and `flash/core/LoginConfig.xml`. The sole HTML, `assets/scene/战斗场景.html`, embeds the adjacent scene SWF.
- **Library configuration.** Loose `flash/core/LoginConfig.xml` lines 20–31 name `flash/core/PluginConfig.xml`, `config/i18n/TranslatedKeyCFG.cfg` and four ordered libraries under `flash/core/` — `naruto.core.swf`, `naruto.include.swf`, `naruto.ui.swf`, `naruto.exui.swf`. The file also contains development links and a local-resource flag. Their runtime use is unknown.
- **Plugin configuration.** `flash/core/PluginConfig.xml` lines 4–11 group server and sound under `autorun`, login and startup under `startup`. All 93 distinct `plugin/def` paths and their 93 direct `logic/link` URLs resolve. `flash/startup/StartupConfig.xml` lists dependencies and links `StartupPlugin.swf` at line 22. These declarations suggest an initialization sequence. Execution order remains unverified.
- **Toolchain and protocol clues.** `flash/core/naruto.core/catalog.xml` names SWC 1.2, Flex 4.6.0 build 23201, `library.swf` and `com.netease.protobuf:Message` (line 1937). In `flash/archives/item2.pkg`, the ABC strings of `flash/server/NarutoServer.swf` include `NarutoSocket` and `com.netease.protobuf`. Those of `flash/login/LoginPlugin.swf` include `serverProto.clientLogin`, `ProtoLoginRequest` and `ProtoLoginResponse`. This suggests socket messaging with Protobuf. No standalone `.proto`, AS3 source tree, player or game launcher was identified. The required host, player version and message layouts remain unknown.

## Resource resolution and conflicts

**Manifest.** `resource.cfg` is LZMA-Alone (`5d 00 00 10 00` prefix). Its 3,496,726 inflated bytes begin with a big-endian length of 3,491,107 and an AMF3 Dictionary (marker `11` hex). A `01` byte and another big-endian length precede 5,610 bytes of `<archives>` XML at offset 3,491,116.

- The dictionary contains `version = PT_NarutoAlpha9.39Build301` and 57,427 `FileAssetInfo` records with `size, belong, tag, ver, url`. Every `tag/url` matches a tracked path under `client/assets/`. Only the manifest itself is outside this mapping.
- **Path coverage does not establish byte identity.** 43,350 recorded sizes differ from disk, including 41,855 JPEG/PNG paths by extension. For `entry.swf`, the index says 392,078 bytes and Git's checkout has 73,521. The cause is unknown. Eleven files are empty, including `assets/rumorPlot/plotimg/213065.jpg` and `214315.jpg`. Their recorded sizes are also zero.
- `config/version.txt` reports `PT_NarutoAlpha8.06_rev12525_2023-11-30(11:04:02)`. Entry metadata gives `2026-6-24`. The plugin list declares `version="2013.10.21"` and `totalFile="61"` despite 93 definitions. Treat these as component-specific clues pending verification.

**Packages.** All five `.pkg` files inflate with zlib. Repeated big-endian 16-bit path length, UTF-8 path, 32-bit payload length and payload consume each stream exactly. All 87 member paths and their order match the manifest XML.

| Package | Comparison with loose files |
|---|---|
| `flash/archives/item1.pkg` | 60 of 61 XML members match inflated loose bytes. Packaged `flash/core/LoginConfig.xml` requests four **.swc** libraries where the loose copy requests **.swf**. No loose `.swc` exists. |
| `flash/archives/item2.pkg` | Nine standard zlib-compressed CWS movies with DoABC, including server, login and startup. All 732 loose `flash/` SWFs instead start `5a 57 53 00 ff ff ff ff`. Version zero and the length field are anomalous. The transformation and code equivalence are unknown. |
| `config/archives/item1.pkg`, `item2.pkg`, `item3.pkg` | 2, 9 and 6 members covering skill/user, battle and mixed data. All match inflated loose bytes after accounting for packaged `config/user/State.xml` versus loose `config/user/state.xml`. |

**Remaining gaps.** Package precedence is unknown. Exact path checks also miss 1 of 277 resource links and 13 of 562 command links in the registered descriptors, including `flash/login/LoginUI.swf` in `flash/login/LoginConfig.xml` line 16. Whether these paths are requested is unresolved.

## Reading the data and media

- **XML.** All 2,785 loose XML files inflate with zlib and decode as UTF-8. Five fail strict XML parsing. For example, `assets/battle/server/NinjaResAction.xml` line 3 uses a numeric element name and `config/rumorPlot/TriggerInfos.xml` line 2 contains repeated hyphens in a comment.
- **Tables and language.** Under `config/`, 176 CFGs and one BIN inflate to `0a 0b 01`, consistent with AMF3 dynamic objects. `skill/SkillCFG.cfg` exposes a typed `SkillCFG` record with `id`, `name` and `cd`. All 177 have XML siblings, 77 under different builds. Equivalence is untested. `i18n/KvDebugCFG.xml` pairs Portuguese `word` with Chinese `word_zh` and an ID. `i18n/TranslatedKeyCFG.xml` includes placeholders and markup.
- **Maps.** `assets/scene/map/10001/_scene_bg.xml` gives tile coordinates and image URLs. The CFG and BIN start directly with AMF3 dictionary data containing `MapBgImgInfo_Class_Alias`. Adjacent `MapInfo.map` begins with two big-endian values of 3000. Its schema remains open.
- **Media.** `assets/sound/soundConfig.xml` links `swf/s265.swf`, whose DefineSound tag contains MP3. Under `assets/battle/effect/`, `GUIJIAOdjd.swf` decompresses as LZMA (ZWS v15) and `DR_Changmen_emenglunhui_chufa.swf` is uncompressed (FWS). Both contain sprites. `assets/loading/19.jpg` is PNG. Of 260 FLV-named files, 218 have FLV headers, 41 have `ftypmp42` and one has RIFF/AVI (`assets/plot/flv/defeatpein/defeatpein.flv`).
- **Other containers.** Both `.mme` files have the 7-Zip signature `37 7a bc af 27 1c`, including `assets/battle/role/left/11001741.mme`. The sole FLA, `assets/scene/战斗场景.fla`, has ZIP headers and a `DOMDocument.xml` name, but Python's ZIP reader rejected its central directory. All 156 `.db` files are named `Thumbs.db` and have compound-file headers.

## Next investigations, in dependency order

1. **Establish launch inputs.** Inspect the entry class for host parameters, version selection and the first configuration reads. Determine which login configuration applies.
2. **Resolve loading.** Follow one library and one packaged plugin through archive selection, path casing and byte handling. Explain the unusual loose headers and what manifest sizes measure before assuming files are damaged.
3. **Validate data and localization.** Compare one XML/CFG pair by ID and trace a translated key to its consumer. Establish which representation wins before expanding extraction.
4. **Locate protocol definitions.** Separate class references from implementations using the packaged plugins and resolved core libraries. Map notification IDs such as `0x30018` in `flash/battle/BattleConfig.xml` line 13 to message classes.
5. **Then map game systems.** Start with ID `21012151`, present in both `config/skill/SkillCFG.xml` and `config/battle/SkillInfos.xml`. For a possible offline command sample, `flash/battle/guideBattleReco.bin` and its identical CFG contain `InitializeBattleCommand`. The action names in `assets/battle/server/SkillAction.xml` alone cannot establish server behavior.
