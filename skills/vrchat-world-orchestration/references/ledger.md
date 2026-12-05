# The ledger

`world/ledger.yaml` is the master agent's memory. A new session reads it and knows the stage, what is done, what is
in flight, what the user decided and what is waiting on them. Start from `../templates/ledger.yaml`. Only the master
writes it; subagents return report blocks that the master merges. Write it **before** each dispatch and **after** each
return, so a crash never loses a decision.

## Fields

| Field | Meaning |
|---|---|
| `version` | `1` |
| `world` | The world's name (`world.name` in the spec) |
| `stage` | The stage the master is working on |
| `updated` | UTC time of the last write |
| `intake` | What the spec does not hold: `world_root` (the folder with `world/`, `blender/`, `export/`), `brief` (the user's request in their words), `answers` (their intake replies, verbatim), `skills_declined` (skills the user chose not to install: QA marks the checks that need them not-run, owner user). The answers themselves live once, in the spec's `world` and `tools` |
| `gates.<name>` | `greybox` and `look` (`SKILL.md`, "Gates"): `status` (`pending`, `approved`, `changes-requested`), `after` (`[QA-GREYBOX]`, `[QA-LOOK]`), `by` (the user, or `master (proxy)` with `world.gates: auto`), `at`, `notes` with the user's words (or the proxy's summary), `history` (earlier decisions, kept when the gate re-opens), `reopened_by` (the task whose output re-opened it, which may run under it; null otherwise). On approval the master also copies `world/spec.yaml` to `world/spec.approved.yaml`, so a re-open can be diffed |
| `tasks[]` | `id`, `stage`, `title`, `role`, `deps` (task ids or `gate:<name>`), `writes`, `status`, `attempts` (1 at the first dispatch, +1 after each QA fail; a crash or a `partial` or `blocked` return does not count), `brief`, `report` (a `QA-` task's report is its `verdict.yaml`), `recheck` (a `QA-` task after a fail: the check ids it runs again; empty runs them all) |
| `flags.generated_assets` | Every prop made with `generate_3d` or imported from a library, and every library material or HDRI a texture uses: piece or material, source, licence, task |
| `flags.open_conflicts` | Unresolved placement-sync conflicts waiting on the user |
| `flags.user_actions` | What only the user can do, open until done: installs, sign-in, uploads, on-device tests, proxy-approved gates to review: `{what, why, task, since}` |
| `flags.backlog` | Every failure and note left for the user instead of a retry (`SKILL.md`, "Backlog, not loops"): `{task, check, measured, fix, since, status}` (`open`, `picked` for a `T-POLISH` task, `done`). The master mirrors it as a readable list in `world/backlog.md`, newest last, grouped by task |
| `log` | Append-only events: dispatches, returns, verdicts, gate decisions, escalations, spec changes, user actions. Every `at` is read from the system clock in UTC (`date -u +%Y-%m-%dT%H:%M:%SZ`, or `Get-Date -AsUTC -Format o`), never estimated |

`writes` lists the files and folders the task alone may write (folders end in `/`; the validator treats a folder as
holding every path inside it either way), plus `@unity` / `@blender-live` when it drives that editor. Paths are
relative to the world folder, or to the Unity project for `Assets/` and `ProjectSettings/`; the per-task paths are
in `stages.md`.

## Task lifecycle

```
todo -> running -> done
                     \-> failed (a QA milestone failed a blocker) -> running (attempt + 1) -> done
                                                                  \-> still failing: backlogged, done (or escalated when
                                                                      the next task cannot run without it)
blocked: its builder waits on a user action (in flags.user_actions), or a dependency was escalated;
         a held task (under a gate that is pending or changes-requested) stays todo
skipped: not needed (say why in the log)
```

A task may start when every dependency is `done` and every gate it reaches through its dependencies is `approved`.
Under a gate that is `pending` or `changes-requested`, every task downstream that has not started is **held**: it
stays `todo`, except the gate's `reopened_by` task, which is re-dispatched with the requested changes. A task already
running when its gate re-opens finishes (its dependants stay held); one whose session died goes back to `todo` with
the same attempt number until the user approves.

| Moment | Master does |
|---|---|
| Dispatch | Write the brief; set `running`; `attempts += 1` only on the first dispatch and after a QA fail; log it. Dispatch every ready task whose `writes` do not overlap in one message |
| Builder returns `complete` | Save its report block to `report`, set `done`, log it, dispatch what it unblocked; self-checks it reports as still failing go to the backlog |
| Builder returns `partial`, the gap its own | Send it straight back with the gap (`SendMessage` while it is alive), same attempt; log it |
| Builder returns `partial` or `blocked` on something only the user can do (an install, a sign-in, a permission refusal, a file only they can export) | Save the report, set `blocked`, add the action to `flags.user_actions`, log it |
| QA `pass` / `pass-with-notes` | Set the `QA-` task `done`; its notes into `flags.backlog` and `world/backlog.md`; release what waits on it (or the gate) |
| QA `fail`, `fast` | Every failed check that is not a blocker (`SKILL.md`, "Backlog, not loops") goes straight to the backlog, its task stays `done`. Each task with a failed blocker: set `failed`, send its `fixes` back (attempt + 1) to the builder with `SendMessage` while it is alive, else a fresh brief with a `## Fix` section; the `QA-` task goes back to `todo` with `recheck` set to those blocker ids. No blocker failed: the `QA-` task is `done` |
| A blocker fails again after its fix round (`fast`) | Backlog it, set the task `done`, log it, and go on when the next task can still run; when it cannot, set the task `escalated` and ask the user (accept it, change course, or one more round with their direction) |
| QA `fail`, `strict` | Every failed blocking check is sent back as above, up to two fix rounds, then `escalated`. Overwrite the verdict file each time; the log keeps the history |
| QA `incomplete` | `fast`: log the `not_run` checks, carry them to the next milestone's brief, set the `QA-` task `done`; after the last milestone they go to the backlog (to `flags.user_actions` when only the user can run them). `strict`: keep the `QA-` task `todo` and re-dispatch it once what each `not_run` entry `needs` is available (the user is asked through `flags.user_actions` when it is theirs). Never back to a builder |
| Deviation accepted | The user (or the master as their proxy, with `world.gates: auto`) accepts a result outside a check: log `{at, event: "deviation accepted: <task> <check>: <what>, by <who>: '<their words>'"}` and list it in the next QA brief; QA marks that check `waived`, citing the entry's `at` |
| Gate approved | Set `status: approved`, `by`, `at`, `notes`; copy `world/spec.yaml` to `world/spec.approved.yaml`; clear `reopened_by`; release the held tasks |
| Gate `changes-requested` | Set the gate's `notes` to the user's words. The tasks that produce what changes go back to `todo` with `attempts: 0` (attempts count QA failures against one intent, and the intent changed); log the old count. Re-dispatch them with the requested changes in the brief, QA again, then ask at the gate again. After `T-GREY` a finished task is never sent back: the change gets new tasks (`world-spec.md`, "Changing the spec") |
| Gate re-opened (a later change touches what it approved: `world-spec.md`, "Changing the spec") | Append `{status, by, at, notes}` to the gate's `history`, set `status: pending` and `reopened_by` to the task whose output re-opened it, and ask the user with the change (`diff world/spec.approved.yaml world/spec.yaml`). Every task downstream that has not started is held |
| A piece renamed after `T-GREY` | Add a `T-RENAME-<PIECE>` task (`stages.md`: its id, writes and ordering; `subagent-briefs.md`: its brief): the collection renamed, never deleted and re-placed, then the FBX, the Unity asset and a placement merge, so placement ids survive |
| The user changed MASTER.blend | Found by a task's `changes_since` (or at resume): the task keeps the user's edits and reports them; when it would have to change the same thing, it returns `blocked` and the master asks the user (`flags.user_actions`). Log what the user changed |
| User action done | Remove it from `flags.user_actions` and log it. A task `blocked` on it: re-dispatch its builder (same attempt number, with what the earlier run left in the brief) |
| Session dies | `SKILL.md`, "Resume" |

## Checks

From the world folder, with the venv that has PyYAML (`mechanics.md`):

```
.venv/Scripts/python <this skill>/scripts/spec_validate.py world/spec.yaml --ledger world/ledger.yaml --mermaid world/diagrams/tasks.mmd
```

It rejects duplicate ids, unknown dependencies or gates, cycles, and two tasks that could run at once writing the
same file or folder; it warns when a task of stage 5 or later does not wait for `gate:greybox` (stage 8 or later, and
every `T-FAM` the look gate does not wait for: `gate:look`), directly or through its dependencies, and notes a build
task that no QA milestone checks. Run it when the task list changes, not at every dispatch. Check the planner's draft
merged in memory with `--draft world/briefs/draft-tasks.yaml`, then merge it into the ledger. A later re-draft is
checked the same way: a draft task replaces the ledger task with the same id, with a NOTE.
