# TabPFN for Insurance — Wiki

This is the knowledge base for the IFoA Actuarial Data Science Working Party's evaluation of [TabPFN](https://github.com/PriorLabs/TabPFN) — a pretrained in-context learning foundation model for tabular data — against the actuarial toolbox: GLM, LightGBM, XGBoost, CatBoost.

The working repo is [IFoA-ADSWP/TabPFN](https://github.com/IFoA-ADSWP/TabPFN). The primary output is the paper **"There's Life in the Old GLM Yet!"**.

## Bottom line (2026-08)

> **TabPFN is a small-data specialist, not a general insurance engine.** It wins where data is scarce (≤ ~5K rows) or where the linear-model floor is ≥ ~3% behind the best model — and it is dominated at scale (≥ ~50K rows). Do not adopt it as a default GLM replacement. Full evidence on the [Findings-Overview](Findings-Overview).

## What's in this wiki

| Page | What it is |
|---|---|
| [Codebase-Overview](Codebase-Overview) | How the repo is organized — the three research eras, key entry points, conventions |
| [Findings-Overview](Findings-Overview) | The verdict and the evidence behind it ("so what" for actuaries) |
| [Findings-Report-Index](Findings-Report-Index) | Every report and analysis in the repo, with links and one-line summaries |
| [Reproduction-Guide](Reproduction-Guide) | How to set up the two environments and rerun the pipeline |
| [Maintenance-Backlog](Maintenance-Backlog) | The task backlog (GitHub issues are disabled on the repo) |
| [Tier-1-Critical](Tier-1-Critical) / [Tier-2-Important](Tier-2-Important) / [Tier-3-Polish](Tier-3-Polish) | Backlog items by priority |
| [Production-Readiness-Audit](Production-Readiness-Audit) | Original audit findings |

## Quick links into the repo

- [README](https://github.com/IFoA-ADSWP/TabPFN/blob/main/README.md) — project pitch and quick start
- [Paper: There's Life in the Old GLM Yet](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/papers/Theres-Life-in-the-Old-GLM-Yet.md)
- [Benchmark summary (one-pager)](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/TABPFN_BENCHMARK_SUMMARY.md)
- [Master analysis](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md) — the full evidence base
- [Report registry](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/reports/REPORT_REGISTRY.md) — canonical index of all reports

New here? Start with [Findings-Overview](Findings-Overview), then [Reproduction-Guide](Reproduction-Guide) if you want to run things.
