---
title: Hermes deltas vs Matt Pocock skills (and SOUL)
date: 2026-11-27
tags:
  - hermes
  - matt-pocock
  - skills
  - changelog
  - soul
aliases:
  - Matt skills CHANGES
  - Hermes Matt CHANGES
status: complete-log
sources:
  - "[[Hermes - Matt Skills CHANGES]]"
---

# Hermes deltas vs Matt original

> [!abstract] Scope
> Single log of **everything different** from Matt Pocock upstream skill text (and related Hermes identity work in the same session), as of 2026-11-27.
> Covers: (1) `$HERMES_HOME/SOUL.md` fine-tune earlier in the session, (2) full Matt pack optimization just completed.

> [!info] Paths
> - Pack root: `~/.hermes/skills/matt-skills/`
> - Skills tree: `~/.hermes/skills/matt-skills/skills/**/SKILL.md` (39 files)
> - Pre-opt backup (Matt-as-installed before Wave A): `~/.hermes/cache/scratch/matt-skills-waveA-backup/20261127-153257/`
> - Plan: `~/.hermes/cache/scratch/matt-skills-OPTIMIZATION-PLAN.md`
> - This note (pack copy): `~/.hermes/skills/matt-skills/CHANGES.md`
> - This note (vault copy): `vault/Vault/Hermes - Matt Skills CHANGES.md`

## Step-back (why these edits exist)

### Higher-order question
How do we keep Matt’s **craft protocols** (grilling, depth, tracer bullets, wayfinding) while making them **fire and execute correctly inside Hermes**, without leaking protocol cosplay into user-facing answers (SOUL) or Claude-only tool names into skill bodies?

### Causal frame
1. **SOUL** is always injected → wording there becomes *voice and structure* of answers unless channel-split is explicit.
2. **Matt skills** were written for Claude Code’s `Skill` tool and slash mental model → Hermes needs `skill_view` / `delegate_task`.
3. A prior **HERMES-PACK** already mapped core loop skills into `software-development/*` converged skills; archive skills still need Hermes-fit in place.

### What counts as proof
- Diff vs Wave A backup (or SOUL pre-edit read).
- No residual `Call the Skill tool` outside intentional Claude-named skills.
- Descriptions carry **Use when…** triggers.
- Audit score baseline → post-pass (approx **92.3 → ~99.5**).

---

## Part A — SOUL.md (session first pass)

> [!note] File
> `$HERMES_HOME/SOUL.md` (`/home/thor/.hermes/SOUL.md`)

### Intent (user)
- Fine-tune **style** because SOUL influences final output.
- Keep **Terminal** section as-is.
- Keep **most** of the document.
- **Techniques are a lock on** (must stay active).

### Diffs from pre-edit SOUL (this session)

| Area | Before (problem) | After (Hermes edit) |
|------|------------------|---------------------|
| Title typo | `Automtaic Super Agent Harness` | `Automatic Super Agent Harness` |
| Velocity phrase | `flip-flip velocity` | `flip-flop velocity` |
| Identity | “Sterile…” mixed into emission | Split **State (internal)** vs **Emission rule** + **Surface vs spine** |
| Emission rule | (missing) | Identity must not color host voice; no performing sterility/jargon/gates unless asked |
| PT protocol | Bare imperatives (easy to dump in answers) | Marked **internal only**; do not dump checklists unless user wants plan/status |
| Techniques | Unlabeled activate list | Section **`TECHNIQUES (LOCKED ON)`**; always available; names internal unless asked |
| Gates | Same | Explicit **internal**; do not print gate boards in final answer unless asked |
| Terminal Lock | — | **Unchanged** (byte-kept RESULT FIRST block through Execution Gates) |
| Equation / ORL / pillars / IFEVAL | — | Kept |

### Intended effect
- Same verification pressure; **less protocol-flavored user prose**.
- Techniques stay forced on for hard work.

### Not done / deferred
- Did **not** mirror SOUL into profile `automatic-super-agent` unless asked.
- Did **not** rewrite full 10-section SOUL-v12.7-clean compile in this pass (live SOUL kept structure of then-current file).

---

## Part B — Matt skills pack optimization

### Intent (user)
- Make a plan and begin optimizing **all** skills in Matt’s downloaded skills folder.
- Best Hermes fit possible.

