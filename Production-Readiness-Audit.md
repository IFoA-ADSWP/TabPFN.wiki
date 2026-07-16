# Production-Readiness Audit

> **Audit date:** 2026-07-15
> **Auditor:** Repository health review (structure / docs / code / reproducibility)

---

## Executive Summary

The repo has **good structural bones** (`src/`, `notebooks/`, `scripts/`, `outputs/`, `docs/`, `data/`) but is currently in a **broken intermediate state**: the README, CI workflow, and PR template all reference files that don't exist, a virtual environment is committed to git, the `.gitignore` doesn't match what the README claims, and there are zero tests. A new contributor would be confused within 5 minutes.

**Headline issues (block any new contributor from day 1):**
1. CI workflow references `pyproject.toml`, `requirements.txt`, `tests/`, and `scripts/generate_dependencies.py` — **none exist**
2. `.venv/` (628 files) is committed to git
3. README instructs `pip install -r requirements.txt` — no such file
4. No `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`
5. `.env` with real API key sits on disk (gitignored, but plaintext)

See the full [Maintenance Backlog](Maintenance-Backlog) for the 36 prioritized tasks.

---

## Section 1 — Repository Structure

### Top-level layout

```
TabPFN-work-scott/
├── .DS_Store                       # Mac junk (in some dirs)
├── .env / .env.example             # local secrets (one-line .env has a real JWT)
├── .github/                        # workflows + agents + skills + templates
├── .gitignore
├── .pre-commit-config.yaml
├── .venv/                          # 628 files COMMITTED to git (critical bug)
├── .venv312/                       # also present, not ignored by name
├── .vscode/
├── data/                           # raw + processed
├── docs/                           # reports/, analyses/, status/, papers/
├── legacy/                         # old R scripts
├── notebooks/                      # adswp_project/ + baseline_experiments/
├── outputs/                        # archive/ + current/ + replication/
├── scripts/                        # 16 .py + 3 .sh run scripts
├── src/                            # 8 .py modules
└── 11 top-level *.md files         # mostly process/audit artifacts
```

### Strengths
- Clear, conventional layout: `src/` for library code, `scripts/` for CLI entry points, `notebooks/` for exploration, `data/` for inputs, `outputs/` for results, `docs/` for prose, `legacy/` for deprecated work.
- Source/notebooks/outputs/data are well separated.
- `src/baseline_config.py` centralizes paths/seeds/metrics — good.
- Notebooks are organized by project (`adswp_project/` and `baseline_experiments/`) with numbered prefixes.

### Issues
- `data/processed/` is misused — it contains output-style artifacts (CSVs and PNGs from `multi_dataset_benchmark`) that should live in `outputs/`.
- `outputs/archive/` and `outputs/current/models/` contain large binary artifacts (`.pkl`, `.tabpfn_fit`) that are tracked in git despite the README claiming they should be ignored.
- 11 `.md` files sit at the repo root. Only `README.md` belongs there; the other 10 are process/audit artifacts and belong in `docs/status/`.
- `src/__init__.py` is empty (0 bytes) — the package is not actually initialized.
- `notebooks/baseline_experiments/05_regression_finetuning.ipynb` is a 119-byte placeholder/stub.
- `notebooks/adswp_project/TabPFN_Classifier_on_eudirectlapse_v1_0.ipynb` is a v1 superseded by `01_TabPFN_classifier_eudirectlapse.ipynb` — should be deleted.
- `__pycache__/` directories are committed under `src/` and `scripts/`.
- 6 `.DS_Store` files committed in non-top-level directories.
- Two duplicated uncommitted files with ` 2` suffix in `.github/agents/` and `.github/skills/`.

---

## Section 2 — Top-level Config / Metadata Files

| File | Present? | Status |
|------|----------|--------|
| `README.md` | ✅ Yes | Present, 228 lines. Covers structure, getting started, output layout, naming conventions, contributing, cleanup. **Stale**: references `pip install -r requirements.txt` (no requirements.txt exists), references files like `docs/reports/ARTICLE_REVISED_COMPLETE.md`, `FINETUNING_SUMMARY.md`, `UNIFIED_PAPER_FINAL.md` that don't exist, references `outputs/shap/` that doesn't exist, and notebook names in the "Directory Structure" tree don't match actual filenames. |
| `LICENSE` | ❌ Missing | No LICENSE, LICENSE.md, or LICENSE.txt at any level. Repository cannot legally be reused. |
| `CONTRIBUTING.md` | ❌ Missing | No contribution guide. |
| `CODE_OF_CONDUCT.md` | ❌ Missing | No community standards. |
| `CHANGELOG.md` | ❌ Missing | The PR template references CHANGELOG.md but no such file exists. |
| `CITATION.cff` | ❌ Missing | No `CITATION.cff`, no `AUTHORS.md`, no `Codemeta.json`. |
| `SECURITY.md` | ❌ Missing | No security disclosure policy. |
| `.gitignore` | ✅ Yes | 166 lines, comprehensive coverage of Python defaults. **Gaps**: `.venv312/` is not listed, `outputs/*.pkl` and `outputs/*.tabpfn_fit` are not excluded, no `*.csv` exclusion in outputs. |
| `pyproject.toml` / `setup.py` / `setup.cfg` | ❌ Missing | **Critical** — no Python packaging metadata. |
| `requirements.txt` | ❌ Missing | **Critical** — README instructs `pip install -r requirements.txt` (line 80), but no such file exists. |
| `NOTICE` / `AUTHORS` | ❌ Missing | No attribution file. |

