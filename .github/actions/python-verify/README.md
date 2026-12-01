# Python Verify (`python-verify`)

Reusable composite action to install dependencies, run Ruff lint and format checks, execute tests, and generate a Cobertura XML coverage report for Python projects.

## Purpose

Provides a configurable Python verification workflow for standalone repositories and monorepo services without assuming `requirements.txt`, a specific framework, or a single packaging tool.

## Inputs

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `python-version` | No | `"3.12"` | Python version to install via `actions/setup-python`. |
| `working-directory` | No | `"."` | Directory containing the Python project. |
| `install-command` | No | `""` | Custom dependency installation command run in `working-directory` (e.g., `"pip install -e .[dev]"`). |
| `requirements-file` | No | `""` | Optional requirements file relative to `working-directory` (e.g., `"requirements.txt"`). |
| `dev-requirements-file` | No | `""` | Optional development/test requirements file relative to `working-directory`. |
| `cache-type` | No | `""` | Package manager cache for `actions/setup-python` (`"pip"`, `"poetry"`, `"pipenv"`, or `""` to auto-enable `"pip"` when requirements files are given). |
| `cache-dependency-path` | No | `""` | Optional path(s) to lockfiles/requirements for caching (defaults to `requirements-file` / `dev-requirements-file`). |
| `run-lint` | No | `"true"` | Run `ruff check .` (`"true"` or `"false"`). |
| `run-format-check` | No | `"true"` | Run `ruff format --check .` (`"true"` or `"false"`). |
| `run-tests` | No | `"true"` | Execute `test-command` (`"true"` or `"false"`). |
| `test-command` | No | `"pytest"` | Test command executed inside `working-directory` (e.g., `"pytest"`, `"python -m unittest"`). |
| `coverage-enabled` | No | `"true"` | Collect coverage via `coverage` and emit Cobertura XML (`"true"` or `"false"`). |
| `coverage-file` | No | `"coverage.xml"` | Coverage XML filename relative to `working-directory`. |

## Outputs

| Output | Description |
| :--- | :--- |
| `coverage-file` | Path to the generated Cobertura XML report relative to the workspace root (empty if `run-tests` or `coverage-enabled` is `"false"`). |

## Supported Installation Strategy & Limitations

- Supports both `requirements*.txt` files (`requirements-file` / `dev-requirements-file`) and arbitrary packaging workflows via `install-command` (e.g., `pip install -e .[dev]`, `poetry install`, or `uv sync`).
- **No unpinned tool installation**: This action intentionally does **not** install unpinned `latest` versions of `ruff`, `pytest`, or `coverage` behind the scenes. Declare pinned versions of enabled tools in your project's dependencies.
- No extra local virtual environment is created by the action unless your `install-command` creates one.

## Prerequisites

- Repository checked out via `actions/checkout`.
- `working-directory` exists, along with any specified `requirements-file` or `dev-requirements-file`.
- Enabled tools (`ruff`, `pytest`, `coverage`) are installed by your dependency configuration.

## Example Usage

### Generic Standalone Repository (`pyproject.toml`)

```yaml
jobs:
  verify:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Verify Python package
        uses: <owner>/ci-components/.github/actions/python-verify@<version>
        with:
          python-version: "3.12"
          install-command: "python -m pip install -e .[dev]"
          cache-type: "pip"
          cache-dependency-path: "pyproject.toml"
```

### Monorepo Service with Requirements Files

```yaml
jobs:
  verify-service:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Verify Python service
        id: py-verify
        uses: <owner>/ci-components/.github/actions/python-verify@<version>
        with:
          python-version: "3.12"
          working-directory: services/my-service
          requirements-file: requirements.txt
          dev-requirements-file: requirements-dev.txt
          test-command: "pytest"
          coverage-enabled: "true"
```

## Required Permissions

Minimum workflow permissions:

```yaml
permissions:
  contents: read
```

## Failure Behavior

The action fails with a clear error message if:

- `working-directory` or any specified requirements file does not exist.
- Boolean inputs or `cache-type` are invalid.
- Dependency installation fails.
- `ruff` is missing when `run-lint` or `run-format-check` is `"true"`, or Ruff reports lint/formatting issues.
- `coverage` is missing when `coverage-enabled` is `"true"`.
- `test-command` exits with a non-zero status.

## Security Considerations

- `actions/setup-python` is pinned to a full 40-character commit SHA.
- Tool versions are never silently pulled from unpinned `latest` PyPI releases.
- Ruff format checks run with `--check` so source files are never modified in CI.
