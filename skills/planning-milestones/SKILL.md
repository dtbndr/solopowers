---
name: planning-milestones
description: "Use when a requested change may be too big for one workstream folder: several parts that each have their own acceptance boundary, parts that must be merged before the next can be designed, or a slice list too long for one final review and one end smoke. Also use when adding a workstream to, or changing, a milestone in docs/milestones/, including when a workstream in progress finds a prerequisite that must merge first."
---

# Planning Milestones

A milestone groups two or more sequential workstreams that serve one outcome. It is a roadmap, not a plan: it names the workstreams and the decisions they share, and each workstream still goes through `solopowers:workstream-brainstorming` and `solopowers:workstream-driven-development` on its own. Keep it light: one short file, one operator approval, then hand off to the first workstream.

## One Workstream or a Milestone

Slice sizing decides how to cut a workstream into slices. It does not decide whether the ask is one workstream. Check that on the whole ask, after exploring context, then re-check once before the workstream folder is written (below):

1. **Existing milestone:** skip this step when the ask is already a line of a milestone (kickoff prompt or `**Milestone**` line). If it matches a line of an Active milestone that is not Done or dropped, treat it as Starting that line (below), not Adding: that continues a workstream already tagged with it, on any branch. A Done or dropped line is not reused; treat the ask as new. Otherwise, if a `docs/milestones/*.md` file with `**Status**: Active` has an Outcome the ask serves, recommend adding it there (Adding one or changing the split, below); if one with `**Status**: Proposed` covers the ask, resume its approval (Writing the Milestone, step 3) instead of writing another. The operator decides; if they decline, go on to step 2, and ask whether a declined Proposed milestone should be removed (`git rm`, as in Approve) so it is not offered again.
2. **Size:** otherwise check the signals below.

It needs a milestone when any of these holds:
- **Separate acceptance boundaries:** two or more parts each have their own happy path and "done", and each could ship and be smoke-tested without the others (e.g. retire provider X; add provider Y; add provider Z).
- **Merge-before-design order:** a later part can only be designed well once an earlier part is merged (e.g. retire the old path first, then build on the leaner codebase).
- **End gates stop covering it:** the slice list is long enough that one whole-branch final review, one end smoke and one `brief.md` screen can no longer judge it coherently.

These do NOT make it a milestone: many files or tests touched by one contract; one cohesive contract that needs many slices; parts that share files or a registry but have a single acceptance boundary.

| Rationalization | Reality |
|---|---|
| "Size is handled by slice granularity" | Slices cut one workstream. A second acceptance boundary is a second workstream. |
| "It's one coherent goal" | The milestone's Outcome holds the goal; each workstream holds one acceptance boundary. |
| "The parts share the registry/keys/tests" | Shared files set the order of the workstreams, not their number. |
| "One branch keeps everything consistent" | Each workstream merges green before the next starts; that is the consistency. |

When none of the signals holds, it is one workstream: continue `solopowers:workstream-brainstorming`. When one holds, recommend a milestone with a one-line reason naming the signal, and show the provisional workstreams (title, what each delivers, the boundary to the next); the operator decides. If they keep one workstream, continue brainstorming where it left off; opt-ins already answered are not asked again.

**Re-check before the writer:** once the approach is settled (and before the playback, when on), sketch the slice breakdown you would hand the writer and check the signals again against it. Raise only a signal that is new since the first check: one the operator already kept as one workstream is settled. No new signal: go on, with no extra turn. A signal: stop and show the provisional workstreams with the recommendation (with playback on, this comes before the playback). On a milestone, that list is the starting Split. There are no further re-checks: no folder exists yet at this point, and if one later turns out too big, the operator invokes this skill and decides what happens to it.

Inside a milestone workstream (its brief has, or will have, a `**Milestone**: M<n>` line), a signal means changing that milestone's split (below), never a new milestone.

## Writing the Milestone

