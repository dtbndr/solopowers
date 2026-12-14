---
name: planning-milestones
description: "Use when a requested change may be too big for one workstream folder: several parts that each have their own acceptance boundary, parts that must be merged before the next can be designed, or a slice list too long for one final review and one end smoke. Also use when starting a workstream that belongs to a milestone in docs/milestones/."
---

# Planning Milestones

A milestone groups two or more sequential workstreams that serve one outcome. It is a roadmap, not a plan: it names the workstreams and the decisions they share, and each workstream still goes through `solopowers:workstream-brainstorming` and `solopowers:workstream-driven-development` on its own. Keep it light: one short file, one operator approval, then hand off to the first workstream. After that, the operator owns the file.

## One Workstream or a Milestone

Slice sizing decides how to cut a workstream into slices. It does not decide whether the ask is one workstream. Check that on the whole ask, after exploring context, then re-check once before the workstream folder is written (below).

When the ask is already a milestone workstream (kickoff prompt or `**Milestone**` line), go to Starting One. Otherwise, if a committed `docs/milestones/*.md` file with `**Status**: Active` covers the ask (by one of its lines or its Scope), tell the operator which milestone and line, if any (say if that line is `(dropped)`), and any `brief.md` already tagged with that line (search as in Starting One), and let them decide whether this is that line (Starting One, below), a line they add, or separate work.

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

**Re-check before the writer:** once the approach is settled (and before the playback, when on), sketch the slice breakdown you would hand the writer and check the signals again against it. Raise only a signal that is new since the first check: one the operator already kept as one workstream is settled. No new signal: go on, with no extra turn. A signal: stop and show the provisional workstreams with the recommendation (with playback on, this comes before the playback). On a milestone, that list is the starting Split. There are no further re-checks.

Inside a milestone workstream the signals still apply, but a signal never creates a new milestone: tell the operator, and they decide whether to change that milestone's workstreams. Then continue brainstorming where it left off, scoped to the line as it now reads.

## Writing the Milestone

1. **Split:** order the workstreams so each one merges green before the next starts. Retire-then-build and contract-before-consumer usually set the order. Each workstream gets one line, numbered `(k)`: what it delivers. Carry over what the brainstorming session already settled (decisions, constraints, rejected options), since each workstream starts in a fresh session: shared ones go in Decisions as they are, and one that concerns a single workstream goes in Decisions prefixed with its number (e.g. `(2) …`). Opt-ins are asked again per workstream.
2. **File:** write it yourself (no writer or reviewer subagent) at `docs/milestones/M<n>-<topic>.md`, where `<n>` is one more than the highest existing `M<n>` (M1 if none) and `<topic>` is kebab-case. Use the template below; keep it to one screen, about 40 lines, no tables.
3. **Approve:** ask the operator to review the file. Their approval is the milestone's only gate. Apply requested changes and ask again; on approval set `**Status**: Active` and commit it on the base branch (explicit path); until then it stays uncommitted and is not a milestone. If they reject it, delete the file and ask whether to continue `solopowers:workstream-brainstorming` as one workstream where it left off.
4. **Hand off:** give the operator a kickoff prompt for the first workstream in a fenced block, to start in a fresh session:
   ```text
   Use solopowers:workstream-brainstorming for M<n> workstream 1: <title>.
   Read docs/milestones/M<n>-<topic>.md first.
   ```

```markdown
# M<n>: <Title>

**Date**: YYYY-MM-DD
**Status**: Draft / Active / Done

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

## Starting One

The milestone file groups and orders workstreams and holds their shared Decisions; it tracks no progress (each workstream's `brief.md` `**Status**` is its progress). When `solopowers:workstream-brainstorming` starts a milestone workstream: read the milestone file; if it is not a committed `**Status**: Active` milestone, or line `(k)` is missing or `(dropped)`, tell the operator and stop. Fetch the base branch if it has a remote. Look for a `brief.md` already tagged `**Milestone**: M<n>, workstream <k>` on the base branch (and its remote) and every local branch (e.g. `git grep` over those refs); if one exists, tell the operator and do not start a second: `**Status**: Done` means it is finished; Approved means resume it with `solopowers:workstream-driven-development`; otherwise continue its brainstorming. If a line above it in the list has no tagged `brief.md` with `**Status**: Done` on the base branch (or its remote) and is not `(dropped)`, tell the operator: it should merge first. Scope the workstream to its line and do not reopen its Decisions. Its `brief.md` gets `**Milestone**: M<n>, workstream <k>`, where `<k>` is the line's `(k)` ID, and the writer copies the Decisions that apply to it.

After approval the file belongs to the operator: adding, reordering or dropping lines (a prerequisite found mid-workstream, a changed plan) and setting `**Status**: Done` are their edits. Make them only when asked, and commit them on the base branch (explicit path); keep `(k)` IDs fixed: a dropped line stays, marked `(dropped)`, a new line takes one more than the highest, and list position is the merge order.
