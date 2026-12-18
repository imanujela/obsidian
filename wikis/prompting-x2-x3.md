---
title: Prompting Techniques X2 / X3 — step descriptions and extended reasoning
aliases:
  - prompting-x2-x3
  - dual-triple-prompting
tags:
  - prompting
  - forecasting
  - brier-score
  - superprediction
  - techniques
date: 2026-12-11
source: research note tied to wikis/power-prediction.md
---

# Prompting Techniques X2 / X3

X2 = two techniques combined in one prompt/pipeline; X3 = three. Each entry below gives the step description, the concrete sub-steps, and extended reasoning (why it should work, where it breaks, and what the evidence actually shows). These are drawn from the forecasting/prediction literature, not invented recipes.

> **Evidence caveat.** Most prompt-pair numbers come from one study (arXiv 2506.01578: 38 prompts, 6 models, 100 ForecastBench questions). Its best compound prompts showed mean Brier differences of −0.012 to −0.017, but **none survived Benjamini–Hochberg correction**. Treat those as plausible effect sizes, not proven wins. The pipeline results (X3) come from separate papers with different tasks and are not directly comparable.

1. **Base Rate First + Chain of Thought (X2)**
   - *Step description:* Anchor on the historical frequency of similar events before case-specific reasoning, then reason step-by-step to a probability.
   - *Steps:*
     1. Ask for the base rate / historical frequency of comparable events before looking at the specifics.
     2. Use that base rate as the starting point.
     3. Adjust for the particular case, then output `Forecast: X%`.
   - *Extended reasoning:* This pairs an outside-view anchor with an inside-view argument. The base rate limits anchoring on vivid details; CoT supplies the causal or conditional path from anchor to forecast. In the study it scored −0.007 Brier (n.s.; mixed-model estimate 0.000), so the pairing added nothing detectable over the components. Base-rate prompts were among the more repeatable single-prompt levers, but the combination with CoT did not make them significantly better. It works best when a real reference class exists and the question is frequency-like; it degrades when the base rate is stale, mis-specified, or the event is genuinely novel, because the "adjustment" step can drift away from the anchor.

2. **Frequency-Based Reasoning + Chain of Thought (X2)**
   - *Step description:* Frame the estimate as a frequency ("out of 100 similar cases"), then reason through the mechanism step by step.
   - *Steps:*
     1. Restate the question as a frequency/expected-count problem.
     2. Reason step by step from that frame.
     3. Convert the conclusion into a probability.
   - *Extended reasoning:* The frequency format reduces reliance on a single vivid scenario and makes the estimate commensurate with base rates; CoT forces the model to expose the assumptions linking frequency to the specific case. This was the best-performing two-prompt pair in the study by mean difference (−0.016, p=.014, adj p=.105). The reason is plausibly complementary: one prompt changes the representation, the other changes the computation. Failure modes: frequency language can invite a fabricated or mismatched reference class, and CoT can rationalize a prior instead of testing it. Use when a defensible reference class exists; skip it when the only "frequency" is invented.

3. **Chain of Thought + Deep Breath (X2)**
   - *Step description:* Structure the reasoning step by step, then add a low-cost "slow down / take a deep breath" cue before the final forecast.
   - *Steps:*
     1. Approach the question step by step, explaining reasoning.
     2. Insert a deliberate pause / calibration cue ("take a deep breath").
     3. Commit to a single probability.
   - *Extended reasoning:* CoT provides the scaffold; the breath cue is a cheap instruction to slow down and re-read rather than jump to an answer. It scored −0.015 (p=.018, adj p=.105). The effect is likely modest and partly ritual: the cue has no independent information content, so any gain comes from changed allocation of effort or reduced premature commitment. It can backfire by increasing confidence without improving calibration, and the benefit is unlikely to transfer to tasks where the model is already correctly calibrated.

4. **Base Rate First + Frequency-Based Reasoning (X2)**
   - *Step description:* State a base rate, express it as a frequency, and combine the two reference-class prompts into one estimate.
   - *Steps:*
     1. Identify the historical frequency of similar events.
     2. Phrase that frequency explicitly ("17 out of 100").
     3. Adjust for case specifics and output a probability.
   - *Extended reasoning:* Both components are reference-based, so this is a pair of similar mechanisms rather than two different ones. It scored −0.012 (p=.072, adj p=.162), weaker than pairs that mixed LLM-side reasoning with human-forecasting-side anchors. The broader lesson: combining synonyms or adjacent techniques tends to produce redundancy, while combining different mechanisms (representation + computation, anchor + argument) has a better chance of additivity. This pair is useful as a base-rate discipline check, not as a performance booster.