### Non-goals (this pass)
- No rewrite of human `docs/` tree.
- No marketplace / plugin.json churn.
- No deleting upstream archive skills.
- No full merge of archive into `software-development` pack (already mapped in HERMES-PACK).

### Process log

| Step | What happened |
|------|----------------|
| Inventory | 39 `SKILL.md` under `skills/{engineering,productivity,misc,in-progress}/` |
| Baseline audit | Scratch `matt-skills-audit.json`; avg score **~92.3** |
| Plan written | `matt-skills-OPTIMIZATION-PLAN.md` (waves A–D, rubric) |
| Wave A v1 | Mechanical replace **FAILED** (regex left literal `\1` / `\2` in bodies) |
| Restore | Full restore from `matt-skills-waveA-backup/20261127-153257/` |
| Wave A v2 | Correct lambda replaces; descriptions; emdash clear; Claude annotations |
| Pack-prefer notes | 12 core-loop skills point at Hermes converged skills |
| ask-matt | Hermes runtime block (`skill_view`, `delegate_task`, pack list) |
| wayfinder | skill_view loads fixed; research path uses `delegate_task` + fresh context |
| HERMES-PACK.md | Added **Optimization status** table |
| Re-audit | Avg **~99.5**; long bodies (ask-matt, wayfinder) still length-penalized only |

> [!warning] Incident
> Wave A v1 briefly corrupted multi-skill call sites with literal backslash-one. **Fully restored from backup** before Wave A v2. No intentional behaviour left from the bad pass.

### Global transforms (vs Matt original as backed up)

1. **Tool map:** phrases like `Call the Skill tool with "X"` → `Load skill via skill_view(name='X')` (and dual-load variants).
2. **Descriptions:** rewritten or tightened to lead with **Use when…** (Hermes description convention + Matt pointer hygiene).
3. **Em dashes:** `—` / `–` cleared or rewritten to ASCII hyphen/spaced hyphen (Matt repo rule + consistency).
4. **Hermes pack prefer** callout on atomic protocols that have a converged twin under `software-development/`.
5. **Claude-native skills** keep Claude purpose; add Runtime note pointing Hermes users elsewhere.
6. **Subagent freshness:** where spawning was specified, Hermes wording (`delegate_task` / fresh context) added on key paths.

### Pack-prefer mapping (added callouts)

| Matt skill | Prefer on Hermes (software-development) |
|------------|------------------------------------------|
| grilling, grill-me, grill-with-docs | `grill-plan` |
| code-review | `code-reviewer` |
| diagnosing-bugs | `bug-loop` |
| handoff | `session-handoff` |
| codebase-design | `deep-modules` (pack name; may be aliased) |
| to-spec, to-tickets, implement, implement-spec | `spec-factory` |
| tdd | `test-driven-development` |

> [!tip] Meaning
> Callout does **not** delete Matt’s atomic protocol. It tells the agent: long Hermes sessions may load the converged pack skill; this file remains the source protocol.

### HERMES-PACK.md extras
- New section **Optimization status (Hermes)** with wave table + pointers to plan and backup.
- Pre-existing archive→pack map left intact.

### ask-matt extras
- Description → Use when router.
- **Hermes runtime** subsection: slash names mean `skill_view`; subagents = `delegate_task`; pack prefer list; link to HERMES-PACK.

### wayfinder extras
- Chart step 1 dual skill_view loads corrected.
- Research fan-out: `delegate_task` (fresh context each) + `skill_view(name='research')`.

### Claude-only annotations
| Skill | Note |
|-------|------|
| `misc/git-guardrails-claude-code` | Runtime: Claude Code-specific; Hermes prefer native approvals/git policy |
| `in-progress/claude-handoff` | Runtime: Claude Code-specific; Hermes prefer `session-handoff` / `handoff` |

---

## Per-skill inventory (39)

> [!example] Legend
> Flags: `description` · `Skill→skill_view` · `pack-prefer` · `hermes-runtime-block` · `delegate_task` · `fresh-context` · `emdash-cleared` · `claude-runtime-note`
> Δchars = current − backup (negative = shorter).

