# Sunken Wastes and the Reef Province

First draft and Forge 1.20.1 prototype, 2026-10-08. Based on main `133c112`.

## Balanced placement and Reef Compass, 2026-10-09

New prototype worlds select placement version 2: 8,192-block cells, 256-block jitter, an ocean center and two-thirds ocean coverage among expanded Cathedral-core probes. Cathedral size and complete outer rings are unchanged. Six native seeds average about 17.6k blocks from their spawn-search hints to a province edge. The older 12,288-block / 75% policy described below is retained for saved version-1 sources, not silently migrated.

Craft the **Reef Compass** with a vanilla Compass, three Amethyst Shards and a Nautilus Shell. Use it to seek the nearest accepted Cathedral within 65,536 blocks; its rotating needle retains that target until retuned. The bounded server search uses biome data without loading distant chunks. This first locator and recipe are part of the Forge 1.20.1 prototype.

## Normal-world preset compatibility and water-finishing budget (0.0.4 draft)

The included vanilla **minecraft:normal** preset JSON wraps Minecraft's Overworld multi-noise source with Tidal Terror's province biome source. Resource-pack selection replaces entire world-preset definitions; it cannot combine two packs defining the same preset. If another mod supplies a competing Overworld/normal preset, one pack wins and the other preset's dimensions or biome source are lost. Custom presets remain untouched. This is a known draft limitation, not a universal composable integration.

First run the preflight collision scanner against mod and datapack folders: **python tools/audit_world_preset_conflicts.py path/to/mods path/to/datapacks**. It exits nonzero if a competing normal-preset resource exists. This is a static modpack check, not a native worldgen compatibility proof. For a collision smoke test, create a disposable datapack that supplies its own valid vanilla normal-world preset with an alternative Overworld source, generate a fresh world with that pack and Tidal Terror, then reverse pack precedence and compare decoded generators. A combined preset must preserve all competing generator and dimension settings and use its biome source as the province wrapper's delegate. Never test generator resource changes on an irreplaceable save. Automated native cross-mod precedence verification remains a release gate.

Forge's reef-water finishing now processes at most **64 horizontal columns per level tick**, stopping between columns after approximately **3 ms** if the time budget is reached. Each unfinished chunk stays marked for completion across saves; a restarted unfinished chunk is rescanned safely. For a burst-load native profile, start with JVM flag **-Dtidalterror.profileWaterFinish=true**, enter a new Sunken Wastes belt, and inspect **REEF_WATER_FINISH_BUDGET** lines for processed columns, outstanding chunks and elapsed nanoseconds alongside server heartbeat/tick timings. A single expensive column may exceed the soft deadline; worst-case populated load measurements remain a promotion gate.

## Current Endless-backed deep preset

Normal worlds on all five supported targets now use the province biome source around a vanilla Overworld delegate. TerraBlender is removed from runtime, build dependencies and publication metadata. The Cathedral keeps its 1,024-block model radius and all outer bands retain their proportional size. Normal worlds use the ordinary terrain height and bedrock at -64; the optional Forge 1.20.1 Endless world type uses the same admission, geometry, gardens and habitat code with a deep floor profile. No legacy TerraBlender world migration is provided.

Only the deep world type is supplied by the conditional Endless pack. The default `minecraft:normal` preset supplies shallow provinces without an addon. Installing Endless does not change that profile; decoding a saved deep world without its supported Endless adapter fails explicitly. Province versions 1 and 2 and their existing deep layouts remain readable. Custom presets and generators are left to their own data packs.

Admission still requires an ocean center and an ocean-dominated full-size Cathedral envelope. It does not guarantee an entirely ocean-only outer footprint: a province can absorb nearby islands/coast within its rings. Native terrain remains delegated outside the footprint. This retains the previously balanced placement and complete ring sizes; this change does not claim coast preservation inside a province.

Both paths use the same Cathedral biome resource, feature graph, spawn tables, `ReefTerrain`, `CoralCathedralFeature.decorate` and `ReefGardenFeature.decorate`. The sparse worker supplies a private block view to those decorators. Canopy-specific spawn restrictions apply only to deep sources; ordinary worlds retain the prior habitat rules. The Reef Compass recipe is available in either world type: normal worlds use native horizontal biome lookup; province worlds use seeded centers. Both searches use the same bounded server worker and saved compass target.

