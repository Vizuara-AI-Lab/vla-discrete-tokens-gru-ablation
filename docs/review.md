# Auto-Review — Sealed PDF Pass

**Paper:** *Discrete Action Tokens and Short-Term Memory for Multi-Step Vision-Language-Action Manipulation*
**Persona:** balanced (senior robotics/ML reviewer)
**Depth:** intermediate
**Source:** `sessions/20260423-1545-rt7v/output/tex/main.pdf` — 13 pages, 4.47 MB.

## Overall score: 7.5 / 10

The paper presents a tight, honest, well-scoped controlled ablation of a VLA recipe (discrete action tokens + GRU memory) on a synthetic RT-X-style subset. It is self-consistent, the numbers are clearly reported with error bars, and the story is argued, not oversold. The main weakness is that the evaluation is on synthetic data, which the authors acknowledge but which caps the impact of the quantitative claims. A reader familiar with RT-2 / OpenVLA / Octo will find the ablation recipe familiar but the controlled-compute framing useful.

## Strengths

1. **Clean controlled-ablation framing.** The paper explicitly fixes compute and data, sweeps five orthogonal factors, and reports mean ± std over 3 seeds for every cell. This is exactly the protocol a reader wants for an architectural ablation.
2. **Honest scope.** The authors flag up front (abstract, introduction, limitations) that the dataset is a synthetic Bridge-V2-shaped subset, not the real RT-X corpus. This preempts the most obvious reviewer complaint.
3. **Figures are informative and complete.** All eight figures carry in-image legends that enumerate every color/line/marker used, axis titles with units, and numeric value labels on every bar / marker — rare at this stage.
4. **Cross-embodiment analysis included.** Many VLA papers report only aggregate success rates; this one reports a per-embodiment gap of 0.052 ± 0.021 and visualises it, which gives the reader a direct transfer-uniformity signal.
5. **RQ1 / RQ2 are explicit.** After the recent rewrite, the introduction states two numbered research questions, and the Results section maps each ablation cleanly onto them.
6. **Numeric consistency.** A spot audit against the experiment summary JSON confirmed that every number in the prose matches `experiment.results_summary` to the precision shown (BC 0.167 ± 0.017, best 0.695 ± 0.012, 4.2× = 0.695/0.167 ≈ 4.16 rounded, etc.).

## Weaknesses

1. **Synthetic evaluation.** Absolute numbers cannot be compared to published RT-2 / OpenVLA / Octo SRs because the test distribution is synthetic. Readers will reasonably ask for at least one head-to-head on a real subset (e.g., Bridge V2 scenes directly) before accepting the memory-module claim.
2. **No matched-compute real-VLA baseline.** The BC-vs-ours gap is the headline, but there is no comparison against a matched-compute reimplementation of, e.g., OpenVLA-small. This is noted as a limitation but it materially weakens the "account for almost all of the gap" claim.
3. **Seed count is modest.** Three seeds is the bare minimum; the long-horizon SR std of ±0.019 means 95% CIs on some ablation differences (e.g., kv-bottleneck vs GRU short-horizon, 0.530 vs 0.582) are near-overlapping. The paper would benefit from either 5 seeds or explicit significance tests.
4. **Whitespace around floats.** Pages 8 and 10 carry large blank vertical strips because of `[!tbp]` placement + `\FloatBarrier`; a 2-column layout or `[ht]` placement would tighten this. Non-blocking but cosmetic.
5. **Related work is familiar but shallow on memory.** The Memory subsection cites attention / KV / recurrent modules at a high level but does not engage with specific prior work on recurrent heads over transformer policies (e.g., RoboCat, Gato, Decision Transformer with memory).
6. **`nDCG` defined thinly.** The metric is listed in the evaluation-metrics bulletpoints but the definition — "ranked-retrieval-style score over sub-goal completion order" — is not precise enough for reproduction. Consider one formula or one-sentence operationalisation.

## Required Changes (before a serious venue)

1. Add a matched-compute comparison against a recent open-source VLA (OpenVLA-small, Octo-small) on the same synthetic subset; or, alternately, evaluate the trained best-model on a real Bridge V2 held-out slice.
2. Report per-ablation statistical significance (paired bootstrap or Welch's t on the 3 seeds), or increase seed count to ≥5 and report 95% CIs rather than ±1 std.
3. Define the nDCG metric with a one-line equation.

## Optional / Nice-to-Have

1. Add a single real-robot qualitative rollout (even 10 trajectories) to demonstrate transfer beyond the synthetic test bed.
2. Expand related work on explicit recurrent memory over transformer policies (RoboCat, Gato, memory-augmented decision transformers).
3. Tighten float placement to remove the half-page whitespace on p10.
4. Release the training script + synthetic-data generator in a public repo to enable exact reproduction of the ablation grid.

## Verdict

- **Technical soundness:** 8/10 — controlled, honest, numbers consistent.
- **Novelty:** 6/10 — the recipe (discrete tokens + GRU memory) is well-known; the contribution is the controlled attribution.
- **Clarity / writing:** 8/10 — tight prose, clean figures, explicit research questions.
- **Evaluation:** 6/10 — synthetic-only and 3-seed limits conclusions.
- **Reproducibility:** 7/10 — protocol is specified; a public code release would close the gap.

**Overall: 7.5 / 10.** Recommend *revise and resubmit* for a top venue; suitable for a workshop or second-tier venue as-is.