| Skill path | Δchars | Flags | Description now |
|------------|--------|-------|-----------------|
| `engineering/ask-matt/SKILL.md` | +531 | description, hermes-runtime-block, delegate_task, emdash-cleared, fresh-context | Use when unsure which Matt skill or flow fits. Router over this pack. |
| `engineering/code-review/SKILL.md` | -121 | description, pack-prefer | Use when reviewing a branch/PR/WIP since a fixed point. Dual-axis Standards + Spec via … |
| `engineering/codebase-design/SKILL.md` | -103 | description, pack-prefer, fresh-context | Use when designing deep modules: interface, depth, seam, adapter, leverage, locality. |
| `engineering/diagnosing-bugs/SKILL.md` | +76 | description, pack-prefer, emdash-cleared | Use when diagnosing hard bugs or performance regressions (tight feedback loop first). |
| `engineering/domain-modeling/SKILL.md` | -169 | description | Use when sharpening codebase terminology, GLOSSARY.md, or ADRs. |
| `engineering/grill-with-docs/SKILL.md` | +141 | description, Skill→skill_view, pack-prefer | Use when grilling a plan/design and you want ADRs + glossary updated as you go. |
| `engineering/implement/SKILL.md` | +163 | description, Skill→skill_view, pack-prefer | Use when implementing from a spec or tickets (TDD + review). |
| `engineering/implement-spec/SKILL.md` | +168 | description, Skill→skill_view, pack-prefer | Use when implementing the output of to-spec / to-tickets in code. |
| `engineering/improve-codebase-architecture/SKILL.md` | -12 | description, Skill→skill_view, emdash-cleared | Use when scanning a codebase for deepening opportunities, then grilling the pick. |
| `engineering/pr/SKILL.md` | -92 | body/whitespace or minor | Use when writing a PR body. |
| `engineering/prototype/SKILL.md` | -105 | description | Use when building a throwaway prototype to answer a design or UI question. |
| `engineering/research/SKILL.md` | -150 | description | Use when researching a topic against primary sources and writing findings into the repo. |
| `engineering/retro/SKILL.md` | +14 | description, Skill→skill_view | Use when running a retrospective on a coding session. |
| `engineering/setup-matt-pocock-skills/SKILL.md` | -84 | description | Use when setting up this repo for Matt engineering skills (tracker, triage labels, doma… |
| `engineering/tdd/SKILL.md` | +94 | description, Skill→skill_view, pack-prefer | Use when building features or fixing bugs test-first (red-green-refactor). |
| `engineering/to-spec/SKILL.md` | +87 | description, pack-prefer | Use when turning the current conversation into a tracker-published spec (no interview). |
| `engineering/to-tickets/SKILL.md` | -19 | description, pack-prefer, emdash-cleared | Use when breaking a plan/spec into tracer-bullet tickets with blocking edges. |
| `engineering/triage/SKILL.md` | -50 | description, Skill→skill_view | Use when moving issues/external PRs through triage roles into agent-ready briefs. |
| `engineering/wayfinder/SKILL.md` | -16 | description, Skill→skill_view, delegate_task | Use when planning work larger than one session as decision tickets on a tracker. |
| `engineering/wizard/SKILL.md` | -224 | description | Use when generating a bash wizard for steps only a human can perform (creds, dashboards). |
| `in-progress/chief-of-staff/SKILL.md` | +5 | description | Use when pursuing a long-running goal in one session by coordinating subagents. |
| `in-progress/claude-handoff/SKILL.md` | +153 | description, claude-runtime-note | Use when handing the conversation to a fresh background Claude agent immediately. |
| `in-progress/loop-me/SKILL.md` | -4 | description | Use when grilling specs for workflows you want to build in this workspace. |
| `in-progress/setup-ts-deep-modules/SKILL.md` | -148 | description, Skill→skill_view | Use when wiring dependency-cruiser so each TS package is a deep module. |
| `in-progress/software-factory/SKILL.md` | -373 | description | Use when designing a software factory: tasks it runs and services it plugs into. |
| `in-progress/writing-beats/SKILL.md` | -46 | description, emdash-cleared | Use when assembling raw writing material into a journey of beats. |
| `in-progress/writing-fragments/SKILL.md` | +3 | description | Use when mining raw writing fragments with no structure yet. |
| `in-progress/writing-shape/SKILL.md` | -9 | description, emdash-cleared | Use when shaping raw material into an article, paragraph by paragraph. |
| `misc/git-guardrails-claude-code/SKILL.md` | -138 | description, claude-runtime-note | Use when adding Claude Code hooks that block dangerous git commands. |
| `misc/migrate-to-shoehorn/SKILL.md` | -183 | description | Use when replacing `as` assertions in tests with @total-typescript/shoehorn. |
| `misc/scaffold-exercises/SKILL.md` | -128 | description | Use when scaffolding exercise sections, problems, solutions, and explainers. |
| `misc/setup-pre-commit/SKILL.md` | -171 | description | Use when adding Husky pre-commit hooks (lint-staged, types, tests). |
| `productivity/grill-me/SKILL.md` | +174 | description, Skill→skill_view, pack-prefer | Use when you want a relentless interview to sharpen a plan or design. |
| `productivity/grilling/SKILL.md` | +69 | description, pack-prefer | Use when grilling the user relentlessly about a plan, decision, or idea. |
| `productivity/handoff/SKILL.md` | +142 | description, Skill→skill_view, pack-prefer | Use when compacting the conversation into a handoff doc for another agent. |
| `productivity/teach/SKILL.md` | -2 | description | Use when teaching a skill or concept inside this workspace. |
| `productivity/to-questionnaire/SKILL.md` | -18 | description, emdash-cleared | Use when a decision needs a questionnaire for someone else to fill in. |
| `productivity/wait-what/SKILL.md` | +10 | description | Use when the last message did not land and must be re-pitched. |
| `productivity/writing-for-agents/SKILL.md` | -31 | description | Use when creating or editing skills, or modifying AGENTS.md / CLAUDE.md. |

### Description before → after (changed only)

#### `ask-matt`
- **Before:** Ask which skill or flow fits your situation. A router over the skills in this repo.
- **After:** Use when unsure which Matt skill or flow fits. Router over this pack.

#### `code-review`
- **Before:** Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented coding standards?) and Spec (does the code match what the originating issue/spec asked for?). Runs both reviews in parallel sub-agents and reports them side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\".
- **After:** Use when reviewing a branch/PR/WIP since a fixed point. Dual-axis Standards + Spec via parallel subagents.

