# UV Workflow Guide

## What is uv?
uv = venv + pip + Python version management, all in one tool.
Replaces manually creating virtual environments and using pip.

---

## One-time global install (per machine)
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
Restart your terminal after installing.

---

## Starting a new project
```bash
# 1. Go to your project folder
cd "/your/project/folder"

# 2. Initialize uv
uv init

# 3. Pin the Python version BEFORE adding packages
uv python pin 3.12

# 4. Install what you need — uv creates .venv automatically
uv add dbt-databricks     # for Databricks
uv add dbt-bigquery       # for BigQuery
```

---

## If something breaks (Python version mismatch)
Check that these two files agree:
- `.python-version` — one line, e.g. `3.12`
- `pyproject.toml` → `requires-python = "==3.12"`

Fix with:
```bash
uv python pin 3.12
rm -rf .venv
uv sync
```

---

## Files uv creates and manages

| File             | Purpose                                          |
|------------------|--------------------------------------------------|
| `pyproject.toml` | Recipe — what packages are needed (human readable) |
| `.python-version`| Which Python version to use                      |
| `uv.lock`        | Exact pinned versions (for reproducibility)      |
| `.venv/`         | The actual virtual environment (auto-created)    |

---

## Old way vs new way

| Old way | New way (uv) |
|---|---|
| `python -m venv dbt-env` | (automatic) |
| `source dbt-env/bin/activate` | (not needed) |
| `pip install dbt-databricks` | `uv add dbt-databricks` |

---

## Key rule
> Always pin your Python version with `uv python pin 3.12`
> immediately after `uv init` — before adding any packages.
