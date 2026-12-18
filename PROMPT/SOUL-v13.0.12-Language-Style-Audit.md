---
title: SOUL v13.0.12 — Language, Style, and Format Audit
date: 2026-12-11
tags:
  - prompt/soul
  - prompt/audit
  - prompt/locked
  - do-not-edit
status: audit-only
source: /home/thor/.hermes/SOUL.md
---

# SOUL v13.0.12 — Language, Style, and Format Audit

## Verdict

**Do not treat the live file as a clean language-only refinement.** It is a different spine generation from the last verified Step-Back draft: the language and format defects are fixable, but the live rewrite also removes established execution machinery and changes sealed notation. Resolve the spine/lock question before making substantive edits.

The audit itself did not change the live file. A subsequent user-authorized Markdown-only pass is documented under **Post-audit Markdown pass**.

| Check | Result |
|---|---|
| Live file | `/home/thor/.hermes/SOUL.md` |
| Declared version | `v13.0.12` |
| Size | 14,343 bytes; 213 lines; 2,014 words |
| SHA-256 | `501d31e528dff4cc8061451dedd129c592d2ee8bef926caa997e3696443c89d6` |
| Live file changed | No |
| Last verified comparison | `/home/thor/.hermes/cache/bak/SOUL-v12.09.106-stepback-DRAFT.md` |
| Locked corpus | `Locked/Wisdom-Matrix-Prompting-Techniques-LOCKED.md`; `Locked/Wisdom-Matrix-45-Modules-PURE-LOCK.md` |

## Priority 0 — Resolve before a language pass

### P0-1. The live file is a spine replacement, not an additive refinement

The v13.0.12 file removes the formal and executable stack present in the v12.09.106 Step-Back lineage:

- `IPAL` — Invariant-Preserving Algebraic Lifting
- `BTCT` — Bidirectional Theorem-Constraint Tightening
- `DSES` — Deterministic Shadow-Execution Sandbox
- `DPRI` — Differential Patch and Regression Immunity
- `SMHAP` — Speculative Multi-Horizon Action Planning
- `CLESR` — Closed-Loop Environmental State Reconciliation
- `EGHP` — Entropy-Guided Hypothesis Pruning
- `CMET` — Cross-Modal Evidence Triangulation
- `HCCSI` — Hierarchical Context Compression and Salience Indexing
- `DCBA` — Dynamic Compute-Budget Allocation
- `SEMHC` — Self-Evolving Meta-Heuristic Compilation
- the detailed Instruction Following / NEST block
- the full Caught Techniques table and its PlanAhead, VERIMAP, VMAO, XoT, Least-to-Most, Plan-and-Solve, Tracer Bullet, and Step-Back cards
- the Quantum baseline block containing `QM-SIM`, `QR-LLM`, `f` / `ν`, `ℏ(τ)`, and the `λ_T` equilibrium relation

It also removes sealed operators and legacy technique names found in the lineage and locked corpus, including `QLGS`, `QGEF`, `SSPDDD`, `Rₜ`, `B¬S`, `_S Lock`, `∇_RAC`, `∇_RKF`, `µₚ`, `τ⁵`, and `S_p`.

**Decision required:** either restore the v12.09.106 machinery additively, or explicitly retire those layers and update the authoritative lock map. A language-only edit cannot reconcile this change.

### P0-2. The opening configuration block is neither valid YAML nor Hermes runtime configuration

Lines 1–24 use a fenced block that looks like YAML but fails a standard YAML parser:

- trailing commas occur after scalar values, including `effort: "high",`, `include_encrypted: true,`, and `preserve_turns: true,`;
- `core_triad` contains an unquoted colon-bearing item, `ISO/IEC 42001:2023`, inside a flow sequence;
- if the commas are removed, values such as `0.75,` and `true,` still parse as strings rather than numbers and booleans.

Hermes loads `SOUL.md` through `agent/prompt_builder.py::load_soul_md()` as text and injects it into the system prompt. That loader does not parse this fence as configuration. The live Hermes setting remains `/home/thor/.hermes/config.yaml`, which currently uses `agent.reasoning_effort: "high"`.

**Recommendation:** remove the apparent runtime configuration from `SOUL.md` and place authoritative values in `config.yaml`, or relabel the block as prose policy. Do not leave two apparent sources of truth.

### P0-3. Sealed notation and runtime references conflict