Cathedral retains its 1,024-block nominal radius and existing roughly 100-block giant coral height. All outer horizontal bands retain the proportional enlargement. The deep profile lowers the core toward Y -448, climbs through a rim crest near -256 (with deeper passages), then climbs through the Inner Wastes toward -144 and the Outer Wastes toward ordinary seabed. Dunes and angular warping vary those heights.

One shared depth profile places the seabed, rock and bedrock. Inside the flooded basin, generation replaces the ordinary Y -64 bedrock with water and continues into Endless's sparse sections. Bedrock follows the seabed 12 blocks below it, with a deterministic 4-6-block thickness below Y -64 to connect neighboring steps. The outer sides are solid deepslate below the ordinary floor. Outside accepted provinces, this generator writes nothing: vanilla bedrock and terrain remain intact, and no sparse terrain pages are allocated there.

Configure Endless **before creating the world** with `buildHeight.minBuildHeight` at or below -512; the development fixtures use -1024 and a maximum of 1024. This version generates a bounded foundation down to -512 rather than filling the entire configured height range. The ordinary dense chunk array remains 24 sections. Do not apply this preset as an existing-world migration: saved chunks are loaded without regeneration, and the sparse generation hook runs only when a fresh protochunk becomes a full chunk.

The generic void-fog correction now belongs to Endless. The prototype no longer contains `DeepProvinceFogMixin`: Endless chooses its configured logical floor whenever sparse mode is active, for every biome and in air as well as water. Tidal Terror remains responsible for biome water colors and any future depth-specific atmosphere.

Endless 0.9.3 is an unreleased PR build. Build `:forge-1.20.1:remapJar` in that checkout, then copy `endless-forge-1.20.1-0.9.3.jar` into this project's `.dependencies/endless` directory. Gradle checks its Forge metadata and refuses an older dependency. The jar is neither committed nor bundled; install it and Architectury on both client and server. This version has not been merged or published.

```powershell
# After installing the local Endless 0.9.3 PR jar:
.\gradlew.bat build

# Ordinary development runtime, without Endless:
.\gradlew.bat runClient

# Development runtime offering the additional deep world type:
.\gradlew.bat -PwithEndless runClient

# Isolated native generation, then a separate process loading the saved world:
.\gradlew.bat -PprovincePrototype -PdeepProvinceTests runServer --offline
.\gradlew.bat -PprovincePrototype -PdeepProvinceTests -PdeepReload runServer --offline

# After both checks, open an independent copy for an in-game tour:
.\gradlew.bat -PprovincePrototype -PdeepProvinceExplore runClient --offline
```

The native fixture resets only its named world under `build/deep-province-test` on the first command; `deepReload` preserves that world. It checks deep sediment and bedrock, the dense/sparse water join, ordinary outside bedrock, unchanged dense array sizes, sparse biome and height queries, giant living coral, buried Wastes skeletons, active ticking, and preservation of a player edit after restart. The exploration fixture is excluded from packaged jars and preserves its independent save after first import.

This is a Forge 1.20.1 worldgen prototype. Other loader/version ports still use their existing adapters. The deep extension supplies rock, sediment, water, giant coral and the full legacy reef garden/decorations described below, plus buried dead coral. It does not generate a new ore or cave system. Native noise-generator base-height/column queries used by structure planning still describe vanilla terrain, so structures are disabled in the audit. Structure integration, cave biome preservation and generation performance remain promotion gates. Surface islands/coasts inside an admitted province can be excavated; unchanged ordinary terrain means **outside the province footprint**.

### Legacy Cathedral feature recovery, 2026-10-09

The first deep pass copied giant coral bodies and substituted isolated floor fans for `ReefGardenFeature`. That omitted clustered branching/layered/folded colonies, rounded sandstone outcrops, coral plants, seagrass, sea pickles, the original five-color spatial field and giant crown fans.