#### `codebase-design`
- **Before:** Shared vocabulary for designing deep modules. Use when the user wants to design or improve a module's interface, find deepening opportunities, decide where a seam goes, make code more testable or AI-navigable, or when another skill needs the deep-module vocabulary.
- **After:** Use when designing deep modules: interface, depth, seam, adapter, leverage, locality.

#### `diagnosing-bugs`
- **Before:** Diagnosis loop for hard bugs and performance regressions. Use when the user says "diagnose"/"debug this", or reports something broken/throwing/failing/slow.
- **After:** Use when diagnosing hard bugs or performance regressions (tight feedback loop first).

#### `domain-modeling`
- **Before:** Build and sharpen a project's domain model. Use when discussing codebase terminology, writing or editing a GLOSSARY.md, or recording or editing an ADR.
- **After:** Use when sharpening codebase terminology, GLOSSARY.md, or ADRs.

#### `grill-with-docs`
- **Before:** A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
- **After:** Use when grilling a plan/design and you want ADRs + glossary updated as you go.

#### `implement`
- **Before:** Implement a piece of work based on a spec or set of tickets.
- **After:** Use when implementing from a spec or tickets (TDD + review).

#### `implement-spec`
- **Before:** Implement the result of /to-spec and /to-tickets in code.
- **After:** Use when implementing the output of to-spec / to-tickets in code.

#### `improve-codebase-architecture`
- **Before:** Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **After:** Use when scanning a codebase for deepening opportunities, then grilling the pick.

#### `prototype`
- **Before:** Build a throwaway prototype to answer a design question. Use when the user wants to sanity-check whether a state model or logic feels right, or explore what a UI should look like.
- **After:** Use when building a throwaway prototype to answer a design or UI question.

#### `research`
- **Before:** Investigate a question against high-trust primary sources and capture the findings as a Markdown file in the repo. Use when the user wants a topic researched, docs or API facts gathered, or reading legwork delegated to a background agent.
- **After:** Use when researching a topic against primary sources and writing findings into the repo.

