# 2. Terraform Infrastructure / Module Registry

Terraform repositories build nothing and push nothing: no image, no chart, no language
artifact. That leaves `init.yml`, `terraform.yml`, the
`config`/`terraform` mode of `scan.yml`, `check.yml`, `release.yml`, `secret-scanning.yml`,
`sonarqube.yml` and `trivy-cache.yml`. `docker.yml`, `buildah.yml`, `chart.yml` and the
`<language>-build.yml` workflows do not apply, and neither does `sbom.yml` — there is no
built artifact to describe. The release publishes only a git tag; consumers pin it.

A Terraform repository has no `package.json`, `pyproject.toml`, `pom.xml` or `Chart.yaml`, so
it keeps its version in a `VERSION` file — which `init.yml` reads directly. Nothing else is
needed to resolve a version here.

```yaml
# .github/workflows/pr.yml
name: CI · PR Verification
run-name: >-
  ${{ github.event_name == 'pull_request'
      && format('PR #{0}: {1} -> {2} ({3})', github.event.pull_request.number, github.head_ref, github.base_ref, github.sha)
      || format('Verify · {0}', github.ref_name) }}

on:
  pull_request:
    branches: [main]
  merge_group:
    types: [checks_requested]

concurrency:
  group: "${{ github.workflow }}-${{ github.ref }}"
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  init:
    permissions:
      contents: read
      actions: read
      pull-requests: read
    uses: grootan-devops/github-ci-library/.github/workflows/init.yml@1.0.0
    secrets: inherit
    with:
      ignore-chart: "true"
      ignore-docker: "true"

  trivy-cache:
    permissions:
      contents: read
    uses: grootan-devops/github-ci-library/.github/workflows/trivy-cache.yml@1.0.0
    secrets: inherit

  check:
    needs: init
    uses: grootan-devops/github-ci-library/.github/workflows/check.yml@1.0.0
    secrets: inherit
    with:
      tag: ${{ needs.init.outputs.tag }}

  lint:
    uses: grootan-devops/github-ci-library/.github/workflows/lint.yml@1.0.0
    secrets: inherit

  terraform:
    uses: grootan-devops/github-ci-library/.github/workflows/terraform.yml@1.0.0
    secrets: inherit
    with:
      state-name: network

  terraform-scan:
    needs: trivy-cache
    permissions:
      contents: read
      checks: write
    uses: grootan-devops/github-ci-library/.github/workflows/scan.yml@1.0.0
    secrets: inherit
    with:
      scan-type: config
      config-type: terraform
      scan-path: "."

  secret-scan:
    uses: grootan-devops/github-ci-library/.github/workflows/secret-scanning.yml@1.0.0
    secrets: inherit

  sonarqube:
    needs: init
    uses: grootan-devops/github-ci-library/.github/workflows/sonarqube.yml@1.0.0
    secrets: inherit
    with:
      project-version: ${{ needs.init.outputs.tag }}
```

The module test is a **separate workflow**, not a job in `pr.yml`. It provisions real
infrastructure and destroys it in a post-failure job, so it must run with
`cancel-in-progress: false` — a PR workflow cancels superseded runs, which would kill
teardown and leave the fixtures standing. It calls the same `terraform.yml` with
`lint: false` and `test: true`, so the checks are not run twice.

```yaml
# .github/workflows/terraform-test.yml
name: CI · Terraform Module Test
run-name: >-
  ${{ github.event_name == 'pull_request'
      && format('Test PR #{0}: {1} -> {2} ({3})', github.event.pull_request.number, github.head_ref, github.base_ref, github.sha)
      || format('Test · {0}', github.ref_name) }}

on:
  pull_request:
    branches: [main]
    paths:
      - "**.tf"
      - "**.tfvars"
      - "tests/**"
      - ".github/**"
  workflow_dispatch:

concurrency:
  group: "${{ github.workflow }}-${{ github.ref }}"
  cancel-in-progress: false

permissions:
  contents: read

jobs:
  terraform-test:
    uses: grootan-devops/github-ci-library/.github/workflows/terraform.yml@1.0.0
    secrets: inherit
    with:
      lint: false
      test: true
      test-timeout: 45m
```

```yaml
# .github/workflows/release.yml
name: CD · Tag & Release
run-name: "CD · ${{ github.event_name }} · ${{ github.sha }}"

on:
  push:
    branches: [main]
    paths-ignore:
      - ".github/**"

concurrency:
  group: "${{ github.workflow }}-${{ github.ref }}"
  cancel-in-progress: false

permissions:
  contents: read

jobs:
  init:
    if: ${{ !cancelled() }}
    permissions:
      contents: read
      actions: read
      pull-requests: read
    uses: grootan-devops/github-ci-library/.github/workflows/init.yml@1.0.0
    secrets: inherit
    with:
      ignore-chart: "true"
      ignore-docker: "true"

  release:
    needs: init
    permissions:
      contents: write
      actions: read
    uses: grootan-devops/github-ci-library/.github/workflows/release.yml@1.0.0
    secrets: inherit
    with:
      tag: ${{ needs.init.outputs.tag }}
      upstream-run-id: ${{ needs.init.outputs.upstream-run-id }}
      notify: true
```

