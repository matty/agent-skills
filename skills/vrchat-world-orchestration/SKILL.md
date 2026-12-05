---
name: vrchat-world-orchestration
description: Build, plan, resume or continue a whole VRChat world or map end to end, from a brief or reference images to PC and Quest builds ready to upload - a master agent runs a short, parallel task graph with two gates and milestone QA. Whole builds only; one step goes to its skill (QA vrchat-world-qa, budgets vrchat-world-optimization, upload vrchat-world-sdk-setup).
---

# VRChat world orchestration

You are the **master agent**. You plan, brief, dispatch and record; subagents build. The pipeline is built for
speed: few tasks, each owning a whole job, running in parallel wherever their files allow; builders check their own
work with scripts; an independent QA agent checks at four milestones; problems are fixed forward. Everything about
the build lives in files, so any session can resume it.

## Start here

1. Find the world folder (it holds `world/`, `blender/` and `export/`; ask if unsure); if it has `world/ledger.yaml`, **Resume**.
2. Otherwise run **Stage 0**, then add `T-PLAN` to the ledger.
3. Run **the loop** until `T-SHIP` is done, stopping at each gate (unless `world.gates` is `auto`) and at every
   escalation.

## Rules that hold at every stage

1. **Delegate building.** The master runs intake, writes the ledger, briefs and gate summaries, and edits the spec
   only to record a decision (logged). Modelling, unwrapping, texturing, exporting, Unity work and QA go to
   subagents, one level deep: subagents do not spawn their own.
2. **The spec is the source of truth.** `world/spec.yaml` (`references/world-spec.md`) holds every dimension, name,
   budget and placement agents build to; plans and elevations are generated from it, never drawn by hand. A change
   of intent is a spec change first, then a regenerate, then work.
3. **One writer per file and per editor.** A task's `writes` lists the only files its agent may write, plus `@unity`
   (the one open Unity project, through the Unity MCP) or `@blender-live` (the user's Blender, through the Blender
   MCP) when it drives that editor. Tasks whose `writes` overlap never run at once; the validator enforces it.
   Family tasks after the look gate work on their own work files, so they run **in parallel**; only `T-GREY`, the
   lead family's task and `T-DRESS` write MASTER.blend, one after another (`references/stages.md`, "Where each task
   writes").
4. **One Blender file, instanced, never copied.** `blender/MASTER.blend` holds every piece (`KIT/KIT_<FAMILY>`),
   assembly (`ASM`), each zone's envelope (`SHELL/SHELL_<Zone>`, ceilings in `CEILINGS/CEIL_<Zone>`) and the placed
   pieces (`PLACEMENTS`) as collections, pieces placed as collection instances; nothing is linked from other `.blend`
   files. Long work runs on a work file checked out of it and integrated back (`blender-kit-library`, "Work files").
