# Tier 2 — Onboarding Friction

These 15 issues do not block functionality but make the repo painful to navigate. Estimated total effort: **~10 hours**. Work these after Tier 1.

[← Back to Maintenance-Backlog](Maintenance-Backlog) | [← Home](Home)

---


### Issue 11 — Add `notebooks/README.md` index

**Problem.** 14 notebooks across 2 directories, no landing page, no ordering, no map from notebook to output. `notebooks/baseline_experiments/REFACTORING_SUMMARY.md` is the only orientation doc and lives in the wrong place.

**Proposed fix.**

Create `notebooks/README.md` with a table:

| Notebook | Project | Status | Produces |
|----------|---------|--------|----------|
| `adswp_project/01_TabPFN_classifier_eudirectlapse.ipynb` | ADSWP | ✓ | `outputs/current/tables/Table1_Model_Performance.csv` |
| `adswp_project/02_TabPFN_regression_*.ipynb` | ADSWP | ✓ | ... |
| ... | | | |

Include a one-paragraph "Start here" pointer at the top.

**Acceptance criteria.**

- [ ] `notebooks/README.md` exists
- [ ] Every notebook in `notebooks/` is listed
- [ ] Each entry notes its output paths

**Effort.** ~1 hour.

---

### Issue 12 — Add `docs/README.md` landing page

**Problem.** 30+ markdown files across `docs/reports/`, `docs/papers/`, `docs/analyses/`, `docs/status/`, plus root-level `funding_request.md`, `procurement_request_A100-80.md`, `provisioning_gpu.md`, `REPLICATION_SETUP_GUIDE.md`. No orientation for a new reader.

**Proposed fix.**

Create `docs/README.md` with:
- One-paragraph project description
- Subdirectory map (`reports/`, `papers/`, `analyses/`, `status/`, `admin/`)
- 1-line description per subdirectory
- Link to `docs/reports/REPORT_REGISTRY.md` (which should be the master index of reports)

**Acceptance criteria.**

- [ ] `docs/README.md` exists and points to every subdirectory
- [ ] Every subdirectory is described in 1–2 lines

**Effort.** ~1 hour.

---

### Issue 13 — Move root-level audit/status `.md` files to `docs/status/`

**Problem.** 11 `.md` files at the repo root. Only `README.md` belongs there. The other 10 are process/audit artifacts and belong in `docs/status/`.

**Files to move.**

```
ADDED_FILES_COMPARISON.md
ADDED_FILES_COMPLETE_LIST.txt
CLEANUP_COMPLETE.md
CLEANUP_PLAN.md
FINAL_STATUS.md
NOTEBOOK_ANALYSIS.md
REFACTORING_PLAN.md
REORGANIZATION_COMPLETE.md
REPOSITORY_STRUCTURE_ANALYSIS.md
SESSION_SUMMARY_APRIL2_REGRESSOR_SCALING.md
STAGE_R1_PHASE1A_REPORT.md
```

**Proposed fix.**

```bash
mkdir -p docs/status
git mv ADDED_FILES_COMPARISON.md docs/status/
git mv ADDED_FILES_COMPLETE_LIST.txt docs/status/
# ... etc.
```

**Acceptance criteria.**

- [ ] Only `README.md` (and `CHANGELOG.md` if added) at repo root
- [ ] All audit files moved to `docs/status/`
- [ ] Internal links in any of these files that point to root-relative paths are updated

**Effort.** ~30 minutes.

---

### Issue 14 — Dedup `src/data_loader.py` and `src/data_loader_class.py`

**Problem.** Two competing data loaders. `data_loader.py` defines functions (`load_data`, `preprocess_data`); `data_loader_class.py` defines a class (`DataLoader`) that wraps and extends the function. `REFACTORING_SUMMARY.md` acknowledges the duplication as "Phase 2" work. Similarly, `src/model_training.py` has its own training functions and `src/baseline_utils.py` has `fit_and_evaluate` and `fit_and_eval` (the latter a near-duplicate added per `REFACTORING_SUMMARY.md:288–291`).

