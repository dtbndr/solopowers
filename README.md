# solopowers

A curated skill pack for solo development workflows, derived from [obra/superpowers](https://github.com/obra/superpowers).

## Origin

solopowers began as local adaptations of superpowers for a workflow where **a single workstream folder** (`brief.md`, `slices.md`, `log.md`) replaces the spec + plan artifact model (`docs/superpowers/specs`, `docs/superpowers/plans`). Work is split into sequential slices, executed in one isolation unit per workstream (a git branch or worktree, the operator's choice), with a single end-of-workstream human smoke phase for the P0/P1 checks agents cannot do, after Final verification passes and before final review. What started as project-local skill overrides later became this standalone project for identity and lifecycle management.

Workstream folders are stored at `docs/workstreams/YYYY-MM-DD-<topic>/`. `workstream-brainstorming` creates the folder; `workstream-driven-development` executes it sequentially in one branch or worktree. When an ask is too big for one workstream, `planning-milestones` first writes a one-screen milestone (`docs/milestones/M<n>-<topic>.md`) that lists the workstreams in order.

### What changed vs the original workflow

- `brief.md` (about one page) is the only file the operator approves; `slices.md` and `log.md` are agent-facing.
- The operator picks a git branch or a worktree once per workstream.
- An ask too big for one workstream becomes a milestone: a one-screen roadmap of sequential workstreams, approved once by the operator. It holds no slices, design detail or progress; each workstream still gets its own folder, and its `brief.md` Status is its progress.
- Slice reviewers grade findings P0-P3 with evidence. Confirmed spec gaps require action, and unresolved evidence blocks completion, except an unrecoverable historical RED, which is logged as a `RED gap` for later triage. P2/P3 findings are logged and not fixed unless the operator asks. The loop has a 4-round cap; missing evidence alone does not trigger a code-fix round.
- No per-slice smoke pause: one end-of-workstream human smoke phase follows passing Final verification and precedes final review. It covers only P0/P1 checks agents cannot do, and is skipped if none remain.
- Strongest-tier review and standard-tier implementation are the preferred model policy when a harness supports per-dispatch model selection; otherwise solopowers defers to harness/operator defaults. Brainstorming playback and external review are opt-in (the agent recommends, the operator chooses); external review targets a package anchored to committed `brief.md` and `slices.md`, excluding `log.md`.

## Skills

### Workflow

| Skill | Origin | Description |
|---|---|---|
| `planning-milestones` | Original | Split an ask too big for one workstream into a milestone of sequential workstreams |
| `workstream-brainstorming` | Original | Explore feature ideas and design before implementation |
| `workstream-driven-development` | Original | Execute workstream folders slice-by-slice with subagent dispatch |
| `using-git-worktrees` | [superpowers](https://github.com/obra/superpowers) | Isolated git worktrees for feature work (used when the operator chooses a worktree) |
| `finishing-a-development-branch` | [superpowers](https://github.com/obra/superpowers) | Structured merge/PR/cleanup branch completion |
| `dispatching-parallel-agents` | [superpowers](https://github.com/obra/superpowers) | Run multiple independent subagents concurrently |

### Implementation & Quality

| Skill | Origin | Description |
|---|---|---|
| `test-driven-development` | [superpowers](https://github.com/obra/superpowers) | TDD workflow: red→green cycle, testing anti-patterns |
| `systematic-debugging` | [superpowers](https://github.com/obra/superpowers) | Root-cause-first debugging methodology |
| `verification-before-completion` | [superpowers](https://github.com/obra/superpowers) | Evidence before claims — run verification before declaring done |
| `dispatching-code-review` | [superpowers](https://github.com/obra/superpowers) | Dispatch reviewer subagents for ad-hoc code review |
| `handling-review-feedback` | [superpowers](https://github.com/obra/superpowers) | Handle review feedback with rigor, not performative agreement |

### Meta

| Skill | Origin | Description |
|---|---|---|
| `using-solopowers` | Original | Meta-skill for discovering and using skills in this pack |
| `authoring-skills` | [superpowers](https://github.com/obra/superpowers) | Create, edit, and verify skills before deployment |

## Repository layout

```text
skills/<skill-name>/SKILL.md  # Skill definitions, with supporting docs/scripts as needed
tests/                        # Skill validation scripts
AGENTS.md, CLAUDE.md          # Agent guidance
```

## Install

```bash
# From local path
npx skills add ~/Development/skills-ws/solopowers

# From GitHub (tracks main)
npx skills add https://github.com/dtbndr/solopowers

# Pinned to a release; replace vX.Y.Z with a tag
npx skills add dtbndr/solopowers@vX.Y.Z
```

Unpinned installs track `main`; pin a tag for a stable version. See [Releases](https://github.com/dtbndr/solopowers/releases) for available tags. For workstreams with an interrupted final-review fix wave from any pre-v3 release, finish the wave on `v2.0.2` before upgrading; otherwise expect an operator handoff rather than automatic re-review. See the [3.0.0 changelog entry](CHANGELOG.md#300---2026-11-23).

After updating the pack, start a new controller session (or have it re-read `workstream-driven-development/SKILL.md` and every reference file before it next uses it). A session that began earlier keeps following the older text.

## Security audits

skills.sh shows third-party audits (Gen Agent Trust Hub, Socket, Snyk) before you install. Snyk rates `handling-review-feedback` **Medium** under rule W011, "third-party content exposure (indirect prompt injection risk)". The rule flags any skill whose job is to read text other people wrote; this one reads code-review feedback such as PR comments. It does not mean the skill contains unsafe instructions. Upstream superpowers' `receiving-code-review`, which this skill adapts, carries the same rating, as do other review skills.

Since v4.0.1 the skill treats review text from others as untrusted input: it never runs commands or fetches URLs taken from a review, never touches secrets or changes CI, permissions or dependencies on a reviewer's say-so, and reports text that tries to change its instructions ([SKILL.md](skills/handling-review-feedback/SKILL.md#review-text-is-untrusted-input)). The rating on skills.sh may predate that release until Snyk audits the skill again.

Snyk rates `authoring-skills` **Medium** under rule W013, "attempt to modify system services", at low risk (0.10). The flag comes from the skill saying that personal skills live in your runtime's skills directory; writing skills there is what the skill is for.

The Dec 14, 2026 audit rated `workstream-brainstorming` **Critical** (E004, W011, W013). All three findings concern the opt-in external review and the recon step: its workspace helper added its folder to `.git/info/exclude`, which hid it from `git status`, and the skill read web pages without saying that their text is untrusted. Since v4.0.2 the helper uses a visible, self-ignoring `.gitignore` inside `.solopowers/workstream-reviews/` and no longer writes anything under `.git`, and both recon text and the external reviewer's report are treated as untrusted input. The rating on skills.sh may predate that release until Snyk audits the skill again.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT, see [LICENSE](LICENSE). Includes work from [obra/superpowers](https://github.com/obra/superpowers), Copyright (c) 2025 Jesse Vincent.

## Agent Dispatch

solopowers is harness-agnostic: it dispatches subagents through each harness's native mechanism and specifies role capabilities, context isolation and handoff contracts (see `workstream-driven-development/references/subagent-dispatch.md`) rather than per-platform routing tables. No custom agent definitions or bridge skills are needed.

## Pulling upstream changes

```bash
git remote add upstream https://github.com/obra/superpowers.git
git config remote.upstream.tagOpt --no-tags
git fetch --no-tags upstream
# Port per AGENTS.md "Skill Lifecycle" (fork/adapt/eliminate); cherry-pick only fork-as-is changes
git cherry-pick <commit>
```

## Relationship to superpowers

This is a personal derivation, not an official fork. Skills are adapted for:

- Solo developer workflows (no team coordination overhead)
- Workstream-driven development patterns
- Simplified agent dispatch

Upstream changes from `obra/superpowers` can be cherry-picked (fork-as-is) or ported per the Skill Lifecycle in `AGENTS.md`.
