---
title: Matt Pocock skills — upstream drift log and the 13th skill (warp)
date: 2026-12-14
updated: 2026-12-14
tags:
  - matt-pocock
  - skills
  - changelog
  - upstream-drift
  - warp
  - reference
aliases:
  - Matt upstream drift
  - warp plan
  - Matt skills 13th
status: active-log
sources:
  - "https://github.com/mattpocock/skills"
  - "https://github.com/mattpocock/skills/tree/dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf"
  - "https://github.com/mattpocock/skills/blob/dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf/docs/engineering/implement.md"
---

# Matt upstream drift and the 13th skill

> [!info] Scope
> Two things live here. First, **what changed upstream** between the commit the local Hermes pack was pinned to and the commit just cloned. Second, **the upgrade trajectory for the 12 pipeline skills plus the design of a 13th skill, `/warp`**, specified but not yet built.
> This is the successor log to [[Hermes - Matt Skills CHANGES]], which covers the 2026-11-27 optimization pass. That note stays as the record of the Hermes deltas; this one covers upstream movement and the next trajectory.

> [!quote] Provenance
> - Fresh clone: `/home/thor/matt-pocock-skills`, pinned at `dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf` (2026-12-13).
> - Local Hermes pack pin: `mattpocock/skills@fe3b143` (2026-11-30), unchanged since the optimization pass.
> - Upstream docs pages extracted with `defuddle parse <github-url> --md` into [[matt-pocock-skills/upstream-docs/README|upstream-docs]].
> - Full plan: `/home/thor/plan-for-matt.md` (573 lines, 47 source citations, all verified against the pinned clone).

---

## 1. The upstream drift: 32 commits the local pack has not seen

`git log fe3b143..dc4eb4d` returns **32 commits** across 14 `SKILL.md` files, 8 docs pages, `AGENTS.md`, `README.md`, `GLOSSARY.md`, `SCOPE.md`, and the plugin manifests.

> [!warning] The gap is real and it is not cosmetic
> The local pack's metadata declares `upstream: mattpocock/skills@fe3b143` in every Matt skill's frontmatter. Upstream has moved **32 commits** past that point, and **no skill was added or removed** in the range. Every change is a behaviour edit to a skill that is already installed locally.

### 1.1 Commits that touch the 12 pipeline skills

| Commit | Date | Subject | Skill |
| --- | --- | --- | --- |
| `12634f6` | 2026-12-03 | setup: point GitLab repos at `pr` for merge requests | setup (support) |
| `1f8d61c` | 2026-12-03 | setup: stop listing the skills that read the config | setup (support) |
| `793bb19` | 2026-12-03 | code-review: review uncommitted work too | **code-review** |
| `58af1d7` | 2026-12-03 | implement-spec: comment the review reports on the PR | **implement-spec** |
| `1429e4d` | 2026-12-04 | improve-codebase-architecture: load domain-modeling before grilling | improve-codebase-architecture |
| `328fd0e` | 2026-12-04 | prototype: cut the branch summaries so the agent reads the branch file | prototype |
| `b6bfc4e` | 2026-12-04 | retro: scope the style guide to steering files | **retro** |
| `bc50b96` | 2026-12-04 | implement-spec: rewrite the PR body before marking it ready | **implement-spec** |
| `f56eded` | 2026-12-04 | implement: fetch a ticket's spec along with the ticket | **implement** |
| `e007eb3` | 2026-12-04 | wayfinder: let the prototype skill define prototype tickets | **wayfinder** |
| `3de4df8` | 2026-12-04 | setup: offer GLOSSARY-MAP by bounded context | setup (support) |
| `64dedfb` | 2026-12-04 | domain-modeling, setup: link to Fowler's bounded context page | **domain-modeling** |
| `72188b2` | 2026-12-04 | grilling: stop asking questions while sub-agents explore | **grilling** |
| `4536c43` | 2026-12-05 | handoff: date the document and warn that its claims may be stale | **handoff** |
| `c31e169` | 2026-12-06 | check-frontmatter: build the repo path with fileURLToPath (Windows) | tooling |
| `3e16bfa` | 2026-12-06 | teach: remove orphaned GLOSSARY-FORMAT.md | teach |
| `0cd50eb` | 2026-12-07 | setup: drop "don't raise it" from the request-surface line | setup (support) |
| `3744ea9` | 2026-12-07 | docs: recommend disableBundledSkills for harness name collisions | docs |
| `b2fb441` | 2026-12-07 | setup-ts-deep-modules: catch type-only deep imports | setup-ts-deep-modules |
| `9169c92` | 2026-12-08 | plugin: declare the version in marketplace.json | tooling |
| `1fffdf0` | 2026-12-09 | grilling: done means every fact looked up | **grilling** |
| `e8b5b03` | 2026-12-10 | ask-matt: three on-ramps, not two | **ask-matt** |
| `acb2bcf` | 2026-12-10 | domain-modeling: commit an ADR with the code it explains | **domain-modeling** |
| `de544d8` | 2026-12-10 | Revert #1577; out-of-scope entry for when docs land relative to code | **domain-modeling** (reverted) |
| `5bcbaba` | 2026-12-11 | tdd: mock drift anti-pattern | **tdd** |
| `26fa27a` | 2026-12-11 | Make AGENTS.md the instructions file, drop the CLAUDE.md symlink | repo-wide |
| `8497ce4` | 2026-12-12 | wayfinder: add resolved decisions under the Decisions so far heading | **wayfinder** |
| `7dd7987` | 2026-12-13 | README: install one skill at a pinned commit | docs |
| `dc4eb4d` | 2026-12-13 | setup: don't rename an agent-context CONTEXT.md | setup (support) |