5. **Step-Back + Hypothetical Scenario Analysis (X2)**
   - *Step description:* First step back to a more abstract principle or category, then imagine success and failure scenarios and synthesize them into a forecast.
   - *Steps:*
     1. Ask a broader "what general principle/category does this belong to?" question.
     2. Imagine the scenario where the outcome occurs and where it does not, tracing the chain of events.
     3. Combine the principle and the scenarios into one probability.
   - *Extended reasoning:* Step-back supplies abstraction; hypothetical scenario analysis supplies causal branching. Together they aim to prevent both too-narrow reasoning and unstructured imagination. It scored −0.009 (n.s.). Both are meta-cognitive, so their gains may overlap; scenario generation can also become narrative spin, and the abstract principle can be vague. Best used when the problem is ambiguous and a useful abstraction exists; avoid it when the scenarios are generated after the forecast is already fixed.

6. **Echo + Chain of Thought (X2)**
   - *Step description:* Repeat/restate the question, then reason step by step and answer.
   - *Steps:*
     1. Echo the question, often rephrased as a statement.
     2. Reason through the restated version.
     3. Output the forecast in the required format.
   - *Extended reasoning:* Echo mainly fixes ambiguity, scope, and answer position; CoT adds reasoning. It scored −0.008 (n.s.). The combination is sensible for underspecified questions where restatement changes the task, but for crisp questions echo is mostly redundant and can import the asker's framing. The study's more consequential negative result was the multi-step conditional odds-ratio prompt (X5), which was significantly worse (+0.016 to +0.023); more elaborate self-prompting is not monotonically better.

7. **Hypothetical Scenario Analysis + Premortem (X2)**
   - *Step description:* Imagine scenarios in which the event occurs or does not, then run a premortem (assume failure and list causes), and combine the outputs.
   - *Steps:*
     1. Generate success and failure scenarios with their causal chains.
     2. Premortem: assume the forecast failed and enumerate plausible reasons.
     3. Weigh the scenario and premortem evidence into one probability.
   - *Extended reasoning:* Both are prospective-bias checks; one expands possibilities, the other forces disconfirmation. It scored −0.004 (n.s.), the weakest of the pairs studied. The likely reason is overlap: both push the model away from a single narrative, so the marginal information is small. The premortem can also bias pessimistic if failure causes dominate the listing. Use when the decision has asymmetric downside; do not expect it to move Brier much.

8. **Reasoning Trace + Consistency Penalty + Finetune (X3)** — arXiv 2611.17735
   - *Step description:* Keep a retrieval-augmented upstream forecaster, train a supervisory model to reason and reconcile related forecasts, with a loss combining Brier, logical-consistency penalties, and proximity to the upstream forecast; emit the reconciled forecast.
   - *Steps:*
     1. Upstream RAG forecaster produces a forecast plus supporting reasoning.
     2. Finetune a supervisory model on reasoning traces with a weighted loss: Brier + logical consistency (complement/partition violations) + regularization toward upstream forecasts; synthetic questions enter only through consistency/proximity terms.
     3. Apply the trained supervisor to reconcile related forecasts and output the updated probabilities.
   - *Extended reasoning:* This is the only result in the sweep with a significant, replicated absolute Brier gain under 0.20: 0.151657 → 0.137519 (−9.32%, ±0.59). Ablations attribute most of the gain to the reasoning-trace supervision: removing the reasoning trace gives 0.141696 (−6.57%); shrinkage toward the cluster mean gives only −0.88%; consistency-set projection −1.21%; zero-shot LLM +2.31%; Platt scaling +1.68%. The consistency term matters for related questions, but the Brier gain is mostly about learning to reason and calibrate, not about post-hoc projection. It needs training data and a supervisory model, can overfit the upstream forecaster, and consistency constraints can strip legitimate nuance. This is the strongest "X3" in the sense of a pipeline, not a single prompt.

9. **Multi-Cognition Agents + Retrieval + Reliability Scoring (X3)** — EMNLP 2025 Findings 258 (MCA)
   - *Step description:* Profile several LLM agents as event participants (perspective-taking), retrieve multi-cognition information, have agents argue from their perspectives, then cluster predictions and weight the groups by a reliability score.
   - *Steps:*
     1. Construct/profile agents from historical event clustering; each agent embodies a participant's cognition.
     2. Retrieve relevant information and let agents reason from their own perspective.
     3. Cluster agent predictions, score group reliability, and aggregate with reliability-based weights.
   - *Extended reasoning:* The leverage is diverse perspective plus principled aggregation, not debate for its own sake. With Llama-3.1-70B it reached 82.3% accuracy vs 79.5% for the human crowd (+4.7% average), and alleviated cognitive biases. The reliability scorer is the important component: it converts disagreement into weights instead of letting the loudest or most confident agent win. Failure modes: agent construction is costly, retrieval can inject noise or poison, the reliability scorer can be overconfident or gameable, and the paper reports accuracy rather than Brier. It is best when relevant event-participant diversity exists and a clean reliability signal can be estimated.

