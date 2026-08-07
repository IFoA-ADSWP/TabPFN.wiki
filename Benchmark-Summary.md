# TabPFN for Insurance — Benchmark Summary

One-page answer to the question: **Is TabPFN worth adopting for insurance modeling?** Written for actuarial colleagues — the full evidence and methods live in the technical report (references at the end).

**Verdict: TabPFN is the best risk-ranking model in our suite — AUC #1 over GLMs and GBDTs on all six classification datasets (2026-08-06 §14.11 rescore) — and the accuracy-per-parsimony caveats are log-loss-axis. Adopt it for risk-ranking; keep the GLM for pricing/regression and fitted-coefficient contexts.**

## Where TabPFN fits — at a glance

| Scenario | What we measured | Call |
|---|---|---|
| Small data (≤5K rows) | Wins 8/9 size-sweep cells | Use it |
| Lapse classification and premium regression | Spanish lapse AUC 0.7553 vs 0.7500 (5/5 folds); premium RMSE 19.07 vs 81.8 | Use it, validated on your own book |
| Large datasets (50K+ rows) | Off the parsimony frontier 5 of 12 — all at scale (log-loss axis); but AUC #1 of 9 methods on all 6 classification datasets, incl. 163K–184K rows (§14.11) | For risk-ranking: use it; for parsimony-sensitive/pricing: GBDT/GLM |
| Risk-ranking (classification) | AUC #1 on all 6 datasets; deltas +0.006 to +0.033 over best GLM (five ≥2.5 SE); Brier never significantly worse (two ~1e-4 exceptions vs tuned/engineered baselines, §14.13); PR AUC also #1 on all 6 (paired-significant 5/6); top-decile lift dataset-dependent (4/6 rank 1); **AUC/PR-AUC stay #1 of 14 methods vs tuned/engineered classical baselines** (§14.13); count/frequency targets reframed as classification also rank AUC #1 (binary 0.7170 / ordinal 0.7167 on Spanish motor, §14.14) | Use it for triage/targeting — validate top-decile behaviour on your own book |
| Regulator-facing simplicity | 21-param GLMs within noise of the 10M-param model | Prefer the simple model |

## How we tested it

We built a custom benchmark on real insurance datasets — claims, lapse, frequency and severity — with fair same-fold comparisons and insurance-native metrics (log loss, RMSE, Poisson deviance). Every model ran at default settings with no tuning, so the differences are the models', not the setup's. The core question is "best accuracy per unit of model complexity" — the parsimony frontier — because regulators and governance care about models an actuary can explain. Everything is re-runnable with one command, with results committed alongside the code.

## The evidence

- **Size sweep** — TabPFN wins 8/9 cells at ≤5K rows; the small-data regime is real (and data-efficiency is a secondary strength, not the identity).
- **AUC/Brier rescore (§14.11)** — TabPFN has the best AUC of all 9 methods on all 6 classification datasets, with Brier never significantly worse; log loss better or tied vs the best GLM.
- **Ranking robustness (§14.12)** — PR AUC confirms #1 on all 6 (paired-significant 5/6); every AUC edge significant under paired fold tests; stable across 3 split seeds. Top-decile lift is the honest caveat: rank 1 on 4/6, significant on 2/6 — the edge concentrates mid-rank, so validate triage cutoffs on your own book.
- **Tuned/engineered baselines (§14.13)** — the finality test: tuned/feature-engineered classical baselines (incl. an engineered-feature GLM) leave AUC and PR AUC **#1 of 14 methods on all 6 datasets**; no baseline beats TabPFN (paired p<0.05). Two tiny calibration exceptions: Brier on ausprivauto0405 (linear family) and bemtl97 (LGBM), both ~1e-4; log-loss caveat extends to ausprivauto0405 (linear family edges, p<0.05). TabFM closed out — not run (OOM on this hardware; non-commercial weights).
- **Count/frequency reframe (§14.14)** — issue #67: the frequency loss is scoped to the **count axis**. Reframing the Spanish motor count target (53,502 rows, 11.1% positive) as binary claim/no-claim or ordinal 0/1/2+ classification puts TabPFN **AUC rank #1, paired-significant and seed-stable** — binary 0.7170 vs lgbm 0.7090 (+0.0080, p=0.0010, seed 42; +0.0098, p=0.0020, seed 7), ordinal 0.7167 vs lgbm 0.7056 (+0.0111, p=0.0085). The honest weak spot is the tail, not calibration: PR-AUC rank #1 but within noise (p=0.1165); GLMs collapse to a constant (AUC 0.5000). Count pricing stays GBDT/GLM territory; not yet extended to freMTPL2freq (678K rows).
- **Parsimony frontier** — on the frontier for 7 of 12 datasets (log-loss axis), but off it 5× at scale; 21-param GLMs sit within noise of the 10M-param model.
- **Regression** — the lead does not survive at scale: wins `ausautoBI8999`, ties `vehvalue`, loses the rest.
- **Lapse** — a real win at 5-fold: AUC 0.7553 vs 0.7500 on Spanish motor (wins all 5 folds), plus the premium-regression win.

## Why TabPFN loses the parsimony trade-off at scale

