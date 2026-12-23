# python

```mermaid
flowchart LR
    D["dependency<br/>uv sync --frozen"] --> B["build<br/>uv build --offline"]
    D --> T["test<br/>pytest + coverage"]
    L["python-lint.yml<br/>ruff ∥ mypy"]
```

| Workflow · Job | Description |
| --- | --- |
| `python-build.yml` · `dependency` | `uv sync --frozen --no-install-project`. Caches `.uv-cache` keyed by `uv.lock`. Strictly frozen — never mutates the lockfile. |
| `python-build.yml` · `build` | `uv build --offline`. Uploads `python-dist`. Not created when `build-command` is empty — an interpreted service goes `dependency` → `test`. |
| `python-build.yml` · `test` | `pytest --junitxml --cov`, published as a GitHub Check. |
| `python-lint.yml` · `lint` | Matrix of `ruff` and `mypy`, in parallel. It installs the locked dev dependencies itself, so both tools belong in the dev group. |

## Project rules

- Install from the lockfile — `uv sync --frozen` or `pip install --require-hashes` — so CI
  cannot resolve a different tree than the one reviewed.
- A containerised service has no build job: dependencies, then tests.
- Linters (`ruff`, `mypy`) run standalone, without waiting on the dependency job.
- `mypy` checks the whole project, or what `files`, `packages` or `modules` in its settings name.
- Ruff also sorts imports and checks style: select its `I`, `E` and `W` rules in `pyproject.toml`. Its default
  selection leaves most of `E` and `W` out.

[Documentation index](../../README.md)
