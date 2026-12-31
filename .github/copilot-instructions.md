# GitHub Copilot instructions

Follow the project conventions and development instructions
defined in `AGENTS.md`.

## Development workflow

Before proposing changes:

- Inspect the existing implementation.
- Identify affected public APIs.
- Check for existing reusable functionality.
- Add or update relevant tests.
- Run the validation commands defined in `AGENTS.md`.

## Environment

- Use Python 3.13.
- Use uv for dependency and environment management.
- Use the existing virtual environment.
- Prefer `uv run --no-sync python -m <module>` for validation commands.
- Do not install packages using pip.
- Do not modify the parent workspace or other repositories unless
  explicitly requested.

## Scope

Keep changes focused on the requested task.

Do not perform unrelated refactoring, introduce unnecessary
dependencies, or change public APIs without explaining the impact.
