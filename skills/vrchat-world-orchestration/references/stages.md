# Tasks in detail

For each task: what goes in, what comes out, what it writes and what it does. Stage numbers name the crafts; QA
checklist letters refer to `vrchat-world-qa` (stage 1 = C, 2 = S, 3 = P, 4 = B, 5 = M, 6 = U, 7 = X, 8 = A, 9 = E,
10 = N, 11 = L, 12 = I, 13 = O), and G1-G5 apply to every task. Without `vrchat-world-qa` installed, QA uses the
minimum acceptance checks at the end of this file.

## Task ids

| Task | Stages | One per |
|---|---|---|
| `T-PLAN` | 1-3 | world |
| `T-GREY` | 4 | world |
| `T-FAM-<FAMILY>` | 5, 6, 7, 9 | family in the spec's `families` (a trim family's layout is the first step of its own task) |
| `T-FAM-SHELL` | 5, 6, 7, 9 | world with `zones[].shell` (every zone's envelope in one task) |
| `T-DRESS` | 8 | world |
| `T-UNITY` | 10 | world |
| `T-LIGHT` | 11 | world |
| `T-UDON` | 12 | world with `interactivity` (every system in one task) |
| `T-SHIP` | 13 | world |
| `QA-GREYBOX`, `QA-LOOK`, `QA-KIT`, `QA-WORLD` | 4, 7, 9, 12 | milestone (`QA-SHIP`, stage 13, in `strict` only) |
| `T-RENAME-<PIECE>` | any after 4 | piece renamed after the greybox (`world-spec.md`, "Names"); `<PIECE>` is the old name in upper case with hyphens (`T-RENAME-EXT-DOOR-2X3-A`) |
| `T-<TASK>-<n>`, `T-POLISH-<n>` | the task's | change after the task finished, limited to what changed (`T-FAM-EXT-2` for one resized piece, `T-LIGHT-2` for a re-bake; `world-spec.md`, "Changing the spec"); a debt item the user picked |

Ids are upper case with hyphens; `<FAMILY>` is the family code (`T-FAM-EXT`). A family of very few pieces may share
a task with another (`T-FAM-PROP-FOL`, writing both families' paths) when that saves a dispatch; the lead family
always has its own.

## Dependencies

Draft every task with these `deps`, so it waits for the right gate and milestone:

| Task | `deps` |
|---|---|
| `T-GREY` | `T-PLAN` |
| `QA-GREYBOX` | `T-GREY`; `gates.greybox.after: [QA-GREYBOX]` |
| `T-FAM-<LEAD>` (`look.lead_family`) | `gate:greybox` |
| `QA-LOOK` | `T-FAM-<LEAD>`; `gates.look.after: [QA-LOOK]` |
| Every other `T-FAM-<FAMILY>` | `gate:look` (nothing else: they run at once) |
| `T-FAM-SHELL` | `gate:look`, plus any other `T-FAM` whose materials `zones[].shell[].material` names (it applies their finished materials) |
| `QA-KIT` | every `T-FAM` after the look gate |
| `T-DRESS` | `QA-KIT` (in a one-family world without an envelope, `gate:look`) |
| `T-UNITY`, `T-LIGHT`, `T-UDON` | the one before, in that order |
| `QA-WORLD` | `T-UDON`, or `T-LIGHT` without interactivity |
| `T-SHIP` | `QA-WORLD` |

The validator warns when a task of stage 5 or later cannot reach `gate:greybox`, a task of stage 8 or later or a
`T-FAM` the look gate does not wait for cannot reach `gate:look`, and notes a build task no `QA-` task depends on.
What happens to tasks under a gate that is not approved: `ledger.md`, "Task lifecycle".

`T-RENAME-<PIECE>` takes the ledger's current `stage` when it is added, lists in `deps` every task that writes one of
its files and has started, and every task that writes one of its files and has not started lists the rename in its
own `deps`. Run the validator with `--ledger` after adding it: each one-writer error names a pair still to order.

## Where each task writes

Put these exact paths in each task's `writes` (relative to `<world>/`, or to the Unity project for `Assets/` and
`ProjectSettings/`). **MASTER** stands for `blender/MASTER.blend`, `blender/MASTER.snapshot.json` and
`blender/work/<task id>/`, plus `@blender-live` when `tools.blender_mcp` is true. Nothing writes `blender/kits/` or
`blender/asm/`: the validator rejects it.

| Task | Writes |
|---|---|
| `T-PLAN` | `world/spec.yaml` (every section but `version`, `world` and `tools`), `world/diagrams/`, `world/briefs/draft-tasks.yaml`, and `world/mockups/` when `world.mockups` is true |
| `T-GREY` | MASTER |
| `T-FAM-<LEAD>` | MASTER, `blender/textures/<FAMILY>/`, `blender/substance/<FAMILY>/`, `blender/bake/<FAMILY>_high.blend`, `export/fbx/<FAMILY>/` |
| Every other `T-FAM-<FAMILY>` | `blender/work/T-FAM-<FAMILY>/`, `blender/textures/<FAMILY>/`, `blender/substance/<FAMILY>/`, `blender/bake/<FAMILY>_high.blend`, `export/fbx/<FAMILY>/`. Never MASTER.blend: it checks its pieces out of the file on disk (`checkout` reads it and saves nothing) and `T-DRESS` integrates them |
| `T-FAM-SHELL` | `blender/work/T-FAM-SHELL/`, `blender/textures/SHL/`, `export/fbx/SHELL/` |
| `T-DRESS` | MASTER (it also deletes each integrated `blender/work/T-FAM-*/` folder: list those too) |
| `T-UNITY` | `Assets/World/` (`Kits/`, `Shell/`, `Assemblies/`, `Scenes/`, `PlacementSync/`, `Editor/`), `ProjectSettings/`, `world/placements/`, `@unity`, and MASTER (placement sync's apply step) |
| `T-LIGHT` | `Assets/World/Scenes/`, `ProjectSettings/`, `@unity` |
| `T-UDON` | `Assets/World/Scripts/`, `Assets/World/Scenes/`, `@unity` |
| `T-SHIP` | `world/reports/optimisation.md`, `world/reports/build-<platform>.md` per platform, `world/reports/publish-fields.md`, `Assets/World/Kits/` (import settings), `Assets/World/Scenes/`, `Assets/World/Editor/`, `ProjectSettings/`, `@unity` |
| `QA-<NAME>` | `world/reports/qa/QA-<NAME>/`, plus `@unity` or `@blender-live` read-only when it drives that editor |
| `T-RENAME-<PIECE>` | MASTER, the piece's `export/fbx/<FAMILY>/` file and `Assets/World/Kits/<FAMILY>/<Piece>/` folder (once they exist), `world/placements/`, `@unity` |

Only the master writes `world/ledger.yaml` and the briefs in `world/briefs/` (the planner's `draft-tasks.yaml` is the
one exception). Every agent keeps its own scripts and scratch renders in the scratch folder its brief names.

## Skills per task

| Task | Load | If it is not installed |
|---|---|---|
| `T-PLAN` | `vrchat-lighting-and-baking` when the brief has a light players switch (`zones[].lighting_states`) | A baked copy per state (`references/world-spec.md`, "Lightmap check") |
| `T-GREY`, `T-DRESS` | `blender-kit-library` | `scripts/kit_library.py` here, the kit rules in `references/world-spec.md` |
| `T-FAM-*` | `blender-mesh-topology` (form and topology), `uv-unwrapping` (+ `rizomuv-uv-pipeline` with RizomUV), `pbr-texturing` (+ the Substance MCP when it answers), `blender-to-unity` (export), `blender-kit-library` (work files) | The minimum steps in `references/stages.md`, `references/texturing.md` for materials, the export settings in `references/stages.md` |
| `T-UNITY` | `blender-to-unity`, `blender-unity-placement-sync`, `unity-batching-and-instancing`, `vrchat-texture-and-vram`, `vrchat-world-sdk-setup` | Placement by hand through Unity MCP (user moves are not tracked); scene setup from the official VRChat creator docs |
| `T-LIGHT` | `vrchat-lighting-and-baking` | Baked lighting with Unity defaults and the footprint table |
| `T-UDON` | `vrchat-udon`; `vrchat-world-sdk-setup` for ClientSim; `vrchat-lighting-and-baking` for a light switch | Event-driven UdonSharp, manual sync, no `Update()` |
| `T-SHIP` | `vrchat-world-optimization`, `vrchat-world-sdk-setup` | The stage 13 minimum checks (`references/stages.md`) |
| `QA-*` | `vrchat-world-qa` | The minimum acceptance checks in `references/stages.md` |

## 0 - Intake (master)

- Do: detect what is installed (below), ask the intake questions in `SKILL.md`, create the layout (`mechanics.md`),
  copy both templates, fill the spec's `world` and `tools` and the ledger's `intake`, and add `T-PLAN`.

| Detect | How |
|---|---|
| Blender CLI path (`tools.blender`) | `bpy.app.binary_path` through the Blender MCP; else `blender` on PATH, `Program Files\Blender Foundation\*`, portable unzips such as `~/.blender/blender-*`, Steam's `common\Blender`; else ask |
| Blender MCP (`tools.blender_mcp`) | A call to it answers. Its `search_assets` lists the asset libraries it reaches, for the generated-assets question |
| Unity project (`tools.unity_project`) | Unity MCP: `mcpforunity://instances` lists the open projects as `Name@hash`; the path is probably in `mcpforunity://project/info` (unverified: read both, and confirm the path with the user) |
| Packages and build modules (`tools.unity_packages`, `tools.build_modules`) | `Packages/vpm-manifest.json` and `Packages/manifest.json`; `BuildPipeline.IsBuildTargetSupported` through Unity MCP. UdonSharp and ClientSim ship inside the Worlds SDK since 3.4.0 (https://creators.vrchat.com/releases/release-3-4-0, checked 2026-10-17): never detect or add them as packages |
| Substance Designer and Painter | Substance MCP `sd_ping`, install folders. Painter is user-assisted unless a Painter bridge (an MCP or plugin) answers |

- Out: `world/spec.yaml` (version, world, tools and the template's budget ceilings), `world/ledger.yaml` with `T-PLAN`.

## T-PLAN - mockups, spec and kit plan (planner; stages 1-3)

- In: the brief, the reference images, the intake answers.
- Mockups (only when `world.mockups` is true): `mockups.md`. One hero view per zone, the key interiors, a material
  swatch sheet per family idea, a street-level view of every kit-built facade, each as `world/mockups/<view>.png`
  with `<view>.prompt.txt`. Without them, the views in the spec carry `matches: null`.
- Spec (`world-spec.md`; `example-spec.yaml` is a complete one): grid, families (1-3 materials, texturing approach,
  texel density, map size, wall thickness), budgets (with `lightmap.texels_per_m`, and `lightmap: false` on props too
  small to lightmap; per platform, `{pc: ..., quest: ...}`, when `world.quality` is `pc_lead`), **every** piece (every
  piece an elevation, room or assembly needs, plus corners, ends and trims; `size` on lightmapped Free pieces; `ref`
  and a `detail` list of features with sizes for every piece players see up close), assemblies with `uses` counts
  and `size`, zones with rooms, openings, shells and placements, elevations for every kit-built facade, views
  matching each mockup, interactivity (with a local post-processing toggle, `sync: none`, when a PC world uses
  post-processing), lighting, and `look` (references, wear, lighting mood, the lead family, material targets:
  `world-spec.md`, "Look"). Mark sockets (doorways, window openings) in piece `desc`.
- Kit choices: one piece used many times over near-duplicates, with 2-3 visibly different variants of the most
  repeated pieces (different wear, a missing brick, another panel layout); texel density per family from the
  viewing-distance classes (`world-spec.md`, families), `detail_map: true` for tiling families players walk right up
  to; props players pick up or lean over get a family of their own at T1024 or T2048 (an atlas).
- A light players switch: load `vrchat-lighting-and-baking`; the switch method comes from it. In a world with
  `quest` or `ios` that is lighting states, a baked copy of the zone's static geometry per state: set the zone's
  `lighting_states`, which the fill check multiplies in. Every piece a switch changes is placed in that zone (a room
  it lights inside a bigger zone becomes its own zone; `world-spec.md`, "Lightmap check"). Never fall back to a
  realtime point light: it does not show on lightmapped Quest surfaces.
- Run `spec_validate.py --footprints` until clean, then `spec_to_svg.py`.
- Draft every later task into `world/briefs/draft-tasks.yaml` (ledger task format, `status: todo`, `attempts: 0`, ids,
  deps and writes from the tables above), checked with `spec_validate.py --ledger world/ledger.yaml --draft
  world/briefs/draft-tasks.yaml`.
- Out: `world/spec.yaml`, `world/diagrams/*`, `world/briefs/draft-tasks.yaml`, mockups if any.
- Self-check: the validator clean (S1, S7); the diagrams regenerated.
- Master, then: merge the draft, run the validator with `--ledger` and `--mermaid`, dispatch `T-GREY` at once. There
  is no gate here: the user sees the plan at the greybox gate, beside the greybox it produced.

## T-GREY - greybox (integrator; stage 4)

One task builds the whole greybox in MASTER.blend, live through the MCP or headless (`mechanics.md`).

1. `kit_library.py`'s `new_master()` (organising collections, `kit_layout = "single"`), first snapshot.
2. Each zone's envelope from `zones[].shell`, in place in `SHELL/SHELL_<Zone>` (ceilings with `ceiling: true` in
   `CEILINGS/CEIL_<Zone>`): `SHL_<id>` objects at their world position, rotation and scale applied, openings cut,
   `M_SHL_*` greybox materials, `kit_status = grey` on the zone collection. A greybox or stand-in the user already
   built is the start of this envelope: move it into the zones and name it, never clear it. Every later task changes
   the same objects in place.
3. Every piece of every family in `KIT/KIT_<FAMILY>`: a collection with simple box geometry at the exact extents of
   its Size, pivot at the bottom-left corner, openings cut where the spec says, `kit_status = grey`.
4. Every assembly as the one collection `ASM_<Name>_<Variant>` under `ASM`, from instances of the pieces, with its
   `uses` counts and socket empties.
5. The `PLACEMENTS` collection from the spec's placements (instances of pieces and assemblies, in or on the
   envelope, never in place of it); a 1.6 m and a 1.9 m scale figure per zone in a `REF` collection.
6. `audit_kit` clean; save (`save_version = 0`, no `.blend1`), `save_snapshot`.
7. Walkthrough renders from every spec view, a top render over each `plan_<zone>.svg` and an orthographic render
   over each `elevation_<id>.svg`, into `world/reports/T-GREY/` (these go to the gate).

Kit rules agents need even without other skills: piece = one collection named `<FAMILY>_<Type>_<Size>_<Variant>`,
mesh objects at identity transform, `instance_offset` zero, walls run along X with thickness in +Y, Size counts
modules in X, Y, Z skipping any axis under one module (thickness); `PLACEMENTS` and `ASM` never hold geometry (the
envelope goes in `SHELL`). Full rules: `world-spec.md`. Give the agent this skill's `scripts/kit_library.py` path:
`new_master`, `new_piece`, `place_piece`, `changes_since`, `checkout`, `integrate`, `save_snapshot`, `save_file` (a
headless save without a `.blend1`), and `audit_kit` (`--audit --module <grid.module>` from the command line).

QA: `QA-GREYBOX`, then the **greybox gate** (`SKILL.md`, "Gates").

## T-FAM - one family, greybox to exported (kit artist; stages 5, 6, 7, 9)

One task takes every piece of one family through modelling, UVs, texturing and export, in that order, and sets
`kit_status` at each step (`modelled`, `uv`, `textured`, `exported`). The lead family (`look.lead_family`) runs alone
after the greybox gate and works in MASTER.blend (live, or on a work file it integrates back itself), so its
look-dev renders show the placed world. Every other family runs after the look gate, all at once:

- check its pieces out of the MASTER.blend on disk, headless: `checkout(r"<world>/blender/work/T-FAM-<FAMILY>/KIT_<FAMILY>.blend", [its pieces])`
  run in a headless session that opens MASTER.blend and saves nothing (the live Blender may hold it; reading is safe,
  writing is not);
- work, render and export from that work file only;
- leave it for `T-DRESS`, which integrates it (`materials="work"`).

### Modelling (stage 5)

- Replace each greybox mesh with final geometry **inside the same collection**, keeping name, pivot and extents.
  Model every feature in the piece's `detail` list at its size, to its `ref` images: relief deep enough to show in
  stereo at the nearest viewing distance is geometry, shallower relief goes to the normal map or the trim bevel,
  chamfers on every edge players see but never on faces that meet a neighbouring piece. Load `blender-mesh-topology`
  (what is geometry and at what size, then topology); paste each piece's `detail` and `ref` into the brief.
- `lods` > 0: the main mesh becomes `<Piece>_LOD0`, with `<Piece>_LOD1` (about 50%) and `<Piece>_LOD2` (about 20%) as
  siblings. Collision per piece `collision`: a `<Piece>_COL` shell for `mesh`.
- A piece with `bake: true` (ornament, carving, rivets, sculpted or cloth forms) also gets its high poly, in
  `blender/bake/<FAMILY>_high.blend` (`<Part>_high` objects, one vertex group per part on the low), never in
  MASTER.blend or a work file, with the current low appended into it (never linked).
- Budget: `budgets.piece_tris.<FAMILY>`, or the piece's `tris`.

### UVs (stage 6)

- UV0 by the family's texturing approach (tiling to `texel_density`, trim onto the trim sheet layout, atlas or unique
  packed to `map_px`); a UV2 on every kit render mesh (LODs and probe-lit props too, not `_COL`), whose gaps matter on
  the lightmapped ones. Load `uv-unwrapping`; also `rizomuv-uv-pipeline` when RizomUV is installed.
- Trim family: first fix the strip layout (strip heights in pixels, which strip is which trim) in
  `blender/substance/<FAMILY>/layout.md`, then unwrap onto it. Atlas family: pack every piece into the shared atlas,
  then paint it.
- Tiling UV0 with `uv-unwrapping`'s `tile_project` (U from each piece's own axes, phase 0 at its pivot), never Cube
  Projection, which centres on each piece so pieces of different sizes start out of phase; the family's tile divides
  `grid.module` and `grid.storey_height` (the validator holds the spec to it) or its `tile_phase` says how the
  pattern continues; outside corners covered by a trim or a corner piece.
