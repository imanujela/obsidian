---
title: Power Prediction — dual/triple technique combos (X2/X3/X4)
aliases:
  - power-prediction
  - prediction-power-combos
tags:
  - forecasting
  - prompting
  - brier-score
  - superprediction
  - arxiv
  - research
date: 2026-12-11
source: deep search, 20 queries + arXiv API + Defuddle extraction
---

# Power Prediction — what dual/triple technique combos actually buy

> **Bottom line (norm = 0.16 Brier).** The strongest direct evidence is a reasoning-guided reconciliation finetune: **−9.3% Brier**, i.e. **0.160 → ~0.145** (−0.0149). The largest dual-combo benchmark (38 prompts, 6 models, 100 ForecastBench questions) reports mean Brier differences of **−0.012 to −0.017** for compound prompts, i.e. **0.160 → 0.143–0.148** — but **none survives Benjamini–Hochberg correction**. Prompt *accumulation* is mostly non-additive; **selection + weighted aggregation** is where the real, repeatable power sits.

---

## 1. Method log (what was actually run)

| Step | What | Count |
|---|---|---|
| Deepsearch | 20 distinct queries (prompt combos, Brier, superprediction, dual/triple prompts, negative results) | 20 |
| Search hits | results returned (5 per query) | ~100 |
| arXiv API sweep | 12 queries, relevance-sorted, deduped by ID | 257 unique papers |
| Screen | abstract mentions Brier **and** prompt combination | 1 |
| Full-text extraction | Defuddle (`defuddle parse <url> --md`) on 13 pages; PDF extraction on 4 papers | 17 |
| Combos catalogued | distinct technique combinations with a reported result | 22 |

Filter applied per your rule: **absolute Brier < 0.2, lower is better** ("world-ranking" cut). Only **2 of 17** sources report a mean Brier strictly under 0.20; the rest report accuracy, MAE, ECE, hallucination rate, or relative deltas only.

Defuddle was installed during this run (`npm install -g defuddle`, v0.19.13) because it was not on PATH.

---

## 2. The 0.16 arithmetic (explicit assumptions)

Brier: `BS = mean((p − o)²)`, lower is better. Climatology at b = 0.5 is `0.25`; Brier skill score `BSS = 1 − BS/BS_clim`.

Two readings of "norm = 0.16", both shown because the source papers do not use a normalized Brier:

| Reading | 0.16 means | BSS at 0.16 | Effect of −9.3% relative Brier gain |
|---|---|---|---|
| A. Raw Brier | BS = 0.160 | 1 − 0.16/0.25 = **0.36** | BS = 0.160 × 0.907 = **0.1451** (−0.0149); BSS = 0.420 |
| B. Normalized Brier | BS/BS_clim = 0.16 | 1 − 0.16 = **0.84** | norm = 0.1459 (−0.0141); BS = 0.25 × 0.1459 = **0.0365**; BSS = 0.854 |

Worked deltas from the catalogue (absolute Brier points, assuming a 0.160 base):

| Combo class | Reported effect | Δ on 0.160 base | Result |
|---|---|---|---|
| Reasoning + consistency + finetune (2611.17735) | −9.32% | −0.0149 | **0.1451** |
| Best compound prompt bundle, All Human (2506.01578) | −0.017 (p=.010, adj .105) | −0.0170 | 0.1430 (n.s. after correction) |
| Frequency-Based Reasoning + CoT (2506.01578) | −0.016 (p=.014, adj .105) | −0.0160 | 0.1440 (n.s.) |
| Chain of Thought + Deep Breath (2506.01578) | −0.015 (p=.018, adj .105) | −0.0150 | 0.1450 (n.s.) |
| All-prompts bundle (2506.01578) | −0.014 (p=.036, adj .124) | −0.0140 | 0.1460 (n.s.) |
| Base Rate First + Frequency-Based Reasoning (2506.01578) | −0.012 (p=.072, adj .162) | −0.0120 | 0.1480 (n.s.) |
| Weak-to-strong pair, learned pooling (2609.33257) | "within 5% of best individual" | **not convertible** | needs best individual's BS |
| Prompt-pattern composition (2026 EMNLP) | 4.25–10.46% of pairs beat stronger constituent | **not convertible** | no absolute BS reported |

> **Honest answer:** if "norm" = raw 0.16, the best defensible combo gain is **≈ −0.015 Brier (−9.3%)**, i.e. **~0.145**. If "norm" = normalized 0.16, the same relative gain is **−0.0141 normalized**, moving BSS 0.840 → 0.854. Anything larger would be fabricated: no paper in this sweep reports a combo that moves a 0.16 baseline by more than ~0.017 Brier.

---

## 3. Master table — all combos found (22)