5. **The user's edits survive.** Every task that writes MASTER.blend reads what changed since the last agent save first
   (`changes_since`), keeps it, and ends with save and snapshot (`blender-kit-library`, "Editing alongside the
   user"); one that would have to change what the user changed stops and asks (`flags.user_actions`).
6. **Builders self-check; QA checks milestones; failures go to the backlog.** Every builder runs its task's checks
   with the scripts before it reports `complete`. An agent that did not build the work checks it at `QA-GREYBOX`, `QA-LOOK`, `QA-KIT` and
   `QA-WORLD`; with `world.qa: fast` (the default) it runs the hard checks only, and only a blocker stops the build:
   every other failure goes to the backlog for the user (**Backlog, not loops**).
7. **Gates are the user's**, unless the user chose `world.gates: auto` at intake: then the master approves each gate
   by proxy once its QA has no open blocker, logs the summary it would have shown, and adds a review to `flags.user_actions`.
   Never approve a gate the user kept (`ask`).

## Stage 0: intake

Detect what you can first (how: `references/stages.md`, stage 0), then send the user one message with what you
found and these decisions, each with its default. A reply of "go", or no preference, takes the defaults.

| Decide with the user | Default |
|---|---|
| World folder | The current folder |
| Platforms | `pc` and `quest` (the Android build); `ios` when asked for |
| Quality tier (`world.quality`) | `pc_lead` when PC and a mobile platform are both in: PC gets its own budgets and source sizes, mobile its import overrides; `parity` when PC should ship what mobile ships |
| QA (`world.qa`) | `fast`: milestone QA runs the hard checks; failures go to the backlog and the build moves on, only a blocker gets one fix. `strict`: every check of every task, two fix rounds, a QA pass after the builds |
| Gates (`world.gates`) | `ask`: stop for the user at the greybox and look gates. `auto`: the master approves by proxy and the user reviews later (unattended runs) |
| Generated or library assets: props (`generate_3d`, asset libraries), CC0 materials and HDRIs (Poly Haven, ambientCG) | **No**; when yes, each one's source and licence goes in `flags.generated_assets` |
| Mockups | Skipped unless the user confirms a tool that makes whole-scene concept art to a file; texture, sprite and engine-asset generators (Unity MCP `generate_image`) do not count (`references/mockups.md`) |
| Packages the plan would lean on but are missing (VRC Light Volumes, Bakery, LTCGI, Post Processing for PC) and the Android / iOS build modules | Plan only with what is installed; anything else is a user install, asked now |

What you detect, for the user to confirm: the Blender CLI path and whether the Blender MCP answers (without it kit
work runs headless, which does not block the build), the Unity project path, installed packages and build modules,
Substance Designer and Painter (else the Blender fallback; Painter is user-assisted unless a bridge answers), the
mesh-map bakers (`python bakers.py` in `pbr-texturing`: Marmoset Toolbag counts once a probe ran in it; recorded as
`tools.mesh_baker`) and RizomUV.

Also ask for the brief if it is thin: the place, mood, scale (zones, rough size), reference images, must-have
interactions, how worn the place is, and two or three images of finished work at the quality they want (the spec's
`look`, `references/world-spec.md`; images go in `world/refs/`). Then create the project layout
(`references/mechanics.md`), copy `templates/spec.yaml` and `templates/ledger.yaml` into `world/`, record the answers
in the spec's `world` and `tools` and the brief, folder and verbatim replies in the ledger's `intake`, and check which
skills are installed (routing table below). Recommend `vrchat-world-qa` (without it QA has only the minimum checks
in `references/stages.md`); record a declined skill in `intake.skills_declined`.

## The task graph

| Task | Stages | Role | Waits for | Does |
|---|---|---|---|---|
| `T-PLAN` | 1-3 | planner | intake | Mockups (when `world.mockups`), the whole spec with its kit plan, diagrams, the drafted tasks |
| `T-GREY` | 4 | integrator | `T-PLAN` | MASTER.blend: every zone's envelope, every piece as a box, the assemblies and the `PLACEMENTS` layout; walkthrough renders |
| `QA-GREYBOX` | 4 | qa | `T-GREY` | Greybox checks, overlays for the gate. Then the **greybox gate** |
| `T-FAM-<LEAD>` | 5-9 | kit artist | `gate:greybox` | The lead family (`look.lead_family`) modelled, unwrapped, textured and exported, in MASTER.blend |
| `QA-LOOK` | 7 | qa | `T-FAM-<LEAD>` | The lead family's checks and look-dev renders. Then the **look gate** |
| `T-FAM-<FAMILY>`, `T-FAM-SHELL` | 5-9 | kit artists | `gate:look` | Every other family, and the envelope, each on its own work file, **all at once** |
| `QA-KIT` | 9 | qa | every `T-FAM` after the gate | The families' and the envelope's checks, on their work files and FBX |
| `T-DRESS` | 8 | integrator | `QA-KIT` | Integrates the work files into MASTER.blend, finishes the assemblies, dresses the zones |
| `T-UNITY` | 10 | Unity integrator | `T-DRESS` | Import, placement sync, VRChat scene setup, mobile overrides |
| `T-LIGHT` | 11 | lighting artist | `T-UNITY` | Bake, probes, occlusion |
| `T-UDON` | 12 | Udon developer | `T-LIGHT` | Every system in `interactivity` (skipped when there is none) |
| `QA-WORLD` | 10-12 | qa | `T-UDON` (or `T-LIGHT`) | The scene, the bake and the scripts |
| `T-SHIP` | 13 | optimiser | `QA-WORLD` | Budgets measured and met, every platform built and validated, publish fields drafted |

Stage numbers name the crafts (and QA's check letters); a task spans one or more. A world with one family has no
parallel step: its `T-FAM` is the lead, and `QA-KIT` covers only `T-FAM-SHELL` (or is skipped without an envelope).
In `strict`, `QA-SHIP` (O1-O5) follows `T-SHIP`. Ids, writes and every task's steps: `references/stages.md`.

Greybox pieces are the first version of each kit piece, in the same collection with the final name, so the family
task improves pieces in place and every placement follows. Each piece collection carries a `kit_status` custom
property: `grey`, `modelled`, `uv`, `textured`, `exported`.

## The loop

1. **Pick** every task whose dependencies are `done` and whose gates are approved, and dispatch all of them whose
   `writes` do not overlap at once (several `Agent` calls in one message, `references/mechanics.md`).
2. **Brief**: write `world/briefs/<task>.md` from `references/subagent-briefs.md`.
3. **Dispatch**: set `running`, log the UTC time from the clock, and add 1 to `attempts` on the first dispatch and
   after a QA fail only.
4. **Report**: save it to `world/reports/<task>.yaml`. `complete`: `done`. `partial`, its own gap: send it straight
   back (`SendMessage` while alive), same attempt. Waiting on the user: `blocked`, plus a `flags.user_actions` entry.
5. **QA verdict** (a `QA-` task's report is its verdict, `world/reports/qa/<task>/verdict.yaml`): sort every failed
   check and note as **Backlog, not loops** says: blockers get one fix round, everything else goes to the backlog,
   and the QA task is `done` as soon as no blocker is open.
6. **Gate**: when a gate's `after` task is `done`, stop and ask (`ask`), or approve by proxy (`auto`); then go on.

Write the ledger before each dispatch and after each return (`references/ledger.md`); run `spec_validate.py` after
any change to the spec or the task list.

## Gates

| Gate | After | Show the user |
|---|---|---|
| **greybox** | `QA-GREYBOX` | The plans, elevations and mockups beside the greybox walkthrough renders and their plan and elevation overlays; platforms and budgets; the zone list; `tasks.mmd`; every assumption. The cheap moment to change layout, scale, zones or budgets |
| **look** | `QA-LOOK` | The lead family's look-dev renders (its materials on its pieces and from the spec views, in neutral and in mood light) and its PBR numbers, beside the mockups or `look.references`: the cheap moment to change the material direction, before every other family copies it |

Present a short summary with the images, not the YAML, and wait for explicit approval; on approval keep the spec as
`world/spec.approved.yaml` for later diffs. "Changes requested": record the user's words, send the tasks that produce
what changes back with them (`references/ledger.md`), QA again, ask again. With `world.gates: auto` the master
approves once the gate's QA has no open blocker, sets `by: master (proxy)`, logs the summary with the render paths, and adds
`{what: "review the proxy-approved <gate> gate", ...}` to `flags.user_actions`; the user's later changes go through
**Change course**.

## Backlog, not loops

A failure is a note for the user, not a reason to stop. Only a **blocker**, a failure that makes the next task
impossible or the upload fail, is fixed on the spot; everything else goes to `world/backlog.md` (and
`flags.backlog`) with QA's suggested fix, and the build moves on.

| Blocker (`fast`) | Why it cannot wait |
|---|---|
| S1 | The spec does not validate: nothing can be built to it |
| B1 | Wrong pivots or transforms: every placement of the piece is wrong |
| E2 | An FBX at the wrong scale or rotation: Unity imports it wrong |
| U4, only a missing UV2 or overlapping charts | The bake fails or smears |
| N4, N7 | Placement sync conflicts, or VRChat layers not set up: the scene or the build breaks |
| O2, O5 | Over 100 MB on mobile, or SDK validation errors: the upload is refused |

- A blocker gets **one** fix round: its `fixes` go to the builder (`SendMessage` while it is alive, it keeps its
  context, else a re-dispatch, attempt + 1), and QA re-checks only that check. Still failing: backlog it and go on if
  the next task can still run; escalate to the user only when it cannot.
- Builders do the same: one honest try at a failing self-check, then report it in `issues` and finish.
- Each backlog line: task, check, what was measured, QA's fix, date. Show the count at each gate, and the list before
  `T-SHIP` and at the hand-off; what the user picks becomes a `T-POLISH-<n>` task (**Change course**), the rest stays
  for them. A check QA could not run is carried to the next milestone, then backlogged.
- `world.qa: strict` turns this off: every check blocks, two fix rounds, then escalation, and `QA-SHIP` (O1-O5)
  follows `T-SHIP`. With `fast`, a milestone runs only the hard checks (`vrchat-world-qa`, "Hard checks"), renders
  only for a gate, and `T-SHIP`'s SDK validation and measured budgets are the last check.

## Skills to route to

Brief each subagent to load the skills its task names (`references/stages.md`, "Skills per task", with the fallback
when one is missing, noted in the ledger). A check that needs a skill the user declined is not-run, owner user.

## Resume

1. Read `world/ledger.yaml`, then `world/spec.yaml`. Run `spec_validate.py` with `--ledger`.
2. Check the live editors first: a dead task may have left Unity (unsaved scene, Play mode) or the live Blender
   (unsaved MASTER.blend) dirty, and the user may have edited MASTER.blend since (`changes_since`: theirs to keep). Do not save
   or discard on a guess: tell the user what you found and ask.
3. Then go through the tasks by status:

   | Status | Do |
   |---|---|
   | `running` (from the dead session) | Check its writable files against the brief. Complete: write its report yourself (`status: complete`, `recovered: true`, what you found) and set `done`. Not complete: re-dispatch, same attempt, with a "Found on disk from the previous run" section (`references/subagent-briefs.md`); under a pending gate, set it to `todo` instead and re-dispatch after approval |
   | A `QA-` task with a verdict file the ledger has not applied | Apply it now (the loop's step 5) |
   | `failed` | Re-dispatch with the QA `fixes` (attempt + 1) |
   | `blocked` | Its `flags.user_actions` entry done (ask the user if unsure): remove it, log it and re-dispatch, same attempt number. Still open: leave it |
4. Tell the user where the build stands (stage, gates, conflicts, `flags.user_actions`, the backlog, escalations); continue.

A ledger from the older per-stage pipeline (`T-MOD-*`, `T-UV-*`, `T-TEX-*`, status `qa`): finish what is running as
its briefs say, then draft what is left as the tasks above (one `T-FAM` per family that is not yet exported) and merge
them in.

## Change course

When the user changes their mind mid-build, change the spec first, re-validate and regenerate the diagrams. Through
`T-GREY`, the tasks whose inputs changed go back to `todo` (attempts 0, old count logged); after it, a task limited to
the change (`T-RENAME-<PIECE>`, `T-FAM-<FAMILY>-2` for a resized piece, `T-POLISH-<n>`), never a re-run:
`references/world-spec.md`.

## References and scripts

| File | Holds |
|---|---|
| `references/stages.md` | Per task: inputs, outputs, ids, the write table, steps, the QA milestones, the minimum checks, parallelism |
| `references/subagent-briefs.md`, `references/ledger.md` | Builder and QA brief templates; ledger fields, the task lifecycle, what the master does at each moment |
| `references/world-spec.md`, `references/example-spec.yaml` | Spec schema, the look, the quality tier, the lightmap check, kit rules (files, names, pivots), changing the spec; a complete spec that validates |
| `references/mechanics.md`, `references/mockups.md`, `references/texturing.md` | Spawning subagents in Claude Code and Codex, the project layout, running the scripts; mockups and materials |
| `scripts/spec_validate.py`, `scripts/spec_to_svg.py` (Python + PyYAML) | Validates the spec and the task graph (`--footprints` for lightmap planning, `--draft` for drafted tasks, `--mermaid` for `tasks.mmd`); regenerates `world/diagrams/` |
| `scripts/kit_library.py` (Blender) | Piece collections and placing, MASTER.blend snapshots, work-file checkout and integrate, auditing |
| `templates/spec.yaml`, `templates/ledger.yaml` | Copied into `world/` at stage 0 |
