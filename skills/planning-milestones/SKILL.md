---
name: planning-milestones
description: "Use when a requested change may be too big for one workstream folder: several parts that each have their own acceptance boundary, parts that must be merged before the next can be designed, or a slice list too long for one final review and one end smoke. Also use when adding a workstream to, or updating, a milestone in docs/milestones/."
---

# Planning Milestones

A milestone groups two or more sequential workstreams that serve one outcome. It is a roadmap, not a plan: it names the workstreams and the decisions they share, and each workstream still goes through `solopowers:workstream-brainstorming` and `solopowers:workstream-driven-development` on its own. Keep it light: one short file, one operator approval, then hand off to the first workstream.

## One Workstream or a Milestone

Slice sizing decides how to cut a workstream into slices. It does not decide whether the ask is one workstream. Check that first, on the whole ask, after exploring context:

1. **Existing milestone:** skip this step when the ask is already a line of a milestone (kickoff prompt or `**Milestone**` line). Otherwise, if a `docs/milestones/*.md` file with `**Status**: Active` has an Outcome the ask serves, recommend adding it there (Adding one, below); if one with `**Status**: Proposed` covers the ask, resume its approval (Writing the Milestone, step 3) instead of writing another. The operator decides.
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

When none of the signals holds, it is one workstream: continue `solopowers:workstream-brainstorming`. When one holds, recommend a milestone with a one-line reason, naming the signal; the operator decides.

Inside a milestone workstream (its brief has, or will have, a `**Milestone**: M<n>` line), a signal means changing that milestone's split (see Changing the split below), never a new milestone.

If the check flips to a milestone after a workstream folder was already committed, remove that folder (`git rm -r`) in the milestone's first commit; its useful content goes into the milestone file or into the first workstream's later brief.

## Writing the Milestone

1. **Split:** order the workstreams so each one merges green before the next starts. Retire-then-build and contract-before-consumer usually set the order. Each workstream gets one line: what it delivers.
2. **File:** write it yourself (no writer or reviewer subagent) at `docs/milestones/M<n>-<topic>.md`, where `<n>` is one more than the highest existing `M<n>` (M1 if none) and `<topic>` is kebab-case. Use the template below; keep it to one screen, about 40 lines, no tables.
3. **Approve:** commit it with `**Status**: Proposed` (explicit path), then ask the operator to review the file. Their approval is the milestone's only gate. Apply requested changes and ask again; on approval set `**Status**: Active` and commit. If the operator rejects it, `git rm` the file and commit.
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

## Scope
- In: <what the milestone covers>
- Out: <what it explicitly does not>

## Workstreams
1. <title> — <what it delivers> — planned
2. <title> — <what it delivers> — planned

## Next start
<the next workstream to brainstorm and anything it must read first>
```

## Workstreams in a Milestone

- **Starting one** (`workstream-brainstorming`): read the milestone file first. Do not reopen its Decisions; scope the workstream to its line. Put `**Milestone**: M<n>` under `**Status**` in `brief.md`. When `brief.md` is approved, change the milestone line's status to `in progress` and link the workstream folder, in the same commit.
- **Finishing one** (`workstream-driven-development`, Finish and Cleanup): mark its line `done (<h7>)`, update Next start, and set the milestone `**Status**: Done` once every line is `done` or `dropped`.
- **Adding one:** when a new ask serves an Active milestone's Outcome, recommend appending it to that milestone instead of opening a new one; the operator decides. Append the line, update Next start, commit, then continue `solopowers:workstream-brainstorming` for it as a milestone workstream.
- **Changing the split:** the operator decides; edit the Workstreams list, update Next start, and commit. Never renumber an existing milestone. Then continue `solopowers:workstream-brainstorming` for the re-scoped current workstream.
- **Abandoning one:** when its branch is discarded or the operator drops it, set its line back to `planned` (without the folder link) or mark it `dropped` (the operator decides) on the base branch, `git rm -r` its workstream folder there, update Next start, set the milestone `**Status**: Done` if every line is now `done` or `dropped`, and commit.