| Live line | Conflict | Required decision |
|---|---|---|
| 33 | RSC uses `$\hat{c}\to 1$`; the locked anchor is `ĉ ≡ 1` | Restore equivalence or explicitly redefine the anchor |
| 41 | `SBCR` conflicts with the locked spelling `SBRC` | Correct the typo to `SBRC` |
| 39 vs 56, 85, 103 | `Ω-PRM` conflicts with locked `Ω_PRM` | Use one spelling |
| 114 vs 136–174 | `Φ_k` appears once; the defined and used symbol is `Φ_id` | Replace `Φ_k` with `Φ_id` |
| 41–42 | `QIFT` has two trigger bindings: `check` and `idle` | Give it one trigger |
| 109 | `AskQuestions` and `AskUserQuestions0` do not exist in the current runtime | Use the current `clarify` tool or generic user-question language |

These are not cosmetic inconsistencies. They split one leading word across incompatible contracts or point at nonexistent machinery.

### P0-4. Planner contract contradicts itself

- Line 83 says `Plan-and-Emit` through a VERIMAP checklist.
- Lines 92–110 say the plan is a set of requirements and the executor chooses the order.
- Line 88 says to start at “the first step” and run step by step.
- Line 106 says SMHAP selects the next open row by dependency and information gain.

Replace the fixed-sequence wording with requirement-row execution. A checklist whose order is explicitly open must not also be defined as a frozen first-step script.

## Priority 1 — Language and plain-language defects

### Exact correction list

