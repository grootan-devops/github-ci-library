# Module catalog

Choose the module you are integrating; unrelated modules need not be loaded.

- [init-check](init-check.md) — Version and registry discovery, downstream outputs and release prerequisite guards.
- `lint.yml` — Dockerfile, YAML, chart values, changelog and migration guide linting; see
  [Pipeline lifecycle](../pipeline-lifecycle.md).
- `trivy-cache.yml` — Warms the Trivy database cache that `scan.yml` and `sbom.yml` restore.
- [nodejs](nodejs.md) — Node.js and TypeScript dependencies, npm builds, tests and linting.
- [python](python.md) — Python dependencies with uv, package builds, tests and code-quality checks.
- [golang](golang.md) — Go modules, binary builds, tests, formatting and static/security analysis.
- [java](java.md) — Java/Maven dependency preparation, builds and tests.
- [image](image.md) — Docker/BuildKit and Buildah packaging, testing, publishing, scanning and promotion.
- [chart](chart.md) — Helm validation, optional unit tests, packaging, OCI publishing, scanning and promotion.
- [terraform](terraform.md) — Terraform validation, formatting, documentation and module testing.
- [sonarqube](sonarqube.md) — Source analysis and quality gates, including available test-coverage reports.
- [secret-scanning](secret-scanning.md) — Git-history scanning with redacted credential findings.
- [license](license.md) — Dependency-license compliance checks and documented license exceptions.
- [sbom](sbom.md) — CycloneDX dependency inventories and vulnerability scanning.
- [gitops](gitops.md) — Argo CD and Komodo target validation, configuration updates and deployment.
- [release-notify](release-notify.md) — Candidate artifact collection, releases, notes and Teams notifications.

[Documentation index](../../README.md)