**Proposed fix.**

1. Keep `src/data_loader_class.py` (more complete).
2. Delete `src/data_loader.py`.
3. Update all callers (`scripts/*`, `notebooks/*`) to use `DataLoader` instead of the functions.
4. Delete `fit_and_eval` from `src/baseline_utils.py` (keep `fit_and_evaluate`).
5. Update callers accordingly.

**Acceptance criteria.**

- [ ] Only one data-loader module in `src/`
- [ ] Only one fit-and-evaluate function in `src/`
- [ ] All callers updated and the test suite (Issue 5) still passes
- [ ] At least one notebook re-runs end-to-end

**Effort.** ~1 hour.

---

### Issue 15 — Make hardcoded `TabPFN-upstream/` path optional

**Problem.** Five scripts hard-code a sibling-repo path: `Path(__file__).resolve().parents[2] / "TabPFN-upstream" / "src"`. No README warning, no check, no fallback.

**Files affected.**

- `scripts/run_small_finetune_classifier_trial.py:30`
- `scripts/check_saved_finetune_classifier_model.py:24`
- `scripts/diagnose_claimnb_finiteness.py:42`
- `scripts/run_finetuned_tabpfn_regression_benchmark.py:21`

**Proposed fix.**

Replace the hard-coded path with a CLI argument or environment variable:

```python
import os
from pathlib import Path

def resolve_upstream_src():
    """Locate the TabPFN upstream source. Set TABPFN_UPSTREAM_SRC env var to override."""
    override = os.environ.get("TABPFN_UPSTREAM_SRC")
    if override:
        return Path(override)
    default = Path(__file__).resolve().parents[2] / "TabPFN-upstream" / "src"
    if not default.exists():
        raise FileNotFoundError(
            f"TabPFN upstream src not found at {default}. "
            f"Either clone https://github.com/IFoA-ADSWP/TabPFN-upstream as a sibling, "
            f"or set TABPFN_UPSTREAM_SRC env var to the absolute path."
        )
    return default
```

**Acceptance criteria.**

- [ ] No hard-coded path to `TabPFN-upstream` outside the `resolve_upstream_src()` helper
- [ ] Scripts raise a clean error if the path is missing
- [ ] README documents the env-var override

**Effort.** ~1 hour.

---

### Issue 16 — Add `scripts/README.md` index

**Problem.** 19 scripts in `scripts/`, no orientation. A new contributor has no idea which to run, in what order, with what inputs.

**Proposed fix.**

Create `scripts/README.md` with a table:

| Script | Purpose | Inputs | Outputs | Notes |
|--------|---------|--------|---------|-------|
| `run_small_finetune_classifier_trial.py` | Single-config TabPFNClassifier fine-tune | CSV, target, rows | `outputs/current/tables/tabpfn_finetune_trial_results.csv` | Run from repo root |
| `run_domain_finetune_stage_a.py` | Leave-one-out domain fine-tune | Insurance datasets | `outputs/current/tables/domain_finetune_study_runs.csv` | Long-running |
| `download_datasets.py` | Pulls coil2000, ausprivauto0405, freMTPL2freq_binary | None | `data/raw/*.csv` | One-shot |
| ... | | | | |

Group by use case: "Quickstart", "Fine-tuning", "Regression benchmarking", "Diagnostics".

**Acceptance criteria.**

- [ ] `scripts/README.md` exists
- [ ] Every script in `scripts/*.py` is listed
- [ ] Each entry names inputs and outputs

**Effort.** ~1 hour.

---

### Issue 17 — Extend `replication_config.json` with versions, SHA, hardware

**Problem.** The current `replication_config.json` captures only: notebook, dataset, paper, authors, seed, split, sample counts, device, target rate, timestamp. Missing: library versions, dataset SHA, commit SHA, OS, hardware details, model checkpoint, calibration params, CV folds.

**Proposed fix.**