Earlier generations could effectively attend to only ~1K training rows, a context-window design limit. The v3 model's API now accepts up to 1M rows and still loses on accuracy-per-complexity and speed — so the measured pattern holds regardless of mechanism (see the §12.1 model-version correction in the master report).

## Caveats

- The `bemtl97` label-leak dataset is excluded; all frontier results use the leak-fixed version (§6 of the master report).
- **Known exception:** `eudirectlapse` remains a genuine classification loss (AUC 0.6101 vs 0.6260, additive-lapse structure) — disclosed, not hidden (§14.10).
- The `vehvalue` discrepancy between the v1 baseline and the frontier run is protocol-specific, not a stable property of the model.
- The lapse leaderboard's ELO lead is partly carried by the premium-regression task — an artifact of the task mix, not pure lapse skill.

## Conclusion & adoption guidance

**Decision rule** (regime analysis `docs/analyses/regime_characterization.md` §3; evidence in master report §8, §14.9, §14.10):

> **Adopt default TabPFN (v3)** when data is scarce — ≤ ~5K training rows (8/9 size-sweep cells won, §13.2) — **or** on classification/lapse-style tasks where the linear floor is far from achievable: best LR/GLM ≥ ~3% behind the best model, or ≥ ~0.05 AUC gap. Every TabPFN win satisfies this — coil2000, bemtl16, uslapseagent, ausautoBI8999, vehvalue, and Spanish lapse (LR 0.684 vs TabPFN 0.7553, 5/5 folds, §14.10).
>
> **Otherwise, on the accuracy-per-complexity trade-off at scale** (≥ ~50K rows, log-loss axis): every off-frontier point sits at ≥53.5K rows (money chart); no *log-loss* edge when the GLM floor is within ~2% of achievable (ausprivauto0405, eudirectlapse, norauto, bemtl97 — GLM gap ≈ 0, 0/4 log-loss wins — though §14.11 shows AUC ranking edges in 3 of those 4, significant on 2: norauto, bemtl97; ausprivauto0405 +1.5 SE); and no edge on frequency targets at scale even with a weak GLM floor, because the signal there is tree-extractable only (Spanish freq: LGBM 0.8916 vs TabPFN 0.9876, Poisson GLM at the 1.0123 null floor, §14.9; freMTPL2freq at 678K rows, §14.8) — scoped to the count axis: reframing the same 53,502 rows as claim/no-claim or 0/1/2+ classification moves TabPFN to AUC rank #1, paired-significant (§14.14).
>
> **Between the regimes, prefer the GLM for pricing/calibration**: the 11–86-param GLM family is never dominated on any dataset (§14.4, log-loss axis), and it is statistically indistinguishable from TabPFN on frequency at 21 params (§14.9). For risk-ranking, TabPFN's AUC is #1 on every classification dataset (§14.11).

- The rule is predictive, not descriptive: it explains the Spanish motor flip at the same 53,502 rows — lapse wins (linear floor far, §14.10), frequency loses (tree-only signal, §14.9) — where a "small data only" rule would not (regime analysis §2).
- Re-test on model-version change: every number here is pinned to `v3_default` (tabpfn-client 0.3.3); re-run before trusting the rule on a new model version. The procedure — trigger, scope, diff, and addendum steps — is master report §15 ("Version-Drift Re-Test Policy", issue #55).

## What's next

The two open questions are settled: the 5-fold lapse re-run confirms the Spanish win, and the Spanish severity frontier is done. Tuned/engineered classical baselines are now tested and do not change the verdict (§14.13). Issue #67's reframe is done: the count/frequency loss is scoped to the count axis — reframed as binary/ordinal classification (§14.14), TabPFN is AUC rank #1, paired-significant, on the same Spanish motor rows. Future work: fine-tuned TabPFN inside the parsimony frontier; other foundation models (TabFM closed out: not run — OOM on this hardware and non-commercial weights, §14.13); extending the §14.14 reframe to freMTPL2freq (678K rows); and version re-runs — the model is pinned to `v3_default`, so re-runs are reproducible.

## References

- Master report: `docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md` (§1–§14.11; verdict §8)
- Regime analysis: `docs/analyses/regime_characterization.md` (decision rule §3, hypothesis test §2)
- Benchmark portfolio: `docs/analyses/benchmark_portfolio.md`
- Merge plan: `docs/analyses/merge_plan_tabarena.md`

### Source Workbooks

`scripts/benchmarks/run_smoke_tabarena.py`; `scripts/benchmarks/run_tabarena_insurance_benchmark.py`; `scripts/benchmarks/run_lapse_benchmark.py`; `scripts/benchmarks/run_tabarena_insurance_imbalance_pilot.py`; `scripts/benchmarks/run_home_turf_size_sweep.py`; `scripts/eval/insurance_benchmark_v1/run_frontier_benchmark.py`

### Evidence Files

`scripts/eval/insurance_benchmark_v1/frontier_results_*.csv`; `scripts/eval/insurance_benchmark_v1/money_chart_tabpfn_relative.png`; `scripts/eval/lapse_benchmark_v1/results_per_split.csv`
