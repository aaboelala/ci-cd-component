# Validation & Testing Guide

`ci-components` is a centralized library of GitHub Composite Actions, not an application repository. Validation is split into static checks, local/CI smoke tests with isolated fixtures, and documented external-service boundaries.

## 1. Automated Repository Validation (`.github/workflows/validate.yml`)

Every push to `main` and every pull request runs:

1. **Static Validation (`static-validation`)**:
   - Runs `actionlint` against `.github/workflows/*.yml`.
   - Parses every `.github/actions/*/action.yml` with PyYAML to verify required metadata (`name`, `description`, `runs.using: composite`), explicit `shell:` on every `run:` step, and full 40-character commit SHA pinning on every `uses:` reference.
2. **Component Smoke Tests (ephemeral fixtures created at runtime)**:
   - `go-verify`: Runs `gofmt -l`, `go vet`, `go test -race`, and coverage generation against an ephemeral Go module.
   - `python-verify`: Runs `ruff check`, `ruff format --check`, `pytest`, and `coverage xml` against an ephemeral Python module.
   - `trivy-dependency-scan`: Runs Trivy filesystem library scanning against an ephemeral `requirements.txt` and verifies SARIF report generation.
   - `docker-buildx-push`: Runs a Buildx build with `push: "false"` and `load: "true"` against an ephemeral `Dockerfile` and verifies `image-name` and `image-tags` outputs.

## 2. Components Requiring External Credentials or Live Registry Targets

The following integrations are **statically validated** in this repository and **not** executed against live external services during PR CI:

- **`sonarqube-scan`**: Requires a live SonarQube Server or SonarQube Cloud project and `SONAR_TOKEN`.
- **`docker-buildx-push` (`push: "true"`)**: Publishing to `ghcr.io` is intentionally disabled (`push: "false"`) during PR validation so CI never pushes test images to GHCR.
- **`trivy-image-scan`**: Scanning a remote GHCR digest (`<image>@sha256:...`) requires a previously pushed image and registry credentials when the package is private.

## 3. Running Static Validation Locally

You can validate YAML syntax, composite action contracts, and shell scripts locally using Python (`pyyaml`), `actionlint` (if installed), and `docker buildx`.
