# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.0] - 2026-12-25

### Added

- `docker.yml`: the build argument `PYTHON_314_MICRO_BASE_IMAGE`, `grootantech/micro-python-3-14:1.0.0`, next to the one for Python 3.12.

### Changed

- Updated [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `2.5.0` to `2.6.0` in every `container:` block and as `TOOLKIT_BUILD_IMAGE`. It adds Python 3.14: `python-build.yml` uses it without a download for a project whose `.python-version` or `requires-python` asks for 3.14. `python` and `python3` stay on 3.12. It also updates uv 0.14.0, Node.js 26.15.1, Java 25.0.5.1, OpenTofu 1.13.13, hadolint 2.17.0, helm-docs 1.16.1, gosec 2.31.0, Biome 2.6.12, Betterleaks 2.0.3 and AWS CLI 2.44.8.
- `secret-scanning.yml` runs Betterleaks 2. It never tries a found secret against its provider, and config files and `.betterleaksignore` need the new format.

### Fixed

- `secret-scanning.yml` reads the `.betterleaks.toml` or `.gitleaks.toml` of the project again. Since toolkit `2.1.0`, Betterleaks no longer loaded it by itself, so its exceptions had no effect.

## [2.0.0] - 2026-12-23

### Added

- `docker.yml`: `build-artifact` and `build-artifact-path` put the output of a `*-build.yml` workflow into the build context. Without them a Dockerfile that copies `dist/`, `bin/` or a jar could not be built, because the image job never received the artifact.

### Changed

- Updated the default runtime base images in `.github/workflows/docker.yml` to their latest stable releases:
  - `grootantech/micro-root` from `1.2.3` to `1.2.4`
  - `grootantech/micro-nginx` from `1.2.6` to `1.2.7`
  - `grootantech/micro-python-3-12` from `1.3.0` to `1.3.2`
  - `grootantech/micro-node-24` from `1.3.1` to `1.3.2`
  - `grootantech/micro-java-25` from `1.4.1` to `1.4.2`
- `python-lint.yml`: `linters` defaults to `["ruff","mypy"]`.

### Removed

- `python-lint.yml`: the `isort` and `pycodestyle` linters. Ruff sorts imports (`I`) and checks style (`E`, `W`), so both ran the same checks twice, and their settings could contradict each other. Naming one in the `linters` input now fails the job.

### Fixed

- `python-lint.yml`: `mypy` checks the whole project when its settings name no `files`, `packages` or `modules`. It stopped with "Missing target module, package, files, or command".
- The documentation says what the workflows do:
  - `docs/pipeline-lifecycle.md`: `python-lint.yml` and `golang-lint.yml` need no other job; which `needs: init` edges are optional; seven guards, under the names the run shows; `docker.yml` and `buildah.yml` have no lint job; a chart is repackaged on release, not promoted by digest; the candidate suffix has no `r`; what a cancelled release leaves behind.
  - `docs/docker.md`: `docker.yml` receives the output of the `*-build.yml` workflows only on request.
  - `docs/configuration.md`: `ARGOCD_SERVER` and `KOMODO_SERVER` are not read, the endpoints are inputs; when `TRIVY_HOST` is used; the default SonarQube key; the Docker Hub chart address.
  - `docs/modules/`: the Go default test command has no `-race`; there is no Node.js `install` job; the smoke test's mount path and shell; the ArgoCD and Komodo jobs; the release assets; five missing `init.yml` outputs.
  - `docs/security.md`: the promotion example passes every input it needs.
  - `docs/examples/gitops.md` deploys released versions with `dev-repository-suffix: ""`; it looked for them in the development repositories. `docs/examples/terraform.md` passes `upstream-run-id`, without which the release has no scan reports.

## [1.11.2] - 2026-12-21

### Changed

- Updated the pinned images in `.github/workflows/` to their latest stable releases:
  - [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `2.4.0` to `2.5.0` in every `container:` block and as `TOOLKIT_BUILD_IMAGE` (Trivy 0.76.2 to 0.77.0, Biome 2.6.9 to 2.6.11, helm-docs 1.14.2 to 1.15.1, Helm 4.3.2 to 4.3.3)
  - [`moby/buildkit`](https://github.com/moby/buildkit) from `v0.35.0` to `v0.35.2` (`docker.yml` BuildKit driver)
  - `grootantech/micro-root` from `1.2.0` to `1.2.3`
  - `grootantech/micro-nginx` from `1.2.1` to `1.2.6`
  - `grootantech/micro-python-3-12` from `1.2.1` to `1.3.0`
  - `grootantech/micro-node-24` from `1.2.1` to `1.3.1` (RHEL 9.8 to 9.9)
  - `grootantech/micro-java-25` from `1.3.1` to `1.4.1`
  - `sonarsource/sonar-scanner-cli` from `12.4.0.4321_8.4.0` to `12.5.0.4351_8.5.0` (`sonarqube.yml`)
- `docs/configuration.md`: the toolkit version in the pinned-images note now matches the workflows.

### Fixed

- Shellcheck 0.12 (toolkit 2.5.0) findings: `.shellcheckrc` no longer sets `severity=warning`, which is not a valid key (SC1107); the threshold is passed as `shellcheck --severity=warning` in `self-lint.yml`. `scripts/scan/trivy.sh` reads the `awk` output through process substitution instead of `awk | grep -q`, which raced under `pipefail` (SC2337). `scripts/buildah/build.sh` uses `cp -R` instead of `cp -r` (SC2336).

### Security

- Node.js image builds no longer fail the image scan on `CVE-2026-136270` (glibc) and `CVE-2026-137201` (`semver`), which `micro-node-24:1.2.1` carries and `1.3.1` fixes.

## [1.11.1] - 2026-12-07

### Changed

- Updated [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `2.3.0` to `2.4.0`

## [1.11.0] - 2026-11-30

### Changed

- Updated [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `2.2.0` to `2.3.0`

## [1.10.0] - 2026-11-30

### Changed

- Updated [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `2.1.0` to `2.2.0`

## [1.9.4] - 2026-11-19

### Fixed

- `sonarqube.yml` runs in `sonarsource/sonar-scanner-cli:12.4.0.4321_8.4.0`, pinned like the
  toolkit. It pulled `<IMAGE_REGISTRY>/<SONAR_SCANNER_IMAGE>`, which was `/` without the
  variable.

### Removed

- `vars.SONAR_SCANNER_IMAGE`.

## [1.9.3] - 2026-11-18

### Fixed

- Re-running a release no longer fails on a repository with immutable releases. `release.yml`
  · `publish` re-uploaded every asset with `--clobber`, which deletes the published asset
  first, and GitHub refuses that on an immutable release ("Cannot delete asset from an
  immutable release"), so a release that had already gone out, or one re-run after a later
  step failed, always failed. An asset already attached with the same sha256 is now left
  alone and a missing one is added; a different one still replaces the old one on a mutable
  release, and fails the job on an immutable release instead of being half-replaced.
- A hotfix release on an older line no longer takes GitHub's "Latest" badge from a higher
  release. GitHub marks every newly published release "Latest", so releasing 1.1.2 after
  1.2.1 showed 1.1.2 as the latest version; `release.yml` · `publish` now publishes a release
  that a higher published release outranks with `--latest=false`, matching the image's
  `latest` alias.
- A release no longer half-publishes. `docker.yml` · `promote` ran before `chart.yml` ·
  `promote`, and each only checked its own candidate, so a release whose chart candidate was
  missing published the image and moved `latest` before the chart was refused, and left no
  GitHub Release. `init.yml` now runs a release preflight after resolving the candidates:
  when an image or chart it would promote has no named candidate, or the candidate is not in
  its registry, the release fails there and nothing is written. A project that publishes no
  image or chart releases as before.
- The release notes describe the released image and chart, not the candidate. Both the pull
  request run and the release run upload `image-info` and `chart-info`, and `release.yml`
  downloaded the candidate run's last, so the notes showed the dev tag
  (`<repo>-dev:<tag>-<run>.<n>`) instead of the released tag, its aliases and the promoted
  chart version. This run's artifacts are now downloaded last and win.
- The release attaches the released chart package. It attached the candidate's
  `<chart>-<tag>-<run>.<n>.tgz`; `chart.yml` · `promote` now uploads `<chart>-<tag>.tgz`, which
  is the only package attached. On a re-run it hands on the bytes already published, so an
  immutable release accepts it.
- Release archives (`trivy_scan_report.tar.gz`, the test report and directory
  `additional-artifacts`) are packed deterministically, so the same reports give the same
  bytes on every run and a re-run's assets match the published ones.

## [1.9.2] - 2026-11-18

### Fixed

- A release promotes only the exact candidate its merged pull request built and scanned.
  `docker.yml`, `buildah.yml` and `chart.yml` · `promote` no longer search when
  `candidate-tag` / `candidate-version` is empty or missing: the newest `<tag>-<run>.<n>` they
  picked could be another pull request's build, scanned or not. `buildah.yml` also searched
  when the named candidate was missing, with a prefix loose enough to match unrelated tags, and
  `chart.yml` fell back to packaging the working tree, which was never scanned. A direct push,
  a pull request whose run did not succeed, or a caller that does not pass the candidate now
  fails the promotion with the production tag unchanged.
- The released image keeps the scanned digest. `crane copy` replaces `crane mutate --label`,
  which rewrote the version label and gave the release a digest no scan had seen.
- A published release is never overwritten. An image tag that already holds the candidate's
  digest, or a chart version with the same content, is a re-run and is skipped, so a release
  that failed after the image step can be re-run; any other content fails the promotion.
- `latest`, `MAJOR` and `MINOR` move only when no higher release is published in their range,
  so a hotfix on an older line no longer rolls them back.
- Several Terraform roots scanned in one run as a matrix reach the release. Every root's
  `scan.yml` uploaded an artifact of the same name, so the second root's upload was rejected,
  and every root wrote the same report and `TF_CVE.md`, so the release kept one. Each root now
  has its own artifact (`scan-config-terraform-reports-<root>`,
  `terraform-test-artifacts-<root>`), report (`terraform-<root>_trivy_scan_report.*`) and
  summary (`TF_CVE-<root>.md`, titled with the root); the release bundles every report and
  lists every summary. A single root at the repository root keeps its names.

### Changed

- Updated the build container and the public images and actions the workflows use to their
  latest releases. The `micro-root`, `nginx`, `python-3-12`, `node-24` and `java-25` base
  images are already on their latest tags (1.2.0, 1.2.1, 1.2.1, 1.2.1, 1.3.1).
  - [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from `2.0.1` to `2.1.0`
    in every `container:` and as `TOOLKIT_BUILD_IMAGE`: Node.js 26.13.0, npm 12.2.2,
    Terraform 1.17.1, OpenTofu 1.13.9, Trivy 0.76.2, uv 0.13.7, Biome 2.6.6, yq 4.54.2,
    buildx 0.38.2 and betterleaks 1.10.0.
  - [`moby/buildkit`](https://github.com/moby/buildkit) from `v0.34.1` to `v0.35.0`, the
    `docker.yml` BuildKit driver.
  - [`docker/login-action`](https://github.com/docker/login-action) from `v3` to `v4`
    (`8aa5831`), [`docker/setup-buildx-action`](https://github.com/docker/setup-buildx-action)
    from `v3` to `v4` (`f87e599`) and
    [`docker/build-push-action`](https://github.com/docker/build-push-action) from `v6` to `v7`
    (`c3c9e26`). All three move from Node.js 20, which GitHub now warns about, to Node.js 24;
    the inputs and outputs the workflows use are unchanged.
  - `actions/checkout@v7`, `actions/upload-artifact@v7`, `actions/download-artifact@v8` and
    `actions/cache@v6` already track their latest releases.

- A monorepo child scanned from its `project-path` without an `ignored-cves.yml` of its own
  uses the repository root's instead of scanning with no suppressions. Entries of that
  shared list the child does not contain are not stale there, so they no longer fail its
  scan; a child's own list, and a single project, are checked exactly as before.

### Added

- `init.yml` input `upstream-workflow`: the workflow file whose successful pull request run
  built the candidate, overriding `vars.UPSTREAM_WORKFLOW` per caller. A monorepo child with
  its own workflow file needs it to find its candidate.

## [1.9.1] - 2026-11-02

### Changed

- Updated [`docker/login-action`](https://github.com/docker/login-action) from [`v3@dbcb813` to `v3@c94ce9f`](https://github.com/docker/login-action/compare/dbcb813823bdd20940b903addbd779551569679f...c94ce9fb468520275223c153574b00df6fe4bcc9)

## [1.9.0] - 2026-11-01

### Changed

- Updated [`grootantech/toolkit`](https://github.com/grootan-devops/toolkit) from [`1.1.0` to `2.0.1`](https://github.com/grootan-devops/toolkit/compare/1.1.0...2.0.1), the build container of every job. Toolkit 2.0.0 moves Node.js from 24 to 26 and npm to 12.2, and updates Helm 4.3.1, Trivy 0.76.1, Terraform 1.17.0, OpenTofu 1.13.2, yq 4.54.1, Go 1.27.3, Maven 3.10.0, uv 0.13.5, golangci-lint 2.15.0 and Biome 2.6.3.
- Updated [`moby/buildkit`](https://github.com/moby/buildkit) from [`v0.29.0` to `v0.34.1`](https://github.com/moby/buildkit/releases/tag/v0.34.1), the BuildKit driver of `docker.yml`.
- Updated the `docker.yml` base images injected as build arguments:
  - `grootantech/micro-root` from `1.1.0` to `1.2.0`
  - `grootantech/micro-nginx` from `1.1.1` to `1.2.1`
  - `grootantech/micro-python-3-12` from `1.1.1` to `1.2.1`
  - `grootantech/micro-node-24` from `1.1.1` to `1.2.1`
  - `grootantech/micro-java-25` from `1.1.1` to `1.3.1`

## [1.7.0] - 2026-10-26

### Added

- `terraform.yml`: the Terraform checks and the module test in one workflow, replacing `terraform-lint.yml` and `terraform-test.yml`. `lint` (default `true`) runs init, validate, fmt, TFLint and the documentation check with `state-name`; `test: true` runs the module test and its teardown, from a workflow that does not cancel superseded runs.
- `docs/workflow-map.json`: the scenario workflow files each project shape needs, for audit tools to read at the release a project pins. `docs/maintainer-guide.md` says how to keep it in step with the examples.

### Changed

- The Terraform jobs no longer look for `main.tf`. Calling `terraform.yml` opts a repository in, as with every other workflow. The jobs no longer run as a one-entry matrix, so `Init (root)`, `Documentation (root)` and `Module Test (root)` report as `Init`, `Documentation` and `Module Test`, under the calling job.
- `terraform.yml`: the provider cache holds only `.terraform/providers`. Restoring it no longer replaces the checked-out `.terraform.lock.hcl` with the default branch's copy, or brings in its modules and backend settings.
- The README header no longer carries a hand-kept release number or a link to the ai-skills compatibility page: the tag is the release, and the maintainer guide states the versioning policy.
- `docs/maintainer-guide.md`: the release and versioning policy (public interface, semantic versioning, deprecations).

### Removed

- `terraform-lint.yml` and `terraform-test.yml`, replaced by `terraform.yml`, with their `discover` jobs ("Detect Terraform Root Module") and the warning for a missing `main.tf`.

### Fixed

- `terraform.yml` · `Validate`, `TFLint`: run `terraform init -backend=false` before checking, instead of relying on the provider cache that only a default-branch run saves. They failed with `Missing required provider` or `Module not installed` when that cache was missing, or had been saved before the root gained a module.
- `scan.yml`: an explicit `IMAGE_DEV_REPOSITORY_SUFFIX` containing `/` is normalised to `-` on Docker Hub, as `init.yml` already did.
- Documentation:
  - `docs/configuration.md` no longer claims the released digest is the scanned one.
  - `docs/modules/init-check.md` counts 29 outputs.
  - `docs/docker.md` no longer mentions the registry layer cache removed in 1.4.0.
  - `docs/examples/gitops.md`: the ArgoCD example passes the required `argocd-server` input. Copied as it was, the call failed at startup.

## [1.6.1] - 2026-10-23

### Changed

- Updated [`docker/build-push-action`](https://github.com/docker/build-push-action) from [`v6@53b7df9` to `v6@10e90e3`](https://github.com/docker/build-push-action/compare/53b7df96c91f9c12dcc8a07bcb9ccacbed38856a...10e90e3645eae34f1e60eeb005ba3a3d33f178e8)

## [1.6.0] - 2026-10-22

### Added

- `buildah.yml` · `test`: optional smoke test executed inside the built image, with the same `test`, `test-script`, `test-path` and `test-shell` inputs and defaults as `docker.yml`. Off by default.

### Changed

- `docs/modules/image.md` and `docs/examples/buildah.md`: document the Buildah smoke test and choosing a `test-shell` the minimal image provides.

## [1.5.0] - 2026-10-01

### Added

- `docs/docker.md`: micro base image limits, final-layer cleanup and `.dockerignore` rules.
- `docs/getting-started.md`: scenario files for the repository's shape (image-only repositories, `paths:` filters), workflow file layout and `.gitignore` entries.
- `docs/pipeline-lifecycle.md`: job responsibilities and the concurrency deadlock of a workflow that is both dispatched and called.
- `docs/security.md`: reviewing a consumer repository — secrets by value, pipeline posture and GitHub specifics.
- The per-stack project rules in the Node.js, Python, Go, Java and chart module guides.

### Changed

- `docs/docker.md`: PID 1 is always `ENTRYPOINT ["/usr/bin/dumb-init", "--"]` with the process or start script in `CMD`; `# renovate:` annotations are required only for public-registry image versions held in an `ARG`; comments are one line saying why; runtime-writable paths are chart mounts; never `ARG` a secret; the stack examples follow these rules, and the SPA example no longer copies `nginx.conf` into the image.

## [1.4.0] - 2026-09-25

### Changed

- Excluded `RELEASE_MIGRATION.md` from downloadable GitHub Release assets (`consolidate-assets.sh` and `publish.sh`); preserved in the consolidated release notes body (`CONSOLIDATED_RELEASE_CHANGELOG.md`).
- Removed remote registry `buildcache` layer pushes and pulls (`cache-from` and `cache-to`) from Docker image builds.
- Cleaned up maintainer documentation to remove orphan Python unit test references.
- Bumped container image tags across all workflows to `grootantech/toolkit:1.1.0`.
- Bumped default container base and builder images in `docker.yml` to latest stable releases (`micro-root:1.1.0`, `micro-nginx:1.1.1`, `micro-python-3-12:1.1.1`, `micro-java-25:1.1.1`, `micro-node-24:1.1.1`, `toolkit:1.1.0`).

## [1.3.0] - 2026-09-25

### Fixed

- Exclude `.venv` and `.uv` directories across Python linting jobs (`ruff`, `mypy`, `isort`, `pycodestyle`).

## [1.2.0] - 2026-09-23

### Added

- Allow the chart workflow's `mock-chart` input to name multiple space-separated consumer
  charts; update each dependency tree and run its suite separately so suites are not
  cross-run against unrelated charts.

### Changed

- Use `tests` as the default mock consumer chart directory in the chart workflow.
- Clarify that Python and Node dependency caches are not automatically handed off to the
  separate Docker image-build job, and correct the offline BuildKit examples accordingly.
- Chart workflows now use the dedicated `CHART_REGISTRY`, `CHART_REPOSITORY`,
  `CHART_REGISTRY_USERNAME` and `CHART_REGISTRY_PASSWORD` configuration. Image registry
  configuration is required only when image publishing is enabled.
- Split the README into a task index with focused module, configuration and integration guides.
- Preserve complete examples while reducing the documentation loaded for a single task.
- Describe module responsibilities and clarify source/ref selection independently of example pins.
- Keep OCI publishing mandatory while allowing separate private-dependency registry authentication.

### Fixed

- Discover Dockerfile examples under `docs/` as well as the root README during self-lint.
- Fail chart lookups and promotion on operational errors instead of treating them as absent versions.
- Use chart credentials, not image credentials, when resolving dependencies for chart scans.

## [1.1.0] - 2026-09-22

### Changed

- Updated the self-check workflows to use the local reusable workflow graph.
- Documented the stable 1.0.0 consumer pin and current self-workflow behavior.

## [1.0.0] - 2026-09-19

### Added

- Initial public release.
