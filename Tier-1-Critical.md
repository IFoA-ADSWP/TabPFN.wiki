# Tier 1 — Day-1 Blockers

These 10 issues are critical: a new contributor cannot onboard until they are fixed. Estimated total effort: **~6 hours**. Work these first.

[← Back to Maintenance-Backlog](Maintenance-Backlog) | [← Home](Home)

---


### Issue 1 — Add `LICENSE` file

**Problem.** The repository has no `LICENSE` file at any level. The project cannot be legally reused or redistributed outside the project team. For an open-source / open-research release this is a day-one blocker.

**Evidence.**

```bash
$ find . -maxdepth 2 -iname 'license*' -not -path '*/.venv*' -not -path '*/.git/*'
$ # (no output)
```

**Proposed fix.**

1. Decide on a license. Suggested: **MIT** (simple, permissive, common for research code) or **Apache-2.0** (explicit patent grant, also common). If a license has already been agreed with the institutional sponsor, use that one.
2. Add `LICENSE` at the repo root with the full license text.
3. Add a one-line badge to the top of `README.md`: `[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)`
4. Add a `License` section under the project description block.

**Acceptance criteria.**

- [ ] `LICENSE` file exists at repo root
- [ ] README has a license badge and section
- [ ] Commit message references the chosen license choice

**Effort.** ~5 minutes (text paste + badge). Trivial unblocker.

**Depends on.** Nothing.

---

### Issue 2 — Untrack and gitignore `.venv/` and `.venv312/`

**Problem.** Two Python virtual environments are tracked in git: `.venv/` (628 files) and `.venv312/` (many more). This bloats the repository, breaks the pre-commit `check-added-large-files` rule, and signals the `.gitignore` is not being enforced.

**Evidence.**

```bash
$ git ls-files | grep -c '^\.venv/'
628
$ git ls-files | grep -c '^\.venv312/'
<many>
```

The current `.gitignore` only lists `.venv`, `env`, `venv` — not `.venv312` or `.venv*`.

**Proposed fix.**

1. Add to `.gitignore`:
   ```gitignore
   .venv/
   .venv*/
   venv/
   env/
   ENV/
   ```
2. Remove from git index:
   ```bash
   git rm -r --cached .venv .venv312
   ```
3. (Optional) `git gc --aggressive --prune=now` to shrink the packfile. Confirm with reviewer first.
4. Commit as a single `chore:` commit.

**Acceptance criteria.**

- [ ] `git ls-files | grep -c '^\.venv' ` returns 0
- [ ] `.gitignore` excludes `.venv/`, `.venv*/`, `venv/`, `env/`
- [ ] `git status` clean after the operation
- [ ] Fresh clone + `python -m venv .venv` works without conflicts

**Effort.** ~5 minutes of git commands + careful review (this rewrites local state visibly).

**Risk.** Medium. `git rm -r --cached` is local-only; the commit is reversible with `git revert`. Reviewer should confirm the diff contains only the venv removal.

---

### Issue 3 — Add `pyproject.toml` and pinned `requirements.txt`

**Problem.** No `pyproject.toml`, `requirements.txt`, `setup.py`, or any dependency manifest. Yet:

- `README.md` line 80 instructs `pip install -r requirements.txt` (will fail)
- `docs/REPLICATION_SETUP_GUIDE.md` line 92 says `pip install tabpfn` (unpinned)
- `.pre-commit-config.yaml` line 53 says "ruff version must be the same as in pyproject.toml" (file missing)
- `.github/workflows/pull_request.yml` lines 14, 19 use `version-file: pyproject.toml` for ruff (file missing)

A new contributor cannot install the environment, and CI is broken from day one.

**Proposed fix.**

**1. Create `pyproject.toml` at repo root:**

```toml
[project]
name = "tabpfn-adswp"
version = "0.1.0"
description = "TabPFN for actuarial / insurance use cases (ADSWP)"
readme = "README.md"
requires-python = ">=3.9,<3.14"
license = { file = "LICENSE" }
dependencies = [
    "tabpfn==2.6.0",
    "numpy>=1.24,<3.0",
    "pandas>=2.0,<3.0",
    "scikit-learn>=1.3,<2.0",
    "matplotlib>=3.7",
    "jupyter>=1.0",
]

[project.optional-dependencies]
finetune = ["torch>=2.0"]
regression = ["catboost>=1.2", "xgboost>=2.0"]
all = ["tabpfn-adswp[finetune,regression]"]

[tool.ruff]
line-length = 100
target-version = "py39"

[tool.ruff.lint]
select = ["E", "F", "W", "I", "B", "UP"]
ignore = ["E501"]

[tool.ruff.format]
quote-style = "double"
```

**2. Generate `requirements.txt` from pyproject:**