#### `retro`
- **Before:** Conduct a retrospective on a coding session.
- **After:** Use when running a retrospective on a coding session.

#### `setup-matt-pocock-skills`
- **Before:** Configure this repo for the engineering skills: set up its issue tracker, triage label vocabulary, and domain doc layout. Run once before first use of the other engineering skills.
- **After:** Use when setting up this repo for Matt engineering skills (tracker, triage labels, domain docs).

#### `tdd`
- **Before:** Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests.
- **After:** Use when building features or fixing bugs test-first (red-green-refactor).

#### `to-spec`
- **Before:** Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed.
- **After:** Use when turning the current conversation into a tracker-published spec (no interview).

#### `to-tickets`
- **Before:** Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker).
- **After:** Use when breaking a plan/spec into tracer-bullet tickets with blocking edges.

#### `triage`
- **Before:** Move issues and external PRs through a state machine of triage roles, categorise, verify, grill if needed, and write agent-ready briefs.
- **After:** Use when moving issues/external PRs through triage roles into agent-ready briefs.

#### `wayfinder`
- **Before:** Plan a huge chunk of work (more than one agent session can hold) as a shared map of decision tickets on your issue tracker, and resolve them one at a time until the way to the destination is clear.
- **After:** Use when planning work larger than one session as decision tickets on a tracker.

#### `wizard`
- **Before:** Generate an interactive bash wizard that walks a human through steps only they can perform. Use when provisioning infrastructure, setting up credentials or CI secrets, walking an unfamiliar third-party dashboard, or running a one-off migration or cutover. Don't invoke this for steps the agent can perform itself.
- **After:** Use when generating a bash wizard for steps only a human can perform (creds, dashboards).

#### `chief-of-staff`
- **Before:** Pursue a long-running goal in a single session by co-ordinating subagents.
- **After:** Use when pursuing a long-running goal in one session by coordinating subagents.

#### `claude-handoff`
- **Before:** Hand the current conversation off to a fresh background agent that picks up the work immediately.
- **After:** Use when handing the conversation to a fresh background Claude agent immediately.

#### `loop-me`
- **Before:** Grill me about specs for the workflows I want to build, within this workspace.
- **After:** Use when grilling specs for workflows you want to build in this workspace.

#### `setup-ts-deep-modules`
- **Before:** Wire dependency-cruiser into a TypeScript repo so each package is a deep module, with implementation hidden in subfolders and reachable only through its entry-point files. User-invoked.
- **After:** Use when wiring dependency-cruiser so each TS package is a deep module.

#### `software-factory`
- **Before:** Shared language for designing a software factory: the tasks it runs and the services it plugs into.
- **After:** Use when designing a software factory: tasks it runs and services it plugs into.

#### `writing-beats`
- **Before:** Writing, exploit; assemble raw material into a journey of beats, grounding each term before a beat leans on it.
- **After:** Use when assembling raw writing material into a journey of beats.

#### `writing-fragments`
- **Before:** Writing, explore: mine raw fragments, no structure yet.
- **After:** Use when mining raw writing fragments with no structure yet.

#### `writing-shape`
- **Before:** Writing, exploit: shape raw material into an article, paragraph by paragraph.
- **After:** Use when shaping raw material into an article, paragraph by paragraph.

#### `git-guardrails-claude-code`
- **Before:** Set up Claude Code hooks to block dangerous git commands (push, reset --hard, clean, branch -D, etc.) before they execute. Use when user wants to prevent destructive git operations, add git safety hooks, or block git push/reset in Claude Code.
- **After:** Use when adding Claude Code hooks that block dangerous git commands.

#### `migrate-to-shoehorn`
- **Before:** Migrate test files from `as` type assertions to @total-typescript/shoehorn. Use when user mentions shoehorn, wants to replace `as` in tests, or needs partial test data.
- **After:** Use when replacing `as` assertions in tests with @total-typescript/shoehorn.

#### `scaffold-exercises`
- **Before:** Create exercise directory structures with sections, problems, solutions, and explainers that pass linting. Use when user wants to scaffold exercises, create exercise stubs, or set up a new course section.
- **After:** Use when scaffolding exercise sections, problems, solutions, and explainers.

