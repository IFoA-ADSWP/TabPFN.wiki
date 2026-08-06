# Reproduction Guide

There are **two distinct environments** in this repo, and they do not share a venv or a dependency set. The notebook/paper stack uses a plain `pip install -r requirements.txt` environment; the TabArena/frontier stack uses a dedicated uv-built Python 3.12 venv with TabArena installed from source. Pick the one that matches what you want to run.

## Environment A — notebook / paper stack

The environment for the paper replication notebook and the `baseline_experiments` notebooks. Python 3.9+ (the TabArena venv below uses 3.12).

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Staleness warning:** `requirements.txt` pins `tabpfn-client>=0.2,<0.3`, which is **stale for frontier work** — the TabArena/frontier stack uses tabpfn-client 0.3.3 (see Environment B). Use this file only for the notebook era.

### eudirectlapse dataset (requires R + pyreadr)

The replication notebook needs the `eudirectlapse` dataset from the CASdatasets R package:

```bash
pip install pyreadr
```

```r
# in R console:
install.packages('CASdatasets')
```

The notebook's data-loading cell auto-detects the dataset via pyreadr. See `docs/REPLICATION_SETUP_GUIDE.md` §2 for the manual CSV fallback.

### macOS: xgboost needs OpenMP

```bash
brew install libomp
```

(From `docs/papers/APPENDIX_REPRODUCIBILITY.md` — XGBoost on macOS requires the OpenMP runtime. This is the same libomp whose path is used in the Environment B workaround below.)

### Paper replication run

1. Open the notebook:

   ```bash
   cd notebooks/adswp_project
   jupyter notebook REPLICATION_There_Is_Life_in_the_Old_GLM_Yet.ipynb
   ```

2. Run the cells in order. The notebook: sets `SEED=45`, does a 70:30 **stratified** train/test split, fits TabPFN, applies post-hoc isotonic calibration, then fits GLM/CatBoost/XGBoost/RandomForest, and regenerates the paper's tables and figures.

3. Expected results (per `docs/REPLICATION_SETUP_GUIDE.md` §5 and `outputs/replication/replication_config.json`):

   | Model | ROC AUC | Brier |
   |-------|---------|-------|
   | GLM | ~0.599 | ~0.1098 |
   | TabPFN (raw) | ~0.593 | ~0.1108 |
   | TabPFN (calibrated) | ~0.593 | **~0.1080** |

4. Outputs land in `outputs/replication/` (`tables/`, `figures/`, `predictions/`, plus `replication_config.json`).

## Environment B — TabArena / frontier stack

