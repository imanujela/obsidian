---
title: Matt Pocock Skills Pack
tags:
  - skills
  - matt-pocock
  - reference
aliases:
  - Matt Pocock Skills
---

# Matt Pocock Skills Pack

> [!info] Source
> Cloned from [mattpocock/skills](https://github.com/mattpocock/skills) at commit `f72828b` on 2026-12-05. MIT licensed; the upstream `LICENSE` sits beside this note.
>
> **Superseded 2026-12-14:** the live local pack is pinned at `mattpocock/skills@fe3b143` (2026-11-30), and upstream has moved to `dc4eb4d` (2026-12-13), **32 commits ahead**. A fresh clone sits at `/home/thor/matt-pocock-skills`. The drift log, the 12 upstream docs pages extracted with Defuddle, and the 13th-skill design live in [[matt-pocock-skills/upstream-docs/README]].

> [!tip] Top three by installs
> [skills.sh/mattpocock/skills](https://skills.sh/mattpocock/skills) reports **35.8M total installs**. The leaders are **grill-me** (1.7M), **grill-with-docs** (1.4M), and **improve-codebase-architecture** (1.3M). `tdd` is fourth at 1.3M.

> [!quote] Evidence
> Ranking: [skills.sh/mattpocock/skills](https://skills.sh/mattpocock/skills), retrieved 2026-12-05. Step run: `docs/engineering/implement.md`, “A run has five steps, in order.” Source snapshot: [github.com/mattpocock/skills/tree/f72828b](https://github.com/mattpocock/skills/tree/f72828b1963140a33111a18bb3c4c64ebac305bc).

> [!note] Layout
> Root: the three most-installed skills plus `implement_step/`. `_support/`: five dependencies plus the `implement-spec` variant. Every description below is 100–450 characters.

## Most-installed skills

### [[grill-me/SKILL|grill-me]] — 1.7M installs
Matt's most-installed skill and the cheapest way in: a tiny user-invoked wrapper that hands the session to the `grilling` primitive. That primitive interviews you in numbered frontier rounds, proposing an answer to every open decision, until the whole design tree is settled. Use it outside a repo, where no glossary or ADR trail is needed.

### [[grill-with-docs/SKILL|grill-with-docs]] — 1.4M installs
The repo-aware version of grill-me. It runs the `grilling` interview and `domain-modeling` together, so every settled decision sharpens the project's ubiquitous language and writes GLOSSARY.md and ADRs inline. Slower than grill-me, but it leaves a durable paper trail that later agent sessions inherit. This is the main-flow starting point for real engineering work.

### [[improve-codebase-architecture/SKILL|improve-codebase-architecture]] — 1.3M installs
Scans the codebase for shallow modules and deepening opportunities, weighting recently changed hot spots. It sends an explorer subagent through the code, writes a self-contained HTML report with before/after diagrams and a top recommendation, then grills you through the candidate you choose. A periodic codebase-health survey, not a rescue mission.

## The step-by-step execution skill

### [[implement_step/SKILL_step|implement_step]] — marked `_step`
Executes work that has already been planned. Point it at a ticket, a spec, or the plan you just agreed; it never reopens the plan. One run is five ordered steps: read the ticket and find the seams, drive TDD slice by slice, typecheck often, run the full suite once, then code-review and commit. The official five-step runbook sits beside it as `RUNBOOK.md`.

> [!question] Why this one is the `_step` skill
> Its official runbook says: “`implement` builds work that has already been decided… It never reopens the plan… A run has five steps, in order.” That is the repo's cleanest “planned execution, step by step.” `implement-spec` is the whole-spec orchestration variant and explicitly says the tickets are a task graph, not a step-by-step checklist.

> [!abstract] Runbook
> [[implement_step/RUNBOOK|Read the five-step run]] — the official doc copied beside the skill.

> [!warning] Where the checklist went
> Current upstream has no per-cycle checklist. `tdd`'s old “Checklist Per Cycle” was deliberately dropped in the 2026 reshape (`CHANGELOG.md`). `to-tickets` is where `- [ ]` acceptance criteria are minted, and `implement` consumes them. The local Hermes rewrite of `tdd` still carries a “Checklist Reasoning (plan-then-follow)” GOALS block, but that text is not in the GitHub repo.

> [!warning] The marker
> The folder is `implement_step/` and its protocol file is `SKILL_step.md`. To install it as a normal Hermes skill, copy the folder as `implement/` and rename the file to `SKILL.md`; keep `RUNBOOK.md` beside it.

## Support skills (`_support/`)

These five are called by name by the four above; `implement-spec` is included as the whole-spec variant. Copy each folder into your skills root, flattened, so the wrappers resolve.

- `grilling` — The reusable interview engine behind grill-me, grill-with-docs, triage, wayfinder and architecture reviews: frontier rounds, numbered questions, a recommended answer for each, facts looked up by the agent, decisions left to you.
- `domain-modeling` — Keeps the project's domain language honest: challenges fuzzy terms, resolves overloaded words, records new terms in GLOSSARY.md, and writes ADRs for decisions that are hard to reverse.
- `codebase-design` — The deep-module vocabulary and design discipline used by tdd and architecture reviews: module, interface, depth, seam, adapter, leverage, locality, plus the deletion test and design-it-twice.
- `tdd` — Red-green-refactor discipline: what makes a test worth keeping, testing at pre-agreed public seams, vertical slices, the anti-patterns, mocking guidance, and the rules of the loop.
- `code-review` — Two-axis review of the diff since a fixed point: Standards (repo conventions) and Spec (does it match the originating issue?), run as parallel subagents so each review stays uncontaminated, then reported side by side.
- `implement-spec` — The whole-spec variant: instead of one ticket per run, it reads the spec's tickets as a task graph, runs implementer subagents across the ready frontier in parallel worktrees, merges to one integration branch, and closes with code-review. A task graph, explicitly not a step-by-step checklist.

> [!example] Installing one skill
> Copy its folder into `~/.hermes/skills/`, keeping `SKILL.md` at the folder root. The three root skills are small wrappers; without `_support/grilling` and `_support/domain-modeling` they have nothing to call.

## Upstream drift, the 12, and the 13th skill

### [[matt-pocock-skills/upstream-docs/README|Upstream drift and `/warp`]]
The 32 upstream commits this pack has not seen, the upgrade trajectory for the 12 pipeline skills, and the full design of `/warp` (the 13th skill, **specified not built**). The 12 upstream docs pages extracted with Defuddle sit in the same folder.