- UV2 gaps come from each mesh's own lightmap square, not from the lightmap's size. Pack them for the worst case,
  UV2 charts whose bounding box fills the tile: at least 2 texels at `texels_per_m x sqrt(A) x Scale In Lightmap`
  px, and at least 1 texel to the tile edge (`world-spec.md`, "Lightmap check"); a `<Piece>_LOD<n>` mesh at 0.5^n of
  that. A is the modelled mesh's real surface area, measured per mesh, never the spec's bounding box (an opening makes
  it much smaller: the example door bay is 11.04 m2 against 15.00 m2 for its box). Per mesh:
  - `--map` = that square rounded down: with `uv-unwrapping`, `uv_audit.lightmap_footprint(ob, texels_per_m,
    scale, coverage=1, lightmapper=<lighting.baker>)`; without it the evaluated mesh's summed polygon areas
    (`sum(p.area for p in ob.evaluated_get(depsgraph).to_mesh().polygons)`) in the formula;
  - `lighting.baker: bakery` changes that square: Bakery sizes a renderer by `texels_per_m x sqrt(2 x A x scale)`,
    minus 6 texels and with no LOD factor (`vrchat-lighting-and-baking`, Bakery); pass `lightmapper=` /
    `--lightmapper` to the packing and audit tools;
  - the gap = `2 / --map` in UV units, the Smart UV margin half of it; audit with `uv_audit ... --layer 1 --lightmap
    --map <--map> --pad 2`.