1. **Split:** order the workstreams so each one merges green before the next starts. Retire-then-build and contract-before-consumer usually set the order. Each workstream gets one line: what it delivers, with its number `(k)` as a fixed ID (numbered in order when the milestone is written). Carry over what the brainstorming session already settled (decisions, constraints, rejected options), since each workstream starts in a fresh session: shared ones go in Decisions as they are, and one that concerns a single workstream goes in Decisions prefixed with its number (e.g. `(2) …`), so that workstream's writer copies it into `slices.md`. Opt-ins are asked again per workstream.
2. **File:** write it yourself (no writer or reviewer subagent) at `docs/milestones/M<n>-<topic>.md`, where `<n>` is one more than the highest existing `M<n>` (M1 if none) and `<topic>` is kebab-case. Use the template below; keep it to one screen, about 40 lines, no tables.
3. **Approve:** commit it with `**Status**: Proposed` (explicit path), then ask the operator to review the file. Their approval is the milestone's only gate. Apply requested changes and ask again; on approval set `**Status**: Active` and commit. If the operator rejects it, `git rm` the file and commit, then ask whether to continue `solopowers:workstream-brainstorming` as one workstream where it left off.
4. **Hand off:** give the operator a kickoff prompt for the first workstream in a fenced block, to start in a fresh session:
   ```text
   Use solopowers:workstream-brainstorming for M<n> workstream 1: <title>.
   Read docs/milestones/M<n>-<topic>.md first.
   ```

```markdown
# M<n>: <Title>

**Date**: YYYY-MM-DD
**Status**: Proposed / Active / Done

## Outcome
2-4 lines: what the operator has when every workstream is done.

## Decisions
- <decision shared by the workstreams> — <why>
- (<k>) <decision for workstream k only> — <why>

## Scope
- In: <what the milestone covers>
- Out: <what it explicitly does not>

## Workstreams
Listed in merge order; `(k)` is a fixed ID, never renumbered or reused.
- (1) <title> — <what it delivers>
- (2) <title> — <what it delivers>
```

## Workstreams in a Milestone

The milestone file is a container: it groups and orders workstreams and holds their shared Decisions. It tracks no progress. Each workstream's own `brief.md` `**Status**` is its progress; its `**Milestone**: M<n>` line ties it to the container.

- **Starting one** (`workstream-brainstorming`): read the milestone file first. Look for a `brief.md` already tagged with this line on the base branch and every `ws/*` branch (e.g. `git grep -l -E '^\*\*Milestone\*\*: M<n>, workstream <k>[[:space:]]*$' <base> $(git for-each-ref --format='%(refname:short)' 'refs/heads/ws/') -- docs/workstreams`); if one exists, do not start a second: continue that workstream (when the line was matched from the operator's wording rather than a kickoff prompt or `**Milestone**` line, first name the line and the existing folder and branch, and confirm with the operator) (brainstorming if its brief is not yet Approved, otherwise `solopowers:workstream-driven-development` resume). Do not reopen its Decisions; scope the workstream to its line. Its `brief.md` gets `**Milestone**: M<n>, workstream <k>`, where `<k>` is its line's `(k)` ID. If a line above it in the list (not a lower number) has no `brief.md` with that line's tag and `**Status**: Done` on the base branch, tell the operator before going on: it should be merged first, unless they dropped it.
- **Adding one or changing the split:** the operator decides; edit the Workstreams list and commit. A new line takes the next unused `(k)` (one more than the highest in the list, dropped lines included) and goes where it belongs in the merge order; list position is the order, so numbers may read out of sequence. Never renumber a line. A dropped line stays, marked `(dropped)`. Then follow Starting one for the workstream at hand (including the earlier-lines check) and continue `solopowers:workstream-brainstorming`.
- **Prerequisite found mid-workstream:** when the workstream in progress needs another workstream merged first, the operator decides between pausing and deferring ([prerequisite-pause.md](../workstream-driven-development/references/prerequisite-pause.md)).
  - **Pause:** after that file's Leave the unit step, add the new line above the paused one and commit it on the base branch; its resume re-plans the remaining slices.
  - **Defer:** `solopowers:workstream-driven-development` continues the current workstream. Add the new line below it on the base branch without touching the isolation unit, unless it is already there (from the main checkout in worktree mode; at this workstream's finish in branch mode, prompted by its `Deferred prerequisite:` line in `log.md`), and brainstorm it only after.
- **Closing:** when the operator says the milestone is finished, set `**Status**: Done` and commit.