10. **Chain of Thought + Retrieval-Augmented Generation + Self-Verification (X3)** — arXiv 2505.09031
    - *Step description:* Retrieve supporting evidence, reason with it, generate an answer, then ask a verifier (with the evidence and, in the paper's setup, the reference answer) to check or revise the output.
    - *Steps:*
      1. Retrieve relevant documents/context.
      2. Reason step by step over the retrieved context.
      3. Generate an answer; self-verify it against the evidence; revise or flag if unsupported.
    - *Extended reasoning:* External grounding addresses missing knowledge; CoT structures the inference; self-verification catches unsupported claims. The paper reports the lowest hallucination rate at 11% (RAG+CoT with self-verification on HaluEval, GPT-3.5-Turbo), ~90% accuracy on FEVER, and ~80% MC2 on TruthfulQA; it does not report Brier. The chain is only as strong as the verifier: a verifier that inherits the generator's biases can rubber-stamp errors, and retrieval can return contradictory or poisoned documents. Use when claims are checkable against retrieved evidence; avoid open-ended tasks where verification criteria are vague.

11. **Weak-to-Strong Pair + Learned Linear Pooling (X2)** — arXiv 2609.33257
    - *Step description:* Choose two individually weaker forecasters, learn linear pooling weights on a training split to minimize Brier, then freeze and apply them to held-out questions.
    - *Steps:*
      1. Select a pair of weaker models/forecasters from a larger pool.
      2. Fit nonnegative pooling weights on training data by minimizing Brier.
      3. Apply the frozen weights to the test set; report Brier and ECE.
    - *Extended reasoning:* Aggregation is an independent lever from prompting: errors across models can decorrelate, so a pair of weaker models can beat a stronger single one. Across 70 forecasters, 16 groups, and 1,121 pairs, learned pooling matched or beat the strongest individual in 11/16 groups and came within 5% Brier in all 16, without needing a near-best constituent, with good calibration. It is not free: weights can overfit small training splits, correlated errors limit gains, and the paper finds adding more models does not help. Requires enough shared questions and a clean train/test split.

12. **Dual Explicit-Prompt + Textual-Embedding Prompt (X2)** — arXiv 2508.04239 (DP-GPT4MTS)
    - *Step description:* Use one explicit prompt as a fixed task-instruction prefix and a second textual prompt to encode timestamped text into embeddings, then fuse both for forecasting.
    - *Steps:*
      1. Build an explicit prompt with clear task instructions; tokenize it as a prefix.
      2. Build a textual prompt over timestamped data; encode it through self-attention/feed-forward layers into embeddings.
      3. Integrate the explicit-prefix signal with the textual embeddings to produce the forecast.
    - *Extended reasoning:* The split separates instruction semantics (what to do) from contextual evidence (what happened), which suits textual-numerical time series where news/events and values must be combined. It reports state-of-the-art results on textual-numerical datasets and is described as the first dual-prompt design for this modality. But it is architecture-specific (GPT-2-base), not a generic prompt recipe for chat LLMs; fusion and tokenization choices matter, and the paper reports accuracy/MAE-style metrics, not Brier or calibration. Treat it as a model-design pattern, not a drop-in prompting technique.

---

## Selection rule

- Pair **different mechanisms**, not synonyms: representation vs computation, anchor vs argument, retrieval vs verification, perspective vs aggregation.
- Cap at two prompt patterns before measuring; the 2026 EMNLP composition study finds saturation around 4–5 patterns and only 4.25–10.46% of ordered pairs beating the stronger constituent.
- Always compare against a single-prompt control on a held-out/chronological split with Brier; if the gain is under ~0.01 Brier and not significant, ship the simpler prompt.
- For a real sub-0.16 Brier improvement, budget for supervised reasoning traces + consistency/proximity finetuning (X3 pipeline) or learned pooling over forecasters (X2 aggregation), not for longer prompts.

## Sources

- arXiv 2506.01578 — *Prompt Engineering Large Language Models' Forecasting Capabilities* (prompt pairs; Study 2).
- arXiv 2611.17735 — *Logically Consistent Accurate Forecasts* (X3 pipeline; Brier ablations).
- arXiv 2609.33257 — *Two Heads Are Better Than One* (weak-to-strong pair + pooling).
- EMNLP 2025 Findings 258 — *Beyond Inherent Cognition Biases ... Multi-Cognition Agentic Framework* (MCA).
- arXiv 2505.09031 — *Improving the Reliability of LLMs: Combining Chain-of-Thought Reasoning and Retrieval-Augmented Generation*.
- arXiv 2508.04239 — *DP-GPT4MTS: Dual-Prompt LLM for Textual-Numerical Time Series Forecasting*.
- EMNLP 2026 Findings 767 — *When Less Is More: An Empirical Study of Prompt-Pattern Composition* (composition/saturation).
