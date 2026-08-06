# Codebase Overview

This is the research repository of the IFoA Actuarial Data Science Working Party (ADSWP), evaluating [TabPFN](https://github.com/PriorLabs/TabPFN) — a pretrained in-context learning foundation model for tabular data — against industry-standard actuarial models (GLM, LightGBM, XGBoost, CatBoost). The primary paper is **"There's Life in the Old GLM Yet!"**. If you just want to run something, jump to the [Reproduction-Guide](Reproduction-Guide) or the entry points below.

## The three eras of this repo

The repository records three distinct phases of work. Read the labels before trusting a file — much of what looks like "the codebase" is historical.

### 1. Notebook era (paper replication + fine-tuning) — historical

The working group's first phase: everything ran in Jupyter notebooks against a plain pip environment. This era produced the paper, its replication notebook, head-to-head GLM-vs-TabPFN baselines, probability-calibration analysis, and the fine-tuning experiments that are now deprecated.

- `notebooks/adswp_project/` — domain applications: `01` eudirectlapse lapse classifier, `02` freMTPL claim frequency, `03` US Auto BI fit, `04` embedding workflow, and the paper's [`REPLICATION` notebook](https://github.com/IFoA-ADSWP/TabPFN/blob/main/notebooks/adswp_project/REPLICATION_There_Is_Life_in_the_Old_GLM_Yet.ipynb).
- `notebooks/baseline_experiments/` — numbered `01`–`08` in run order: classification baseline, TabPFN-vs-GLM lapse, summary, calibration, regression fine-tuning, synthetic data, multi-dataset classification benchmark, and `08` multi-dataset **regression** benchmark.
- `scripts/legacy_finetuning/` — the fine-tuning era's scripts (finetune pilots, crossover batches, homogeneity checks). **Deprecated.**
- `docs/reports/` — the report registry and all notebook-era analysis reports.
- `outputs/current/` (figures/tables/logs) and `outputs/replication/` (paper outputs).

**Historical labels that matter:** `08_multi_dataset_regression_benchmark.ipynb` is **SUPERSEDED** by the frontier benchmark (era 2) — the frontier covers the same ground with a sounder methodology (fixed folds, leak fixes, parameter counting). `scripts/legacy_finetuning/` and `legacy/` (deprecated R analysis scripts) are kept for provenance only.

### 2. TabArena benchmark era (script-based benchmarks) — CURRENT, authoritative

The second phase replaced notebooks with scripted benchmarks on the [TabArena](https://github.com/autogluon/tabarena) harness. Runs are repeatable, and **results are committed alongside the code** rather than living in notebook outputs.

- `scripts/benchmarks/` — the active runners: `run_smoke_tabarena.py`, `run_tabarena_insurance_benchmark.py` (v1 baseline), `run_tabarena_insurance_imbalance_pilot.py`, `run_lapse_benchmark.py`, `run_home_turf_size_sweep.py` (+ `finish_home_turf_sweep_v2.py`).
- `scripts/eval/` — committed benchmark outputs: `smoke_test/`, `lapse_benchmark_v1/`, `insurance_imbalance_pilot/`, and `insurance_benchmark_v1/` — the **frontier benchmark**, the repo's definitive pipeline.
- `scripts/infra/` — dataset download/prep and wiki sync (`push_wiki.sh`).
- `docs/analyses/` — the specs and the master analysis: `insurance_frontier_benchmark_spec.md`, `tabpfn_vs_gbdt_baselines_finetuning.md` (the master report, §14 holds per-dataset results), `benchmark_portfolio.md` (the research chain), `class_imbalance_analysis_summary.md`, plus session notes in `docs/sessions/` and `docs/status/`.

### 3. Adoption-guidance era (the "so what") — current output

The verdict phase: what the benchmark means for an actuarial practitioner. `docs/analyses/regime_characterization.md` (when does TabPFN win — thin signal, small data — and why it loses frequency/severity), `docs/analyses/levers_assessment.md` (fine-tuning, HPO, ensembling as levers), `docs/analyses/benchmark_portfolio.md` (stage-by-stage summary), and the non-technical `docs/reports/TABPFN_BENCHMARK_SUMMARY.md`.

## Top-level layout

| Path | Contents |
|------|----------|
| [`src/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/src) | Shared modules: [`data_loader.py`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/src/data_loader.py), `data_loader_class.py` (OOP wrapper), [`model_training.py`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/src/model_training.py), [`evaluation_metrics.py`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/src/evaluation_metrics.py), [`baseline_config.py`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/src/baseline_config.py) (centralised seeds/paths/params), `baseline_utils.py`, `cleanup_outputs.py` |
| [`scripts/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/scripts) | [`benchmarks/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/scripts/benchmarks) — active TabArena-era runners; [`eval/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/scripts/eval) — committed benchmark outputs, incl. `insurance_benchmark_v1/` (the frontier benchmark); [`infra/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/scripts/infra) — dataset prep + wiki sync; [`legacy_finetuning/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/scripts/legacy_finetuning) — deprecated |
| [`notebooks/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/notebooks) | [`adswp_project/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/notebooks/adswp_project) — domain applications incl. the [paper replication notebook](https://github.com/IFoA-ADSWP/TabPFN/blob/main/notebooks/adswp_project/REPLICATION_There_Is_Life_in_the_Old_GLM_Yet.ipynb); [`baseline_experiments/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/notebooks/baseline_experiments) — `01`–`08` in run order |
| [`data/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/data) | `raw/` (tracked input CSVs), `processed/` (intermediate results), [`README.md`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/data/README.md) with full provenance (CASdatasets / OpenML / derived) |
| [`outputs/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/outputs) | `current/` (figures, tables, logs), `replication/` (paper replication outputs) |
| [`docs/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/docs) | `reports/` (analysis reports, registry-controlled), `analyses/` (methodology + specs), `papers/`, `sessions/` (dated session notes), `status/`, `References/`, [`REPLICATION_SETUP_GUIDE.md`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/REPLICATION_SETUP_GUIDE.md) |
| [`tests/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/tests) | Smoke tests — `src/` imports cleanly, `baseline_config` constants present |
| [`.github/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/.github) | Issue/PR templates, dependabot. **No CI workflows** — this repo has no CI |
| [`0_roadmap and project dashboard/`](https://github.com/IFoA-ADSWP/TabPFN/tree/main/0_roadmap%20and%20project%20dashboard) | The xlsx workstream roadmap |
| `legacy/` | Deprecated R analysis scripts |

## Datasets at a glance

Full provenance lives in [`data/README.md`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/data/README.md); the short version:

- **Classification core (4):** `eudirectlapse` (23,060 rows, lapse), `coil2000` (9,822, caravan ownership), `ausprivauto0405` (67,856, claim occurred), `freMTPL2freq_binary` (50K sample, `ClaimNb > 0`).
- **Frontier suite (12 tasks):** the core plus `bemtl97`, `bemtl16`, `norauto`, `uslapseagent` (classification) and `ausautoBI8999`, `ausprivauto0405_vehvalue`, `bemtl97_amount`, `freMTPL2freq`, `spanish_motor_freq`, `spanish_motor_severity` (regression).
- **Spanish motor portfolio** (Segura-Gisbert et al. 2024): lapse/freq/severity variants built from a raw source CSV by `prepare_insurance_datasets.py` — includes known leak exclusions (`Date_lapse`, claim-history columns).
- Sources: CASdatasets R package (`.rda` via pyreadr), OpenML (coil2000), and in-house derivation (freMTPL2freq_binary).

## Key entry points

- **The frontier benchmark runner** (the authoritative pipeline): [`scripts/eval/insurance_benchmark_v1/run_frontier_benchmark.py`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/scripts/eval/insurance_benchmark_v1/run_frontier_benchmark.py). Accuracy-vs-complexity Pareto frontiers across 12 insurance datasets (6 classification + 6 regression), D1–D5 methodology (re-fits, parameter counting, beyond-SE dominance). TabPFN/CAT/LGBM/XGB log-loss rows are reused from the home-turf sweep where splits match; the rest runs fresh. Usage:

  ```bash
  source /tmp/tabarena/.venv-ta/bin/activate
  python scripts/eval/insurance_benchmark_v1/run_frontier_benchmark.py          # all datasets
  python scripts/eval/insurance_benchmark_v1/run_frontier_benchmark.py coil2000 # subset, case-insensitive
  python scripts/eval/insurance_benchmark_v1/run_frontier_benchmark.py --regression
  ```

  Outputs per dataset: `frontier_results_<dataset>.csv` (`method, mean, se, n_params, on_frontier`) and `frontier_plot_<dataset>.png`.

- **The paper replication notebook**: [`notebooks/adswp_project/REPLICATION_There_Is_Life_in_the_Old_GLM_Yet.ipynb`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/notebooks/adswp_project/REPLICATION_There_Is_Life_in_the_Old_GLM_Yet.ipynb) — full setup and expected results in [`docs/REPLICATION_SETUP_GUIDE.md`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/docs/REPLICATION_SETUP_GUIDE.md).
- **Data prep**: [`scripts/infra/download_datasets.py`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/scripts/infra/download_datasets.py) (coil2000, ausprivauto0405, freMTPL2freq_binary) and [`scripts/infra/prepare_insurance_datasets.py`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/scripts/infra/prepare_insurance_datasets.py) (CASdatasets `.rda` → clean CSVs, incl. the Spanish motor portfolio).
- **Configuration**: [`src/baseline_config.py`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/src/baseline_config.py) — paths, seeds, preprocessing and model parameters shared by the notebook era.

## Working conventions

- **Evidence is committed alongside code.** Benchmark result CSVs live in `scripts/eval/` (e.g. `insurance_benchmark_v1/frontier_results_*.csv`) — a rerun that changes numbers should land as a committed diff, not a private file.
- **Report dedup control.** `docs/reports/REPORT_REGISTRY.md` maps every report to its source workbooks and evidence files; search it before drafting anything new.
- **Notebook ordering.** `baseline_experiments` notebooks are numbered `01`–`08` in run order.
- **Pre-commit hooks** (ruff, ruff-format, commitizen, mypy via `.pre-commit-config.yaml`); run `pytest tests/` after any `src/` change (smoke tests are quick).
- **Docs are written in a human voice** — see `docs/sessions/2026-07-28-tabarena-benchmark-setup.md` for the style: what was tried, what broke, what fixed it.
- **GitHub issues are disabled.** The task backlog lives in [`TASKS.md`](https://github.com/IFoA-ADSWP/TabPFN/blob/main/TASKS.md) and in this wiki (`scripts/infra/import_backlog_to_github.py` exists for the day issues are re-enabled; `scripts/infra/push_wiki.sh` syncs wiki content from `.wiki-content/`).

## Where to go next

- [Reproduction-Guide](Reproduction-Guide) — the two supported environments and how to rerun the pipeline.
- `docs/analyses/benchmark_portfolio.md` — the full research chain, stage by stage.
- `docs/reports/TABPFN_BENCHMARK_SUMMARY.md` — the non-technical bottom line for stakeholders.