Sorted by evidence strength, not by claimed novelty. "Brier<0.2" = does the source report a mean absolute Brier below 0.20?

| # | Combo (arity) | Domain / task | Source | Result | Brier<0.2 | Δ on 0.16 |
|---:|---|---|---|---|---|---|
| 1 | Reasoning trace + consistency loss + finetune on RAG forecaster (X3 pipeline) | ForecastBench, 243 market + 1,344 dataset questions | arXiv 2611.17735 | BS 0.151657 → 0.137519 (−9.32%, ±0.59); vs no-reasoning-trace 0.141696 (−6.57%) | **Yes** (0.1375) | −0.0149 |
| 2 | All-Human bundle: Base Rate First + Frequency-Based Reasoning + Pros/Cons + premortem + hypotheticals + … (9-prompt, X9) | ForecastBench, 6 models incl. o1/o1-mini | arXiv 2506.01578 | Mean Δ −0.017 (SD .140), N=465, p=.010, adj p=.105 | No (~0.21) | −0.0170 |
| 3 | Frequency-Based Reasoning + Chain of Thought (X2) | same | 2506.01578 | −0.016 (SD .136), N=462, p=.014, adj p=.105 | No | −0.0160 |
| 4 | Chain of Thought + Deep Breath (X2) | same | 2506.01578 | −0.015 (SD .132), N=452, p=.018, adj p=.105 | No | −0.0150 |
| 5 | All prompts, comprehensive bundle (X~17) | same | 2506.01578 | −0.014 (SD .142), N=464, p=.036, adj p=.124 | No | −0.0140 |
| 6 | Base Rate First + Frequency-Based Reasoning (X2) | same | 2506.01578 | −0.012 (SD .144), N=462, p=.072, adj p=.162 | No | −0.0120 |
| 7 | Weak-to-strong pair + learned linear pooling (X2 models, learned weights) | ForecastBench, 70 forecasters, 16 groups, 1,121 pairs | arXiv 2609.33257 | Beats strongest individual in 11/16 groups; within 5% Brier in 16/16; no near-best constituent needed; good ECE | No (relative) | not convertible |
| 8 | Multi-cognition agents (perspective-taking) + retrieval + group reliability scoring (X3 pipeline) | 8 event categories; Llama-3.1-70B | EMNLP 2025 Findings 258 (MCA) | 82.3% accuracy vs 79.5% human crowd; +4.7% avg; biases alleviated | No (accuracy) | n/a |
| 9 | Prompt-pattern selection over accumulation (choice-based composition, 1.01× tokens) | 18 patterns, 306 ordered pairs, 7 benchmarks, 6 task types | EMNLP 2026 Findings 767 | Only 6.86/10.46/4.25% of ordered pairs beat the stronger constituent; saturation at 4–5 patterns | No | n/a |
| 10 | Prompt selection on validation + inverse-Brier weighting of 3 scratchpad prompts (X1+X4) | ForecastBench-style, GPT-4 + Claude-2.1 | arXiv 2402.18563 | GPT-4 mean BS ≈ 0.20; near human aggregate; ensemble beats single best scratchpad | Borderline (~0.20) | n/a |
| 11 | Mandatory Probability + Base Rate Fallback (X2) | ForecastBench | 2506.01578 | −0.002 (n.s.) | No | −0.0032 |
| 12 | Multi-step "Yes vs. No" reflection (single, X1) | ForecastBench | 2506.01578 | −0.002 (n.s.) | No | −0.0032 |
| 13 | Scratchpad instructions (single) | ForecastBench | 2506.01578 | −0.004 (n.s.) | No | −0.0064 |
| 14 | Step-Back + Hypothetical Scenario Analysis (X2) | ForecastBench | 2506.01578 | −0.009 (n.s.) | No | −0.0144 |
| 15 | Echo + Chain of Thought (X2) | ForecastBench | 2506.01578 | −0.008 (n.s.) | No | −0.0128 |
| 16 | Base Rate First + Chain of Thought (X2) | ForecastBench | 2506.01578 | −0.007 (n.s.); mixed-model estimate 0.000 | No | −0.0112 |
| 17 | Hypothetical Scenario Analysis + Premortem (X2) | ForecastBench | 2506.01578 | −0.004 (n.s.) | No | −0.0064 |
| 18 | Superforecaster-authored Conditional Odds-Ratio (multi-step X5) | ForecastBench | 2506.01578 | +0.016 (p=.036); mixed model +0.023, adj p=.010 — **significant harm** | No | +0.0256 |
| 19 | Automatic prompt generators (Anthropic / OpenAI) | ForecastBench | 2506.01578 | −0.012 / −0.011 (p≈.045–.048, adj .124) | No | −0.0192 / −0.0176 |
| 20 | Superforecasting Persona, long (single) | ForecastBench | 2506.01578 | −0.010 (n.s.) | No | −0.0160 |
| 21 | CoT + RAG + Self-Consistency + Self-Verification (X4) | HaluEval / FEVER / TruthfulQA | arXiv 2505.09031 | Lowest hallucination 11% (RAG+CoT+SV); FEVER ~90% accuracy; TruthfulQA MC2 ~80% | No (no Brier) | n/a |
| 22 | Multi-aspect prompting: global domain + local domain + statistical (ACF/PACF/Fourier) + temporal, fused with embeddings (X4) | 8 time-series datasets | arXiv 2510.23090 (MAP4TS) | Outperforms SOTA LLM-based methods; GPT-2 backbone beats LLaMA long-term | No (MAE) | n/a |
| 23 | Dual-prompt: explicit task prefix + textual embeddings for timestamps (X2) | Textual-numerical time series | arXiv 2508.04239 (DP-GPT4MTS) | Outperforms SOTA; first dual-prompt design for this modality | No (MAE) | n/a |
| 24 | Multi-persona + external news + multi-agent debate (X3+) | Event forecasting | arXiv 2406.04446 | **Worse** Brier than a single basic prompt; personas/news degrade accuracy | No (~0.20+) | negative |
| 25 | Single-prompt GPT-4 baseline (no combo) | Real-world tournament | arXiv 2310.13014 | Mean BS ≈ 0.20 vs 0.25 no-information | Borderline | n/a |