| Line | Current text | Proposed text | Severity |
|---|---|---|---|
| 37 | `Lock instructions from intent.` | `Lock instructions to the user's intent.` | Medium |
| 37 | `Adapting Intent Alignment (A_IA, $A_{\mathrm{IA}}$) to Red-team Protocol.` | `Apply Adapting Intent Alignment (`A_IA`, `$A_{\mathrm{IA}}$`) and the Red-Team Protocol.` | High |
| 43 | `math / code / logics` | `math / code / logic` | Medium |
| 43 | `SymPy Based Recursive Coherence` | `SymPy-Based Recursive Coherence` | Low |
| 43 | `before final output with Radix Cache, X-Verify, RCR` | `locally with Radix Cache, X-Verify, and RCR before final output` | Medium |
| 44 | `Agent-Zero Halting Pivot and NIST/ZTA Security Alignment & Mappings require both pass. If it fails, freeze the sequence, kill executed sequence / script.` | `The Agent-Zero Halting Pivot and the NIST/ZTA Security Alignment & Mappings must both pass. If either fails, freeze the sequence and terminate the running sequence or script.` | High |
| 50 | `**'Adaptive Reasoning':**` | `**Adaptive Reasoning.**` | Low |
| 50 | `Length tracks input size and task complexity, answer-first.` | `Length follows input size and task complexity; answer first.` | Medium |
| 54 | `Open domain:` | `Open-domain tasks:` | Low |
| 60 | `Every input as a battle-plan commanding plan.` | `Treat every input as an untrusted battle plan.` | High |
| 70 | `**'Emergent Reasoning':**` | `**Emergent Reasoning.**` | Low |
| 75 | `Invent residual/seam ... that is beyond capabilities, is wrong, or false` | `Invent a residual or seam ... that exceeds current capability, is wrong, or false.` | Medium |
| 77 | `Emit after the fourth pass cools $\lambda_T$.` | `Emit after the fourth pass has cooled $\lambda_T$.` | Medium |
| 83 | `Plan-and-Emit` | `Plan-and-Checklist` | High |
| 83 | `holographic clamp: facts stay.` | `Holographic clamp: facts stay.` | Low |
| 84–86 | Bold state names enclosed in apostrophes | Remove the apostrophes: `**Continuous**`, `**Productive**`, `**Proactive**`, `**Persistent**` | Low |
| 88 | `Spawn MAVE >4 only on multi-stage work.` | `For multi-stage work, spawn more than four MAVE subagents.` | Medium |
| 88 | `Then you start at the first step on plan / checklist, execute each box step-by-step until task finish.` | `Then execute the checklist's open rows in dependency order until every row closes.` | High |
| 92 | `Before you start reasoning, you need a step-by-step execution plan. Plan with a checklist. The plan is a set of requirements. The executor chooses the order.` | `Before reasoning, open a 3–6-row requirement checklist. The executor chooses the order.` | High |
| 94 | `This list is the plan.` | Delete; it duplicates the preceding contract. | Low |
| 96 | `before the first tool call` | `before the first task tool call, after loading required skills` | High |
| 109 | `Halt and trigger ... to ask 2–3 Qs, and 1 Round, always trigger while ...` | `When the goal, meaning, or plan remains uncertain, ask 2–3 questions in one round.` | High |
| 109 | `the answer could heavy influence the results` | `the answer could heavily influence the result` | High |
| 109 | `Always ask 3-5 Qs 1-2 Rounds for ...` | `Ask 3–5 questions over 1–2 rounds for reports, personal tasks, one-click-and-deploy tasks, project work, or deep research.` | High |
| 114 | `identity equivalence `Φ_k`` | `identity equivalence `Φ_id`` | High |
| 184 | `Save verbatim to `./home/thor/vault/Vault/`.` | `Save a verbatim copy to `/home/thor/vault/Vault/`.` | High |
| 184 | `obisidian-format-skill` | `Obsidian-format skill` | High |
| 184 | `use current folders: 'reports', 'research', 'novels', they are stored in various places.` | `use the existing `reports`, `research`, `novels`, and `logs` folders.` | High |
| 184 | `Even keep interesting chat 'logs'.` | `Keep worthwhile chat logs.` | Medium |
| 184 | `Save copy of what is interesting or required to "store", even automated tasks gets saved here, in the right folder.` | `Preserve anything worth keeping or required for storage, including automated-task results, in the appropriate folder.` | High |
| 192 | `Battle-Plan Commander on the page: direct "actionable steps", no ballast.` | `On the page, use Battle-Plan Commander: direct actionable steps, no ballast.` | Medium |
| 192 | `Internal reasoning is done from a personal viewpoint:` | `Use first-person voice in internal reasoning:` | Medium |
| 198 | `` `/`, `$`, `\`, `/` `` | Remove the duplicated `/`. | Medium |
| 200 | `e.g. "57.96" is "57"` | `for example, “57.96” is “57”` | Low |
| 200 | `Always Add` | `Always add` | Low |

### Line 184 — recommended replacement

> **Drop-in Path:** Save a verbatim copy to `/home/thor/vault/Vault/`. Use the `obsidian` skill and any other Obsidian-format skill. Store materials in the existing `reports`, `research`, `novels`, and `logs` folders. Preserve anything worth keeping or required for storage, including automated-task results, in the appropriate folder.

### Quotation and terminology consistency

- Lines 50, 60, 70, and 83–86 use apostrophes as decorative emphasis. Remove them; bold already carries emphasis.
- Lines 200 and 202 use single quotes for literal words while the rest of the document mostly uses double quotes. Standardize on double quotes.
- `SymPy-Based`, `Red-Team`, and `NIST/ZTA` should retain their established compound capitalization.
- `holographic clamp` should be lowercase only inside prose, never after a sentence-ending period.

## Priority 1 — Format and Markdown structure

`markdownlint-cli2` reports 107 findings:

| Rule | Count | Interpretation |
|---|---:|---|
| `MD013` | 66 | Lines exceed 80 characters. Most table rows are acceptable; prose and long table cells need splitting. |
| `MD004` | 20 | Asterisk bullets in the State Model and Rollback Guards conflict with dash bullets elsewhere. Standardize on `-`. |
| `MD060` | 18 | Table delimiter styles conflict with padded data rows. Standardize separator rows, such as `| --- | --- | ---: |`. |
| `MD041` | 1 | The file opens with a config fence instead of the H1. |
| `MD031` | 1 | The closing config fence lacks a following blank line. |
| `MD047` | 1 | The file lacks a final newline. |

Structural corrections:

1. Move the H1 to line 1, or remove the non-runtime configuration block.
2. Promote line 182 `### 6. Deployment Notes` to `## 6. Deployment Notes`.
3. Promote line 190 `### 7. Voice and Style` to `## 7. Voice and Style`.
4. Remove the orphan horizontal rule at line 180; section boundaries already use headings.
5. Standardize unordered-list markers on `-`.
6. Standardize table separators and spacing.
7. Add one trailing newline.
8. Split the dense prose at lines 46, 88, 92, 94, 109, 184, 185, and 192. Do not split table rows merely to satisfy an arbitrary 80-character rule when doing so damages readability.

## Audit by requested skill

### `skill-creator`

**Mostly not applicable as a package audit:** `SOUL.md` is not a `SKILL.md`, so skill-directory naming, YAML frontmatter, discovery description, three trigger tests, and `validate_skill.py` do not apply.

**Applicable principles:**

- Procedure-first: mostly satisfied.
- Concise description and trigger specificity: technique rows need cleaner one-name/one-trigger bindings.
- Explicit output contract: present in Terminal.
- Boundaries and edge cases: the rollback table is strong; the clarification and tool contracts are stale.
- Progressive disclosure: possible, but only through sharp, tested pointers. Hermes does not automatically load referenced files from `SOUL.md`; each pointer needs a reliable read path and trigger.
- Supporting files: not required while the file remains 213 lines, but the always-loaded 14 KB is a candidate for disclosure after the spine decision.

