# SonarQube Scan (`sonarqube-scan`)

Reusable composite action to run static code analysis against SonarQube Server or SonarQube Cloud and enforce the real Quality Gate result.

## Purpose

Provides a consistent, secret-safe SonarQube/SonarCloud scanning step for standalone repositories and monorepo microservices, with first-class support for Go and Python coverage reports.

## Inputs

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `sonar-token` | **Yes** | — | SonarQube Server or SonarQube Cloud token (pass via `${{ secrets.SONAR_TOKEN }}`). |
| `sonar-host-url` | No | `"https://sonarcloud.io"` | SonarQube Server URL or `"https://sonarcloud.io"`. |
| `project-base-dir` | No | `"."` | Project base directory relative to the workspace root (`sonar.projectBaseDir`). |
| `sonar-args` | No | `""` | Additional SonarScanner CLI arguments (never embed tokens here). |
| `quality-gate-wait` | No | `"true"` | Wait for the Quality Gate result (`-Dsonar.qualitygate.wait=true`) and fail if it fails. |
| `quality-gate-timeout` | No | `"300"` | Quality Gate wait timeout in seconds (`-Dsonar.qualitygate.timeout`). |
| `scanner-version` | No | `"8.5.0.16571"` | SonarScanner CLI version. |

## Outputs

This action does not define custom outputs; analysis results and Quality Gate status are reported directly to SonarQube and propagated via exit code.

## Prerequisites

- **Full Git History**: Consumers must check out the repository with `fetch-depth: 0` so SonarQube can compute blame, new code periods, and PR decorations accurately:

  ```yaml
  - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    with:
      fetch-depth: 0
  ```

- If importing test coverage, run `go-verify` or `python-verify` beforehand so the coverage report exists on disk.

## Monorepo Project Keys & Language Properties

In a monorepo, **every service must have a unique `sonar.projectKey`** (either in `<service>/sonar-project.properties` or passed via `sonar-args`) so analyses do not overwrite each other.

### Go Required Properties

- `sonar.projectKey=<unique-service-key>`
- `sonar.sources=.`
- `sonar.tests=.`
- `sonar.test.inclusions=**/*_test.go`
- `sonar.go.coverage.reportPaths=<path-to-coverage.out>` (e.g., `${{ steps.go-verify.outputs.coverage-file }}`)

### Python Required Properties

- `sonar.projectKey=<unique-service-key>`
- `sonar.sources=.`
- `sonar.python.version=3.12` (match your runtime)
- `sonar.python.coverage.reportPaths=<path-to-coverage.xml>` (e.g., `${{ steps.py-verify.outputs.coverage-file }}`)

## Example Usage

### Generic Standalone Repository

```yaml
jobs:
  sonarqube:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout full history
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0

      - name: Run SonarQube Scan
        uses: <owner>/ci-components/.github/actions/sonarqube-scan@<version>
        with:
          sonar-token: ${{ secrets.SONAR_TOKEN }}
          sonar-host-url: ${{ vars.SONAR_HOST_URL }}
          sonar-args: >-
            -Dsonar.organization=my-org
            -Dsonar.projectKey=my-project
```

### Monorepo Go Service with Coverage

```yaml
jobs:
  sonar-service:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout full history
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          fetch-depth: 0

      - name: Verify Go service
        id: go-verify
        uses: <owner>/ci-components/.github/actions/go-verify@<version>
        with:
          working-directory: services/my-service

      - name: Run SonarQube Scan
        uses: <owner>/ci-components/.github/actions/sonarqube-scan@<version>
        with:
          sonar-token: ${{ secrets.SONAR_TOKEN }}
          sonar-host-url: ${{ vars.SONAR_HOST_URL }}
          project-base-dir: services/my-service
          quality-gate-wait: "true"
          quality-gate-timeout: "300"
          sonar-args: >-
            -Dsonar.projectKey=my-org-my-service
            -Dsonar.sources=.
            -Dsonar.tests=.
            -Dsonar.test.inclusions=**/*_test.go
            -Dsonar.go.coverage.reportPaths=${{ steps.go-verify.outputs.coverage-file }}
```

## Required Permissions

Minimum workflow permissions:

```yaml
permissions:
  contents: read
```

Required repository/environment secrets:

- `SONAR_TOKEN` (passed to `sonar-token`)
- `SONAR_HOST_URL` (variable or secret for self-hosted SonarQube Server; defaults to `https://sonarcloud.io`)

## Failure Behavior

- Fails during validation if `sonar-token` is empty, `sonar-host-url` is not `http(s)://...`, `project-base-dir` does not exist, or `sonar.token` / `sonar.login` is embedded in `sonar-args`.
- When `quality-gate-wait` is `"true"`, `SonarSource/sonarqube-scan-action` polls SonarQube for the real computed Quality Gate status and fails the step if the Quality Gate fails or times out.

## Security Considerations

- `SonarSource/sonarqube-scan-action` is pinned to a full 40-character commit SHA.
- `sonar-token` is passed strictly via the `SONAR_TOKEN` environment variable and never printed or embedded in CLI arguments.
