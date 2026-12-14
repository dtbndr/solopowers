# Pausing for a Prerequisite

Use when a workstream in progress turns out to need another change merged first: work the current workstream cannot or should not absorb, with its own acceptance boundary (for example, a worker reports `BLOCKED` because something it needs does not exist yet). The operator decides between:

- **Pause:** build the prerequisite as its own workstream first, then resume this one with its remaining slices re-planned.
- **Defer:** this workstream can meet its acceptance without it; finish this one first and do the prerequisite after.

The rest of this file is the pause path. It relies on the ledger: completed slices stay as they are; only slices that are not `complete` are revisited.

## 1. Pause

Ask the operator before step 2: it resets the branch.

1. **Save the slice in progress.** In the isolation unit, create `wip/<slug>-<ID>` at `HEAD` (`git branch wip/<slug>-<ID>`), switch to it, commit any uncommitted changes there by explicit path (list them with `git status --porcelain -uall`), then switch back to `ws/<slug>`. Skip if the slice has no commits past the last `complete` `<head7>` and no uncommitted changes.
2. **Reset to the last complete slice.** Confirm `wip/<slug>-<ID>` holds the slice's commits and changes, then `git reset --hard <head7>` (the last `complete` line's head; first slice: the `Pre-flight:` commit). Only completed slices remain on `ws/<slug>`.
3. **Set aside the slice's workspace files.** Move `<workspace>` files written for that slice's attempt (such as `findings-<ID>.md`) into `<workspace>/paused-<ID>/`, so resume cannot route from them.
4. **Record it.** Append to `<workspace>/progress.md`: `Slice <ID>: paused for prerequisite — <title> (work saved at wip/<slug>-<ID>; reset to <head7>)`.
5. **Leave the unit.** The tree is clean, so switching to the base branch is safe in branch mode; in worktree mode leave the worktree as it is. Do not change this workstream's `brief.md` or `log.md`.

If the workstream belongs to a milestone, add the prerequisite's line above this one in the milestone file and commit it on the base branch (`solopowers:planning-milestones`, Workstreams in a Milestone). Then the prerequisite goes through `solopowers:workstream-brainstorming` and `solopowers:workstream-driven-development` from the base branch like any workstream, and merges.

## 2. Resume and Re-plan

On resume ([resuming.md](resuming.md)), a last state line `paused for prerequisite` routes here:

1. **Confirm the prerequisite is merged** on the base branch (its `brief.md` `**Status**: Done`). If not, tell the operator and stop.
2. **Merge, never rebase.** `git merge <base>` into `ws/<slug>`; rebasing breaks the ledger's recorded commits. Resolve conflicts, then run the `slices.md` **Final verification** commands; if they fail, stop and ask the operator.
3. **Re-plan the remaining slices.** Dispatch a `document-writer` subagent (standard tier if selectable, [document-writer-prompt.md](../../workstream-brainstorming/document-writer-prompt.md)) to revise only the slices that are not `complete` in `slices.md`, against what the prerequisite delivered. Give it the prerequisite's folder and merged diff, the ledger's completed slices (never to be changed), and `wip/<slug>-<ID>` as reference only. Slices may change, be split or merged, or stay as they are; keep each unchanged slice's ID and give new slices IDs not used before. It changes `brief.md` only if acceptance or decisions changed.
4. **Review.** Dispatch the internal `document-reviewer` ([workstream-document-reviewer-prompt.md](../../workstream-brainstorming/workstream-document-reviewer-prompt.md), strongest tier if selectable) and revise until `Approved`. If `brief.md` changed, the operator approves it.
5. **Commit and record.** Commit the folder changes by explicit path, then append `Re-planned after prerequisite (at <h7>)` to `progress.md`, where `<h7>` is that commit.
6. **Continue.** After a `Re-planned` line, every slice that is not `complete` counts as having no state line, and the first one's `BASE` is `<h7>`, so the merged prerequisite never appears in a slice review. The implementer may read `wip/<slug>-<ID>` for reference; it does not reapply it.

Keep `wip/<slug>-<ID>` until the workstream finishes; the operator may then delete it.