Note: rows 11–20 are the same paper's Study 2, so they are 10 entries from one experiment — not 10 independent confirmations. That is why the ranking is dominated by row 1 and row 7.

---

## 4. TOP ranking by evidential power (12, not padded to 30)

| Rank | Combo | Why it ranks here | Effect |
|---:|---|---|---|
| 1 | Reasoning + consistency + finetune (2611.17735) | Only result with a significant, replicated, absolute Brier under 0.2 and clean ablations (−6.57% without reasoning trace; shrinkage −0.88%; projection −1.21%; zero-shot +2.31%; Platt +1.68%) | −9.32% |
| 2 | Weak-to-strong pair + learned pooling (2609.33257) | Large-scale (70 models, 16 groups, 1,121 pairs), strong generalization claim, within 5% of best everywhere, beats best in 11/16 | within 5%; 11/16 wins |
| 3 | All-Human bundle (2506.01578) | Biggest mean gain in the largest prompt-combination experiment, but n.s. after BH | −0.017 |
| 4 | FBR + CoT (2506.01578) | Replicated direction across p=.014; adj .105 | −0.016 |
| 5 | CoT + Deep Breath (2506.01578) | Same, p=.018; adj .105 | −0.015 |
| 6 | All-prompts bundle (2506.01578) | p=.036; adj .124 | −0.014 |
| 7 | FBR + Base Rate First (2506.01578) | p=.072; adj .162 | −0.012 |
| 8 | MCA multi-cognition agents (EMNLP 2025) | Beats human crowd 82.3 vs 79.5; but accuracy, not Brier | +2.8 pts |
| 9 | Prompt-pattern selection (2026 EMNLP) | Best mechanism-level finding (selection > accumulation; 1.01× cost), but only 4–10% of pairs win | not a point gain |
| 10 | Prompt selection + inverse-Brier scratchpad ensemble (2402.18563) | Near-human at BS ≈ 0.20; borderline to the 0.2 cut | ~0.20 |
| 11 | CoT+RAG+SC+SV (2505.09031) | Strong reliability gains (11% hallucination) but no Brier | 11% hallucination |
| 12 | Dual/multi-aspect TS prompting (2508.04239, 2510.23090) | Solid SOTA on MAE, different metric family | not Brier |

---

## 5. What the evidence actually says (design rules)

1. **Accumulate less, select more.** 2026 EMNLP: only 4.25–10.46% of ordered prompt pairs beat their stronger constituent; performance saturates after 4–5 patterns; choice-based composition costs 1.01× tokens vs 3.41× for best-of-N.
2. **Compound prompts are not additive.** In 2506.01578, the 9-prompt bundle (−0.017) beats every 2-prompt pair, yet all are n.s. after BH; the multi-step odds-ratio prompt is *significantly worse* (+0.016–0.023). More instructions can hurt.
3. **The reliable gains live outside the prompt.** Reasoning-trace supervision + a consistency penalty + finetuning gives a significant −9.3%; ablations attribute most of it to the reasoning trace, with consistency/proximity terms contributing smaller increments.
4. **Aggregation beats a single strong model.** Weak-to-strong learned pooling matches/beats the best individual in 11/16 groups and stays within 5% in all 16, without a near-best partner.
5. **Base rates and frequency framing are the most repeatable prompt lever** (FBR, Base Rate First, All Human), consistent with the superforecasting literature — but effect sizes are ~0.01 Brier, not transformations.
6. **Brier < 0.2 is rare in this literature.** Only 2611.17735 (0.1375–0.1517) and 2511.07678 (0.096–0.109) report mean Brier under 0.20; 2402.18563 and 2310.13014 sit at ~0.20; most prompt work reports ~0.21.