The deep worker now calls the same `ReefGardenFeature.decorate` and `CoralCathedralFeature.decorate` used by the legacy native features, in the same order (gardens before giants). Seed rules, density field, three small-colony forms, boulder chance, five colors, support checks, plant mixture and crown-fan rules come directly from the original implementations. Native generation uses a native block view; the deep worker uses a private view of its pending sections, with terrain-only halo reads that never request neighbouring chunks. Writes remain confined to the owning chunk and precede bulk admission. The Cathedral footprint and tall-coral height cap remain unchanged. Sand thickness now also uses the original coordinate rule.

The published 0.0.3 (`133c112`) biome inventory remains the reference: the native feature graph, inherited carver registrations and all spawn tables are retained, not replaced by a short reef-only list. A frozen native inventory regression checks those three fields against the actual loaded biome. The recovery does not invent underground features absent from the original flooded basin: its RAW excavation already filled the interior's former caves with sandstone before decoration, and filtered magma, geodes, kelp and several native aquatic decorators. Deep structure/cave integration remains a separate limitation.

Existing generated pages are preserved, so already saved bare terrain is not retroactively decorated. Review this change in a new world or an independent copy of the newly audited world. Never overwrite the preserved v4 exploration/benchmark saves.

![Recovered legacy Cathedral gardens in the deep preset](assets/deep-cathedral-garden-2026-10-09.png)

Capture uses vanilla rendering, Creative flight and Night Vision. Reproduce the close-up tour after the fresh/reload audits with `./gradlew.bat -PprovincePrototype -PdeepProvinceExplore -PprovinceProfile -PreefGardenReview runClient --offline`. The profile exits after completion; omit `provinceProfile` to keep the review world open. The v5 copy is imported only when absent, preserving previous review saves.

### Fog ownership migration, 2026-10-09

