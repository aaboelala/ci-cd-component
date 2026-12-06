# Go Verify (`go-verify`)

Reusable GitHub Composite Action to validate, format-check, statically analyze, test, and optionally lint and collect test coverage for Go modules.

---

## A. What Go Verify Does (Execution Flow)

When invoked by a consumer workflow, `go-verify` executes the following stages in order:

1. **Module & Input Validation**: Verifies that `working-directory` exists inside the workspace, contains a `go.mod`, all boolean flags are `"true"` or `"false"`, version inputs do not conflict, and `coverage-file` is a safe relative path without parent-directory traversal (`..`).
2. **Go Toolchain Setup**: Configures the requested Go version via `actions/setup-go`—from `go-version`, `go-version-file`, or `<working-directory>/go.mod` when neither is specified.
3. **Dependency Management & Caching**: Enables `actions/setup-go` caching keyed on `<working-directory>/go.sum` (falling back to `<working-directory>/go.mod` for modules without external dependencies). Dependencies are resolved on demand by Go commands rather than via an unconditional `go mod download`, which avoids unnecessary network calls for vendored projects or test-disabled runs.
4. **Formatting Verification** *(optional, enabled by default)*: Scans non-vendored `.go` files under `working-directory` using `gofmt -l` without modifying any files.
5. **Static Analysis** *(optional, enabled by default)*: Runs `go vet ./...` to catch suspicious constructs that still compile.
6. **Unit Testing** *(optional, enabled by default)*: Runs `go test ./...` using a safely constructed Bash argument array.
7. **Race Detection** *(optional, disabled by default)*: Adds `-race` to `go test` when `race-enabled` is `"true"`.
8. **Coverage Generation** *(optional, enabled by default)*: Adds `-coverprofile` (and `-coverpkg` when `coverage-packages` is set), prints per-function coverage via `go tool cover -func`, and exports the workspace-relative path.
9. **Linting** *(optional, disabled by default)*: Runs `golangci-lint` using `golangci/golangci-lint-action` with a pinned default version (`v2.15.0`).
10. **Outputs**: Publishes `coverage-file` to `$GITHUB_OUTPUT` (or an empty string when tests or coverage are disabled).

---

## B. Inputs

**Mandatory vs. Optional Behavior**: No inputs are strictly `required: true` in `action.yml`, because all inputs have documented defaults. However, `working-directory` **must** point to an existing directory containing `go.mod`—otherwise the action fails immediately during validation.

| Input | Type / Accepted Values | Default | Purpose & When to Change |
| :--- | :--- | :--- | :--- |
| `go-version` | String (e.g., `"1.24"`, `"1.24.2"`) | `""` | Explicit Go toolchain version. Set when you want CI to test against a specific Go version instead of reading `go.mod`. Conflicts with `go-version-file`. |
| `go-version-file` | Relative file path (e.g., `"go.mod"`, `".go-version"`) | `""` | Path to a file specifying the Go version. If both `go-version` and `go-version-file` are empty, defaults to `<working-directory>/go.mod`. |
| `working-directory` | Relative directory path | `"."` | Directory containing `go.mod`. Change this for monorepos (e.g., `"services/orders"`). |
| `run-format-check` | `"true"` \| `"false"` | `"true"` | Runs `gofmt -l` on non-vendored `.go` files. Keep `"true"` in standard CI; disable only if formatting is enforced elsewhere. |
| `run-vet` | `"true"` \| `"false"` | `"true"` | Runs `go vet ./...`. Disable only if you intentionally rely on `golangci-lint`'s `govet` analyzer and want to avoid running both. |
| `run-tests` | `"true"` \| `"false"` | `"true"` | Runs `go test ./...`. Disable if you want a lint/format-only check job. |
| `race-enabled` | `"true"` \| `"false"` | `"false"` | Enables `-race` during `go test`. Enable on PR/main CI for concurrency-heavy services (note higher CPU/memory cost and CGO requirement). |
| `test-arguments` | Space-separated flags (e.g., `"-v -short"`) | `""` | Extra arguments passed to `go test`. **Limitation**: split on whitespace (`read -r -a`); does not preserve arbitrary shell-style quoted arguments. |
| `run-linter` | `"true"` \| `"false"` | `"false"` | Runs `golangci-lint`. Enable for deeper static analysis beyond `go vet`. |
| `linter-version` | Version string (e.g., `"v2.15.0"`) | `"v2.15.0"` | Explicit `golangci-lint` version when `run-linter` is `"true"`. Override to match your repository's `.golangci.yml` version. |
| `coverage-enabled` | `"true"` \| `"false"` | `"true"` | Generates a Go coverage profile and prints `go tool cover -func`. Disable for faster test runs when coverage is not needed. |
| `coverage-file` | Relative file path (e.g., `"reports/coverage.out"`) | `"coverage.out"` | Coverage profile path relative to `working-directory`. Absolute paths and `..` traversal are rejected. |
| `coverage-packages` | Comma-separated Go package patterns (e.g., `"./..."`) | `""` | Value passed to `-coverpkg`. Leave empty for per-package coverage; set to `"./..."` when integration/end-to-end tests in one package exercise code in other packages of the module. |

---

## C. Outputs

| Output | Description |
| :--- | :--- |
| `coverage-file` | Path to the generated coverage profile **relative to the GitHub workspace root** (e.g., `services/api/reports/coverage.out`), or an **empty string** (`""`) when `run-tests` is `"false"` or `coverage-enabled` is `"false"`. |

