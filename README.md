# Machine Learning Zoomcamp

Coursework and homework, one folder per module.

## Setup

Dependencies are declared in `pyproject.toml` and pinned in `uv.lock`.
One command creates `.venv` (Python 3.15) and installs everything:

```bash
uv sync
```

Then launch JupyterLab from the project root:

```bash
uv run jupyter lab
```

`uv run` re-syncs automatically, so the environment always matches `pyproject.toml`.
If you prefer an activated shell: `source .venv/bin/activate` (and `deactivate` when done).

To add a new package: `uv add scikit-learn` (updates `pyproject.toml`, `uv.lock` and `.venv`).

## Modules

| Module | Folder |
| --- | --- |
| 1 | [module1](module1/) |
| 2 | [module2](module2/) |
| 3 | [module3](module3/) |
| 4 | [module4](module4/) |
| 5 | [module5](module5/) |
| 6 | [module6](module6/) |
| 7 | [module7](module7/) |
