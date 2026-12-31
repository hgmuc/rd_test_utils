# RD Test Utils

## Project overview

This is a reusable Python library used by the OSM Routing project
and other related Python projects.

## Python environment

- Python 3.13
- Package manager: uv
- Source code is located in `src/rd_test_utils/`
- Tests are located in `tests/`
- Package configuration is in `pyproject.toml`
- This repository may be part of a larger uv workspace.
- The workspace provides the shared virtual environment and lockfile.

## Setup

When working within the parent uv workspace, install all workspace
packages and optional development dependencies from the workspace root:

```powershell
uv sync --all-packages --all-extras
```

When working with this repository independently:

```powershell
uv sync --all-extras
```

Do not use `pip install` to manage project dependencies.

## Validation

Before submitting changes, run the following commands from the
repository root:

```powershell
uv run --no-sync python -m ruff check .
uv run --no-sync python -m ruff format --check .
uv run --no-sync python -m mypy src
uv run --no-sync python -m pytest -m "not integration and not localdata"
```

The `--no-sync` option prevents uv from modifying the existing
environment during validation.

If development dependencies are missing, synchronize the environment
with the appropriate extras before running validation.

## Coding conventions

- Use type annotations for public functions.
- Prefer the Python standard library where appropriate.
- Use NumPy for numerical operations.
- Keep public APIs backwards compatible.
- Do not introduce unnecessary dependencies.
- Use UTF-8 for text files.
- Prefer deterministic behaviour.
- Avoid relying on unordered set iteration.
- Use pathlib for filesystem operations.

## Dependency management

- Manage dependencies through `pyproject.toml` and uv.
- Keep runtime, development and type-checking dependencies separate.
- Do not manually edit `uv.lock`.
- Do not introduce a separate virtual environment when working
  within the parent workspace.
- Do not modify the parent workspace configuration unless explicitly
  requested.
- Do not modify dependencies in other workspace packages.

## Windows development

- Use PowerShell commands in Windows examples.
- Prefer invoking Python tools using `python -m`.
- Avoid relying on generated executable launchers.
- Do not recreate the virtual environment to resolve execution errors
  without first investigating the cause.
- Do not change Windows security settings.

## Testing

- Add or update tests for changed behaviour.
- Unit tests must not require internet access.
- Unit tests must not depend on external datasets.
- Use pytest fixtures and temporary directories.
- Mark tests requiring external data as `integration` or `localdata`.

## Restrictions

- Do not modify unrelated modules.
- Do not perform broad refactoring unless requested.
- Do not commit generated files.
- Do not change public APIs without explaining the impact.
- Do not modify other repositories in the workspace unless explicitly
  requested.
- Do not change the Python version or development tooling without
  explicit approval.