```bash
pip-compile pyproject.toml -o requirements.txt
```

**3. Update README install line** to: `pip install -e .[all]`.

**Acceptance criteria.**

- [ ] `pyproject.toml` exists with deps pinned to current working versions
- [ ] `requirements.txt` exists, byte-identical to a `pip-compile` output
- [ ] `pip install -e .` succeeds in a fresh venv
- [ ] `ruff check src/` reads version from pyproject
- [ ] README install line updated
- [ ] `REPLICATION_SETUP_GUIDE.md` updated

**Effort.** ~2 hours (test the install in a fresh venv, verify imports).

**Depends on.** Issue 1 (LICENSE).

---

### Issue 4 — Rewrite broken CI workflow

**Problem.** `.github/workflows/pull_request.yml` was copied from the upstream TabPFN repo and never adapted. It references:

- `./tests/` directory (does not exist)
- `pyproject.toml` (does not exist)
- `requirements.txt` (does not exist)
- `scripts/generate_dependencies.py` (does not exist)

Every PR will fail CI, no matter what the change is.

**Proposed fix.**

Replace `.github/workflows/pull_request.yml` with a minimal, working workflow:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/ruff-action@v1
        with:
          version-file: pyproject.toml
          args: "check src/ scripts/ --output-format=github"
      - uses: astral-sh/ruff-action@v1
        with:
          version-file: pyproject.toml
          args: "format --check src/ scripts/"

  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.9", "3.10", "3.11", "3.12"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - run: pip install -e .[all]
      - run: pytest tests/ -q
```

**Acceptance criteria.**

- [ ] Workflow file references only files that exist in the repo
- [ ] Lint job runs ruff and passes
- [ ] Test job runs `pytest tests/` and passes
- [ ] Tested on a sample PR — both jobs green

**Effort.** ~1 hour.

**Depends on.** Issue 3 (`pyproject.toml`), Issue 5 (`tests/`).

---

### Issue 5 — Add `tests/` directory with smoke test

**Problem.** No `tests/` directory, no `test_*.py` files, no `conftest.py`. CI calls `pytest tests/` and the directory is missing. Zero test coverage.

**Proposed fix.**

1. Create `tests/__init__.py` (empty) and `tests/test_smoke.py`:
   ```python
   """Smoke tests — fail loudly if the package is broken."""

   def test_imports():
       from src import data_loader, evaluation_metrics, model_training
       from src import baseline_config, baseline_utils, data_loader_class
       assert data_loader is not None
       assert evaluation_metrics is not None
       assert model_training is not None

   def test_baseline_config_constants():
       from src.baseline_config import RANDOM_SEED, DATA_DIR
       assert isinstance(RANDOM_SEED, int)
       assert RANDOM_SEED == 42
   ```
2. Add `conftest.py`:
   ```python
   import sys
   from pathlib import Path
   sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
   ```

**Acceptance criteria.**

- [ ] `pytest tests/` returns 2 passing tests
- [ ] `tests/conftest.py` makes `src` importable

**Effort.** ~15 minutes.

---

### Issue 6 — Fix `.gitignore` to match what the README claims

**Problem.** `.gitignore` does not match the README's "gitignore Strategy" section. README claims `outputs/archive/`, `*.pkl`, and `data/` are excluded; none are. Tracked binary artifacts:

- 9 `.pkl` files in `outputs/archive/`
- 17 `.tabpfn_fit` files in `outputs/current/models/` (different extension, slips past `*.pkl`)
- 6 `.DS_Store` files in non-top-level directories
- 2 `__pycache__/` directories in `src/` and `scripts/`

**Proposed fix.**

Append to `.gitignore`:

```gitignore
# Output artifacts
outputs/archive/
*.pkl
*.tabpfn_fit
*.joblib
*.npy
*.npz

# OS / editor junk
**/.DS_Store
**/Thumbs.db

# CatBoost
**/catboost_info/

