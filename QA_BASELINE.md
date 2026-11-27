# QA Baseline — RAG Benchmarking Fork

## Project and upstream
- Fork repository: https://github.com/yazanus94-dot/rag-benchmarking
- Upstream repository: https://github.com/aiexponent/rag-benchmarking
- Verification date: 2026-11-27

## Python version and environment
- Local Python: 3.14.7 (system) used for baseline; Python 3.11/3.12 not installed locally.
- Virtual environment: `.venv` (not deleted/recreated).
- Install command: `python -m pip install -e ".[test,lint]"` (completed successfully).

## Exact commands executed
- `python -m ruff check src tests`
- `python -m ruff format --check src tests`
- `python -m mypy src`
- `python -m pytest tests/unit/ -v`
- `python -m pytest tests/integration/ -v`
- `python -m pytest tests/e2e/ -v`
- `python -m pip install pip-audit`
- `pip-audit --desc --ignore-vuln PYSEC-2026-3447 --ignore-vuln PYSEC-2026-76 --ignore-vuln PYSEC-2026-2447 --ignore-vuln PYSEC-2026-3046`

## Results
- Ruff: All checks passed.
- Ruff format: 62 files already formatted (no errors).
- Mypy: Success, no issues in 37 source files.
- Unit tests: 57 passed, 0 failed (17 warnings).
- Integration tests: 4 passed, 0 failed (17 warnings).
- E2E tests: 3 passed, 0 failed (20 warnings).
- Total: 64 passed, 0 failed.

## Security audit
- `.env` and `.venv` are ignored by `.gitignore`.
- `.env.example` contains placeholders only.
- pip-audit with documented exclusions: No known vulnerabilities found, 2 ignored.
- Gitleaks: Not installed locally; no scan performed.

## GitHub Actions status
- Workflows present: CI, License Compatibility, Publish to PyPI (all active).
- Observed runs: 0 (no workflow runs recorded for this fork despite pushes).
- Actions permissions: enabled=true, allowed_actions=all.
- Likely cause: fork workflow execution may require manual enabling in the GitHub Actions UI; not yet verified.

## Known limitations / unresolved issues
- No local Python 3.11/3.12 interpreter; baseline executed on 3.14.
- pip-audit found diskcache vulnerability waived per upstream CI (PYSEC-2026-2447).
- Gitleaks not available locally.
- GitHub Actions has not produced any runs yet; CI not verified on GitHub.
- Deprecation warnings from FastAPI/langchain/ragas are upstream-level and not blocking.