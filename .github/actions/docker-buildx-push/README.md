# Docker Buildx and Push (`docker-buildx-push`)

Reusable, registry-agnostic composite action to build container images with Docker Buildx, restore and export BuildKit layer caches, attach configurable SBOM and provenance attestations, and optionally publish images to any OCI-compliant container registry.

## Purpose

Standardizes container image builds across standalone services and monorepo microservices without hardcoding any registry, repository owner, or release tagging policy.

## Inputs

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `image-name` | **Yes** | — | Full lowercase OCI image name (e.g., `"registry.example.com/org/my-service"` or `"ghcr.io/org/my-service"`). |
| `context` | No | `"."` | Docker build context directory. |
| `dockerfile` | No | `"Dockerfile"` | Path to the Dockerfile. |
| `push` | No | `"false"` | Push image to registry (`"true"` or `"false"`). Must be explicitly enabled. |
| `registry` | No | `""` | Registry host for login (e.g., `"ghcr.io"`, `"docker.io"`). Required when `registry-token` is provided. |
| `registry-username` | No | `""` | Registry username for login. Required when `registry-token` is provided. |
| `registry-token` | No | `""` | Registry token/password for login (omit if pre-authenticated via OIDC, e.g., AWS ECR or GCP Artifact Registry). |
| `platforms` | No | `"linux/amd64"` | Target Buildx platforms (e.g., `"linux/amd64,linux/arm64"`). |
| `tags` | No | `""` | Newline-separated `docker/metadata-action` tag rules. Required when `push` is `"true"`. |
| `cache-enabled` | No | `"true"` | Enable BuildKit GHA layer caching (`"true"` or `"false"`). |
| `cache-scope` | No | `""` | Unique cache scope per service (defaults to sanitized `image-name`). |
| `cache-write` | No | `""` | Override cache export (`"true"` or `"false"`). Defaults to exporting only on trusted non-fork builds. |
| `sbom` | No | `"true"` | Attach an SBOM attestation (`"true"` or `"false"`). |
| `provenance` | No | `"mode=max"` | Provenance attestation mode (`"mode=max"`, `"mode=min"`, or `"false"`). |
| `build-args` | No | `""` | Newline-separated Docker build arguments (never pass secrets here). |
| `build-secrets` | No | `""` | Newline-separated BuildKit secret mounts (e.g., `"id=netrc,src=.netrc"`). |
| `load` | No | `"false"` | Load single-platform image into local Docker daemon when `push` is `"false"`. |

## Outputs

| Output | Description |
| :--- | :--- |
| `image-name` | Normalized image name passed to the action. |
| `image-tags` | Newline-separated list of generated image tags. |
| `image-digest` | Immutable OCI image digest (`sha256:...`) produced by Buildx (populated when pushed). |

## Tagging & Publishing Policy

This action does **not** impose `latest` or any branch/release tagging strategy (`flavor: latest=false`). Consumer workflows explicitly provide `tags` rules (such as `type=sha`, `type=semver`, or `type=raw`) and decide when `push` is `"true"`.

## BuildKit Caching Strategy

- Uses `type=gha` with `scope=<cache-scope>` so multiple services in a monorepo never overwrite each other's cache.
- Separates cache reads (`cache-from`) from cache writes (`cache-to` with `mode=max`):
  - PR builds can **read** existing cache layers for fast builds.
  - Untrusted fork PRs **never** write to the cache.

## Prerequisites

- Repository checked out via `actions/checkout`.
- `context` directory and `dockerfile` must exist.
- `image-name` must be completely lowercase.

## Example Usage

### Generic OCI Registry (Build Only on PR, Push on Consumer Condition)

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Build and optionally push image
        id: docker
        uses: <owner>/ci-components/.github/actions/docker-buildx-push@<version>
        with:
          image-name: registry.example.com/my-org/my-service
          context: services/my-service
          dockerfile: services/my-service/Dockerfile
          cache-scope: my-service
          platforms: linux/amd64,linux/arm64
          push: ${{ github.event_name == 'push' }}
          registry: registry.example.com
          registry-username: ${{ vars.REGISTRY_USERNAME }}
          registry-token: ${{ secrets.REGISTRY_TOKEN }}
          tags: |
            type=sha,prefix=sha-,format=short
            type=semver,pattern={{version}}
```

### Example with GitHub Container Registry (GHCR) and Trivy Image Scan

```yaml
jobs:
  build-and-scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      security-events: write
    steps:
      - name: Checkout repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Build and push to GHCR
        id: docker
        uses: <owner>/ci-components/.github/actions/docker-buildx-push@<version>
        with:
          image-name: ghcr.io/${{ github.repository_owner }}/my-service
          context: .
          dockerfile: Dockerfile
          push: "true"
          registry: ghcr.io
          registry-username: ${{ github.actor }}
          registry-token: ${{ secrets.GITHUB_TOKEN }}
          tags: |
            type=sha,prefix=sha-,format=short

      - name: Scan pushed image digest
        if: ${{ steps.docker.outputs.image-digest != '' }}
        uses: <owner>/ci-components/.github/actions/trivy-image-scan@<version>
        with:
          image-ref: ${{ steps.docker.outputs.image-name }}@${{ steps.docker.outputs.image-digest }}
          platform: linux/amd64
          registry-username: ${{ github.actor }}
          registry-token: ${{ secrets.GITHUB_TOKEN }}
```

## Required Permissions

- **Build only (`push: "false"`)**:
  ```yaml
  permissions:
    contents: read
  ```
- **Publish to GHCR (`push: "true"`)**:
  ```yaml
  permissions:
    contents: read
    packages: write
  ```
- **External registries / OIDC**: Configure the permissions required by your registry or cloud OIDC action (e.g., `id-token: write` for AWS/GCP OIDC).

## Failure Behavior

- Fails during validation if `image-name` is uppercase or invalid, `context` or `dockerfile` is missing, `push: "true"` without `tags`, `registry-token` is set without `registry` and `registry-username`, or both `push` and `load` are `"true"`.
- Registry login is skipped when `push` is `"false"` or `registry-token` is empty.

## Security Considerations

- All four Docker actions (`setup-buildx-action`, `login-action`, `metadata-action`, `build-push-action`) are pinned to full 40-character commit SHAs.
- `push` defaults to `"false"` so pull requests never publish images unintentionally.
- SBOM and `mode=max` provenance attestations are enabled by default and remain configurable.
- Never pass secrets in `build-args`; use `build-secrets` (BuildKit secret mounts) so secrets are never baked into image layers or build history.
