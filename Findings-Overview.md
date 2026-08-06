# TabPFN for Insurance — Findings Overview

*"So what?" page for actuaries and business readers. Current as of 2026-08. Every number below is traceable to a committed report — see the evidence table and the [Findings-Report-Index](Findings-Report-Index) for the full document set.*

## The headline verdict (2026-08)

**TabPFN is a small-data specialist, not a general insurance engine.**

Adopt it where:

- **Data is scarce** — roughly ≤5K training rows, where TabPFN won 8/9 size-sweep cells; or
- **The linear-model floor is far from achievable** — best LR/GLM ≥ ~3% behind the best model (or ≥ ~0.05 AUC gap), which held for every TabPFN win.

Do **not** adopt it as a default replacement for GLMs. From ~50K rows up, expect TabPFN to drop off the accuracy-per-parsimony frontier — every off-frontier point in the 12-dataset frontier sits at ≥53.5K rows, and 21-parameter GLMs sit within statistical noise of TabPFN's fixed 10M-parameter model.

## Key evidence

| Finding | Numbers | Source |
|---|---|---|
| eudirectlapse paper (v2.0-era API) | GLM ROC **0.5991** vs TabPFN **0.5929**; after isotonic calibration TabPFN Brier **0.1080** vs GLM **0.1098** — GLM wins ranking, calibrated TabPFN wins probability accuracy | [Theres-Life-in-the-Old-GLM-Yet](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/papers/Theres-Life-in-the-Old-GLM-Yet.md), [Technical Companion](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/TECHNICAL_COMPANION.md) |
| 12-dataset parsimony frontier | TabPFN on the Pareto frontier **7/12** datasets; **wins** on coil2000, bemtl16, uslapseagent, ausautoBI8999, vehvalue (plus Spanish lapse); **dominated at scale** on ausprivauto0405, Spanish frequency/severity, bemtl97_amount, freMTPL2freq; norauto and bemtl97 are fold-noise ties | [Master report §14](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md), [Benchmark Summary](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/TABPFN_BENCHMARK_SUMMARY.md) |
| Size sweep | **8/9 wins at ≤5K rows** (all six ≤5K cells plus the small full-size datasets); the only loss is bemtl97 at 163K rows, a 0.0010 fold-noise margin | [Master report §13.2](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md) |
| Lapse, settled at 5 folds | TabPFN **0.7553** vs LightGBM **0.7500** AUC on Spanish motor lapse, winning all 5 folds (linear LR floor: 0.6841) | [Master report §14.10](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md) |
| Regime rule | TabPFN wins need **thin signal** (linear floor ≥ ~2.5% behind, or ≥ ~0.05 AUC) — but thin signal alone is not enough (4 of 10 thin-signal tasks still lose, e.g. frequency where only trees extract the signal). **GLM gap ≈ 0 ⇒ no TabPFN win, in 4/4 cases** (ausprivauto0405, eudirectlapse, norauto, bemtl97) | [Regime characterization](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/regime_characterization.md) |

Full tables (per-dataset means, standard errors, parameter counts, the D3 beyond-SE frontier rule) live in the [master report](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md); the decision rule is paste-ready in the [regime characterization](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/regime_characterization.md) and the [one-pager](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/TABPFN_BENCHMARK_SUMMARY.md).

## What did NOT work

- **Fine-tuning does not consistently improve insurance performance.** Round 3 pooled deltas stayed negative at a larger budget (ΔROC −0.08, ΔPR −0.04); the aggregate Stage A/B picture is the same (ROC −0.0752 across targets). Only freMTPL2freq_binary improved (+0.05). The fine-tuning hypothesis is downgraded to an experimental path pending stability-gated, multi-seed wins. Evidence: [Combined analysis](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/COMBINED_TABPFN_CLASSIFIER_REGRESSOR_ANALYSIS.md), [master report §5](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md).
- **Rebalancing/SMOTE does not fix TabPFN miscalibration.** Rebalancing to 50/50 improved traditional models by **+19–26%** but TabPFN by only **+0.9%** — the miscalibration is a pre-training prior mismatch, not class imbalance. The fix is post-hoc isotonic calibration (Brier 0.1108 → 0.1080 on eudirectlapse). Evidence: [Class imbalance analysis](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/class_imbalance_analysis_summary.md), [paper §calibration](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/papers/Theres-Life-in-the-Old-GLM-Yet.md).
- **bemtl97 had a label leak.** `nclaims`/`amount` were kept as features beside the `claim` target, making the target exactly derivable — every method hit AUC 1.0. Excluded from all conclusions; the leak-fixed version is used throughout the frontier results. Evidence: [master report §6](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md).
- **Count/frequency targets (ClaimNb) are numerically unstable.** Non-finite loss skips, astronomical loss magnitudes, and negative R² under zero-inflation; the regressor stability gate fails for these targets. Evidence: [Combined analysis](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/COMBINED_TABPFN_CLASSIFIER_REGRESSOR_ANALYSIS.md).

## Operational guidance

1. **Pin the model version.** All hosted runs use `model_path="v3_default"` (tabpfn-client 0.3.3). TabPFN results are version-sensitive — re-test on any model/client version change before trusting the rule (procedure: master report §15, issue #55).
2. **Do not use `balance_probabilities=True`.** It actively harms calibration — coil2000 log loss 0.4716 vs 0.2008 default, inflating mean predicted probability from 0.047 to 0.327 on a 6% base rate — and it is rank-invisible to AUC (a measurement dead end). Evidence: [master report §11](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md).
3. **The 1M-row context changes the mechanism, not the result.** The v3 API accepts up to 1M rows / 200M cells — the at-scale size pattern held even after the earlier "~1K context ceiling" explanation was superseded (master report §12.1). TabPFN still loses on accuracy-per-complexity and speed at scale.
4. **Between the regimes, prefer the GLM.** The 11–86-parameter GLM family is never dominated on any frontier dataset, and it is statistically indistinguishable from TabPFN on frequency at 21 parameters.
5. **Calibrate before comparing probabilities.** Raw TabPFN probabilities are overconfident; isotonic calibration is the demonstrated, cheap fix.

## Canonical sources

- [Benchmark Summary (one-pager)](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/TABPFN_BENCHMARK_SUMMARY.md) — verdict and adoption guidance for colleagues.
- [Master report: TabPFN vs GBDT baselines & fine-tuning](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md) — full evidence, §1–§15.
- [Regime characterization](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/regime_characterization.md) — when the rule predicts wins, with the hypothesis test.
- [Levers assessment](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/levers_assessment.md) — fine-tuning / HPO / ensembling levers, mostly closed by existing evidence.
- [Paper: There's Life in the Old GLM Yet](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/papers/Theres-Life-in-the-Old-GLM-Yet.md) — the original eudirectlapse study.
- [Findings-Report-Index](Findings-Report-Index) — every report and analysis document in the repo, with links.