---

## 6. Sources (all fetched this run)

1. Schoenegger, Jones, Tetlock, Mellers — *Prompt Engineering Large Language Models' Forecasting Capabilities*, arXiv 2506.01578. https://arxiv.org/abs/2506.01578 (PDF: https://arxiv.org/pdf/2506.01578)
2. *Logically Consistent Accurate Forecasts*, arXiv 2611.17735. https://arxiv.org/abs/2611.17735 (PDF: https://arxiv.org/pdf/2611.17735)
3. Peng, Luo, Chen, Tang — *Two Heads Are Better Than One: Aggregating Weaker LLMs for Better Forecasts*, arXiv 2609.33257. https://arxiv.org/abs/2609.33257
4. *AIA Forecaster: Technical Report*, arXiv 2511.07678. https://arxiv.org/abs/2511.07678
5. Li, Shi, Li, Han, Wang — *When Less Is More: An Empirical Study of Prompt-Pattern Composition*, Findings EMNLP 2026, pp. 16169–16188. https://aclanthology.org/2026.findings-emnlp.767/
6. Wang et al. — *Beyond Inherent Cognition Biases in LLM-Based Event Forecasting: A Multi-Cognition Agentic Framework*, Findings EMNLP 2025, pp. 4799–4818. https://aclanthology.org/2025.findings-emnlp.258/
7. *Approaching Human-Level Forecasting with Language Models*, arXiv 2402.18563. https://arxiv.org/abs/2402.18563
8. *Can Language Models Use Forecasting Strategies?*, arXiv 2406.04446. https://arxiv.org/abs/2406.04446
9. *Large Language Model Prediction Capabilities: Evidence from a Real-World Forecasting Tournament*, arXiv 2310.13014. https://arxiv.org/abs/2310.13014
10. *Improving the Reliability of LLMs: Combining CoT, RAG, Self-Consistency, and Self-Verification*, arXiv 2505.09031. https://arxiv.org/abs/2505.09031
11. *MAP4TS: A Multi-Aspect Prompting Framework for Time-Series Forecasting with LLMs*, arXiv 2510.23090. https://arxiv.org/abs/2510.23090
12. *DP-GPT4MTS: Dual-Prompt LLM for Textual-Numerical Time Series Forecasting*, arXiv 2508.04239. https://arxiv.org/abs/2508.04239
13. *Consistency Checks for Language Model Forecasters*, ICLR 2025. https://proceedings.iclr.cc/paper_files/paper/2025/hash/5107a33432b9a5cffafd0a53ef6c6a18-Abstract-Conference.html
14. *What Ensemble Brier Scores Hide: Evidence Routing at a Fixed Article-Exposure Budget in LLM Prediction-Market*, ACL 2026. https://aclanthology.org/2026.finnlp-1.30/
15. *Wisdom of the silicon crowd* (LLM ensemble), Science Advances 2024. https://pmc.ncbi.nlm.nih.gov/articles/PMC11800985/
16. *Evaluating Strategic Reasoning in Forecasting Agents*, arXiv 2604.26106. (surfaced in search, not mined)
17. *Mirai: Evaluating LLM Agents for Event Forecasting*, arXiv 2407.01231. (surfaced, not mined)

---

## 7. Limitations

- **One paper dominates the prompt-combo rows** (2506.01578); its "winners" are not significant after correction. Treat −0.012…−0.017 as an upper bound on plausible prompt-composition gains, not an effect size.
- **2611.17735 and 2609.33257 are different tasks** (ForecastBench vs ForecastBench subquestions/aggregates). Their percentages are not directly summable.
- **No paper reports a normalized Brier of 0.16.** The 0.16 base is a user-supplied anchor; all "Δ on 0.16" cells are arithmetic propagation, not reported measurements.
- **Brier < 0.2 cut is absolute, not relative.** Several papers would qualify on a normalized or subset basis but not on the full benchmark.
- Search recall is bounded by 20 queries × 5 results plus 12 arXiv queries; additional combo papers likely exist outside these phrasings.

---

## 8. Reuse

- For a new forecast task: start from a **single base-rate-anchored prompt**, add **one** reasoning or step-back element, and only then consider a second pattern. Measure on a chronological holdout with Brier, not on a single benchmark.
- If you need a real Brier gain under 0.16, budget for **supervised reasoning traces + a consistency/proximity penalty + finetuning**, or for **learned pooling over several forecasters** — not for longer prompts.
