# Subagent briefs

A subagent starts with nothing: no conversation, no ledger, no memory of earlier attempts. The brief is everything
it knows. Write it to `world/briefs/<task>.md` and pass the whole text as the subagent's prompt. Keep it short: the
goal, the spec excerpt, the files it may write, the steps that differ from its skills' defaults, the checks.

## Template

```markdown
# <task id>: <title>

Do the work yourself: do not spawn subagents. Work fast: take the skills' defaults unless this brief says
otherwise, and do not polish past the checks below. Do not loop on a failing check: give it one honest fix, and if
it still fails, list it in your report's `issues` (what failed, what you measured, what would fix it) and finish the
rest. It goes to the user's backlog. Only stop for something that makes the rest of the task impossible.

## Goal
<one or two sentences: what exists when you are done>

## Project
All paths are relative to <world folder, absolute>. The Unity project is <tools.unity_project>.
Scratch folder for your own scripts, renders and notes: <absolute folder outside the project>.

## Load these skills first
- <skill name>: <what for>
(If a skill is not available, say so in your report and follow the fallback below.)

## Inputs (read only)
- world/spec.yaml excerpt: <the relevant YAML: the family, its pieces, budgets, grid, look>
- <files, diagrams, mockups to work from>

## You may write ONLY
- <exact files or folders: the task's `writes` from the ledger>
- <@unity / @blender-live if this task owns that editor; otherwise do not touch it>
- your scratch folder
Anything else is out of bounds, including files you think need fixing. Report those instead.

## Steps
1. ...

## Tools and hosts
- Blender CLI: <path>. Headless: blender -b --factory-startup --python-exit-code 1 <file> --python <script>.py,
  the script in your scratch folder, with bpy.context.preferences.filepaths.save_version = 0 set before saving.
- <a task that writes MASTER.blend: "The user may edit MASTER.blend too. Before changing it, run kit_library.py's
  changes_since on blender/MASTER.snapshot.json and keep everything the user changed; if your task must change the
  same thing, stop and return blocked with the diff lines. Edit live through the Blender MCP when it has MASTER.blend
  open (never headless then). End with save, then save_snapshot.">
- <a family task after the look gate: "Never write MASTER.blend. Check your pieces out of it headless (checkout reads
  the file and saves nothing) to blender/work/<task id>/KIT_<FAMILY>.blend and do all your work there.">
- Python: <world folder>/.venv/Scripts/python (has PyYAML), run from the world folder; other skills' scripts by
  their absolute path.
- <Blender MCP / Unity MCP / Substance MCP if this task owns them>

## Checks (run them yourself before you report complete)
- <check ids and plain words, with numbers from the spec; with world.qa fast, the hard ones (vrchat-world-qa,
  "Hard checks") are the ones QA will hold you to>

## Fallbacks
- <what to do if a skill or tool is missing>

## Report
End your final message with exactly this block, and nothing after it:

    report:
      task: <task id>
      attempt: <n>
      status: complete | partial | blocked
      outputs: [<files written>]
      measurements: {<check id>: "<measured value>"}
      renders: [<render paths, for a gate>]
      skills_used: [<names>]
      fallbacks_used: [<what and why>]
      issues: [<for QA or the master; if partial or blocked: what is missing, what would unblock it>]
```

After a QA fail on a blocker (only blockers come back; the rest goes to the backlog), send the builder the verdict's
`fixes` for those checks word for word: by `SendMessage` while it is
alive ("QA failed these checks; fix them and report again"), else as a `## Fix` section added to the original brief,
with the attempt number. A re-dispatch after a crash or a `partial` or `blocked` return keeps the attempt number and
adds a `## Found on disk from the previous run` section: what exists, what is half done, what to keep and redo.

## QA brief (one per milestone)