Extend the JSON schema:

```json
{
  "Notebook": "...",
  "Dataset": "...",
  "Paper_Title": "...",
  "Authors": "...",
  "Seed": 45,
  "Train_Test_Split": "70.0%/30.0%",
  "Stratified": true,
  "Samples_Train": 16142,
  "Samples_Test": 6918,
  "Features": 18,
  "Target_Lapse_Rate": 0.128,
  "Device": "cpu",
  "Timestamp": "2026-07-14T22:00:00Z",
  "Python_Version": "3.11.9",
  "Package_Versions": {
    "tabpfn": "2.6.0",
    "numpy": "1.26.4",
    "scikit-learn": "1.4.1.post1"
  },
  "Dataset_Sha256": "...",
  "Commit_Sha": "...",
  "Hardware": {
    "cpu": "Apple M2",
    "ram_gb": 16,
    "os": "macOS 14.5"
  },
  "Model_Checkpoint": "tabpfn-v2-classifier",
  "Calibration": "isotonic",
  "CV_Folds": null
}
```

Also update `REPLICATION_SETUP_GUIDE.md` to document the schema and how it's auto-populated.

**Acceptance criteria.**

- [ ] JSON includes the new fields
- [ ] The REPLICATION notebook writes the JSON on completion
- [ ] README references the new schema

**Effort.** ~30 minutes.

---

### Issue 18 — Standardize random seed defaults via `baseline_config.py`

**Problem.** `src/data_loader.py:9,32` defaults to `random_state=0`. `src/model_training.py:75,84,85,86,93,100` hard-codes `random_state=0`. Scripts and notebooks use 42. The REPLICATION uses 45. Three different seeds for "default" depending on where you start.

**Proposed fix.**

1. Add a centralized `RANDOM_SEED` to `src/baseline_config.py` (already there as `RANDOM_SEED = 42`).
2. Replace every `random_state=0` and `random_state=None` in `src/` with `random_state=baseline_config.RANDOM_SEED` (or import as `from .baseline_config import RANDOM_SEED`).
3. Document in `baseline_config.py` that REPLICATION uses 45 (a project-specific override).

**Acceptance criteria.**

- [ ] No literal `random_state=0` or `random_state=None` in `src/`
- [ ] `RANDOM_SEED` from `baseline_config.py` is the single source of truth
- [ ] Existing tests still pass

**Effort.** ~30 minutes.

---

### Issue 19 — Unify output naming conventions

**Problem.** Three different filename conventions in three subdirectories of `outputs/`:

- `outputs/archive/model_comparison_YYYYMMDD_HHMMSS.csv` (matches README)
- `outputs/current/models/YYYYMMDDTHHMMSSZ_*` (ISO-style, no README)
- `outputs/current/figures/FigureN_*.png` (matches README)

**Proposed fix.**

Pick one convention: `YYYYMMDD_HHMMSS_*` (matches README, separator is space-friendly). Apply across all `outputs/`. Rename existing files with `git mv`.

**Acceptance criteria.**

- [ ] All `outputs/` files use one timestamp format
- [ ] README documents the convention
- [ ] No `Z`-suffix files remain

**Effort.** ~1 hour.

---

### Issue 20 — Move `data/processed/` outputs to `outputs/`

**Problem.** `data/processed/` contains output-style artifacts (CSVs and PNGs from the multi-dataset benchmark) that belong in `outputs/`, not `data/`. `data/` should be inputs only.

**Files to move.**

```
data/processed/glm_vs_tabpfn_head_to_head.csv
data/processed/multi_dataset_benchmark_results.csv
data/processed/multi_dataset_regression_benchmark_results.csv
data/processed/multi_dataset_regression_rmse_comparison.png
data/processed/multi_dataset_roc_comparison.png
```

**Proposed fix.**

```bash
mkdir -p outputs/benchmarks
git mv data/processed/*.csv data/processed/*.png outputs/benchmarks/
rmdir data/processed
```

Update README and any notebook that references the old path.