---

## Section 3 — Environment Management

| Mechanism | Present? | Status |
|-----------|----------|--------|
| Virtual env / conda env (`environment.yml`, `Pipfile`, `poetry.lock`) | ❌ Missing | No declared environment. |
| `.python-version` (pyenv) | ❌ Missing | No Python version pin. |
| `Dockerfile` / `docker-compose.yml` | ❌ Missing | No containerized reproducibility. |
| `.env.example` | ✅ Yes | One line documenting `TABPFN_API_KEY`. **Issue**: a real `.env` with a live JWT is sitting on disk. |
| `requirements*.txt`, `pyproject.toml` | ❌ Missing | No lockfile, no pinned deps. |

---

## Section 4 — CI/CD

| Item | Status |
|------|--------|
| `.github/workflows/` | ✅ Exists |
| Workflows present | `pull_request.yml` only (one workflow) |
| `.github/dependabot.yml` | ✅ Present |
| `.github/ISSUE_TEMPLATE/` | ✅ Three templates |
| `.github/PULL_REQUEST_TEMPLATE.md` | ✅ Present |

### The single workflow is broken

`pull_request.yml` references:
- `./tests/` (doesn't exist)
- `pyproject.toml` (doesn't exist)
- `requirements.txt` (doesn't exist)
- `scripts/generate_dependencies.py` (doesn't exist)

**Net effect: PRs will fail CI on every check, no matter what.**

The `.pre-commit-config.yaml` is also configured to run Ruff against `./src` and `tests/` and references `pyproject.toml` for the Ruff version pin. Same breakage.

---

## Section 5 — Tests

| Check | Result |
|-------|--------|
| `tests/` directory | ❌ Missing |
| `test_*.py` files | 0 found |
| `*_test.py` files | 0 found |
| `conftest.py` | 0 found |
| `pytest.ini` / `tox.ini` | 0 found |
| Notebook-based smoke tests | ❌ None |

**Verdict:** there are **no automated tests** of any kind.

---

## Section 6 — Quick Stats (excluding `.venv`, `.venv312`, `.git`)

| Metric | Count |
|--------|-------|
| Total files | 190 |
| Python files (`.py`) | 23 (8 in `src/`, 15 in `scripts/`) |
| Jupyter notebooks (`.ipynb`) | 14 |
| Markdown docs (`.md`) | 52 |
| CSV files | 32 (24 in `outputs/`, 5 in `data/raw/`, 3 in `data/processed/`) |
| Top-level `.md` files | 11 (only `README.md` belongs there) |
| Tracked `.pkl` files | 9 in `outputs/archive/` |
| Tracked `.tabpfn_fit` files | 17 in `outputs/current/models/` |
| Tracked `.venv/` files | **628** |
| Committed `__pycache__/` dirs | 2 (`src/`, `scripts/`) |
| `.DS_Store` files | 6 |

---

## Section 7 — Tier 1 / Tier 2 / Tier 3 Issue Totals

| Tier | Issues | Effort |
|------|--------|--------|
| **T1 — Day-1 Blockers** | 10 | ~6 h |
| **T2 — Onboarding Friction** | 15 | ~10 h |
| **T3 — Production Polish** | 11 | ~10 h |
| **Total** | **36** | **~26 h** |

See the [Maintenance Backlog](Maintenance-Backlog) for the full list, or browse per tier:
- [Tier-1-Critical](Tier-1-Critical)
- [Tier-2-Important](Tier-2-Important)
- [Tier-3-Polish](Tier-3-Polish)

---

## Section 8 — Recommended Remediation Priority

| Priority | Action |
|----------|--------|
| **P0** | Add `LICENSE` |
| **P0** | Add `requirements.txt` (or `pyproject.toml`) |
| **P0** | Untrack `.venv/`: `git rm -r --cached .venv/` |
| **P0** | Rotate `TABPFN_API_KEY` and confirm `.env` is ignored |
| **P1** | Create minimal `tests/` directory and remove broken CI jobs or rewrite them |
| **P1** | Untrack `.pkl` and `.tabpfn_fit` files; add to `.gitignore` |
| **P1** | Add `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md` |
| **P1** | Move 10 root-level process `.md` files into `docs/status/` |
| **P2** | Move `data/processed/*.csv` and `data/processed/*.png` into `outputs/` |
| **P2** | Initialize `src/__init__.py` (version + `__all__`) |
| **P2** | Delete or replace `05_regression_finetuning.ipynb` stub |
| **P2** | Add `CHANGELOG.md` (PR template already references it) |
| **P3** | Add `CITATION.cff` |
| **P3** | Add `.python-version` and a Dockerfile |
| **P3** | Fix README stale references |
