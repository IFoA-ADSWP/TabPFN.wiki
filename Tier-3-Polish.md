# Tier 3 — Production Polish

These 11 issues are required for a true open-source release (citation, containers, parameterization, coverage, smoke tests). Estimated total effort: **~10 hours**. Work these last.

[← Back to Maintenance-Backlog](Maintenance-Backlog) | [← Home](Home)

---


### Issue 26 — Add `CITATION.cff` and citation block to README

**Problem.** No way to cite this work. `docs/REPLICATION_SETUP_GUIDE.md` has a BibTeX entry but the main README does not.

**Proposed fix.**

1. Create `CITATION.cff` at repo root (GitHub auto-renders this on the repo page):
   ```yaml
   cff-version: 1.2.0
   message: "If you use this work, please cite it as below."
   title: "TabPFN for Insurance / Actuarial Use Cases (ADSWP)"
   authors:
     - family-names: Hawes
       given-names: Scott
   type: software
   ```
2. Add a `## Citation` section to the README with the BibTeX entry.

**Acceptance criteria.**

- [ ] `CITATION.cff` exists and is valid (verified at https://citation-file-format.github.io/cff-initializer-javascript/)
- [ ] README has a `## Citation` block

**Effort.** ~1 hour.

---

### Issue 27 — Add `.python-version` and a minimal `Dockerfile`

**Problem.** No Python version pin, no containerized reproducibility. A new contributor's `python --version` may differ from a year-old commit, silently.

**Proposed fix.**

1. Create `.python-version`:
   ```
   3.11.9
   ```
2. Create `Dockerfile`:
   ```dockerfile
   FROM python:3.11.9-slim
   WORKDIR /app
   COPY pyproject.toml .
   COPY src/ src/
   COPY scripts/ scripts/
   COPY notebooks/ notebooks/
   COPY data/ data/
   RUN pip install --no-cache-dir -e .
   CMD ["jupyter", "notebook", "--ip=0.0.0.0", "--port=8888", "--no-browser"]
   ```
3. Add a "Docker" section to the README.

**Acceptance criteria.**

- [ ] `.python-version` exists
- [ ] `Dockerfile` builds (`docker build -t tabpfn-adswp .`)
- [ ] README documents the Docker usage

**Effort.** ~2 hours.

---

### Issue 28 — Add `Makefile` for one-button reproduction

**Problem.** No `Makefile`, no `tox.ini`, no `noxfile.py`. Reproduction is ad-hoc.

**Proposed fix.**

Create `Makefile`:

```makefile
.PHONY: install test lint format reproduce-paper clean

install:
	pip install -e .[all]

test:
	pytest tests/ -v

lint:
	ruff check src/ scripts/
	ruff format --check src/ scripts/

format:
	ruff format src/ scripts/

reproduce-paper:
	jupyter execute notebooks/adswp_project/REPLICATION_There_Is_Life_in_the_Old_GLM_Yet.ipynb

clean:
	rm -rf .pytest_cache/ htmlcov/ .coverage
```

**Acceptance criteria.**

- [ ] `Makefile` exists with `install / test / lint / format / reproduce-paper / clean` targets
- [ ] Each target runs the documented command
- [ ] README documents `make install`, `make test`, `make reproduce-paper`

**Effort.** ~1 hour.

---

### Issue 29 — Add `pytest-cov` and coverage reporting

**Problem.** No coverage tooling. Once Issue 5 (smoke test) is in, we want a baseline and a way to track growth.

**Proposed fix.**

1. Add `pytest-cov` to `[project.optional-dependencies]` in `pyproject.toml`.
2. Add `[tool.coverage.run]` and `[tool.coverage.report]` to `pyproject.toml`.
3. Update the test job in CI to run `pytest tests/ --cov=src --cov-report=term-missing`.

**Acceptance criteria.**

- [ ] `pytest tests/ --cov=src` shows a coverage report
- [ ] CI uploads the report (or prints it)

**Effort.** ~1 hour.

---

### Issue 30 — Parameterize the REPLICATION notebook (papermill)

**Problem.** All notebooks have hardcoded paths and parameters. The REPLICATION notebook has 36 cells, no `parameters` tag.

**Proposed fix.**

1. Identify the hardcoded values in the REPLICATION notebook: dataset path, target column, seed, train/test split, device.
2. Convert the first cell into a `parameters` cell using the papermill convention (`# parameters` comment).
3. Add `papermill` to `pyproject.toml` optional dependencies.

**Acceptance criteria.**

- [ ] The REPLICATION notebook can be executed via `papermill execute REPLICATION_There_Is_Life_in_the_Old_GLM_Yet.ipynb output.ipynb -p seed 45 -p device cpu`

**Effort.** ~2 hours.

---

### Issue 31 — Add notebook smoke test (headless run)

**Problem.** 14 notebooks, zero automated smoke test. A typo in cell 1 breaks everything and nobody knows until a human opens it.

**Proposed fix.**

1. Add `nbval` or `pytest-notebook` to dev dependencies.
2. Write `tests/test_notebooks.py` that runs each notebook against a 100-row fixture and asserts successful execution.
3. Add this to the CI test job.

**Acceptance criteria.**

- [ ] `pytest tests/test_notebooks.py` runs all 14 notebooks and passes
- [ ] CI runs the smoke test on every PR

**Effort.** ~2 hours.

---

### Issue 32 — Enable Dependabot auto-merge for patch updates

**Problem.** `.github/dependabot.yml` is configured but not configured to auto-merge. Minor/patch PRs sit unmerged.

**Proposed fix.**

In `.github/dependabot.yml`, add:

```yaml
version: 2
updates:
  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5
    # Allow auto-merge
    labels:
      - "dependencies"
```

And enable auto-merge in the repo's Settings → General → Pull Requests → "Allow auto-merge".

**Acceptance criteria.**

- [ ] Dependabot PRs are auto-mergeable for patch updates
- [ ] `SECURITY.md` documents the policy

**Effort.** ~1 hour.

---

### Issue 33 — Move import-time I/O under `if __name__ == "__main__":`

**Problem.** `scripts/analyze_round3_results.py` calls `pd.read_csv(...)` at module top level. Importing the file triggers I/O. Surprising and untestable.

**Proposed fix.**

Wrap the top-level call in:

```python
if __name__ == "__main__":
    df = pd.read_csv(...)
    ...
```

**Acceptance criteria.**

- [ ] `import analyze_round3_results` no longer triggers I/O
- [ ] Running the script directly still produces the same output

**Effort.** ~10 minutes.

---

### Issue 34 — Move admin docs to `docs/admin/`

**Problem.** `docs/funding_request.md`, `docs/procurement_request_A100-80.md`, `docs/provisioning_gpu.md` are institutional admin docs mixed with technical docs.

**Proposed fix.**

```bash
mkdir -p docs/admin
git mv docs/funding_request.md docs/admin/
git mv docs/procurement_request_A100-80.md docs/admin/
git mv docs/provisioning_gpu.md docs/admin/
```

Update `docs/README.md` (Issue 12) to mention `admin/`.

**Acceptance criteria.**

- [ ] Three files moved to `docs/admin/`
- [ ] `docs/README.md` updated

**Effort.** ~10 minutes.

---

### Issue 35 — Delete superseded `TabPFN_Classifier_on_eudirectlapse_v1_0.ipynb`

**Problem.** `notebooks/adswp_project/TabPFN_Classifier_on_eudirectlapse_v1_0.ipynb` is a v1 of `01_TabPFN_classifier_eudirectlapse.ipynb`. Confusing versioning.

**Proposed fix.**

```bash
git rm notebooks/adswp_project/TabPFN_Classifier_on_eudirectlapse_v1_0.ipynb
```

**Acceptance criteria.**

- [ ] File is deleted
- [ ] No references to it elsewhere

**Effort.** ~5 minutes.

---

### Issue 36 — Gitignore `catboost_info/`

**Problem.** `notebooks/baseline_experiments/catboost_info/` is auto-generated CatBoost training metadata, committed to git. Bloat.

**Proposed fix.**

```bash
echo "**/catboost_info/" >> .gitignore
git rm -r --cached notebooks/baseline_experiments/catboost_info/
```

**Acceptance criteria.**

- [ ] `.gitignore` contains `**/catboost_info/`
- [ ] `git ls-files | grep catboost_info` returns nothing

**Effort.** ~10 minutes.