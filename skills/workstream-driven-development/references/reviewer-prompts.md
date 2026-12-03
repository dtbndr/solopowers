# Constructing Reviewer Prompts

Part of `solopowers:workstream-driven-development`.

Run helpers by their absolute path, from the working tree you are executing in.

Per-slice reviews are slice-scoped gates; the broad review happens once at the final whole-workstream review. When filling the reviewer template:

- Do not add open-ended directives like "check all uses" or "run race tests if useful" without a slice-specific reason.
- Do not ask a reviewer to re-run tests the worker already ran — the worker's report carries the test evidence.
- Do not pre-judge findings — never instruct a reviewer to ignore or not flag a specific issue. If the prompt contains "do not flag," "don't treat X as a defect," or "the workstream chose" — stop: you are pre-judging.
- The controller fills `[ACCEPTANCE_BOUNDARY]` from `brief.md`'s "Happy path and acceptance boundary" section.
- Copy binding requirements verbatim from the slice header in `slices.md` into the global-constraints block.
- Pass the diff as a file using `bash scripts/review-package BASE HEAD <workspace-slug> WORKSTREAM_FILE` with the recorded `BASE` commit (never `HEAD~1`).
- Do not paste accumulated prior-slice history into later dispatches.
- Dispatch fix subagents for P0/P1 findings only. P2/P3 go to `<workspace>/p2p3.md` (see [fix-loop.md](fix-loop.md)); slice lines are `Slice <ID>: P2: …`, final-review lines `Final: P2: …`.
- Fill `[SEVERITY_DEFINITIONS]` (also in the re-review template): if `.memory/*grounding*.md` exists and defines P0/P1 for the project, paste its P0/P1 definitions verbatim plus the default P2/P3 lines below; otherwise paste the default below. Do not add a project's "happy path" filter to the default.

  ```
  P0: breaks the slice's stated behavior or acceptance, data loss, security hole, or a new build/test failure. At slice handoff, report a failure separately when the same or demonstrably equivalent check on BASE and slice tip verifies it is unchanged; an unverified failure is graded by its evidence and impact, not automatically P0. This handoff allowance does not relax final all-pass verification.
  P1: a correctness bug or missing required behavior a user of the slice would hit on its intended path.
  P2: real but non-blocking (edge case, maintainability, missing non-critical test).
  P3: nit, style, preference.
  ```
- Findings labeled workstream-mandated are the user's decision: present the finding and the workstream text to the user.
- Write the filled template to `<workspace>/reviewer-<ID|final>[-r<N>]-prompt.md`; the dispatch message names it, the review package, and the required last line `Verdict: …` (see [subagent-dispatch.md](subagent-dispatch.md)). Re-review dispatches follow the same rule.
