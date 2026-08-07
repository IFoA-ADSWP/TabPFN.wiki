# TabPFN for Insurance — Findings Overview

*"So what?" page for actuaries and business readers. Current as of 2026-08. Every number below is traceable to a committed report — see the evidence table and the [Findings-Report-Index](Findings-Report-Index) for the full document set.*

## The headline verdict (2026-08)

**TabPFN is the best risk-ranking model in the suite — AUC #1 over GLMs, LightGBM, CatBoost, XGBoost and RF on all six classification datasets (2026-08-06 §14.11 rescore), not a small-data-only engine.**

Adopt it where:

- **The question is *which* policies are risky** — underwriting triage, lapse/surrender propensity, claim/no-claim targeting: TabPFN ranks risk best on every classification dataset (AUC and PR AUC both #1, paired-significant 5–6/6, stable across split seeds), at production scale (up to 184K rows) as well as small data. Caveat: at the extreme top decile the edge is dataset-dependent (4/6 rank 1 by lift) — validate on your own book for triage cutoffs.
- **Data is scarce** — roughly ≤5K training rows, where TabPFN won 8/9 size-sweep cells; or
- **The linear-model floor is far from achievable** — best LR/GLM ≥ ~3% behind the best model (or ≥ ~0.05 AUC gap), which held for every TabPFN log-loss win.

Do **not** adopt it as a default *pricing/regression* replacement for GLMs: on regression/frequency targets (severity, claim counts, amount) GBDTs win, and on the accuracy-per-parsimony frontier (log-loss axis) 21-parameter GLMs sit within statistical noise of TabPFN's fixed 10M-parameter model — the GLM stays the defensible default where a fitted-coefficient story is required. For risk-ranking (AUC), the parsimony caveat does not apply: TabPFN is #1 on every classification dataset.

## Key evidence

| Finding | Numbers | Source |
|---|---|---|
| eudirectlapse paper (v2.0-era API) | GLM ROC **0.5991** vs TabPFN **0.5929**; after isotonic calibration TabPFN Brier **0.1080** vs GLM **0.1098** — GLM wins ranking, calibrated TabPFN wins probability accuracy | [Theres-Life-in-the-Old-GLM-Yet](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/papers/Theres-Life-in-the-Old-GLM-Yet.md), [Technical Companion](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/TECHNICAL_COMPANION.md) |
| 12-dataset parsimony frontier | TabPFN on the Pareto frontier **7/12** datasets (log-loss axis); **wins** on coil2000, bemtl16, uslapseagent, ausautoBI8999, vehvalue (plus Spanish lapse); **dominated at scale** on Spanish frequency/severity, bemtl97_amount, freMTPL2freq; norauto and bemtl97 are fold-noise ties; ausprivauto0405 was "dominated" on log loss but is AUC-best of the suite (§14.11) | [Master report §14](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md), [Benchmark Summary](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/TABPFN_BENCHMARK_SUMMARY.md) |
| AUC/Brier rescore | TabPFN **AUC #1 of 9 methods on all 6 classification datasets**; deltas +0.006 to +0.033 over best GLM (five ≥2.5 SE); Brier never loses significantly; log loss better or tied vs best GLM | [Master report §14.11](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md) |
| Ranking robustness (§14.12) | **PR AUC also #1 on all 6** (paired-significant 5/6); all AUC edges significant under paired fold tests (p ≤ 0.006); stable across 3 split seeds (9/9 cells rank 1); **top-decile lift dataset-dependent** (rank 1 on 4/6, significant 2/6) | [Master report §14.12](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md) |
| Tuned/engineered baselines (§14.13) | AUC and PR AUC stay **#1 of 14 methods on all 6 datasets** against tuned/feature-engineered classical baselines — no baseline beats TabPFN (paired p<0.05); the engineered-feature GLM (`glm_eng`) is the closest and still loses (ausprivauto0405 AUC +0.0036, p=0.003). Supersedes the §14.11 "Brier never loses" phrasing on two ~1e-4 exceptions (ausprivauto0405 linear family, bemtl97 LGBM) and extends the log-loss caveat to ausprivauto0405. TabFM closed out — **not run** (OOM on this hardware, non-commercial weights) | [Master report §14.13](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md) |
| Size sweep | **8/9 wins at ≤5K rows** (all six ≤5K cells plus the small full-size datasets); the only loss is bemtl97 at 163K rows, a 0.0010 fold-noise margin | [Master report §13.2](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md) |
| Lapse, settled at 5 folds | TabPFN **0.7553** vs LightGBM **0.7500** AUC on Spanish motor lapse, winning all 5 folds (linear LR floor: 0.6841) | [Master report §14.10](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md) |
| Regime rule | TabPFN wins need **thin signal** (linear floor ≥ ~2.5% behind, or ≥ ~0.05 AUC) — but thin signal alone is not enough (4 of 10 thin-signal tasks still lose, e.g. frequency where only trees extract the signal). **GLM gap ≈ 0 ⇒ no *log-loss* win, in 4/4 cases** (ausprivauto0405, eudirectlapse, norauto, bemtl97) — but §14.11 shows **AUC ranking edges** in 3 of those 4 GLM-captured cases (significant on 2: norauto, bemtl97; ausprivauto0405 +1.5 SE) | [Regime characterization](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/regime_characterization.md) |

Full tables (per-dataset means, standard errors, parameter counts, the D3 beyond-SE frontier rule) live in the [master report](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md); the decision rule is paste-ready in the [regime characterization](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/regime_characterization.md) and the [one-pager](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/TABPFN_BENCHMARK_SUMMARY.md).

## What did NOT work

- **Fine-tuning does not consistently improve insurance performance.** Round 3 pooled deltas stayed negative at a larger budget (ΔROC −0.08, ΔPR −0.04); the aggregate Stage A/B picture is the same (ROC −0.0752 across targets). Only freMTPL2freq_binary improved (+0.05). The fine-tuning hypothesis is downgraded to an experimental path pending stability-gated, multi-seed wins. Evidence: [Combined analysis](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/COMBINED_TABPFN_CLASSIFIER_REGRESSOR_ANALYSIS.md), [master report §5](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md).
- **Rebalancing/SMOTE does not fix TabPFN miscalibration.** Rebalancing to 50/50 improved traditional models by **+19–26%** but TabPFN by only **+0.9%** — the miscalibration is a pre-training prior mismatch, not class imbalance. The fix is post-hoc isotonic calibration (Brier 0.1108 → 0.1080 on eudirectlapse). Evidence: [Class imbalance analysis](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/class_imbalance_analysis_summary.md), [paper §calibration](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/papers/Theres-Life-in-the-Old-GLM-Yet.md).
- **bemtl97 had a label leak.** `nclaims`/`amount` were kept as features beside the `claim` target, making the target exactly derivable — every method hit AUC 1.0. Excluded from all conclusions; the leak-fixed version is used throughout the frontier results. Evidence: [master report §6](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md).
- **Count/frequency targets (ClaimNb) are numerically unstable.** Non-finite loss skips, astronomical loss magnitudes, and negative R² under zero-inflation; the regressor stability gate fails for these targets. Evidence: [Combined analysis](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/COMBINED_TABPFN_CLASSIFIER_REGRESSOR_ANALYSIS.md).

## Operational guidance

1. **Pin the model version.** All hosted runs use `model_path="v3_default"` (tabpfn-client 0.3.3). TabPFN results are version-sensitive — re-test on any model/client version change before trusting the rule (procedure: master report §15, issue #55).
2. **Do not use `balance_probabilities=True`.** It actively harms calibration — coil2000 log loss 0.4716 vs 0.2008 default, inflating mean predicted probability from 0.047 to 0.327 on a 6% base rate — and it is rank-invisible to AUC (a measurement dead end). Evidence: [master report §11](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md).
3. **The 1M-row context changes the mechanism, not the result.** The v3 API accepts up to 1M rows / 200M cells — the at-scale size pattern held even after the earlier "~1K context ceiling" explanation was superseded (master report §12.1). On the accuracy-per-complexity and speed axes TabPFN still loses at scale (log-loss axis); its **AUC ranking edge persists** at 163K–184K rows (§14.11).
4. **Between the regimes, prefer the GLM for pricing/calibration.** The 11–86-parameter GLM family is never dominated on any frontier dataset (log-loss axis), and it is statistically indistinguishable from TabPFN on frequency at 21 parameters. For *risk-ranking*, TabPFN's AUC is #1 on every classification dataset (§14.11) — use it for underwriting triage and propensity targeting, keep the GLM where a fitted-coefficient story is required.
5. **Calibrate before comparing probabilities.** Raw TabPFN probabilities are overconfident; isotonic calibration is the demonstrated, cheap fix.

## Canonical sources

- [Benchmark Summary (one-pager)](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/TABPFN_BENCHMARK_SUMMARY.md) — verdict and adoption guidance for colleagues.
- [Master report: TabPFN vs GBDT baselines & fine-tuning](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md) — full evidence, §1–§15.
- [Regime characterization](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/regime_characterization.md) — when the rule predicts wins, with the hypothesis test.
- [Levers assessment](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/levers_assessment.md) — fine-tuning / HPO / ensembling levers, mostly closed by existing evidence.
- [Paper: There's Life in the Old GLM Yet](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/papers/Theres-Life-in-the-Old-GLM-Yet.md) — the original eudirectlapse study.
- [Findings-Report-Index](Findings-Report-Index) — every report and analysis document in the repo, with links.
