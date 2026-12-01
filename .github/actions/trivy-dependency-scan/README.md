# Trivy Dependency Scan (`trivy-dependency-scan`)

Reusable composite action to scan application dependency manifests and lockfiles for known library vulnerabilities using Aqua Security Trivy filesystem scanning.

## Purpose

Detects vulnerable third-party application libraries (`go.mod`/`go.sum`, `requirements.txt`, `poetry.lock`, `package-lock.json`, etc.) **before** building container images. This component is intentionally independent from `trivy-image-scan`.

## Dependency Scanning vs. Secret / Misconfiguration Scanning

- **Dependency scanning (`scanners: vuln`, `vuln-type: library`)**: Inspects language dependency manifests and lockfiles against vulnerability databases (CVEs/GHSAs) for known vulnerable library versions.
- **Secret and misconfiguration scanning (`secret`, `misconfig`)**: Inspects source files, Dockerfiles, Kubernetes manifests, and Terraform files for hardcoded credentials or insecure infrastructure configuration.

This action focuses strictly on **library vulnerability scanning** so each security check stays focused and composable.

## Inputs

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `scan-directory` | No | `"."` | Directory containing dependency manifests and lockfiles. |
| `severity` | No | `"HIGH,CRITICAL"` | Comma-separated severities to report and enforce. |
| `exit-code` | No | `"1"` | Exit code when vulnerabilities matching `severity` are found (`"0"` or `"1"`). |
| `ignore-unfixed` | No | `"false"` | Ignore vulnerabilities without an available fix (`"true"` or `"false"`). |
| `trivy-version` | No | `"v0.70.0"` | Trivy CLI version to use. |
| `trivy-config` | No | `""` | Optional path to a `trivy.yaml` configuration file. |
| `trivyignores` | No | `""` | Optional comma-separated paths to `.trivyignore` files or a single `.trivyignore.yaml` file. |
| `report-format` | No | `"sarif"` | Report format (`"sarif"`, `"json"`, or `"table"`). |
| `report-path` | No | `"trivy-dependency-results.sarif"` | Output file path for the generated report. |
| `cache-enabled` | No | `"true"` | Enable Trivy vulnerability DB caching (`"true"` or `"false"`). |

## Outputs

| Output | Description |
| :--- | :--- |
| `report-path` | Path to the generated Trivy dependency vulnerability report. |

## Prerequisites

- Repository checked out via `actions/checkout`.
- `scan-directory` exists, along with any specified `trivy-config` or `trivyignores` files.

## Example Usage

### Generic Standalone Repository

```yaml
jobs:
  dependency-scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Scan dependencies
        uses: <owner>/ci-components/.github/actions/trivy-dependency-scan@<version>
        with:
          severity: "HIGH,CRITICAL"
          exit-code: "1"
```

### Monorepo Service Scan with Custom Config & Optional SARIF Upload

```yaml
jobs:
  dependency-scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - name: Checkout repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Scan service dependencies
        id: trivy-deps
        uses: <owner>/ci-components/.github/actions/trivy-dependency-scan@<version>
        with:
          scan-directory: services/my-service
          severity: "HIGH,CRITICAL"
          exit-code: "1"
          trivy-config: services/my-service/trivy.yaml
          trivyignores: services/my-service/.trivyignore
          report-format: sarif
          report-path: reports/my-service-deps.sarif

      - name: Upload SARIF to GitHub Security
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: ${{ steps.trivy-deps.outputs.report-path }}
          category: trivy-deps-my-service
```

## Required Permissions

Minimum workflow permissions:

```yaml
permissions:
  contents: read
```

Add `security-events: write` only if your workflow uploads the generated SARIF file to GitHub Code Scanning.

## Failure Behavior

- Fails immediately during input validation if `scan-directory`, `trivy-config`, or any `trivyignores` file does not exist, or if `report-format` is invalid.
- Fails with exit code `1` (configurable via `exit-code`) when vulnerabilities matching `severity` are detected.
- `limit-severities-for-sarif: "true"` is enabled so SARIF output honors your configured `severity` threshold rather than failing on `LOW`/`MEDIUM` findings.

## Security Considerations

- `aquasecurity/trivy-action` is pinned to a full 40-character commit SHA.
- Vulnerabilities are not suppressed by default (`ignore-unfixed: "false"`, no bundled `.trivyignore`).
- Any ignore rules in consumer repositories should be explicitly justified and reviewed in `trivy-config` or `trivyignores`.