```markdown
# <QA-MILESTONE> (attempt <n>)

Do the work yourself: do not spawn subagents. Load `vrchat-world-qa`. You did not build this and must not change it.
Project: <world folder, absolute>; Unity project: <path>. Scratch folder: <absolute folder outside the project>.
Mode: <fast: the hard checks of each task's row (vrchat-world-qa, "Hard checks") | strict: every check of each row>
Recheck only: <the check ids the ledger's `recheck` lists, or "everything">
Carried from the last milestone: <checks a previous pass could not run, or none>

| Task | Row (vrchat-world-qa, "Checks per task") | Brief | Report | Files it wrote |
|---|---|---|---|---|
| <id> | <row> | world/briefs/<id>.md | world/reports/<id>.yaml | <its writes> |

Spec excerpt: <grid, budgets, the families and pieces covered, look>
Views and diagrams to compare (G4): <view ids, svg paths>
For the gate (QA-GREYBOX, QA-LOOK): <the renders to make or confirm, and where to put them>
Live editors you may drive: <@unity / @blender-live, read-only, or none> (the master holds them for you meanwhile)
Python: <world folder>/.venv/Scripts/python; <this skill, absolute>/scripts/spec_validate.py and spec_to_svg.py
Accepted deviations (cite as waived_by): <ledger log entries "deviation accepted: ...", or none>
Skills the user declined: <list, or none>: their checks are not-run, owner user
Save evidence under world/reports/qa/<QA-MILESTONE>/<task>/ and end with the verdict list from vrchat-world-qa: one
block per task.
```

## Filled example: the lead family

```markdown
# T-FAM-EXT: Finish the exterior kit, greybox to exported

Do the work yourself: do not spawn subagents. Work fast: take the skills' defaults unless this brief says
otherwise, and do not polish past the checks below. Do not loop on a failing check: give it one honest fix, and if
it still fails, list it in your report's `issues` (what failed, what you measured, what would fix it) and finish the
rest. It goes to the user's backlog. Only stop for something that makes the rest of the task impossible.

## Goal
Every EXT piece (KIT/KIT_EXT in blender/MASTER.blend) modelled to its detail list, unwrapped, textured with
M_EXT_Brick and M_EXT_Stone and exported, in place in its collection with the same name, pivot and extents;
kit_status = exported. Look-dev renders of the family for the look gate. Everything else in MASTER.blend, including
anything the user changed, is as it was.

## Project
All paths are relative to C:/Users/me/Worlds/ExampleMarket. Scratch folder: C:/Users/me/AppData/Local/Temp/T-FAM-EXT/.

## Load these skills first
- blender-mesh-topology: finishing each piece's form (what is geometry, at what size) and clean low-count topology
- uv-unwrapping: tiling UV0 with tile_project, UV2 packed per mesh
- pbr-texturing: the brick and stone materials, values and bakes
- blender-to-unity: the batch FBX export
- blender-kit-library: work files and kit piece rules

## Inputs (read only)
- world/spec.yaml excerpt:
    grid: {module: 1.0, storey_height: 3.0}
    families: {EXT: {thickness: 0.3, texturing: tiling, texel_density: 512, map_px: 512,
                     materials: [M_EXT_Brick, M_EXT_Stone]}}
    budgets: {piece_tris: {EXT: 800}, lightmap: {texels_per_m: 40}}
    lighting: {baker: progressive}
    pieces:
      - EXT_Wall_2x3_A (box), detail: ["plinth: 0.45 m high, 30 mm proud, chamfered top"]
      - EXT_Window_2x3_A (box), ref: [world/refs/sash_window_01.jpg], detail: ["reveal: 100 mm deep",
        "stone sill: 60 mm projection, 50 mm thick", "sash frame: 50 mm", "glazing bars: 20 mm"]
      - EXT_Door_2x3_A (box), detail: ["door lining: 70 mm architrave", "fanlight: 0.4 m tall", "step: 150 mm"]
    look: {wear: weathered, lead_family: EXT, references: [world/refs/market_dusk_01.jpg],
           materials: {M_EXT_Brick: {albedo_srgb: [70, 150], roughness: [0.7, 0.95]}}}
- world/diagrams/elevation_square_north_row.svg
- Nearest walkable viewing distance of the facade: 1.5 m (the square's pavement)

## You may write ONLY
- blender/MASTER.blend, blender/MASTER.snapshot.json, blender/work/T-FAM-EXT/
- blender/textures/EXT/, blender/substance/EXT/, export/fbx/EXT/
- @blender-live (the user's Blender has MASTER.blend open; drive it only through the Blender MCP)
- your scratch folder

## Steps
1. Through the MCP: changes_since(r"//MASTER.snapshot.json"); if the user edited an EXT piece, stop and return
   blocked with the diff lines. Then checkout(r"//work/T-FAM-EXT/KIT_EXT.blend", [the EXT pieces]).
2. Model on the work file headless: final mesh per piece at the collection origin, footprint exactly 2 x 0.3 x 3 m,
   openings where the greybox has them, every detail item at its size (relief that shows in stereo at 1.5 m is
   geometry, shallower relief goes to the textures; chamfer every edge players see, never a face that meets the next
   bay). kit_status = modelled.
3. UVs: UV0 by uv_audit.tile_project(pieces, tile_m=1.0, material="M_EXT_*") (512 px at 512 px/m), never Cube
   Projection; UV2 on every render mesh, packed per mesh for its own lightmap square at 40 texels/m (the per-mesh
   sizing in the stages reference, pasted below). kit_status = uv.
4. Textures: M_EXT_Brick and M_EXT_Stone at 512, base colour, normal and metallic-smoothness, weathered, inside the
   look targets; pbr_check.py --tiling clean (tile_flatten.py when it fails). kit_status = textured.
5. Through the MCP: integrate(r"//work/T-FAM-EXT/KIT_EXT.blend", [the EXT pieces], materials="work"); if it refuses,
   return blocked with its message. Export one FBX per piece to export/fbx/EXT/ with blender-to-unity's batch export;
   kit_status = exported. changes_since once more, save, save_snapshot.
6. Look-dev renders (EEVEE, each material's own nodes) of the pieces close up and from the spec views square_north
   and square_east, in neutral light and in the mood light, into world/reports/T-FAM-EXT/.

## Tools and hosts
- Blender CLI: C:/Users/me/.blender/blender-5.2.2/blender.exe, headless on the work file only.
- Blender MCP (execute_blender_code) for MASTER.blend: changes_since, checkout, integrate, save, save_snapshot.

## Checks (run them yourself before you report complete)
- M1 names, identity transforms, pivot bottom-left, extents match Size; M2 LOD0 <= 800 tris; M3 no n-gons, no edges
  shared by 3+ faces, no loose geometry
- U4 a UV2 on every render mesh, inside 0-1, no overlaps, gaps >= 2 texels at each mesh's own square
- X1 materials named and every slot filled; X2 maps load at <= 512; X3 metallic in R, smoothness in A, OpenGL normals
- E1 one FBX per piece; E2 a re-import is at scale 1, rotation 0, the piece's size; E4 two UV channels per mesh

## Fallbacks
- No uv-unwrapping: Smart UV Project, margin method Fraction, island margin half each mesh's gap.
- No pbr-texturing: the Blender procedural route in the orchestration skill's texturing reference (pasted below).
```

