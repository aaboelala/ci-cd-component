# Trivy Image Scan (`trivy-image-scan`)

Reusable, registry-agnostic composite action to scan a built container image for operating-system and application-library vulnerabilities using Aqua Security Trivy.

## Purpose

Scans a container image reference (preferring an immutable `@sha256:...` digest) for OS base-image CVEs and packaged application dependencies. This component is distinct from `trivy-dependency-scan`, which scans source dependency manifests before image build.

## Platform Scanning Behavior

Trivy scans **one platform per invocation** (defaulting to the runner's host architecture when `platform` is omitted). If you build a multi-architecture image (e.g., `linux/amd64,linux/arm64`), invoke `trivy-image-scan` once per architecture (for example, via a job matrix) — never assume a single scan covers all architectures in a multi-arch manifest list.

## Inputs

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `image-ref` | **Yes** | — | Container image reference to scan (prefer immutable `<image>@sha256:...`). |
| `platform` | No | `""` | Explicit target platform to scan (e.g., `"linux/amd64"`, `"linux/arm64"`). |
| `severity` | No | `"HIGH,CRITICAL"` | Comma-separated severities to report and enforce. |
| `exit-code` | No | `"1"` | Exit code when vulnerabilities matching `severity` are found (`"0"` or `"1"`). |
| `ignore-unfixed` | No | `"false"` | Ignore vulnerabilities without an available fix (`"true"` or `"false"`). |
| `trivy-version` | No | `"v0.70.0"` | Trivy CLI version to use. |
| `report-format` | No | `"sarif"` | Report format (`"sarif"`, `"json"`, or `"table"`). |
| `report-path` | No | `"trivy-image-results.sarif"` | Output file path for the generated report. |
| `cache-enabled` | No | `"true"` | Enable Trivy vulnerability DB caching (`"true"` or `"false"`). |
| `registry-username` | No | `""` | Registry username for private images. |
| `registry-token` | No | `""` | Registry token/password for private images. |

## Outputs

| Output | Description |
| :--- | :--- |
| `report-path` | Path to the generated Trivy container image vulnerability report. |

## Prerequisites

- Target container image must be reachable in the registry (or local Docker daemon).
- For private registries, supply `registry-username` and `registry-token` (or pre-authenticate the runner).

## Example Usage

### Generic Registry with Explicit Platform & Optional SARIF Upload

```yaml
jobs:
  image-scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - name: Scan image digest for linux/amd64
        id: trivy-image
        uses: <owner>/ci-components/.github/actions/trivy-image-scan@<version>
        with:
          image-ref: registry.example.com/my-org/my-service@sha256:0123456789abcdef...
          platform: linux/amd64
          severity: "HIGH,CRITICAL"
          exit-code: "1"
          report-format: sarif
          report-path: reports/my-service-image.sarif
          registry-username: ${{ vars.REGISTRY_USERNAME }}
          registry-token: ${{ secrets.REGISTRY_TOKEN }}

      - name: Upload SARIF to GitHub Security
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: ${{ steps.trivy-image.outputs.report-path }}
          category: trivy-image-my-service-amd64
```

### Example with GHCR after `docker-buildx-push`

```yaml
      - name: Scan pushed GHCR image digest
        if: ${{ steps.docker.outputs.image-digest != '' }}
        uses: <owner>/ci-components/.github/actions/trivy-image-scan@<version>
        with:
          image-ref: ${{ steps.docker.outputs.image-name }}@${{ steps.docker.outputs.image-digest }}
          platform: linux/amd64
          registry-username: ${{ github.actor }}
          registry-token: ${{ secrets.GITHUB_TOKEN }}
```

## Required Permissions

Minimum workflow permissions:

```yaml
permissions:
  contents: read
```

Add:
- `packages: read` when pulling private GHCR images.
- `security-events: write` when uploading SARIF reports to the GitHub Security tab.

## Failure Behavior

- Fails immediately if `image-ref` is empty, `platform` has an invalid format, or `report-format` is invalid.
- Emits a warning if `image-ref` does not use an immutable `@sha256:` digest.
- Fails with exit code `1` (configurable via `exit-code`) when OS or library vulnerabilities matching `severity` are found for the scanned platform.

## Security Considerations

- `aquasecurity/trivy-action` is pinned to a full 40-character commit SHA.
- Registry credentials are passed strictly via `TRIVY_USERNAME` and `TRIVY_PASSWORD` environment variables on the scan step and never echoed.
- Prefer scanning `@sha256:...` digests over mutable tags like `:latest` to prevent TOCTOU tag-mutation issues.
