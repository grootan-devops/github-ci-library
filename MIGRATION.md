# Migration Guide

This document records required consumer actions when upgrading between releases.
Breaking changes must include an entry before release.

To upgrade, apply every section after your pinned version up to the target, oldest first.
Newer sections are split into **Required** (the upgrade breaks or misbehaves without it),
**Recommended** (aligns an existing project with the current standards) and **Verify**.

## 2.1.0

Python 3.12 projects stay on 3.12. The pinned toolkit image moved to `2.6.0`.

### Required

- **Convert the project's `.betterleaks.toml` or `.gitleaks.toml`, if it has one.** The secret scan runs on Betterleaks 2, which
  refuses `allowlist`, `allowlists`, `entropy` and `secretGroup`: the scan fails with "unknown configuration fields". Write
  exceptions as `prefilter` (whole files) or `filter` (single findings), before the first table:

  ```toml
  prefilter = '''
  matchesAny(attributes["path"] ?? "", [`(^|/)testdata/`])
  '''
  filter = '''
  finding.secret == "password"
  || (finding.rule_id in ["generic-api-key"] && matchesAny(attributes["path"] ?? "", [`^docs/`]))
  '''

  [extend]
  useDefault = true
  ```

  A rule with the id of a built-in one now replaces it completely. Check the file with
  `betterleaks config check --config .betterleaks.toml` ([all changes](https://github.com/betterleaks/betterleaks/blob/v2.0.3/docs/v2_migration.md)).
- **Replace entries of `.betterleaksignore` that name a commit and a file.** Only SHA-256 fingerprints of the secret itself count;
  others are skipped with a warning, and their findings return in scans of the full history. For the findings that were
  accepted before, copy `match.fingerprint` from
  `betterleaks git . --config .betterleaks.toml --include merges --redact --output report.json`.
- **Regenerate `chart/README.md`.** The toolkit moves helm-docs from 1.15.1 to 1.16.1, whose version is in the last line of the
  file, so the chart docs check fails until then. Run the command
  that the failed check prints, with helm-docs 1.16.1.

### Recommended

- A Python 3.14 project writes `3.14` in `.python-version`, without a patch version, so `uv` uses the toolkit's Python and
  downloads none. Its image is built from `${PYTHON_314_MICRO_BASE_IMAGE}`.

### Verify

- A manual secret scan of the full history passes.
- In such a project, the dependency job of `python-build.yml` names CPython 3.14 and shows no download of Python.
- The toolkit brings uv 0.14.0, Node.js 26.15.1, Java 25.0.5.1, OpenTofu 1.13.13, hadolint 2.17.0, helm-docs 1.16.1, gosec 2.31.0, Biome 2.6.12, Betterleaks 2.0.3 and AWS CLI 2.44.8. New lint findings may appear.
- The chart docs check passes.

## 2.0.0

### Required

- **`python-lint.yml` runs only `ruff` and `mypy`.** A caller that sets the `linters` input removes `isort` and
  `pycodestyle` from it; the job fails for a linter it does not know.
- A branch protection rule that requires the `isort` or `pycodestyle` check drops it, or pull requests wait for a
  check that never reports.

### Recommended

- Let Ruff do the work of both. Its default selection leaves most of `E` and `W` out:

  ```toml
  [tool.ruff]
  line-length = 110

  [tool.ruff.lint]
  extend-select = ["E", "W", "I"]
  ```

  Take `line-length` from `max-line-length` in the `[pycodestyle]` section, or from the isort settings. Ruff's
  rules for spaces around operators and commas (`E2`) are still in preview: a formatter, `ruff format` or Black,
  covers them.
- Remove `isort` and `pycodestyle` from the dev dependency group, run `uv lock`, and delete `[tool.isort]` and the
  `[pycodestyle]` section of `setup.cfg` or `tox.ini`.
- An image that copies the output of a language build passes `build-artifact` to `docker.yml`
  ([names and paths](docs/modules/image.md#build-output-in-the-image)) and drops its own workaround, such as a second
  build in the Dockerfile.
- A deploy workflow copied from `docs/examples/gitops.md` that deploys released versions adds
  `dev-repository-suffix: ""`.
- A Terraform `release.yml` copied from `docs/examples/terraform.md` passes
  `upstream-run-id: ${{ needs.init.outputs.upstream-run-id }}` to `release.yml`, so the scan reports reach the release.
- Remove entries from `ignored-cves.yml` that the image scan reports as stale after the upgrade: the new base images carry fewer findings.

### Verify

- The Python lint run shows two jobs, `ruff` and `mypy`, and both pass.

## 1.11.2

No migration is required. The pinned images were bumped: toolkit `2.5.0`, BuildKit `v0.35.2`,
`micro-root` 1.2.3, `micro-nginx` 1.2.6, `micro-python-3-12` 1.3.0, `micro-node-24` 1.3.1,
`micro-java-25` 1.4.1 and `sonar-scanner-cli` 12.5.0.4351_8.5.0.

### Verify

- `Chart:Check:README`-style checks that compare generated docs still pass: the toolkit now ships
  helm-docs 1.15.1 (was 1.14.2). Regenerate `chart/README.md` if the checksum differs.
- Lint and scan jobs run on Biome 2.6.11 and Trivy 0.77.0; new findings may appear.
- Image builds run against the new base tags, and the image scan no longer reports
  `CVE-2026-136270` and `CVE-2026-137201`. Remove `ignored-cves.yml` entries the scan reports as stale.
- The SonarQube job still completes on `sonar-scanner-cli` 12.5.

## 1.11.1

No migration is required. Default toolkit image bumped to `2.4.0`.

## 1.11.0

No migration is required. This release only updates dependencies.

## 1.10.0

No migration is required. This release only updates dependencies.

## 1.9.4

### Required

- Remove `vars.SONAR_SCANNER_IMAGE`: it is no longer read. SonarQube runs in
  `sonarsource/sonar-scanner-cli:12.4.0.4321_8.4.0`.

## 1.9.3

No migration is required.

### Verify

- Re-running a release workflow for a version that is already published succeeds, and its
  log says each asset is already attached with the same sha256.
- A hotfix release on an older line leaves GitHub's "Latest" badge on the higher release.
- A release whose image or chart candidate is missing fails in `init` ("Release preflight"),
  with the production tags and charts unchanged, instead of in a promote job after part of
  it was published.
- The release notes' Container Image section names the released tag and its aliases, the Helm
  chart section the released chart version, and the attached chart package is
  `<chart>-<tag>.tgz`.

## 1.9.2

### Required

- **A release promotes only an exact, named candidate.** A caller of `docker.yml`,
  `buildah.yml` or `chart.yml` with `is-release: true` passes `candidate-tag` /
  `candidate-version` from `init.yml`'s `candidate-image-tag` / `candidate-chart-version`, as
  the examples do. Without it, or when the candidate is missing, the promotion fails instead of
  promoting the newest matching candidate.
- **A monorepo child with its own workflow file passes `upstream-workflow`** to `init.yml` in
  its release workflow (for example `upstream-workflow: pr-admin-ui.yml`). Before, it found no
  candidate run and promotion guessed; now it is refused.
- **A direct push to the release branch no longer publishes an image or chart.** Merge through
  a pull request whose run succeeded. A project without an image or chart still releases.
- **`chart.yml` with `publish-candidate: false` can no longer release a chart**: the working
  tree is never packaged. Publish the candidate on the pull request.

### Recommended

- Run the pull request pipeline once on this release before pinning it everywhere: the toolkit
  moves to 2.1.0 (Trivy 0.76.2, Terraform 1.17.1, OpenTofu 1.13.9, Node.js 26.13.0, Biome
  2.6.6), which can report new findings or lint warnings.
- Run several Terraform roots as a `strategy.matrix` of `terraform.yml` and `scan.yml` calls
  over `project-path`
  ([example](docs/examples/terraform.md#several-terraform-roots)), and drop any job of your own
  that copied each root's reports for the release.

### Verify

- A self-hosted runner (`vars.CI_RUNNER`) is Actions Runner v2.327.1 or later, which the
  Node.js 24 Docker actions require, as `actions/checkout@v7` already did.
- The released image's digest equals the scanned candidate's (`IMAGE_INFO.md` shows one
  digest), and its `org.opencontainers.image.version` label carries the candidate version.
- A hotfix release on an older line leaves `latest` and the higher `MAJOR` / `MINOR` tags
  where they were; the summary lists the aliases it kept.
- With several Terraform roots, the release notes carry one Terraform scan summary per root
  and `trivy_scan_report.tar.gz` holds each root's report.
- A monorepo child without its own `ignored-cves.yml` now applies the repository root's: a
  finding suppressed there no longer fails the child's scan, and the log says the root list
  was used. Give the child its own file to keep the suppressions separate.

## 1.9.1

No migration is required. This release only updates dependencies.

## 1.9.0

### Required

- **Node.js projects build and lint on Node.js 26.** `node-build.yml` and `node-lint.yml` run in
  `grootantech/toolkit:2.0.1`, which ships Node.js 26 and npm 12.2 instead of Node.js 24. A
  project whose `package.json` `engines` field, lockfile or tests require Node.js 24 must allow
  26 before taking this release. The runtime image is unchanged: `NODE_JS_24_MICRO_BASE_IMAGE`
  stays on Node.js 24.

### Recommended

- Run the pull request pipeline once on this release before pinning it everywhere: the toolkit
  also moves Terraform to 1.17, OpenTofu to 1.13, Maven to 3.10 and Trivy to 0.76, which can
  report new findings or lint warnings.

### Verify

- The pull request pipeline passes with the new pin.
- `docker.yml` passes the new base image tags as build arguments (for example
  `grootantech/micro-node-24:1.2.1`).

## 1.7.0

### Required

Only repositories that call the Terraform workflows change.

- **`terraform.yml` replaces `terraform-lint.yml` and `terraform-test.yml`.** Point the job that
  called `terraform-lint.yml` at `terraform.yml`, with the same `state-name` and `check-docs`.
  Point the module-test workflow's job at `terraform.yml` with `lint: false` and `test: true`,
  keeping its `test-timeout`, `destroy-on-failure` and `cancel-in-progress: false`. See the
  [Terraform example](docs/examples/terraform.md).
- **Terraform status checks are renamed.** Checks report under the calling job, and `Init (root)`,
  `Documentation (root)` and `Module Test (root)` become `Init`, `Documentation` and
  `Module Test`: with the example's job names, `terraform / Init` and
  `terraform-test / Module Test`. Update any branch protection rule or ruleset that requires the
  old names, or pull requests wait on a check that never reports.
- **Terraform jobs run wherever `terraform.yml` is called.** None checks for `main.tf` any more.
  Point `project-path` at the Terraform root, or stop calling it from a repository that has no
  Terraform.

### Verify

- `Validate` and `TFLint` pass on a pull request that adds a module, and in a repository whose
  default branch has never saved a Terraform provider cache.

## 1.6.1

No migration is required. This release only updates dependencies.

## 1.6.0

### Required

No migration required. `buildah.yml` gains optional `test`, `test-script`, `test-path` and
`test-shell` inputs that default to off; existing callers behave as before. A `buildah.yml`
caller that passes any of these inputs must pin `1.6.0` or later, because earlier releases reject
them as unknown inputs.

### Recommended

- Smoke-test Buildah images the same way as Docker images: set `test: true` on the `buildah.yml`
  caller and commit a `ci_image_test.sh` (or point `test-script`/`test-path` at an existing one).
- A minimal Buildah image usually has no `bash`. Set `test-shell` to an interpreter the image
  actually contains, e.g. `sh`, or the test fails before the script runs.

### Verify

- The pull request pipeline passes with the new pin.
- With `test: true`, the run summary shows the `🧪 Image smoke test` section for the Buildah
  image, run against its `image-ref-digest`.

## 1.5.0

### Required

No migration required. The reusable workflow inputs, outputs and behaviour are unchanged; this
release documents the standards the workflows already assume.

### Recommended

Align an existing project with the documented standards:

- PID 1 is `ENTRYPOINT ["/usr/bin/dumb-init", "--"]`, with the process, or a start script that
  ends in `exec`, in `CMD`.
- Base images come from the injected build-arg `ARG`s. A `# renovate:` annotation goes only on a
  public-registry image version held in an `ARG`, and no secret is passed as an `ARG`.
- Paths the application writes at runtime, and a single-page application's runtime
  configuration, are chart mounts rather than files built into the image.
- The repository keeps only the scenario files its shape needs. A workflow that can also be
  called (`workflow_call`) declares no `concurrency:` group, and release and deploy callers keep
  `cancel-in-progress: false`.

### Verify

- The pull request pipeline passes with the new pin.

## 1.4.0

No consumer workflow migration is required. Docker image builds no longer push or pull remote registry `buildcache` layers by default, and `RELEASE_MIGRATION.md` is consolidated directly into the GitHub Release body notes rather than published as a standalone downloadable asset. Container base and builder images have been upgraded to their latest stable releases (`micro-root:1.1.0`, `micro-nginx:1.1.1`, `micro-python-3-12:1.1.1`, `micro-java-25:1.1.1`, `micro-node-24:1.1.1`, `toolkit:1.1.0`).

## 1.3.0

No migration is required. The reusable workflow inputs remain backward-compatible.

## 1.2.0

The documentation restructuring requires no consumer configuration changes. Start at the
README index and follow its task-specific links; update bookmarks to moved sections.

The chart workflow's default mock consumer chart directory is now `tests` instead of
`test`. Rename the fixture directory to `tests/`, or keep the old location temporarily by
setting `mock-chart: test`. Mock chart suites are selected from each chart's own
`tests/*_test.yaml` files.

The Dockerfile guide now clarifies a cache limitation in the GitHub workflows: Python and Node
dependency caches are not automatically transferred from their language workflow jobs into the
separate `docker.yml` image-build job. Consumers whose Dockerfiles perform offline Python or
Node installs must explicitly provide the matching cache directory in the Docker build context;
the image workflow's registry-backed BuildKit cache is not a substitute. The examples use
read-write bind mounts because package managers may update cache metadata. This documentation
correction does not change workflow behavior; verify the cache handoff before relying on these
offline-install examples.

Publishing remains OCI-only and requires the chart registry, repository and credential pair.
Optional `CHART_DEPENDENCY_REGISTRY` and its username/password pair authenticate private
dependencies on a different host. Chart scans no longer use image credentials for dependencies.
If a standalone chart scan previously relied on image credentials, configure the chart
credential pair or the separate dependency-registry pair instead.
Registry errors now stop collision checks and promotion; only confirmed missing candidates
permit the existing warned working-tree fallback.

## 1.1.0

No migration is required. Consumers should pin reusable workflow references to
the stable `1.0.0` tag.

## 1.0.0

No migration is required for the initial release.