The generic correction is in [Endless PR #24](https://github.com/UpperMoon0/Endless/pull/24), targeting its `master` mainline and kept unmerged. Endless has been bumped from 0.9.2 to 0.9.3. The two older Minecraft versions share one client hook; 26.1.2 has a separate target matching its changed fog API. Floor-policy regressions, all five packaged jars, and Endless tooling passed locally.

## Layout

One seeded province contains every zone. Distance is measured against the same angularly warped boundary, so independently placed biome patches cannot cut holes through the ring.

| Zone | Draft radius from center | Floor and landmarks | Ecology |
| --- | --- | --- | --- |
| Cathedral | 0-1,024 blocks | Existing basin near Y -49; current giant coral and gardens | Existing reef ecosystem; prototype spawns Rays, Veilglows and Crushers in the lower water column |
| Dead Reef Rim | 1,024-1,593 | Broken escarpment rising toward Y 0, with three broad low passages | First Crusher territory; bleached skeleton silhouettes |
| Inner Wastes | 1,593-2,389 | Low sandy shelf near Y -18; open valleys below the rim | Sparse Shardbacks and ordinary fish; stronger environmental warning is a later pass |
| Outer Wastes | 2,389-3,413 | Shelf rising toward Y 18; outermost 569 blocks blend back into native seabed | Mostly empty; sparse Shardbacks and ordinary fish |
| Ocean | Beyond 3,413 | Native delegate biome and terrain | Native ecology |

The original TerraBlender Cathedral has no fixed radius. The recorded native survey in `Reef-Spawn-Balance.md` measured a largest connected patch of approximately 3.3 km� and a maximum span of 3,200 blocks. The new 1,024-block model radius gives approximately 3.3 km� of core area before angular warping. This preserves the scale of a large legacy Cathedral, rather than reproducing its irregular boundary or every old patch size.

All horizontal bands and terrain transition widths use the same factor, 1,024 / 180 (about 5.69), relative to the first prototype. These are model radii, not exact circles: the boundary varies by about 11%. Nominal province diameter is 6,827 blocks, with roughly 2,389 blocks of approach between its outer edge and the Cathedral. Candidate centers occupy a 12,288-block grid with seed-derived offsets up to 1,024 blocks. Even the maximum warped ring stays inside its placement cell; neighboring provinces cannot overlap. Placement frequency remains a tuning question. Coral height, local dune wavelengths, and landmark density retain their existing scale.

The rim is deliberately higher than the Inner Wastes. Swimming toward the Cathedral reveals a wall, a passage, then the basin drop. The three passages currently follow a simple three-fold angular field. A later pass should vary their orientation and widths by seed so every province does not share the same compass alignment.

## Appearance

- Pale sand dunes with long, gently curved ridges. The prototype uses continuous waves, with larger amplitude outside the core. A later terrain pass should introduce broader dunes and erosion channels.
- Smooth sandstone and grey dead coral skeletons. Landmarks reuse the Cathedral's staghorn, chalice and fan geometry at 16-28 blocks high, buried four blocks into the sediment. Their anchor grid is 144 blocks with a 24% occurrence chance, preserving broad empty stretches.
- Muted water `#648f91` and blue-grey water fog `#304f60`, contrasting with the existing turquoise Cathedral. These colors need in-game visual review; biome colors alone do not provide a continuous thermocline.
- No living coral garden or seagrass blanket in the Wastes prototype. Awakening reef pockets near the inner boundary are a planned art pass.

Future landmarks: exposed sandstone spires, dune graves, occasional blue holes, and rare living oases. Suspended sediment and visible currents should reinforce the routes once the terrain works. Actual current forces, depth-dependent fog, new enemies, resources and equipment gates are outside this first implementation.

## Implementation in this branch

The selectable **Reef Province (Prototype)** world preset wraps vanilla Overworld multi-noise with `ReefProvinceBiomeSource`. It owns province placement and both biome assignments. Nether and End retain their vanilla sources. The new source has a native codec, so world serialization records its delegate and both biome holders.

`ReefProvinceLayout` is shared, pure Java geometry. `ReefProvinceAccess` lets the existing terrain system recognize the opt-in source without coupling every loader to the Forge prototype class. `ReefTerrain` uses the province field for depth, but retains the released terrain calculation for other biome sources. The existing basin and water finishing features now recognize the full province. Living giant corals and gardens remain restricted to the Cathedral.

The actual world seed is bound to the native `Climate.Sampler` when `RandomState` is constructed, and propagated to the separate chunk-cached sampler used by native `NoiseBasedChunkGenerator.doCreateBiomes`. Province admission always uses the canonical sampler, avoiding chunk-cache-dependent placement. Weak keys avoid retaining closed worlds. The source delegates unchanged if it receives an unbound sampler. Its bounded eligibility cache keys both seed and center.

The earlier small-core prototype required its entire footprint to fit sampled vanilla ocean. That requirement already made a 600-block outer radius scarce and rejected all 3,721 tested candidates at 900 blocks. Enlarging the Cathedral must not be undone to satisfy that admission rule.

The revised source accepts ocean-dominated provinces: the center must be ocean, at least 75% of samples within the core envelope must be ocean. The sampled core disk includes the maximum 11% angular expansion, at 128-block spacing. The outer bands do not require vanilla ocean coverage: a first native search found no candidates among 3,721 cells when requiring even 50% ocean across the enlarged full envelope. One cached decision admits or rejects the entire province, preserving every complete ring. **Accepted provinces can contain islands and substantial coastal land in their outer bands that the basin feature excavates.** These thresholds are experimental; they do not preserve coastlines or guarantee placement rarity. A future density-driven ocean domain or stricter measured placement policy is needed before making this default.

This prototype keeps basin excavation in `RAW_GENERATION`, as the released mod does. It does not reshape native density functions. For accepted provinces, excavation now also clears the original above-sea surface when it crosses coastal land, avoiding floating terrain roofs. Outer transition columns can retain a dry shore when their blended native floor rises above sea level. Consequently native height queries and structure planning still see the original noise terrain. Existing Cathedral structure adaptations remain in place, but Wastes structures are not enabled yet. Moving the terrain into the noise pipeline is a separate design decision after the province layout is validated.

The source currently assigns province biomes through the subterranean region down to the normal minimum height. Full cave-biome preservation under the new seabed needs another pass. Flooded quart cells are resolved to the intended zone during excavation. Existing worlds and existing saved chunks are not regenerated.

## Earlier TerraBlender-free packaging (historical)

This section records the original isolated prototype. The current shared-jar behavior is described at the top.

The Forge experimental build runs without TerraBlender. `-PprovincePrototype` changes TerraBlender to a compile-only dependency, marks it optional in Forge metadata, removes the TerraBlender-dependent distribution mixin from the built config, and includes the preset and Wastes data. A resource marker disables the isolated legacy integration in the packaged experimental jar as well as development runs.

Normal builds retain mandatory TerraBlender and the released ocean-replacement path. Public release dependency metadata and the Fabric/NeoForge adapters retain their current requirements. A prototype proves that the province approach can stand independently; it does not complete removal across the supported release matrix.

Do not switch an existing save between the released and prototype generators. Use a new world. A release migration needs an explicit old-world policy, a versioned province algorithm, every loader adapter, and updated publication dependencies. Avoid changing the seeded radii after a world has generated adjoining chunks: that creates terrain seams.

## Running and reviewing

Forge 1.20.1 uses the repository's Java 17 toolchain.

```powershell
# Native shallow-preset audit (no companion mod required):
.\gradlew.bat -PprovinceTests runServer --offline

# Interactive review: select Deep Reef Province (Endless) in a NEW world.
.\gradlew.bat -PprovincePrototype runClient --offline

# Produce a distinctly named experimental jar:
.\gradlew.bat -PprovincePrototype build --offline

# Layout invariants and a model preview:
javac -d build/province-model common-universal/src/main/java/com/nhat/tidal_terror/worldgen/ReefProvinceLayout.java tools/province/ProvinceLayoutCheck.java
java -cp build/province-model ProvinceLayoutCheck
```

For the automated native exploration tour, run `./gradlew.bat -PprovincePrototype -PprovinceExplore runClient --offline` after the successful native audit (with its output recorded in `build/province-scale-audit.log`). The tour imports an independent save into `build/province-explore/saves/Reef Province Exploration v2` only if it does not exist; subsequent launches preserve that exploration save. It uses vanilla rendering, captures four underwater approach views and one Cathedral surface view into `build/province-explore/captures`, checks sampled water columns after active ticking, and returns control to the player. The `provinceExplore` source set is excluded from release builds. To review a generator revision, create a new exploration copy rather than relying on old generated chunks.

The standalone check writes `build/province-model/layout.svg`. That preview is sampled from the implemented geometry; it does not depict Minecraft rendering or ocean admission. The native audit uses its private `build/province-native-test/province-test-world`, seed 0, structures disabled, and server port 25579. Only that named test world is reset. Completion requires `passed.txt`, not merely a clean server exit.

The audit checks preset loading, absence of TerraBlender, world seed binding, biome-source codec round trip, normal-world feature ordering, all five zones, actual generated sediment/water/biomes in four representative chunks, and predator depth/outer-ring rejection. The independent layout check samples six seeds, negative grid cells and every three degrees around 150 candidate centers, checking ordered complete rings, repeatability, outer blending and bounded terrain changes.

## Before making it the default

1. Inspect the in-world approach from the Outer Wastes, rim passages and Cathedral, including boat-level views and existing full-height coral.
2. Survey province frequency and sampled coast/island violations across seeds; add a reliable placement diagnostic so finding a province is easy during review.
3. Test chunk-generation order, negative chunk edges, save/reload, structure anchors, neighboring native decorations and underwater block survival after ticking.
4. Preserve cave biomes below the new seabed; measure generation time and bound coral-plan work.
5. Review native spawn populations. The first pass permits Crushers only at the rim/core and in the lower 65% of the water column; it does not yet provide a continuous population-density gradient. Sparse spawn weights alone do not guarantee low absolute counts with independent species caps.
6. Default provinces now replace TerraBlender on all supported targets; maintain the native default-preset, biome-graph and serialization checks for each loader.

The visual targets and remaining gates above are proposals and unverified work unless a test result is explicitly recorded. Passing the layout model or a compile is not an in-world appearance check.