**Acceptance criteria.**

- [ ] `data/processed/` is removed
- [ ] All files end up in `outputs/benchmarks/`
- [ ] All callers updated

**Effort.** ~15 minutes.

---

### Issue 21 — Add module docstrings to 5 scripts

**Problem.** Five scripts lack a top-of-file module docstring:

- `scripts/debug_preprocess.py`
- `scripts/diagnose_claimnb_finiteness.py`
- `scripts/run_finetuned_tabpfn_regression_benchmark.py`
- `scripts/run_raw_tabpfn_regression_benchmark.py`
- `scripts/summarize_classifier_homogeneity_smoke.py`

**Proposed fix.**

Add a 1-paragraph module docstring to each: what it does, what it produces, when to run it.

**Acceptance criteria.**

- [ ] All 5 scripts have module docstrings
- [ ] Ruff `D` rule (docstrings) passes on the new files

**Effort.** ~20 minutes.

---

### Issue 22 — Add `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`

**Problem.** None of the standard open-source community files exist. The repo's `PULL_REQUEST_TEMPLATE.md` and `ISSUE_TEMPLATE/` reference a `CHANGELOG.md` but no `CONTRIBUTING.md` is present.

**Proposed fix.**

1. Create `CONTRIBUTING.md` (use the [GitHub-standard template](https://github.com/github/.github/blob/main/CONTRIBUTING.md.template)). Cover: how to file issues, branch naming, commit style, PR process, local testing.
2. Create `CODE_OF_CONDUCT.md` based on the [Contributor Covenant](https://www.contributor-covenant.org/).
3. Create `SECURITY.md` with disclosure policy (e.g., "Report security issues to security@ifoa.example.org").

**Acceptance criteria.**

- [ ] All three files exist at repo root
- [ ] Linked from the README

**Effort.** ~30 minutes (mostly text).

---

### Issue 23 — Add `data/README.md` with per-CSV schema

**Problem.** Five CSVs in `data/raw/`, zero schema docs. New contributor has no idea which dataset has which target, how many rows, or where it came from.

**Proposed fix.**

Create `data/README.md` with one section per CSV:

```markdown
## eudirectlapse.csv
- **Source:** `CASdatasets` R package, accessed via `pyreadr`
- **Rows:** 23,160
- **Target:** `lapse` (binary, 12.8% positive rate)
- **Features:** 18 (mix of numeric and categorical)
- **Acquisition:** See `docs/REPLICATION_SETUP_GUIDE.md`
- **SHA256:** ...
```

Repeat for the other 4.

**Acceptance criteria.**

- [ ] `data/README.md` exists
- [ ] All 5 CSVs documented with rows, target, source, features

**Effort.** ~1 hour.

---

### Issue 24 — Populate `src/__init__.py`

**Problem.** `src/__init__.py` is a 0-byte empty file. The package is not initialized.

**Proposed fix.**

```python
"""ADSWP TabPFN experiments — actuarial / insurance use cases."""

__version__ = "0.1.0"
__all__ = [
    "data_loader",
    "data_loader_class",
    "evaluation_metrics",
    "model_training",
    "baseline_config",
    "baseline_utils",
    "cleanup_outputs",
]
```

**Acceptance criteria.**

- [ ] `src/__init__.py` has a module docstring, `__version__`, `__all__`
- [ ] `import src; src.__version__` works

**Effort.** ~10 minutes.

---

### Issue 25 — Delete dead `BaselineConfig` wrapper

**Problem.** `src/baseline_utils.py:22–32` defines a `BaselineConfig` class that is a single-line wrapper around `config_module.set_random_seeds`. Not referenced anywhere else.

**Proposed fix.**

Delete the class. If any caller uses it, replace with a direct call to `set_random_seeds()`.

**Acceptance criteria.**

- [ ] `BaselineConfig` removed from `src/baseline_utils.py`
- [ ] No callers broken
- [ ] Tests pass

**Effort.** ~5 minutes.

---