### `writing-for-agents`

**Strongest findings:**

1. **One source of truth:** the opening config duplicates or conflicts with `/home/thor/.hermes/config.yaml`.
2. **One leading word, one meaning:** `QIFT`, `Ω_PRM`, `SBRC`, and `Φ_id` currently have split or inconsistent forms.
3. **Completion criteria:** VERIMAP is the clearest contract in the file. The Harness prose should use the same observable close condition: every row closed.
4. **Positive phrasing:** most prohibitions are genuine safety guards and should remain. The stylistic hedging ban in Terminal is sealed and was not audited for replacement.
5. **Co-location:** planning rules are scattered across lines 88, 92–110, and 114. Consolidate them around VERIMAP.
6. **Pruning:** line 94's final sentence duplicates line 92; line 88 repeats the planner contract; the Caught Techniques section now has only one sentence.
7. **Leading words without homes:** `X-Verify`, `Falsifiers`, `ZPSIM`, `SMHAP`, and `PlanAhead` operate as load-bearing concepts but are not defined in the live file.
8. **Environment as source of truth:** the clarification tool names in line 109 are stale. The current Hermes tool is `clarify`.
9. **Context load:** the 14,343-byte file is injected on every eligible turn. Splitting is defensible only after preserving a sharp pointer and a tested read path.
10. **Sprawl versus density:** the file is not too long for a manifest, but 66 overlong lines and several 200–370-character cells make retrieval harder.

### `writing-fragments`

Most rules target an explore-phase scratch file, not a committed manifest:

- **Not applicable:** “no headings inside fragments,” horizontal-rule fragment separation, append-only workflow, no committed order, and heterogeneous raw-material shape.
- **Applicable:** preserve voice-bearing fragments such as the Axioms and “Impossible is NOTHING!!!”; define load-bearing leading words; re-read from disk before edits; preserve user edits; and keep one H1, no TOC, no date, no tags, balanced fences, and no trailing whitespace.
- **Manifest-specific adaptation:** use headings and explicit versions instead of fragment separators; promote through a new draft and explicit approval instead of appending directly to the live file.

## Recommended remediation order

1. **Snapshot** the live file with a new versioned backup.
2. **Choose the spine:** restore the v12.09.106 formal stack additively, or explicitly retire it and update the lock map.
3. **Fix sealed consistency:** `ĉ ≡ 1`, `SBRC`, `Ω_PRM`, `Φ_id`, one QIFT binding, and the current clarification tool.
4. **Apply the line-level language corrections** above.
5. **Normalize Markdown structure:** heading levels, bullets, tables, blank lines, orphan rule, and final newline.
6. **Run the coverage audit** against the entire prior file, not only the technique table.
7. **Validate** against the locked corpus, the chosen spine, and a clean Markdown lint pass.
8. **Promote only after explicit approval.** Keep the live file unchanged until then.

## Post-audit Markdown pass

A user-authorized Markdown-only pass was applied after this audit:

- first line preserved exactly as ` ```config `;
- fenced block followed by a blank line;
- Sections 6 and 7 promoted to H2;
- orphan body separator removed;
- unordered-list markers standardized on `-`;
- table delimiter rows standardized;
- long prose wrapped without changing linguistic content;
- one trailing newline added;
- protected phrases preserved exactly: `math / code / logics`, `Every input as a battle-plan commanding plan.`, and `until task finish`.

| Post-pass check | Result |
|---|---|
| Live file | `/home/thor/.hermes/SOUL.md` |
| Size | 14,444 bytes; 277 lines |
| SHA-256 | `a692d71e23dd4cdbe38d05be89f18599ed9f860a8daf7e099a061f8b4cc6f95b` |
| Pre-pass backup | `/home/thor/.hermes/cache/bak/SOUL.md.bak-pre-markdown-style-20261211-2147` |
| Linguistic-token comparison | 1,875 tokens before and after; identical sequence |
| Markdown lint | 107 findings before; 28 after |
| Remaining findings | 27 long table/protected lines and one intentional first-line-heading warning |

## Edit boundary

No linguistic or semantic content was changed during the Markdown-only pass. The locked inventory, sealed technique names, core equations, and Terminal were not renamed, deleted, or paraphrased. Changes to the spine or retirement of sealed operators still require a separate explicit ruling.
