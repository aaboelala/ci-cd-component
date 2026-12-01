# CI Components (`ci-components`)

A public, general-purpose library of independent **GitHub Composite Actions** designed for Go, Python, and containerized workloads across both single-service repositories and monorepos.

## 1. Project Purpose

`ci-components` standardizes build, verification, static analysis, container publishing, and vulnerability scanning without imposing workflow triggers, branch strategies, release policies, or deployment environments. Consumer repositories control orchestration and compose only the components they need.

## 2. Component Inventory

| Component | Path | Responsibility |
| :--- | :--- | :--- |
| **Go Verify** | [`.github/actions/go-verify`](file:///home/ahmed/center-cicd/.github/actions/go-verify/README.md) | `go.mod` validation, `go.mod` or explicit Go version setup, `setup-go` caching, configurable `gofmt -l`, `go vet`, `go test` (optional `-race`), coverage, and optional `golangci-lint`. |
| **Python Verify** | [`.github/actions/python-verify`](file:///home/ahmed/center-cicd/.github/actions/python-verify/README.md) | Configurable Python setup & caching, requirements or custom `install-command`, Ruff lint & format checks, configurable test runner, and Cobertura XML coverage. |
| **Trivy Dependency Scan** | [`.github/actions/trivy-dependency-scan`](file:///home/ahmed/center-cicd/.github/actions/trivy-dependency-scan/README.md) | Pre-build Trivy filesystem scanning (`scanners: vuln`, `vuln-type: library`) with custom config/ignore files and SARIF/JSON output. |
| **SonarQube Scan** | [`.github/actions/sonarqube-scan`](file:///home/ahmed/center-cicd/.github/actions/sonarqube-scan/README.md) | SonarQube Server / SonarCloud static analysis with real Quality Gate enforcement (`sonar.qualitygate.wait=true`). |
| **Docker Buildx & Push** | [`.github/actions/docker-buildx-push`](file:///home/ahmed/center-cicd/.github/actions/docker-buildx-push/README.md) | Registry-agnostic Buildx setup, optional registry login, consumer-controlled tags, scoped GHA layer caching, configurable SBOM/provenance, and digest output. |
| **Trivy Image Scan** | [`.github/actions/trivy-image-scan`](file:///home/ahmed/center-cicd/.github/actions/trivy-image-scan/README.md) | Post-build Trivy container image scanning (OS + library CVEs) with explicit platform selection and immutable `@sha256:...` digest support. |

## 3. Architecture & Separation of Responsibility

- **The Library Owns**: Individual, self-contained Composite Actions with validated inputs, explicit outputs, pinned upstream dependencies, and safe shell execution.
- **Consumer Repositories Own**: Workflow triggers, branch and PR policies, job dependencies, secrets and permissions, image naming, release tagging strategies, deployment environments, and GitOps orchestration.
- **Zero Hardcoded Identity**: No GitHub username, organization, repository, service name, registry, or branch name is hardcoded.

## 4. Consuming Actions from Another Repository

Reference any component by release tag (or commit SHA for strict pinning):

```yaml
uses: <owner>/ci-components/.github/actions/<component>@<version>
```

### Example 1: Monorepo Go Service Verification

```yaml
- name: Verify Go Service
  uses: <owner>/ci-components/.github/actions/go-verify@v1.0.0
  with:
    working-directory: services/my-service
    race-enabled: "true"
```

### Example 2: Build with Docker Buildx and Scan the Immutable Digest (GHCR Example)

```yaml
jobs:
  build-and-scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      security-events: write
    steps:
      - name: Checkout
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Build and push image
        id: docker
        uses: <owner>/ci-components/.github/actions/docker-buildx-push@v1.0.0
        with:
          image-name: ghcr.io/${{ github.repository_owner }}/my-service
          context: services/my-service
          dockerfile: services/my-service/Dockerfile
          cache-scope: my-service
          push: ${{ github.event_name != 'pull_request' }}
          registry: ghcr.io
          registry-username: ${{ github.actor }}
          registry-token: ${{ secrets.GITHUB_TOKEN }}
          tags: |
            type=sha,prefix=sha-,format=short

      - name: Scan pushed image digest
        if: ${{ steps.docker.outputs.image-digest != '' }}
        id: image-scan
        uses: <owner>/ci-components/.github/actions/trivy-image-scan@v1.0.0
        with:
          image-ref: ${{ steps.docker.outputs.image-name }}@${{ steps.docker.outputs.image-digest }}
          platform: linux/amd64
          registry-username: ${{ github.actor }}
          registry-token: ${{ secrets.GITHUB_TOKEN }}
```

## 5. Required Permissions and Secrets

Composite actions inherit the calling job's `permissions`. Use least-privilege permissions per job:

| Component | Minimum `permissions` | Secrets / Tokens |
| :--- | :--- | :--- |
| `go-verify` | `contents: read` | None (`github.token` used automatically if `run-linter: "true"`). |
| `python-verify` | `contents: read` | None. |
| `trivy-dependency-scan` | `contents: read` (`security-events: write` if uploading SARIF) | None. |
| `sonarqube-scan` | `contents: read` | `SONAR_TOKEN` (secret), `SONAR_HOST_URL` (var/secret). |
| `docker-buildx-push` | `contents: read` (`packages: write` when pushing to GHCR) | Registry credentials when `push: "true"` (or cloud OIDC). |
| `trivy-image-scan` | `contents: read` (`packages: read` for private GHCR; `security-events: write` for SARIF upload) | Registry credentials for private images. |

## 6. Versioning Strategy

- Publish immutable Semantic Versioning tags (`v1.0.0`, `v1.1.0`, `v2.0.0`).
- Consumers requiring strict immutability should pin to an exact tag (`@v1.0.0`) or 40-character commit SHA.
- Breaking input or output changes require a major version bump.

## 7. Security Considerations

- **Full-SHA Pinning**: Every third-party action used inside `ci-components` is pinned to a 40-character commit SHA with its release version documented in an inline comment.
- **Automated Updates**: [`.github/dependabot.yml`](file:///home/ahmed/center-cicd/.github/dependabot.yml) monitors `github-actions` dependencies weekly.
- **Shell Injection Prevention**: Every `run` step explicitly sets `shell: bash`, enables `set -euo pipefail`, and passes inputs via `env:` rather than direct `${{ inputs.* }}` shell interpolation.
- **Safe Defaults**: `docker-buildx-push` defaults to `push: "false"`, does not impose `latest` or release tags, enables `sbom: "true"` and `provenance: "mode=max"`, and skips cache writes on untrusted fork pull requests.
- **Validation**: See [docs/validation.md](file:///home/ahmed/center-cicd/docs/validation.md) for details on static checks and smoke tests.