- Pack the UV2 charts to fill their bounding box: Unity packs the box, so empty space inside it costs lightmap texels.
- Without `uv-unwrapping`: Smart UV Project with `margin_method='FRACTION'` and `island_margin` = half the mesh's
  gap. FRACTION leaves exactly twice the margin between islands and the margin itself at the tile edge (measured in
  Blender 5.2.2, 2026-10-17); the default `SCALED` left between 0.34 and 1.33 times it. UV0 of an atlas or unique map:
  islands `map_px / 64` apart and `map_px / 128` from the tile edge (Margin Method Fraction, margin 1/128).
- Under 64 px a Free prop (a Free `PROP` or `FOL` piece) is probe-lit (`lightmap: false`; its UV2 needs no gaps),
  unless its zone has lighting states; every other piece stays lightmapped whatever its size.

### Texturing (stage 7)

- The family's materials (`M_<FAMILY>_<Name>`), trim sheet or tiling sets or atlas, unique prop textures, a detail
  map where the family has `detail_map: true`. Load `pbr-texturing` (without it, `texturing.md`), with the spec's
  `look` and the family's `look.materials` targets; the Substance MCP when it answers.
- Every signal of a unique map comes from 3D space (bakes, Object-coordinate procedurals, Box-projected images,
  tri-planar fills), so no UV seam shows; tiling maps are even at tile scale (`pbr_check.py --tiling`;
  `tile_flatten.py` when they fail); dielectric base colours within 30-240 sRGB luma. `bake: true` pieces are baked
  from their highs with `bake_maps.py --engine auto --prefer <tools.mesh_baker>` (exploded where parts sit close),
  with the bake report kept beside the maps.
