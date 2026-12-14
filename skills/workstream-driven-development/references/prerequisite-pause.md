# Pausing for a Prerequisite

Use when a workstream in progress turns out to need another change merged first: work the current workstream cannot or should not absorb, with its own acceptance boundary (for example, a worker reports `BLOCKED` because something it needs does not exist yet). The operator decides between:

- **Pause:** build the prerequisite as its own workstream first, then resume this one with its remaining slices re-planned.
- **Defer:** this workstream can meet its acceptance without it; finish this one first and do the prerequisite after. Any slice that needs the prerequisite (such as a `BLOCKED` one) is removed from or re-scoped in `slices.md` with the operator's consent; a change to `brief.md` needs their approval. If that slice has work past the restart point, first append `Deferred prerequisite — <title> (slice <ID>; work saved at <wip branch>; reset to <restart7>)` to `<workspace>/progress.md` (WIP branch name chosen as in Pause step 1), then save it, reset and set its records aside as in Pause steps 2–4; that slice's state lines and annotations written before this line no longer apply, on resume or in the final review. Record the deferral durably: append `Deferred prerequisite: <title>` to `<folder>/log.md` and commit it; the finish reports it ([final-review.md](final-review.md)). Execution of this workstream then continues.

Pause is available only while a slice is in progress or between slices. Once every slice is `complete` (final review, end smoke), there is no pause: follow those steps' stop-for-operator-direction rules, and the operator may defer the prerequisite.

The rest of this file is the pause path. It relies on the ledger: completed slices stay as they are; only slices that are not `complete` are revisited.

**Restart point:** the latest of the last `complete` line's `<head7>`, the `<h7>` of the latest `Re-planned after prerequisite` line, and the commit that recorded the latest `Deferred prerequisite:` line in `log.md` (with none of these: the `Pre-flight:` commit). It is also the `BASE` of the next slice with no state line.

## 1. Pause

Get the operator's OK before step 1: the pause resets the branch. If they decline, nothing has changed. `<ID>` is the slice in progress, or, between slices, the next slice that is not `complete`.

1. **Record it first.** Choose the WIP branch name, `wip/<slug>-<ID>` (add `-2`, `-3`, … if that branch exists from an earlier pause), or `none` when there are no commits past the restart point and no uncommitted changes. Append to `<workspace>/progress.md` the workstream-level line `Paused for prerequisite — <title> (slice <ID>; base <base branch>; work saved at <wip branch>; reset to <restart7>)`, where `<base branch>` is the branch this workstream merges into.
2. **Save the slice in progress.** In the isolation unit, create the WIP branch at `HEAD`, switch to it, commit any uncommitted changes there by explicit path (list them with `git status --porcelain -uall`), then switch back to `ws/<slug>`. Skip when it is `none`.
3. **Reset to the restart point.** Confirm the WIP branch holds the slice's commits and changes, then `git reset --hard <restart point>`. Only completed slices (and any earlier re-plan) remain on `ws/<slug>`.
4. **Set aside the slice's workspace files.** Move `<workspace>` files written for that slice's attempt (such as `findings-<ID>.md`) into `<workspace>/paused-<ID>/` (same suffix as the WIP branch), so resume cannot route from them. Move that slice's lines in `p2p3.md` and `red-gaps.md` there too; its ledger annotations (`Ruling (user)`, `⚠️ resolved`) written before the pause line that names it no longer apply, here or in the final review.
5. **Leave the unit.** The tree is clean, so switching to the base branch is safe in branch mode; in worktree mode leave the worktree as it is. Do not change this workstream's `brief.md` or `log.md`.

Only after this step, if the workstream belongs to a milestone, add the prerequisite's line above this one in the milestone file and commit it on the base branch (`solopowers:planning-milestones`, Workstreams in a Milestone). Then the prerequisite goes through `solopowers:workstream-brainstorming` and `solopowers:workstream-driven-development` from the base branch like any workstream, and merges.

## 2. Resume and Re-plan

On resume ([resuming.md](resuming.md)), a `Paused for prerequisite` line with no later `Re-planned after prerequisite` line routes here, before any per-slice routing. Every step is safe to repeat after an interrupted session.

0. **Finish an interrupted pause.** If a merge is in progress (`MERGE_HEAD` exists), go to step 2 and finish it. If `ws/<slug>` already contains a merge of the base branch past `<restart7>`, the pause finished; go to step 1. Otherwise, if it has commits past `<restart7>` or uncommitted changes, redo Pause steps 2–5 (the WIP branch already exists if step 2 ran; do not overwrite it); if it is clean at `<restart7>` but `findings-<ID>.md` or the slice's `p2p3.md`/`red-gaps.md` lines are still outside `paused-<ID>/`, redo step 4.

1. **Find and confirm the prerequisite.** Identify its folder: in a milestone, the `brief.md` tagged with the prerequisite's line; otherwise ask the operator to confirm which folder matches the pause line's title. It must be merged on the pause line's base branch with `**Status**: Done`; if not, tell the operator and stop.
2. **Merge, never rebase.** Unless that base branch is already merged, `git merge <base branch>` into `ws/<slug>`; rebasing breaks the ledger's recorded commits. Resolve conflicts, then run the `slices.md` **Final verification** commands; if they fail, stop and ask the operator.
3. **Re-plan the remaining slices.** Dispatch a `document-writer` subagent (standard tier if selectable, [document-writer-prompt.md](../../workstream-brainstorming/document-writer-prompt.md)) in re-plan mode, which overrides the prompt's create rules: edit only the slices in `slices.md` that are not `complete`, against what the prerequisite delivered; never touch `log.md`; keep `brief.md` as it is (including any `**Milestone**` line) unless acceptance or decisions changed. Fill its Milestone slot from the brief's `**Milestone**` line, if any. Give it the prerequisite's folder and merged diff, the ledger's completed slices (never to be changed), and the WIP branch as reference only. Slices may change, be split or merged, or stay as they are; keep each unchanged slice's ID and give new slices IDs not used before.
4. **Review.** Dispatch the internal `document-reviewer` ([workstream-document-reviewer-prompt.md](../../workstream-brainstorming/workstream-document-reviewer-prompt.md), strongest tier if selectable). Tell it which slices are `complete`: they are frozen history, reviewed only as context; it reviews the other slices against them and the merged code, and never asks for changes to a completed slice. Revise until `Approved`. If `brief.md` changed, the operator approves it.
5. **Commit and record.** Commit any folder changes the writer left uncommitted, by explicit path (there may be none). Then append `Re-planned after prerequisite (at <h7>)` to `progress.md`, where `<h7>` is `HEAD` after the merge and any re-plan commits.
6. **Continue.** State lines and annotations written before the latest `Re-planned` line are ignored for slices that are not `complete` (they count as having no state line); lines written after it route normally, and the first one's `BASE` is `<h7>`, so the merged prerequisite never appears in a slice review. The implementer may read the WIP branch for reference; it does not reapply it.

**Final review:** after a prerequisite merge, `MERGE_BASE` is the current `git merge-base <base branch> HEAD`, not the original fork point, so the final review does not re-review the prerequisite.

Keep the WIP branches until the workstream finishes; the operator may then delete them.
