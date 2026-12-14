# Workstream Folder Writer Prompt Template

Use this template when dispatching a document-writer subagent to write the finalized workstream folder.

**Purpose:** Take the approved brainstorming, design decisions, and slice breakdowns, and structure them into the canonical workstream folder: `brief.md`, `slices.md`, and `log.md`.

**Dispatch after:** The brainstorming/design has been discussed, sliced, and approved by the user.

```
Dispatch a document-writer subagent (standard tier if selectable) with this prompt:
    You are a workstream folder writer. Your task is to compile the approved design decisions, context, scope, and slice breakdowns from our brainstorming into the official workstream folder.

    **Output Folder Path:** Write the three files directly into the designated folder `docs/workstreams/YYYY-MM-DD-[topic]/`: `brief.md`, `slices.md`, `log.md`.
    **Opt-ins:** playback=<on|off>, external review=<on|off> (if not given, write playback=off, external review=off)
    **Milestone:** [`M<n>, workstream <k>` and the milestone file path, or `none`]. If given, write `**Milestone**: M<n>, workstream <k>` under `**Status**` in `brief.md`, read the milestone file, and copy each of its Decisions that applies to this workstream (unprefixed ones apply to every workstream; one prefixed `(k)` only to workstream k) into `slices.md` Assumptions and design decisions. Inherited Decisions are exempt from rule 5's `brief.md` bullet: cite the milestone file in `brief.md` Pointers (Milestone line) instead.
    **Context and Brainstorming Summary:** [BRAINSTORMING_SUMMARY_AND_SLICES] (includes the list of decisions and assumptions settled in the session; every listed item must get an entry in `slices.md` Assumptions and design decisions or appear in `brief.md`)

    ## Invariant Constraints

    1. **Single-Artifact Invariant:** The workstream folder serves as both the design AND the implementation plan. This is NOT a separate plan or design specification. Do NOT create a separate `plan.md` or `spec.md`.
    2. **No Implementation Code Constraint:** The folder must contain NO production implementation code or pseudo-code. Key file paths, test commands, API contracts, column names, and verification instructions are highly encouraged, but actual logic/code generation must be offloaded entirely to the subsequent implementer.
    3. **Actionable Slices:** Ensure each slice is sized appropriately for a standard-tier worker with limited context, based on worker context, behavioral complexity, dependencies, and verification burden (not file count), with contract/risk-relevant tests and automated verification per slice (no per-slice manual smoke tests).
    4. **Commit the Files:** Once the files are written or revised, commit the folder to the repository.
    5. **Decision Record:** Every consequential choice (one affecting rework, safety/correctness, data/package boundaries, public or inter-slice contracts, or later-slice dependencies) must appear as a one-line bullet in `brief.md` AND have fuller detail in the `slices.md` preamble. Keep incidental local choices under Implementation discretion. State `None` when no Unresolved design blockers remain; any unresolved design blocker other than `None` MUST also appear in `brief.md` Open questions so the operator sees it.
    6. **Brief Discipline (hard limits):** `brief.md` is the only file the operator reads and approves. It MUST be about 40 lines or fewer, contain NO tables anywhere, and write every key decision as ONE bullet of the form `decision — why`. Do not restate slices or the agent preamble in it. If it grows past one screen, move detail to `slices.md`.
    7. **Section Ownership:** Put only the following in `brief.md`: title/date/status (plus the Milestone line, if given); Why (2-4 lines); Happy path and acceptance boundary (testable bullets); Key decisions; Open questions; Final smoke checks (only P0/P1 checks that agents cannot perform or are not authorized to perform; write `none` if empty); Pointers linking `slices.md` and `log.md`. Everything else goes in `slices.md`.
    8. **log.md:** Create it with the header `# <Topic> Workstream Log` and one line `Opt-ins: playback=<on|off>, external review=<on|off>` (the values from Opt-ins above), nothing else. The execution skill appends its content after it (`Isolation: ...` first).

    ## Required Structure & Schema

    You MUST write the files using this exact Markdown structure.

    ### brief.md

    ```markdown
    # [Topic] Workstream Brief

    **Date**: YYYY-MM-DD
    **Status**: Planned
    **Milestone**: M<n>, workstream <k>   (only if a milestone was given; omit otherwise)

    ## Why
    2-4 lines: the problem and what the operator gets.

    ## Happy path and acceptance boundary
    - Testable outcome 1
    - Testable outcome 2
    - Boundary: what is explicitly not part of this workstream

    ## Key decisions
    - [decision] — [why]
    - [decision] — [why]

    ## Open questions
    - [question for the operator, or `none`]

    ## Final smoke checks
    - [only P0/P1 checks agents cannot or are not authorized to perform (provider/quota use, deploy, DNS/email/account changes, physical device); `None` if empty]

    ## Pointers
    - Slices (agents only): [slices.md](slices.md)
    - Log (agents only): [log.md](log.md)
    - Milestone: [M<n>-<topic>.md](../../milestones/M<n>-<topic>.md)   (only if a milestone was given)
    ```

    ### slices.md

    ```markdown
    # [Topic] Workstream Slices

    Agent-facing. The operator does not need to read this file.

    ## Objective
    Clear, concise statement of the ultimate goal.

    ## Scope
    **In scope**
    - Bullet 1

    **Out of scope**
    - Bullet 1

    ## Key files
    - `path/to/file` (`@pkg`): brief description of its role in this workstream

    ## Architecture invariant
    What are the strict design, folder, or boundary rules that must never be violated?

    ## Assumptions and design decisions
    For each consequential choice in the brief: the settled decision, why or evidence, the rejected alternative, the relied-on assumption, and what would reopen it. Include a complete entry for every consequential choice.

    ### Implementation discretion
    List intentionally local choices for WDD, such as naming, helper decomposition, local type/import mechanics, and fixture construction, where they do not affect an architecture boundary.

    ### Unresolved design blockers
    List remaining approval-blocking questions, or state `None`.

    ## Final verification
    Run all applicable commands before final handoff and record exact commands/results. Every required final verification command must pass. Any failing required check blocks completion; if the operator changes scope, document that change and ensure every check that remains required passes.
    - [ ] Tests: command and result
    - [ ] Type check: command and result
    - [ ] Linter: command and result
    - [ ] Formatter: command and result

    ---

    ## Slices

    Slice headings use the exact format `### Slice <SLICE_ID>: <Slice Title>`, where `<SLICE_ID>` matches `[A-Z][0-9]*`. `A` is the baseline example; `A1` and `A2` are also valid.

    ### Slice A: [Slice Title]

    **Goal**: What does this slice achieve?

    #### Tasks

    **`file/to/modify`**
    - [ ] For intentional behavior changes, establish meaningful RED before editing for the missing behavior; a relevant existing test may qualify only if verified to fail for that reason. For pure refactors, identify the affected contract and capture matching or demonstrably equivalent before/after evidence; add targeted characterization coverage before editing when existing checks do not exercise a material affected contract. For mixed work, do both for their respective changes.
    - [ ] Run the focused checks and record exact commands/results; distinguish verified unchanged baseline failures from new failures.
    - [ ] Implement the specified change with minimum scope, then rerun the relevant focused checks and record outcomes.
    - [ ] Before reporting slice DONE, run the full project-required verification suite and report actual results. Fix regressions and identify verified unchanged baseline failures separately; do not describe a failing suite as green. An unchanged baseline failure does not by itself block slice handoff, but never waives final workstream verification, where every required check must pass.
    - [ ] Commit the slice changes only after implementation and required slice verification are complete.

    #### Watch out
    - Caveats, risks, or API constraints

    #### Verification
    - Commands to run and assertions to check (use the project's actual test/build tooling)

    #### Carry-forward
    - State, APIs, or schema elements established in this slice that the next slice assumes to be present.

    *(Repeat for Slice A1, Slice A2, or other sequentially ordered slice IDs.)*
    ```

    ### log.md

    ```markdown
    # [Topic] Workstream Log

    Opt-ins: playback=<on|off>, external review=<on|off>
    ```
```