- The lead family also renders look-dev views for the gate: its materials on its pieces and from the spec views, in
  neutral light and in the mood light (`qa_measure --light lookdev` when `vrchat-world-qa` is installed).

### Export (stage 9)

- One FBX per piece collection into `export/fbx/<FAMILY>/<Piece>.fbx` (`T-FAM-SHELL`: one per zone collection into
  `export/fbx/SHELL/`, `blender-to-unity`'s `batch_export_fbx.py --shell`: triangulated, custom properties on).
- Load `blender-to-unity` (its batch export exports each piece collection whole). Without it, use these settings:
  Limit to Selected, with every LOD and `_COL` object of the piece unhidden and selected (the exporter skips hidden
  objects without a word), Object Types Mesh, Scale 1.0, Apply Scalings FBX All, -Z Forward, Y Up, Apply Unit on,
  Use Space Transform on, Bake Space Transform (Apply Transform in the UI) on, Smoothing Face, Apply Modifiers on,
  Triangulate on, Tangent Space off (Unity calculates MikkTSpace tangents on import), Vertex Colors None, no
  animation, Path Mode Strip (kit pieces use the family's shared Unity material), embed off. Apply rotation and scale
  first. These are the FBX add-on's options, documented as "FBX (Legacy)" in the Blender 5.2 manual:
  https://docs.blender.org/manual/en/latest/files/import_export/fbx_legacy.html (checked 2026-10-17).

### T-FAM-SHELL

The same four steps on every zone's `SHL_` objects (checked out with `checkout(work, ["SHELL_<Zone>", ...])`): final
geometry in place, same name, same zone, same position (openings, reveals, profiles), shaded smooth with a
sharp-by-angle step; UV0 to the material's texel density or trim layout and a UV2 packed for each object's own
lightmap footprint (shell objects are large and lightmapped); the greybox `M_SHL_*` swapped for the finished material,
a shared `M_<FAMILY>_*` from `zones[].shell[].material` (new ones only when no family has it; a family's material
comes finished from that family's task, which it waits for); one FBX per zone. It never moves an object to `PLACEMENTS` or deletes the envelope.

QA: the lead family at `QA-LOOK`, then the **look gate**; the others at `QA-KIT`. A family task fixes a failed
blocker before `T-DRESS` integrates it; every other failure goes to the backlog (`SKILL.md`, "Backlog, not loops").

## T-DRESS - integrate, assemblies and dressing (integrator; stage 8)

1. `changes_since` on MASTER.blend; keep what the user changed.
2. Integrate every family's work file (`integrate(work, pieces, materials="work")`) and the envelope's; a refusal
   means the user edited those pieces since the checkout: return blocked with its message.
3. Set every piece's `kit_status = exported` (its FBX exists); delete the integrated work folders.
4. Assemblies: check each with its final pieces, add sockets.
5. Dressing: props and trims placed in `PLACEMENTS` from the spec's placements plus dressing for life (clutter,
   foliage), within budget; variants ordered so no two identical ones touch and no sequence repeats; breakers
   (pilasters, doors, downpipes, props, decals) at irregular spacing along any run long enough to show the repeat
   (*practice*: one every 4-8 m along a facade, never at a fixed interval).
6. `audit_kit` clean; save, `save_snapshot`.

Checked at `QA-WORLD` (on MASTER.blend, read-only).

## T-UNITY - Unity assembly (Unity integrator, Unity MCP; stage 10)

One task, in this order (each step is one editor session, so splitting them only adds handoffs):

1. **Import.** Copy FBX files into `Assets/World/Kits/<FAMILY>/<Piece>/`, set import settings (Read/Write off,
   Generate Lightmap UVs off, no cameras or lights, Animation Type None, Tangents Calculate Mikktspace on
   normal-mapped materials and None otherwise, Mesh Compression Off: on kit pieces Medium already shifted tiling UVs
   up to 0.6 px at a joint and shrank 2-texel UV2 gaps to 1.8, measured in Unity 2022.3.22f1 on 2026-10-18), make
   family materials in `<FAMILY>/_Shared/` and remap by name (with the family's detail map where `detail_map` is set,
   on UV0, and emissive practicals' Global Illumination set to Baked; a Standard material made by script also enables
   the keyword of each map it uses, `_NORMALMAP`, `_METALLICGLOSSMAP`, `_DETAIL_MULX2`, `_EMISSION`, which only the
   inspector sets), turn `_COL` into a MeshCollider, make a prefab variant per FBX. `blender-to-unity` ships this as
   `KitImport.cs`; its `Check()` output goes in the report. Copy `export/fbx/SHELL/*.fbx` to `Assets/World/Shell/`
   (`ShellImport.cs`: colliders, static flags, materials remapped by name) and instance each `SHELL_<Zone>` under a
   root `SHELL` and each `CEIL_<Zone>` under a root `CEILINGS`.
2. **Sync.** Each assembly (`Assets/World/Assemblies/ASM_<Name>_<Variant>.prefab`), then scope `PLACEMENTS` (Unity
   root `PLACEMENTS`), with `blender-unity-placement-sync`; the first sync installs its Unity scripts. Conflicts go to
   the master, who asks the user. Scene roots stay one job each: `VRCWorld` (descriptor, spawns), `SHELL` and
   `CEILINGS` (the envelope, never synced; changed only by re-exporting a zone), `PLACEMENTS` (the sync scope: kit
   prefab instances only), `LIGHT_STATES` when a zone has lighting states, and the world's own roots for lighting,
   AV or debug objects. A Unity-only test copy never goes under `PLACEMENTS`.
3. **Setup.** The SDK's Setup Layers for VRChat and Setup Collision Matrix first (a build otherwise fails on them;
   self-check `UpdateLayers.AreLayersSetup()` and `UpdateLayers.IsCollisionLayerMatrixSetup()`), then scene
   descriptor, spawns, respawn height, reference camera, layers, colliders for walkable areas, static flags, GPU
   instancing on the materials of repeated pieces, and a VRC Mirror Reflection at each `zones[].mirrors` slot, off by
   default, with Reflect Layers Player and MirrorReflection, never PlayerLocal, placed by the slot conversion in
   `world-spec.md`, "Mirrors". Load `vrchat-world-sdk-setup`, `unity-batching-and-instancing`.
4. **Platform** (cross-platform worlds). Texture import overrides on both the Android and the iOS tab (1024 or
   below), a mobile shader per material, per-platform objects (in a `pc_lead` world the PC-only extras too), the
   Android and iOS build modules present (a missing module is a user install: `flags.user_actions`). A
   `VRChat/Mobile/Standard Lite` material made by script gets its keywords set by the script too, and Metallic and
   Smoothness at 1 under a metallic-smoothness map, which it multiplies by them (`vrchat-world-sdk-setup`). Load
   `vrchat-texture-and-vram`. Done here so every later task is measured on the platform that is hardest to fit.

From here on, layout edits happen on either side and go through placement sync, never by re-exporting MASTER.blend.

## T-LIGHT - lighting and bake (lighting artist; stage 11)

- Lighting per `lighting` in the spec, light probes (plus VRC Light Volumes when installed), reflection probes, bake,
  with Lightmap Resolution = `budgets.lightmap.texels_per_m`. With `quest` or `ios` in the platforms, every light is
  Baked: a cross-platform world shares one bake, and Quest/iOS show no realtime shadows. Then occlusion culling, and
  on each mirror untick Turn Off Mirror Occlusion unless objects flicker in the reflection. A piece with
  `lod_lightmap: false` gets Receive Global Illumination = Light Probes on its LOD1+ renderers. The lights follow
  `look.lighting_mood`; the final bake uses the lighting skill's final-quality settings. On PC with the Post
  Processing package, the grading and bloom go on here too, kept out of the mobile builds. Load
  `vrchat-lighting-and-baking`, and give it the `--footprints` table and the spec's `look`.
- One or two fast preview bakes (the lighting skill's preview settings) to set the light, then the final bake once.
  What still looks off goes in the report's `issues` for the backlog, not into more bakes.
- A zone with `lighting_states`:
  - one render-only copy of the zone's static geometry per state, made here under a `LIGHT_STATES` root outside the
    `PLACEMENTS` root, so placement sync never sees them;
  - the placed originals under `PLACEMENTS` keep their place, colliders and sync role, with their Mesh Renderers off;
    never move, delete or deactivate them;
  - during the bake the copy whose state avatars should match sits at the origin inside the light probe group, the
    others far away, and every copy moves back afterwards;
  - a later placement sync that changes a switched piece needs a `T-LIGHT-<n>` that rebuilds the copies' contents
    (keeping the state parents the `T-UDON` scripts reference) and re-bakes;
  - hand-off: tell the user that a layout edit in a switched zone goes to the originals under `PLACEMENTS` (selected
    in the Hierarchy) or to Blender, never to a copy.

## T-UDON - interactivity (Udon developer; stage 12)

Every system in `interactivity` in one task: UdonSharp (it ships inside the Worlds SDK), event-driven, sync as
specified, no `Update()` loops. Load `vrchat-udon`; for a light switch also `vrchat-lighting-and-baking`: every state
copy stays enabled at load, and the script disables all but the starting one in `OnEnable`. Self-check each in
ClientSim.

## T-SHIP - optimise and build (optimiser; stage 13)

1. Measure everything in `budgets` on the PC build and estimate the mobile platforms from the import overrides
   (`vrchat-world-optimization`'s method); fix the biggest costs in one pass, in rank order; re-measure once. A
   budget still over goes to the backlog with the numbers, unless it is a hard limit (100 MB on mobile, SDK
   validation), which blocks. Fixes that change geometry or UVs become a `T-FAM-<FAMILY>-<n>` task, never patched in
   Unity; Mesh Compression stays off on kit pieces.
2. Per platform in `world.platforms`, one at a time: switch the build target, clear SDK validation and console
   errors, measure that platform's budgets on the real build (on mobile, the 100 MB download limit too), Play-mode test
   with ClientSim, and on PC a Build & Test with two clients when the SDK is signed in. One project serves every
   platform: its Pipeline Manager keeps the blueprint ID across build-target switches, so there is nothing to attach;
   a new world gets its ID at the user's first upload (`vrchat-world-sdk-setup`, cross-platform).
3. Draft the publish fields (name, description, capacities, content warnings, tags, thumbnail) into
   `world/reports/publish-fields.md`; write `world/reports/optimisation.md` and `build-<platform>.md`; switch the
   build target back to Windows.

The user's part, recorded in `flags.user_actions`: uploads, on-device Build & Test (Android over ADB, iOS over VTP),
any multi-client test that needs their sign-in. Then tell the user the world is ready to upload on each platform,
with the measured numbers, the drafted publish fields and that list.

## QA milestones

Each is one QA subagent (brief: `subagent-briefs.md`) covering several tasks at once, writing
`world/reports/qa/<milestone>/verdict.yaml` with one block per covered task (`vrchat-world-qa`, "Verdict"). With
`world.qa: fast` it runs the hard checks of each task's row; with `strict`, the whole row.

| Milestone | Covers | Also produces |
|---|---|---|
| `QA-GREYBOX` | `T-PLAN`, `T-GREY` | The plan and elevation overlays and scale-figure views for the greybox gate (from `T-GREY`'s renders when they pass) |
| `QA-LOOK` | `T-FAM-<LEAD>` | X5's look-dev renders and X8's numbers for the look gate |
| `QA-KIT` | every other `T-FAM`, `T-FAM-SHELL` (on their work files and FBX) | - |
| `QA-WORLD` | `T-DRESS`, `T-UNITY`, `T-LIGHT`, `T-UDON` | L7's lit views in Unity (strict), for the user's hand-off |
| `QA-SHIP` (strict) | `T-SHIP` | - |

A QA pass that drives a live editor holds it like a task: it runs only when no running task lists that `@unity` /
`@blender-live`.

## Minimum acceptance checks (when vrchat-world-qa is not installed)

A QA agent without `vrchat-world-qa` checks at least this, records what it measured, and says in its verdict that the
deeper checklist was unavailable. Builders use the same rows as their self-check.

| Craft | Minimum checks |
|---|---|
| Every task | Every output the brief lists exists; names follow `world-spec.md`; the result matches the spec and its diagrams |
| 1-3 | `spec_validate.py` reports no errors, with `--draft` on the drafted tasks; budgets no looser than the platform targets; doors at least 1 x 2.1 m, ceilings at least 2.6 m; every family has 1-3 materials and a texturing approach |
| 4 | `kit_library.py --audit` reports no problems on MASTER.blend, layout checks included; assemblies and `PLACEMENTS` hold only instances; a top render matches each plan within half a module; the 1.6 m and 1.9 m figures fit the doors and ceilings |
| 5 | The same audit with `kit_status` `modelled`; LOD0 triangles within budget; no n-gons, no edges shared by three faces, no loose geometry; LODs and collision as the spec says |
| 6 | A UV2 on every kit render mesh (not `_COL`), inside 0-1, no overlaps; on lightmapped ones, gaps of at least 2 texels at the mesh's real lightmap square and 1 texel to the tile edge |
| 7 | 1-3 materials per family, named `M_<FAMILY>_<Name>`; maps no larger than `map_px`; metallic in R and smoothness in A, normal maps OpenGL; dielectric base colours within 30-240 sRGB luma; tiling maps seamless in a 3 x 3 repeat |
| 8 | No greybox left (every placed piece `textured` or later); grid pieces on the grid in 90-degree turns |
| 9 | One FBX per piece in `export/fbx/<FAMILY>/`; a re-import has scale 1, rotation 0 and the piece's size; two UV channels on every render mesh |
| 10 | One folder, FBX and prefab variant per piece; Read/Write and Generate Lightmap UVs off, model roots at rotation 0; placement sync committed with no conflicts; VRChat layers and collision matrix set up, one scene descriptor, spawns on floors; Android and iOS overrides at 1024 or below |
| 11 | The bake reports no UV overlaps; lightmap count and size within budget; avatars lit everywhere (probes); no realtime lights in a world with a mobile platform |
| 12 | Each interaction works in ClientSim; no Udon console errors |
| 13 | Every budget measured per platform and within it; mobile builds under 100 MB; every platform builds with no SDK validation or console errors |

## Parallelism at a glance

| Runs together | Must wait |
|---|---|
| Every `T-FAM` after the look gate, and `T-FAM-SHELL`: each writes only its own work, texture, bake and export folders | `T-GREY`, the lead `T-FAM` and `T-DRESS`: they write MASTER.blend, one at a time |
| A QA pass beside building, unless it drives a live editor another task holds | `T-UNITY`, `T-LIGHT`, `T-UDON`, `T-SHIP`: one Unity editor (`@unity`), one at a time |
| Planning an Udon system's behaviour and sync while kit work runs (writing nothing in `Assets/`) | The bake waits for final geometry and placements |