## Filled essentials for the other tasks

Expand each into the template: these are the parts that differ per task. Writes are always the task's row in the
`stages.md` write table, copied into the ledger's `writes`. Each `Checks:` list is the task's whole row in
`vrchat-world-qa`; with `world.qa: fast` the builder and QA hold it to the hard ones.

**Stages 1-3, T-PLAN (planner).** Goal: mockups if `world.mockups` is true, then a spec that validates with every
piece, family and assembly complete, diagrams generated, every later task drafted into
`world/briefs/draft-tasks.yaml`. Load: none. Paste `world-spec.md` (and point to `example-spec.yaml`), from
`stages.md` the task-id, dependency and write tables, from `ledger.md` the `tasks[]` fields, `mockups.md` when there
are mockups, and the script commands: `spec_validate.py world/spec.yaml --footprints`, `spec_to_svg.py world/spec.yaml
--out world/diagrams`, `spec_validate.py world/spec.yaml --ledger world/ledger.yaml --draft
world/briefs/draft-tasks.yaml`. A light players switch: also `vrchat-lighting-and-baking`. Checks: S1-S7, P1-P4,
plus C1-C4 with mockups.

**Stage 4, T-GREY (integrator, live Blender or headless).** Goal: MASTER.blend with every zone's envelope in `SHELL`,
every piece as a box collection at its exact extents in `KIT`, every assembly in `ASM`, the `PLACEMENTS` layout and
scale figures in `REF`; `audit_kit` clean; walkthrough renders and plan and elevation overlays in
`world/reports/T-GREY/`. Load: `blender-kit-library`. Paste the kit rules from `stages.md` and the
`kit_library.py` path. Checks: B1-B8.