# Python build artifacts (if not already there)
**/__pycache__/
*.pyc
*.pyo
```

Then untrack:

```bash
git rm -r --cached outputs/archive/
git rm --cached '*.pkl' '*.tabpfn_fit' '*.DS_Store' 2>/dev/null
git rm -r --cached src/__pycache__ scripts/__pycache__ 2>/dev/null
```

**Acceptance criteria.**

- [ ] `git ls-files outputs/archive/` returns nothing
- [ ] `git ls-files '*.pkl' '*.tabpfn_fit'` returns nothing
- [ ] `.gitignore` matches the README's claims
- [ ] README is updated to reflect the new rules (Section: "gitignore Strategy")

**Effort.** ~30 minutes.

---

### Issue 7 — Fix or remove empty `05_regression_finetuning.ipynb`

**Problem.** `notebooks/baseline_experiments/05_regression_finetuning.ipynb` is a 119-byte JSON stub with no cells. But `docs/reports/REPORT_REGISTRY.md` lists it as a source workbook for **4 reports**: `INSURANCE_DOMAIN_FINETUNING_METHOD_PROTOCOL`, `COMBINED_TABPFN_CLASSIFIER_REGRESSOR_ANALYSIS`, `INSURANCE_SPECIFIC_FINETUNING_EVIDENCE`, `TABPFN_FINE_TUNING_LIMIT_STUDY`, `CLASSIFIER_HOMOGENEITY_HYPOTHESIS_METHOD`. Either the reports are ungrounded or the notebook needs filling.

**Proposed fix.**

Pick one:

- **Option A (preferred):** Fill the notebook with the regressor fine-tuning experiment scaffold, using the existing scripts (`run_small_finetune_regressor_trial.py`, `run_finetuned_tabpfn_regression_benchmark.py`). Connect each cell to the outputs in `outputs/current/tables/`.
- **Option B:** Remove the notebook and update `REPORT_REGISTRY.md` to remove it as a source for the affected reports (which must then list their actual sources).

**Acceptance criteria.**

- [ ] Notebook either contains a complete experiment with visible outputs, or is deleted
- [ ] `REPORT_REGISTRY.md` is consistent with the chosen path

**Effort.** ~30 min (Option B) to several hours (Option A).

---

### Issue 8 — Rewrite README directory tree to match reality

**Problem.** `README.md`'s directory diagram is significantly out of date:

- Lists 5 baseline notebooks; repo has 8
- Claims `outputs/shap/` and `outputs/catboost_info/` exist; they don't
- Claims `legacy/adswp_project_scripts/TabPFN_ausprivauto0405.R` exists; it doesn't
- `data/processed/` exists with files but isn't mentioned
- `outputs/replication/` exists (created 14 Jul 2026) but isn't in the tree
- Only lists 2 raw datasets in `data/raw/`; actual is 5
- Only references `data_loader.py` and `evaluation_metrics.py` in src/; actual is 6 modules

**Proposed fix.**

1. Generate the tree: `tree -L 3 -I '.venv*|.venv312*|.git|__pycache__|*.pyc' --dirsfirst`
2. Manually edit the README to insert the generated tree in place of the existing one.
3. Add a "Data" subsection listing all 5 raw CSVs.
4. Add an "Outputs" subsection listing `current/`, `archive/`, `replication/`.
5. Update the "Python Modules" list to include all 6 modules.

**Acceptance criteria.**

- [ ] README tree matches `tree -L 3` output
- [ ] All file references in the README resolve to existing files
- [ ] "Last updated" date is set to today's date

**Effort.** ~1 hour.

---

### Issue 9 — Rotate `TABPFN_API_KEY` and confirm `.env` is not committed

**Problem.** A real JWT-style API key is sitting in plaintext at `.env` at the repo root. The file is correctly listed in `.gitignore`, so it is not in the git tree, but:

- The key is exposed to anyone with filesystem access
- If the gitignore rule is ever weakened, the key leaks
- Best practice: rotate the key, regenerate, and re-establish `.env` from `.env.example`

**Proposed fix.**

1. In the TabPFN API console (or wherever the key was issued), revoke the current key and generate a new one.
2. Update local `.env` with the new key.
3. Verify `.env` is still in `.gitignore` and **not** in the git tree:
   ```bash
   git ls-files | grep -E '^\.env$'  # must return nothing
   ```
4. If `.env.example` exists, ensure it has only a placeholder like `TABPFN_API_KEY=your-key-here`.
5. Add a note to the README: "Never commit `.env`. Use `.env.example` as a template."

**Acceptance criteria.**

- [ ] Old key revoked in provider console
- [ ] New key generated and stored in local `.env`
- [ ] `.env` is not in `git ls-files`
- [ ] `.env.example` exists with placeholders only
- [ ] README has a `.env` warning

**Effort.** ~5 minutes (assuming access to the key issuance console).

---

### Issue 10 — Add `CHANGELOG.md` (PR template references it)

**Problem.** `.github/PULL_REQUEST_TEMPLATE.md` line 20 asks contributors to add a `CHANGELOG.md` entry, but no such file exists. Either remove the line or create the file.

**Proposed fix.**

Create `CHANGELOG.md` at repo root with the Keep a Changelog format:

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- (TBD)

### Changed
- (TBD)

### Removed
- (TBD)
```

**Acceptance criteria.**

- [ ] `CHANGELOG.md` exists at repo root
- [ ] PR template line is now satisfiable
- [ ] First entry will be added with the next release

**Effort.** ~5 minutes.

---