- **Path Semantics**: Even though the `coverage-file` *input* is relative to `working-directory`, the `coverage-file` *output* is normalized relative to the repository/workspace root so downstream steps (SonarQube, artifact upload, PR comments) can reference it directly without reconstructing `working-directory`.
- **Artifact Upload**: Returning a file path **does not** automatically upload the file as a GitHub Actions artifact. Composite actions leave artifact retention, upload policies, and security-tool integration to the consumer workflow.

---

## D. Go Engineering Concepts

- **Why Go uses `go.mod` and `go.sum`**: `go.mod` declares the module path, minimum Go version, and direct/indirect dependency versions; `go.sum` stores cryptographic hashes of downloaded module contents so builds are reproducible and tamper-evident.
- **Why `gofmt` matters**: `gofmt` enforces a single canonical Go formatting style across all teams, eliminating style debates and noisy diffs. Running `gofmt -l` (without `-w`) verifies compliance without mutating workspace files during CI. `vendor/` is excluded so third-party vendored code does not break your build.
- **`go vet` vs. compiler checks vs. `golangci-lint`**: The Go compiler rejects syntax and type errors; `go vet` catches legal Go code that is likely a bug (e.g., `Printf` format mismatches, unreachable code, lock copies). `golangci-lint` orchestrates dozens of linters (including `govet`). Native `go vet` remains enabled by default because `run-linter` defaults to `"false"` and `go vet` is fast, zero-config, and tied directly to the active Go toolchain.
- **`go test ./...` and package patterns**: `./...` is a Go package pattern meaning the current directory's package and all subdirectories recursively (excluding `vendor/` and directories starting with `.` or `_`).
- **Race Detector**: `-race` instruments memory accesses at compile time to detect unsynchronized concurrent reads/writes (data races) at runtime. It requires `CGO_ENABLED=1` and a C compiler (such as `gcc` on `ubuntu-latest`), increases CPU and memory usage (typically 2–10×), and only detects races in code paths actually executed by tests.
- **Coverage profiles, `go tool cover`, and `-coverpkg`**: `go test -coverprofile` records statement execution counts. By default, Go uses `-covermode=set` (fast) when `-race` is off and automatically switches to `-covermode=atomic` when `-race` is enabled—so `go-verify` does not force `-covermode=atomic` unnecessarily. Without `-coverpkg`, each package's tests only measure coverage of that package itself; setting `coverage-packages: "./..."` measures module-wide coverage across packages. **Note**: Coverage percentage measures executed lines/statements, *not* assertion strength or test quality.

---

## E. Usage Examples

### 1. Standard Go Service (Auto-detect Go Version from `go.mod`)

```yaml
jobs:
  verify:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Verify Go service
        uses: <owner>/ci-components/.github/actions/go-verify@<version>
```

### 2. Project in a Subdirectory (Monorepo)

```yaml
      - name: Verify API service
        uses: <owner>/ci-components/.github/actions/go-verify@<version>
        with:
          working-directory: services/api
          go-version: "1.24"
```

### 3. Race Detection Enabled

```yaml
      - name: Verify with Race Detector
        uses: <owner>/ci-components/.github/actions/go-verify@<version>
        with:
          race-enabled: "true"
          test-arguments: "-v -count=1"
```

### 4. Linting Enabled (`golangci-lint`)

```yaml
      - name: Verify and lint
        uses: <owner>/ci-components/.github/actions/go-verify@<version>
        with:
          run-linter: "true"
          linter-version: "v2.15.0"
```

### 5. Module-Wide Coverage (`-coverpkg`)

```yaml
      - name: Verify with module-wide coverage
        id: go-verify
        uses: <owner>/ci-components/.github/actions/go-verify@<version>
        with:
          coverage-packages: "./..."
          coverage-file: reports/coverage.out
```

### 6. Downstream Step Uploading the Coverage Profile

```yaml
      - name: Verify Go service
        id: go-verify
        uses: <owner>/ci-components/.github/actions/go-verify@<version>
        with:
          working-directory: services/api
          coverage-file: reports/coverage.out

      - name: Upload coverage artifact
        if: ${{ steps.go-verify.outputs.coverage-file != '' }}
        uses: actions/upload-artifact@v4
        with:
          name: go-coverage
          path: ${{ steps.go-verify.outputs.coverage-file }}
```

---

## Required Permissions

```yaml
permissions:
  contents: read
```

## Failure Behavior

The action fails immediately with an actionable `::error::` message if:
- `working-directory` is empty, missing, outside the workspace, or lacks `go.mod`.
- Any boolean input is not `"true"` or `"false"`.
- Both `go-version` and `go-version-file` are supplied, or `go-version-file` is missing.
- `coverage-file` is empty, absolute, or uses `..` traversal when coverage is enabled.
- `gofmt -l`, `go vet`, `go test`, or `golangci-lint` fails.

## Security Considerations

- External actions (`actions/setup-go`, `golangci/golangci-lint-action`) are pinned to full 40-character commit SHAs.
- Inputs are passed via `env:` rather than direct `${{ inputs.* }}` interpolation inside `run:` scripts, and commands are constructed with Bash arrays (never `eval`).
- `linter-version` defaults to an explicit pinned release (`v2.15.0`) rather than `latest`.