### 1.2 The behaviour changes, verbatim

Every hunk below was produced by `git diff fe3b143 dc4eb4d` against the pinned clone.

**`code-review`** (PR #1532, plus the diff-command change)
> The diff is `git diff --merge-base <fixed-point>` plus the untracked files (`git ls-files --others --exclude-standard`).

Before it was `git diff <fixed-point>...HEAD` (three-dot). The new form **also picks up untracked files**, so review now sees work that was never committed. Both sub-agent prompts changed from "The full diff command" to "Both diff commands". This is a real capability gain, and it interacts with a known upstream bug: review findings are *"a hypothesis, not evidence"* and are not re-verified.

**`implement`** (PR #1548)
> If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting.

One clause added: the spec comes with the ticket. This closes a handoff hole where the build ran against a ticket with no spec in context.

**`implement-spec`** (PR #1556, #1537, #1546)
> Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Before: only "Start every subagent with a fresh context window." The scope widened to **all hands-on work including debugging**. Two further changes: the code-review reports are now commented on the PR, and the PR body is rewritten (keeping closing references) before it is marked ready.

**`tdd`** (PR #1580)
> **Mock drift**: a boundary mock returns, raises or writes something the real dependency never would, so the test passes against behaviour that doesn't exist. Take the mock's behaviour from an independent source of truth too: a recorded response, the dependency's docs or types, a contract test.

A **fourth anti-pattern**, joining implementation-coupled, tautological, and horizontal slicing. The local Hermes `test-driven-development` overlay does not carry it.

**`wayfinder`** (PR #1549, #1585)
> Call the Skill tool with "prototype". Links the prototype as an asset.

The prototype ticket's inline definition was removed so the prototype skill owns it. And the resolution step now says to add the context pointer *"under the map's `## Decisions so far` heading"* rather than append to "Decisions-so-far", which removes an ambiguity in where a decision lands.

**`grilling`** (PR #1553, #1574)
> The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed.

Two changes: a running exploration no longer blocks the rest of the frontier (only downstream questions wait), and **"every fact looked up"** is now part of the done condition.

**`retro`** (PR #1547)
> Call the Skill tool with "writing-for-agents" for the style guide to steering files.

Narrowed from "the writing style guide" to steering files specifically.

**`handoff`** (PR #1554)
> Start the document with the date and time you wrote it, and tell the next agent that every claim was true then but may have moved on: check any state (branches, PRs, issues) before acting on it.

**`domain-modeling`** (PR #1551, #1577 then #1578)
PR #1577 added "commit an ADR with the code it explains" and was **reverted the next day** into a `.out-of-scope/` entry: the skills deliberately do not decide when a `GLOSSARY.md` change or an ADR is committed relative to the code it describes. Only the Fowler bounded-context link survived.

**`ask-matt`** (PR #1480)
Three on-ramps, not two.

**Repo-wide** (PR #1583)
> Make AGENTS.md the instructions file, drop the CLAUDE.md symlink

`AGENTS.md` was a symlink to `CLAUDE.md`; it is now a real file. Anything that reads the `CLAUDE.md` path to find repo instructions needs updating.

### 1.3 What did NOT change

- **No skill was added or removed.** The set is identical: 20 engineering, 9 in-progress, 4 misc, 7 productivity.
- **The invocation split is unchanged.** 8 user-invoked and 4 model-invoked among the 12 pipeline skills, exactly as before.
- **The `disable-model-invocation: true` rule is unchanged**, so upstream's own constraint still binds: a user-invoked skill can never be called by another skill (`.agents/invocation.md:8` and `:22`).

---

## 2. Why the 12

Upstream ships **40 skills** (27 in the plugin, 20 in engineering). The 12 are the pipeline that moves a change to a release-ready candidate:

`grill-with-docs` · `to-spec` · `to-tickets` · `implement` · `implement-spec` · `tdd` · `code-review` · `diagnosing-bugs` · `pr` · `retro` · `triage` · `wayfinder`

The other eight are not stages: `ask-matt` (router), `setup-matt-pocock-skills` (config), `codebase-design` and `domain-modeling` (vocabulary layers), `improve-codebase-architecture` (survey), `prototype` / `research` / `wizard` (detours).

> [!abstract] Extraction criterion
> A skill is in the 12 if removing it from the main flow leaves a hole a release-ready candidate falls through. All eight survive removal. The twelve do not.

---

## 3. The upgrade trajectory for the 12

Nine of twelve are SAFE or CAREFUL and can ship as one patch set. U12 is deliberately untouched.

| # | Skill | Main upgrade | Risk |
| --- | --- | --- | --- |
| U1 | `grill-with-docs` | Dependency precondition: name the missing skill instead of interviewing without the paper trail | SAFE |
| U2 | `to-spec` | Label honesty (the spec is an input, not a work order) plus ADR citation | CAREFUL |
| U3 | `to-tickets` | Size bound (one ticket when it fits a window) plus a failability check per criterion | SAFE |
| U4 | `implement` | Seam precondition, and an explicit closure handoff | CAREFUL |
| U5 | `implement-spec` | Worktree and `refs/stash` hazard: never share a working directory | CAREFUL |
| U6 | `tdd` | The worth-the-loop gate (upstream issue #746, still open) | SAFE |
| U7 | `code-review` | Re-verify every finding against the file it cites before acting | CAREFUL |
| U8 | `diagnosing-bugs` | Enforce the red-capable loop gate before Phase 3 | SAFE |
| U9 | `pr` | Require the spec in front of the merge-danger call | CAREFUL |
| U10 | `retro` | Cap the proposal queue, prune the oldest first | SAFE |
| U11 | `triage` | Label-mapping precondition, report a missing label rather than invent one | CAREFUL |
| U12 | `wayfinder` | The plan-don't-do guard moves into `/warp`, not into the skill | RISKY (deferred) |

> [!danger] The load-bearing finding
> Upstream's own docs state that `implement` *"has no completion step. It ends at the commit and never touches the work item"*, and that on a dependency chain *"if nothing gets closed, nothing ever becomes visibly unblocked."* **No skill in the set closes the ticket.** That is the hole the 13th skill fills, and the reason a 13th skill is architecturally correct rather than a band-aid.

---

## 4. The 13th skill: `/warp`

> [!tip] One line
> `/warp` walks a change up a ladder of levels, one level per run, and hands back a release-ready candidate with the tracker closed.

**Why it is not a band-aid:** upstream's `.out-of-scope/new-skills.md:9` rejects new skills that compose from existing ones. So `/warp` must own something the 12 do not own, and it owns exactly two things: **the ladder state** and **the closure guarantee**. Everything else it does, it delegates. If upstream ever fixes the closure gap, `/warp` should be deleted. That condition belongs in the skill body.

**The invocation constraint drives the design.** Eight of the twelve are user-invoked, and upstream forbids one skill calling another user-invoked skill (`.agents/invocation.md:8`, `:22`). So `/warp` is itself user-invoked, it can call only `tdd`, `code-review`, `diagnosing-bugs`, and `pr` directly, and every other stage is handed to the human with one precise instruction.

**The ladder:** Raw → Sharp → Sized → Built → Reviewed → Shipped. One level per run, never down.

**The seven internal steps:** Read the ground · Check the ladder's invariants · Choose one step, not several · Drive the stage · Verify the artifact, do not trust it · Raise the stone · Close the loop, or say why you cannot.

> [!todo] Deferred
> `/warp` is **specified, not built**. Phase P3 of the plan is parked on purpose. The full brief, including the composition table, the nine hard boundaries, the completion contract, the state artifact, and the exact repo obligations it would owe (SKILL.md, `agents/openai.yaml`, docs page, both READMEs, `plugin.json`, `ask-matt` rewiring, no em-dashes, a changeset), lives in `/home/thor/plan-for-matt.md` Section 4.

---

## 5. Upstream docs pages (Defuddle extraction)

> [!info] What these are
> The **upstream-authored** docs pages for the 12 pipeline skills, extracted from the GitHub HTML at the pinned commit `dc4eb4d` with `defuddle parse <url> --md`. They are the reference for what upstream currently says, separate from the local Hermes rewrites.

| Page | Upstream page |
| --- | --- |
| [[matt-pocock-skills/upstream-docs/grill-with-docs\|grill-with-docs]] | `docs/engineering/grill-with-docs.md` |
| [[matt-pocock-skills/upstream-docs/to-spec\|to-spec]] | `docs/engineering/to-spec.md` |
| [[matt-pocock-skills/upstream-docs/to-tickets\|to-tickets]] | `docs/engineering/to-tickets.md` |
| [[matt-pocock-skills/upstream-docs/implement\|implement]] | `docs/engineering/implement.md` |
| [[matt-pocock-skills/upstream-docs/implement-spec\|implement-spec]] | `docs/engineering/implement-spec.md` |
| [[matt-pocock-skills/upstream-docs/tdd\|tdd]] | `docs/engineering/tdd.md` |
| [[matt-pocock-skills/upstream-docs/code-review\|code-review]] | `docs/engineering/code-review.md` |
| [[matt-pocock-skills/upstream-docs/diagnosing-bugs\|diagnosing-bugs]] | `docs/engineering/diagnosing-bugs.md` |
| [[matt-pocock-skills/upstream-docs/pr\|pr]] | `docs/engineering/pr.md` |
| [[matt-pocock-skills/upstream-docs/retro\|retro]] | `docs/engineering/retro.md` |
| [[matt-pocock-skills/upstream-docs/triage\|triage]] | `docs/engineering/triage.md` |
| [[matt-pocock-skills/upstream-docs/wayfinder\|wayfinder]] | `docs/engineering/wayfinder.md` |
| [[matt-pocock-skills/upstream-docs/CHANGELOG\|CHANGELOG]] | upstream `CHANGELOG.md` (66 KB) |

> [!note] Fidelity
> The extraction was verified against the local clone. `pr.md` is byte-identical. The other eleven differ only in Defuddle's markdown normalization: upstream renders a bold question and its answer on separate lines, Defuddle merges them onto one. No content was dropped. The chrome check found no GitHub navigation residue in any file.

> [!example] Re-extracting
> ```bash
> BASE="https://github.com/mattpocock/skills/blob/dc4eb4d7e5e8c7a6720fb10d7823984ad11b49bf/docs/engineering"
> for s in grill-with-docs to-spec to-tickets implement implement-spec tdd \
>          code-review diagnosing-bugs pr retro triage wayfinder; do
>   defuddle parse "$BASE/$s.md" --md -o "$s.md"
> done
> ```
> `aihero.dev` timed out from this machine (10 s fetch limit), so the extraction ran against the GitHub HTML instead. `raw.githubusercontent.com` is rejected by Defuddle because it is not an HTML page.

---

## 6. Related notes

- [[Hermes - Matt Skills CHANGES]] — the 2026-11-27 optimization log: every Hermes delta against Matt upstream, and how to revert it.
- [[matt-pocock-skills/README]] — the installed-pack reference: most-installed skills, the `implement_step` variant, and the `_support/` dependencies.
- Plan file (filesystem): `/home/thor/plan-for-matt.md`.
- Fresh clone (filesystem): `/home/thor/matt-pocock-skills`.

---

*Logged 2026-12-14 by a Hermes session that cloned upstream at `dc4eb4d`, diffed it against the local `fe3b143` pack, extracted the 12 upstream docs pages with Defuddle, and specified the 13th skill.*
