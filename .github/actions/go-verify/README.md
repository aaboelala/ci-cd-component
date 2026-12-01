# Go Verify (`go-verify`)

Reusable composite action to validate, format-check, vet, test, and optionally lint and collect test coverage for any Go module.

## Purpose

Provides a configurable Go verification step for standalone repositories and monorepo services without assuming `go.mod` lives at the repository root or hardcoding a Go toolchain version.

## Inputs

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `go-version` | No | `""` | Explicit Go version (e.g., `"1.24"`). If both `go-version` and `go-version-file` are empty, defaults to `<working-directory>/go.mod`. |
| `go-version-file` | No | `""` | Path to `go.mod` or `.go-version` file to read the Go version from. |
| `working-directory` | No | `"."` | Directory containing `go.mod` (relative to the repository root). |
| `run-format-check` | No | `"true"` | Verify formatting with `gofmt -l .` without modifying files (`"true"` or `"false"`). |
| `run-vet` | No | `"true"` | Run `go vet ./...` (`"true"` or `"false"`). |
| `run-tests` | No | `"true"` | Run `go test ./...` (`"true"` or `"false"`). |
| `race-enabled` | No | `"false"` | Enable `-race` during `go test` (`"true"` or `"false"`). |
| `test-arguments` | No | `""` | Additional space-separated flags passed to `go test` (e.g., `"-v -short"`). |
| `run-linter` | No | `"false"` | Run `golangci-lint` via `golangci/golangci-lint-action` (`"true"` or `"false"`). |
| `linter-version` | No | `"latest"` | `golangci-lint` version when `run-linter` is `"true"` (e.g., `"v2.1.6"`). |
| `coverage-enabled` | No | `"true"` | Generate a Go coverage profile (`"true"` or `"false"`). |
| `coverage-file` | No | `"coverage.out"` | Coverage output filename relative to `working-directory`. |

## Outputs

| Output | Description |
| :--- | :--- |
| `coverage-file` | Path to the generated coverage profile relative to the workspace root (empty if `run-tests` or `coverage-enabled` is `"false"`). |

## Prerequisites

- The repository must be checked out (e.g., `actions/checkout`) before calling this action.
- `working-directory` must exist and contain a valid `go.mod`.
- If `run-linter` is `"true"`, provide a `golangci-lint` configuration if needed in your repository.

## Example Usage

### Generic Standalone Repository (Auto-detect Go Version from `go.mod`)

```yaml
jobs:
  verify:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Verify Go module
        uses: <owner>/ci-components/.github/actions/go-verify@<version>
        with:
          race-enabled: "true"
```

### Monorepo Service with Explicit Go Version & Linter

```yaml
jobs:
  verify-service:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Verify Go service
        id: go-verify
        uses: <owner>/ci-components/.github/actions/go-verify@<version>
        with:
          go-version: "1.24"
          working-directory: services/my-service
          race-enabled: "true"
          run-linter: "true"
          linter-version: "v2.1.6"
```

## Required Permissions

Minimum workflow permissions:

```yaml
permissions:
  contents: read
```

## Failure Behavior

The action fails immediately with an explicit error message if:

- `working-directory` does not exist or does not contain `go.mod`.
- Both `go-version` and `go-version-file` are provided simultaneously, or `go-version-file` does not exist.
- Boolean inputs are not `"true"` or `"false"`.
- `go mod download`, `gofmt -l .`, `go vet ./...`, `go test ./...`, or `golangci-lint` fails.

## Security Considerations

- All external actions (`actions/setup-go`, `golangci/golangci-lint-action`) are pinned to full 40-character commit SHAs.
- Inputs are passed through environment variables rather than interpolated directly into shell commands.
- Formatting checks use `gofmt -l` without `-w` so CI never mutates repository files.