**Stages 5-9, T-FAM-STR (kit artist, after the look gate).** As the filled example, but on a work file only: checkout
headless from the MASTER.blend on disk, model, unwrap, texture and export there, and leave the work file for
`T-DRESS`; no look-dev renders. Start from the approved look (the lead family's materials and the gate's notes). A
trim family fixes its strip layout in `blender/substance/<FAMILY>/layout.md` before its UVs. Checks: M1-M8, M10,
U1-U7, X1-X10, E1-E4.

**Stages 5-9, T-FAM-SHELL (kit artist, after the look gate).** Goal: every zone's `SHL_` objects finished in place on a
work file (`checkout(work, ["SHELL_<Zone>", ...])`): final geometry, UV0 and a UV2 packed for each object's own
footprint, the finished material from `zones[].shell[].material`, one FBX per zone in `export/fbx/SHELL/`. It never
moves an object to `PLACEMENTS` or deletes the envelope. Checks: M3-M6, B8, U1-U7, X1-X5, E1-E4.

**Stage 8, T-DRESS (integrator).** Goal: every family's and the envelope's work file integrated into MASTER.blend
(`materials="work"`), every piece `kit_status = exported`, assemblies checked with final pieces and sockets added,
props and dressing placed within budget, variants ordered so no two identical ones touch, breakers at irregular
spacing on long runs. Load: `blender-kit-library`. Checks: A1-A5, M9.

**Stage 10, T-UNITY (Unity integrator).** Goal: import (one folder, FBX and prefab variant per piece, family materials
in `_Shared/`, `KitImport.cs` and `ShellImport.cs`, `Check()` output in the report), placement sync (assemblies, then
`PLACEMENTS`), VRChat setup (layers and collision matrix first, then descriptor, spawns, respawn height, reference
camera, colliders, static flags, instancing, mirrors at their slots, off, Reflect Layers Player and
MirrorReflection), and the Android and iOS overrides. Paste stage 10 of `stages.md`. Load: `blender-to-unity`,
`blender-unity-placement-sync`, `vrchat-world-sdk-setup`, `unity-batching-and-instancing`, `vrchat-texture-and-vram`.
Conflicts go to the master. Checks: N1-N8.

**Stage 11, T-LIGHT (lighting artist).** Goal: baked lighting within `budgets.lightmap`, avatars lit everywhere, every
lightmapped renderer keeping its UV2 gaps (paste the `--footprints` table), occlusion culling baked, lights
following `look.lighting_mood`; preview bakes while iterating, one final bake. A zone with `lighting_states`: paste the
lighting-states list from `stages.md`. Load: `vrchat-lighting-and-baking`. Checks: L1-L7.

**Stage 12, T-UDON (Udon developer).** Goal: every system in `interactivity`, synced as specified, no `Update()`, each
pressed once in ClientSim before reporting. Load: `vrchat-udon`; `vrchat-lighting-and-baking` for a light switch.
Checks: I1-I4.

**Stage 13, T-SHIP (optimiser).** Goal: every budget measured and met (PC measured, mobile estimated, then each
platform built and measured for real, the 100 MB limit on mobile), SDK validation and console clean on every
platform, ClientSim walk passed, publish fields drafted, the reports written, the build target back on Windows;
uploads and on-device tests listed for the user. Geometry or UV problems go back as `T-FAM-<FAMILY>-<n>` tasks. Load:
`vrchat-world-optimization`, `vrchat-world-sdk-setup`. Checks: O1-O5.

**Any stage after 4, T-RENAME-EXT-DOOR-2X3-A (integrator).** Goal: the piece renamed, and its FBX and Unity asset
once they exist: its collection renamed in MASTER.blend, which every instance follows. Never deleted and re-placed, so
placement ids survive; after stage 10, a placement merge that carries the rename into Unity. Ordering: `stages.md`,
"Dependencies". Load: `blender-kit-library`, `blender-unity-placement-sync`. Checks: B2-B3, M9 (every earlier
placement keeps its id, position and rotation), and N4-N5 after stage 10.