The environment for everything in `scripts/benchmarks/` and the frontier benchmark. Python 3.12 venv built with [uv](https://docs.astral.sh/uv/), TabArena installed from source. The exact commands below come from the docstring of `scripts/benchmarks/run_tabarena_insurance_benchmark.py` (they match `docs/sessions/2026-07-28-tabarena-benchmark-setup.md`).

```bash
# 1. Clone and install TabArena (one-time)
git clone https://github.com/autogluon/tabarena.git /tmp/tabarena
uv venv --seed --python 3.12 .venv-ta
source .venv-ta/bin/activate
uv pip install --prerelease=allow -e "/tmp/tabarena/packages/tabarena[benchmark,tabfm]"
```

The session notes record 140 packages installed via uv (PyTorch 2.13, LightGBM, XGBoost, CatBoost, scikit-learn, tabpfn-client 0.3.3).

### API key

TabPFN runs via the hosted API and needs a key. The runner scripts accept, in order: the `TABPFN_API_KEY` environment variable, a repo-root `.env` file containing `TABPFN_API_KEY=...`, or `TABPFN_ENV_FILE` pointing at a `.env` file elsewhere. Scripts fail with a clear error if none is found.

### macOS libomp workaround (SIGSEGV)

On Apple Silicon, three copies of `libomp.dylib` (LightGBM wheel, scipy wheel, Homebrew) loaded into one process corrupt the OpenMP barrier state and crash with SIGSEGV ~1 minute in. Force every lookup to the Homebrew copy by prefixing commands:

```bash
DYLD_LIBRARY_PATH=/opt/homebrew/opt/libomp/lib python scripts/benchmarks/run_lapse_benchmark.py
```

`num_threads=1` and `KMP_DUPLICATE_LIB_OK=TRUE` do **not** fix it. If your libomp lives elsewhere, point the prefix at that directory.

### Data prep first

```bash
python scripts/infra/download_datasets.py                 # coil2000, ausprivauto0405, freMTPL2freq_binary (eudirectlapse already present)
python scripts/infra/prepare_insurance_datasets.py [SRC_DIR]   # CASdatasets .rda files -> data/raw/ CSVs (default SRC_DIR: /tmp/opencode/datasets)
```

## Pipeline order (frontier chain)

The research chain in order (`docs/analyses/benchmark_portfolio.md` §5). Outputs land in `scripts/eval/`:

1. **Smoke test** — `scripts/benchmarks/run_smoke_tabarena.py` — 1 dataset (coil2000), 3 models, 2 folds, ~2 min. Validates the harness end-to-end before anything expensive.
2. **v1 baseline** — `scripts/benchmarks/run_tabarena_insurance_benchmark.py` — default-config head-to-head, 9 tasks / 7 datasets, 8 models, insurance metrics (1−AUC, RMSE).
3. **Imbalance pilot** — `scripts/benchmarks/run_tabarena_insurance_imbalance_pilot.py` — does `balance_probabilities` help on imbalanced insurance data (coil2000 + uslapseagent, 5 folds).
4. **Size sweep** — `scripts/benchmarks/run_home_turf_size_sweep.py`, then `scripts/benchmarks/finish_home_turf_sweep_v2.py` — 3 datasets × 1K/5K/full sizes × 5 folds, log loss / Brier / 1−AUC, feeds `home_turf_sweep_results.csv`.
5. **Frontier benchmark** — `scripts/eval/insurance_benchmark_v1/run_frontier_benchmark.py` — the core deliverable. Classification reuses the sweep's TabPFN/CAT/LGBM/XGB log-loss rows (identical splits); datasets with no sweep rows run fresh; regression (`--regression`) always runs fresh:

   ```bash
   source /tmp/tabarena/.venv-ta/bin/activate
   python scripts/eval/insurance_benchmark_v1/run_frontier_benchmark.py          # all datasets
   python scripts/eval/insurance_benchmark_v1/run_frontier_benchmark.py coil2000 # subset, case-insensitive
   python scripts/eval/insurance_benchmark_v1/run_frontier_benchmark.py --regression
   python scripts/eval/insurance_benchmark_v1/run_frontier_benchmark.py --regression ausautoBI8999
   ```

   Outputs per dataset: `frontier_results_<dataset>.csv` (columns `method, mean, se, n_params, on_frontier`) and `frontier_plot_<dataset>.png` (log10 params vs metric, Pareto frontier).

## Gotchas

- **`TABPFN_API_KEY` is required** for every TabArena/frontier run — TabPFN always executes via the hosted API. No key, no run.
- **libomp SIGSEGV on macOS** — prefix with `DYLD_LIBRARY_PATH=/opt/homebrew/opt/libomp/lib` (see above).
- **`requirements.txt` is stale** for frontier work — `tabpfn-client<0.3` vs 0.3.3 in the TabArena venv. Do not mix the two environments.
- **Dataset prep is from CASdatasets `.rda` files** — `prepare_insurance_datasets.py` reads `.rda` via pyreadr (default source dir `/tmp/opencode/datasets`); the Spanish motor portfolio is a raw-CSV special case handled in the same script.
- **bemtl97 label leak** — classification drops `nclaims`/`amount` (`drop=["nclaims","amount"]`, "leak-fixed"); the `bemtl97_amount` regression frontier drops `claim` because `claim == (amount > 0)` at 100% — a deterministic leak of the target (verified). `freMTPL2freq` drops `IDpol` and uses `log(Exposure)` as the Poisson offset.
- **Version pin `v3_default` + re-test policy** — every benchmark number is pinned to TabPFN `model_path="v3_default"` (tabpfn-client 0.3.3, pinned 2026-08-03). On a model-version change, apply the version-drift re-test procedure (issue #55; `docs/analyses/tabpfn_vs_gbdt_baselines_finetuning.md` §15) before trusting the verdict.
- **Count/frequency targets are a known weak regime** — TabPFN is dominated on both frequency tasks (`freMTPL2freq`, `spanish_motor_freq`); don't expect a win there.

## Verification — did my rerun succeed?

- **Frontier results**: diff your `frontier_results_*.csv` against the committed ones in `scripts/eval/insurance_benchmark_v1/`. Columns are stable (`method, mean, se, n_params, on_frontier`); compare `mean` ± `se` per method and the `on_frontier` flag.
- **Lapse reference numbers**: Spanish motor lapse classification, 5-fold settlement (§14.10 of the master analysis; also `docs/reports/TABPFN_BENCHMARK_SUMMARY.md`): **TabPFN AUC 0.7553 ± 0.0026 vs LightGBM 0.7500 ± 0.0022** — TabPFN wins all 5 folds.
- **Smoke test**: ~2 min runtime is normal (coil2000, 3 models, 2 folds). The reference classification frontier suite completed in ~222 s on an 8-core Mac (per `frontier_benchmark_run.log`).