#### `setup-pre-commit`
- **Before:** Set up Husky pre-commit hooks with lint-staged (Prettier), type checking, and tests in the current repo. Use when user wants to add pre-commit hooks, set up Husky, configure lint-staged, or add commit-time formatting/typechecking/testing.
- **After:** Use when adding Husky pre-commit hooks (lint-staged, types, tests).

#### `grill-me`
- **Before:** A relentless interview to sharpen a plan or design.
- **After:** Use when you want a relentless interview to sharpen a plan or design.

#### `grilling`
- **Before:** Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
- **After:** Use when grilling the user relentlessly about a plan, decision, or idea.

#### `handoff`
- **Before:** Compact the current conversation into a handoff document for another agent to pick up.
- **After:** Use when compacting the conversation into a handoff doc for another agent.

#### `teach`
- **Before:** Teach the user a new skill or concept, within this workspace.
- **After:** Use when teaching a skill or concept inside this workspace.

#### `to-questionnaire`
- **Before:** Turn a decision you can't fully answer into a questionnaire for someone else to fill in.
- **After:** Use when a decision needs a questionnaire for someone else to fill in.

#### `wait-what`
- **Before:** Stop. That last message did not land: re-pitch it.
- **After:** Use when the last message did not land and must be re-pitched.

#### `writing-for-agents`
- **Before:** Writing documents for agents. Use when creating or editing skills, or modifying AGENTS.md or CLAUDE.md.
- **After:** Use when creating or editing skills, or modifying AGENTS.md / CLAUDE.md.

---

## Scratch artifacts produced (not Matt upstream)

| Artifact | Role |
|----------|------|
| `cache/scratch/matt-skills-OPTIMIZATION-PLAN.md` | Plan, rubric, execution log |
| `cache/scratch/matt-skills-audit*.json` | Score snapshots |
| `cache/scratch/matt-skills-waveA-report.json` | Wave A machine report |
| `cache/scratch/matt-skills-waveA-backup/20261127-153257/` | Pre-opt SKILL.md tree |
| `skills/matt-skills/CHANGES.md` | **This log (pack)** |
| `vault/Vault/Hermes - Matt Skills CHANGES.md` | **This log (Obsidian vault)** |

---

## Intended but not finished

> [!todo] Deferred
> - Deeper progressive disclosure: split **wayfinder** / long **ask-matt** reference into `references/` files.
> - Optional compress **setup-matt-pocock-skills** body.
> - Mirror SOUL and/or skill edits into profile `automatic-super-agent` only on explicit request.
> - Re-sync upstream Matt git pull without losing Hermes deltas (needs merge strategy).
> - Human docs under `matt-skills/docs/` still Claude-flavored; not rewritten this pass.

---

## Install / overwrite (2026-11-27 16:35)

> [!success] Applied
> Optimized Matt skills **installed** into Hermes and **overwrote** prior live pack copies.

| Layer | Path | Result |
|-------|------|--------|
| First-class Matt | `~/.hermes/skills/matt-engineering/` (20), `matt-productivity/` (7), `matt-misc/`, `matt-in-progress/` | **39** skills copied from optimized archive |
| Runtime pack | `~/.hermes/skills/software-development/` | **Overwrote** `grill-plan`, `code-reviewer`, `bug-loop`, `session-handoff`, `spec-factory`; **added** `deep-modules`; **overlay** on `test-driven-development` |
| Harness symlinks | `~/.agents/skills`, `~/.claude/skills` | `matt-skills/scripts/link-skills.sh` **exit 0** |
| Pre-install backup | `~/.hermes/cache/scratch/matt-install-backup-20261127-163552/` | Prior pack + any prior matt-* cats |

### Pack overwrite sources

| Pack skill | Built from optimized Matt |
|------------|---------------------------|
| grill-plan | grilling + domain-modeling + docs-mode |
| code-reviewer | code-review |
| bug-loop | diagnosing-bugs |
| session-handoff | handoff |
| deep-modules | codebase-design (**new** pack skill) |
| spec-factory | to-spec + to-tickets + implement + implement-spec |
| test-driven-development | existing Hermes TDD + Matt tdd overlay section |

### How to unload this install