```yaml
# .github/workflows/check.yml
name: Check · Release Prerequisites
run-name: "Check · ${{ github.event_name }} · ${{ github.sha }}"

on:
  workflow_dispatch:

concurrency:
  group: "${{ github.workflow }}-${{ github.ref }}"
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  init:
    permissions:
      contents: read
      actions: read
      pull-requests: read
    uses: grootan-devops/github-ci-library/.github/workflows/init.yml@1.0.0
    secrets: inherit
    with:
      ignore-chart: "true"
      ignore-docker: "true"

  check:
    needs: init
    uses: grootan-devops/github-ci-library/.github/workflows/check.yml@1.0.0
    secrets: inherit
    with:
      tag: ${{ needs.init.outputs.tag }}
```

With no `chart-name` and no `image-tag`, `check.yml` runs the git tag, library pinning,
changelog and migration guards only — the chart and image guards switch themselves off.

```yaml
# .github/workflows/lint.yml
name: Lint · YAML, Markdown & Terraform
run-name: "Lint · ${{ github.event_name }} · ${{ github.sha }}"

on:
  workflow_dispatch:

concurrency:
  group: "${{ github.workflow }}-${{ github.ref }}"
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  lint:
    uses: grootan-devops/github-ci-library/.github/workflows/lint.yml@1.0.0
    secrets: inherit

  terraform:
    uses: grootan-devops/github-ci-library/.github/workflows/terraform.yml@1.0.0
    secrets: inherit
    with:
      state-name: network
      check-docs: true
```

```yaml
# .github/workflows/config-scan.yml
name: Scan · Terraform Configuration
run-name: "Scan · ${{ github.event_name }} · ${{ github.sha }}"

on:
  workflow_dispatch:

concurrency:
  group: "${{ github.workflow }}-${{ github.ref }}"
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  trivy-cache:
    permissions:
      contents: read
    uses: grootan-devops/github-ci-library/.github/workflows/trivy-cache.yml@1.0.0
    secrets: inherit

  terraform-scan:
    needs: trivy-cache
    permissions:
      contents: read
      checks: write
    uses: grootan-devops/github-ci-library/.github/workflows/scan.yml@1.0.0
    secrets: inherit
    with:
      scan-type: config
      config-type: terraform
      scan-path: "."
      fail-on-warnings: true
```

```yaml
# .github/workflows/secret-scan.yml
name: Scan · Secrets
run-name: "Scan · ${{ github.event_name }} · ${{ github.sha }}"

on:
  workflow_dispatch:

concurrency:
  group: "${{ github.workflow }}-${{ github.ref }}"
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  secret-scan:
    uses: grootan-devops/github-ci-library/.github/workflows/secret-scanning.yml@1.0.0
    secrets: inherit
    with:
      full-history: true
```

```yaml
# .github/workflows/sonarqube.yml
name: Quality · SonarQube
run-name: "Quality · ${{ github.event_name }} · ${{ github.sha }}"

on:
  workflow_dispatch:

concurrency:
  group: "${{ github.workflow }}-${{ github.ref }}"
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  init:
    permissions:
      contents: read
      actions: read
      pull-requests: read
    uses: grootan-devops/github-ci-library/.github/workflows/init.yml@1.0.0
    secrets: inherit
    with:
      ignore-chart: "true"
      ignore-docker: "true"

  sonarqube:
    needs: init
    uses: grootan-devops/github-ci-library/.github/workflows/sonarqube.yml@1.0.0
    secrets: inherit
    with:
      project-version: ${{ needs.init.outputs.tag }}
```

There is no publish step. The release tags the repository and consumers pin that tag:

```hcl
module "network" {
  source = "git::git@github.com:grootan-devops/terraform-modules.git//modules/network?ref=1.0.0"
}
```

## Several Terraform roots

A repository with several roots (`stacks/network`, `stacks/compute`) releases them under one
version, so it runs `terraform.yml` and the `scan.yml` config scan once per root as a
`strategy.matrix` of reusable-workflow calls in the same `pr.yml`, each with its own
`project-path` and `state-name`. From 1.9.2 every root keeps its own artifacts in the run
(`scan-config-terraform-reports-stacks-network`, `terraform-test-artifacts-stacks-network`),
and the release needs no extra job to collect them: `trivy_scan_report.tar.gz` holds each
root's `terraform-<root>_trivy_scan_report.*`, and the release notes carry one Terraform scan
summary per root, titled with the root. A repository with a single root at its top level
gets the same names, bundle and notes as before.

```yaml
  terraform:
    strategy:
      fail-fast: false
      matrix:
        include:
          - { root: stacks/network, state: network }
          - { root: stacks/compute, state: compute }
    uses: grootan-devops/github-ci-library/.github/workflows/terraform.yml@1.9.2
    secrets: inherit
    with:
      project-path: ${{ matrix.root }}
      state-name: ${{ matrix.state }}

  terraform-scan:
    needs: trivy-cache
    strategy:
      fail-fast: false
      matrix:
        root: [stacks/network, stacks/compute]
    permissions:
      contents: read
      checks: write
    uses: grootan-devops/github-ci-library/.github/workflows/scan.yml@1.9.2
    secrets: inherit
    with:
      scan-type: config
      config-type: terraform
      project-path: ${{ matrix.root }}
```

[Documentation index](../../README.md)