```bash
# Restore software-development pack from install backup
cp -a ~/.hermes/cache/scratch/matt-install-backup-20261127-163552/software-development/. \
      ~/.hermes/skills/software-development/
# Remove first-class cats if desired
rm -rf ~/.hermes/skills/matt-engineering ~/.hermes/skills/matt-productivity \
       ~/.hermes/skills/matt-misc ~/.hermes/skills/matt-in-progress
```

## How to revert (optimization only, archive text)

```bash
# Restore all SKILL.md to pre-optimization Matt text
cp -a ~/.hermes/cache/scratch/matt-skills-waveA-backup/20261127-153257/. \
      ~/.hermes/skills/matt-skills/skills/
```

SOUL: restore from preferred backup under `~/.hermes/SOUL.md.bak-*` if needed (Terminal-lock fine-tune is only on current `SOUL.md`).

---

## Related notes

- Plan file (filesystem): `matt-skills-OPTIMIZATION-PLAN.md` in Hermes scratch.
- Pack map: see `HERMES-PACK.md` beside this file in the pack root.
- Matt writing standard still lives at `skills/productivity/writing-for-agents/SKILL.md` (body largely upstream; minor hygiene only).
- **Upstream drift + the 13th skill:** [[matt-pocock-skills/upstream-docs/README]].

---

*Logged 2026-11-27 by Hermes session optimizing Matt pack + SOUL style.*

---

## Addendum 2026-12-14 — upstream moved 32 commits past the local pin

> [!info] What changed since this log
> This note records the **Hermes deltas** against Matt upstream as of 2026-11-27, pinned at `mattpocock/skills@fe3b143`. Upstream has since moved to `dc4eb4d` (2026-12-13), **32 commits ahead**. A fresh clone was made at `/home/thor/matt-pocock-skills` and diffed against the pin.

> [!warning] The gap is behavioural, not cosmetic
> **No skill was added or removed** in the range. Every commit is a **behaviour edit to a skill that is already installed locally**. A blind `git pull` of the upstream tree would overwrite the Hermes deltas logged above. A re-sync needs a merge strategy, which was already flagged as deferred in this note.

### Changed inside the 12 pipeline skills

| Skill | Upstream change | Effect on the local pack |
| --- | --- | --- |
| `code-review` | Diff is now `git diff --merge-base <fixed-point>` **plus untracked files** | Review now sees uncommitted work. Not present locally |
| `implement` | Fetch the ticket **and its spec** together | Closes a handoff hole. Not present locally |
| `implement-spec` | Delegate **all** hands-on work incl. debugging to subagents; comment review reports on the PR; rewrite the PR body before ready | Three behaviour changes. None present locally |
| `tdd` | New anti-pattern: **mock drift** | The local `test-driven-development` overlay lacks it |
| `wayfinder` | Prototype ticket body defers to the prototype skill; resolution pointers go under `## Decisions so far` | Two changes. None present locally |
| `grilling` | Exploration no longer blocks the frontier; **"every fact looked up"** is now part of done | Not present locally |
| `retro` | Style guide scoped to **steering files** | Not present locally |
| `handoff` | Date the document; warn that claims may be stale | Not present locally |
| `domain-modeling` | Only the Fowler bounded-context link survived; the ADR-commit change was **reverted** into `.out-of-scope/` | Not present locally |
| `ask-matt` | **Three** on-ramps, not two | Local router still describes the older map |

### Repo-wide

`AGENTS.md` was a symlink to `CLAUDE.md`; it is now a **real file** (PR #1583). Anything reading the `CLAUDE.md` path to find repo instructions needs updating.

### What did NOT change

- The skill set: 20 engineering, 9 in-progress, 4 misc, 7 productivity. Identical.
- The invocation split: 8 user-invoked and 4 model-invoked among the 12 pipeline skills.
- Upstream's rule that a user-invoked skill can never be called by another skill (`.agents/invocation.md:8`, `:22`).

### Next trajectory

An upgrade plan for the 12 and the design of a 13th skill, `/warp`, live in [[matt-pocock-skills/upstream-docs/README]] and in `/home/thor/plan-for-matt.md`. `/warp` is **specified, not built**.

### Upstream docs pages

The 12 upstream docs pages, extracted with Defuddle from the pinned GitHub HTML, sit in [[matt-pocock-skills/upstream-docs/README]].

*Addendum logged 2026-12-14 from a fresh clone at `dc4eb4d`.*
