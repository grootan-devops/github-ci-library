# Pipeline lifecycle

## Concurrency & cancellation

GitLab pins `interruptible: false` on the release jobs (`release/.gitlab-ci.yml:7`) and on
both deploy jobs (`deploy/gitops/.argocd.gitlab-ci.yml:148`,
`deploy/gitops/.komodo.gitlab-ci.yml:78`), so the project-level
`auto_cancel.on_new_commit: conservative` can never cancel a promotion or a deploy that is
already running.

**A reusable workflow cannot declare `concurrency:`** — the key is only valid on the
calling workflow. The guarantee therefore does not survive the port on its own; it is the
caller's to reinstate.

Every workflow that starts itself declares a group; a workflow that can also be called
declares none. Inside a called workflow `github.workflow` is the caller's name, so a
dual-purpose workflow (`workflow_dispatch` and `workflow_call`) evaluates to the caller's own
group, queues behind it, and GitHub cancels the run with "a deadlock was detected for
concurrency group". The caller's group already covers the whole run.

| Calling scenario | `group:` | `cancel-in-progress:` |
| --- | --- | :--: |
| Pull request verification | `${{ github.workflow }}-${{ github.ref }}` | `true` |
| Production release (`release.yml`) | `release-${{ github.ref }}` | **`false`** |
| GitOps deploy (`deploy-*-gitops.yml`) | `deploy-${{ inputs.environment }}` | **`false`** |

A release caller that carries `workflow_dispatch` should also refuse a ref that is not the
default branch. GitLab forbids a manual release outright (`.release-rules` sends `web` and
`api` pipelines to `when: never`); a GitHub dispatch is looser still, because it can target
any ref, so without that guard a release can be cut from a feature branch.

> [!WARNING]
> Leave a release or deploy caller at `cancel-in-progress: true` and the next push or
> dispatch cancels the run already in flight. A release cancelled between `publish` and
> `notify` leaves the GitHub Release published but the Teams card never sent; one cancelled
> between two promotions leaves the image released and the chart not. A re-run completes
> both. A deploy cancelled between the GitOps commit and the Komodo or ArgoCD sync leaves the
> cluster on the old image while the GitOps repository claims the new one. Cancelling PR
> verification costs a rebuild; cancelling a promotion costs a broken release.

## Pipeline Phases & Lifecycle

GitHub Actions has no `stages:` keyword. The GitLab stage order is expressed as `needs:`
edges between jobs, which means a job starts the moment its own inputs are ready rather
than waiting for an entire stage to drain.

```mermaid
flowchart LR
    init["init"] --> prepare["prepare"] --> lint["lint"] --> test["test"] --> build["build"] --> push["push"] --> security["security"] --> qa["qa"] --> check["check"] --> deploy["deploy"] --> release["release"] --> notify["notify"]
```

| Phase | Purpose | Workflow · Job |
| --- | --- | --- |
| `init` | Version discovery, registry target resolution, promotion provenance | `init.yml` · `initialize` |
| `prepare` | Warm package manager and Trivy database caches | `*-build.yml` · `dependency`, `trivy-cache.yml` · `warm` |
| `lint` | Style, syntax, YAML, Dockerfile and chart linting | `lint.yml`, `python-lint.yml`, `golang-lint.yml`, `node-lint.yml`, `terraform.yml`, `chart.yml` · `lint` |
| `test` | Unit tests and coverage, published as GitHub Checks | `*-build.yml` · `test` |
| `build` | Compile, package images and charts, generate SBOM | `*-build.yml` · `build`, `docker.yml`, `buildah.yml`, `chart.yml` · `build`, `sbom.yml` · `generate` |
| `push` | Publish candidate artifacts to the dev repositories | `docker.yml` · `build`, `buildah.yml` · `build`, `chart.yml` · `push` |
| `security` | Trivy CVE, misconfiguration, license and secret scans | `scan.yml`, `sbom.yml` · `scan`, `secret-scanning.yml` |
| `qa` | Quality gates and container verification | `sonarqube.yml`, `docker.yml` · `test`, `buildah.yml` · `test`, `chart.yml` · `unittest`, `terraform.yml` · `test` |
| `check` | Release prerequisite guards | `check.yml` · seven guards + `verdict` |
| `deploy` | GitOps repository updates and sync | `deploy-argocd-gitops.yml`, `deploy-komodo-gitops.yml` |
| `release` | Tag, GitHub Release, OCI promotion | `release.yml`, `docker.yml` · `promote`, `buildah.yml` · `promote`, `chart.yml` · `promote` |
| `notify` | Microsoft Teams Adaptive Card | `release.yml` · `notify`, `notify.yml` |

> [!NOTE]
> There is no `trigger` phase: the GitLab monorepo child-pipeline pattern has no counterpart
> here. A repository that needs per-project pipelines gets one workflow file per project, and
> each project's release passes its own pull request workflow to `init.yml` as
> `upstream-workflow`. Several Terraform roots of one project run as a `strategy.matrix` of
> reusable-workflow calls instead ([example](examples/terraform.md#several-terraform-roots)).

### Job responsibilities

An application pipeline separates dependency preparation, build and test. Jobs that exchange a
dependency cache share one cache identity and path.

| Job | Responsibility | Must not |
| --- | --- | --- |
| dependency | Populate the dependency cache | compile, test or lint |
| build | Compile or bundle; emit the artifact later jobs consume | install ad hoc, run tests |
| test | Unit tests against the source tree | wait for the build |

- Interpreted stacks with nothing to compile go dependencies → test; leave out the build job
  rather than adding a no-op.
- Linters that can run standalone do not depend on the dependency job.
- Key a cache on something only a reviewed change moves, such as a lockfile — never a branch
  name or other mutable ref that whoever can push it can poison.
- A skipped upstream skips its dependents, and there is no `optional:` on `needs:`: a job that
  must tolerate a skipped dependency uses `if: ${{ needs.build.result != 'failure' }}`, and a
  cleanup or teardown job uses `if: always()`.

---

## Caller Dependency Map

In GitLab every job carried its own `needs:`, so the dependency graph shipped **inside** the
library. In GitHub the library ships jobs, but the edges *between* library workflows belong
to the calling workflow. This table gives, for each library workflow, the GitLab job it
ports and the `needs:` a caller must declare — derived from the GitLab `needs:` graph rather
than guessed. *Optional* edges only order the run graph: those workflows read nothing from
`init.yml`.

Edges marked *internal* are already declared inside the library workflow; a caller must not
repeat them.

| Library workflow · job | GitLab job(s) | Caller must declare | Derived from |
| --- | --- | --- | --- |
| `init.yml` · `initialize` | `Common:Init` | *(nothing — it is the root)* | — |
| `trivy-cache.yml` · `warm` | `Trivy:Cache:Warm` | `needs: init` *(optional)* | `Common:Init` |
| `lint.yml` | `.YAML:Lint`, `Changelog:Lint`, Dockerfile & chart-values lint | `needs: init` *(optional)* | `Common:Init` |
| `node-lint.yml` | `Node:Lint` | `needs: init` *(optional)* | `Common:Init` |
| `python-lint.yml` | `Python:Lint:Ruff`, `Python:Lint:MyPy` | *(nothing)* | It syncs the locked dependencies itself. |
| `golang-lint.yml` | `.go-lint-common` | *(nothing)* | It downloads the modules itself. |
| `*-build.yml` · `dependency` → `build` ∥ `test` | `.Node:Build`, `.Python:Build`, `.Go`, `.java-common` | `needs: init` *(optional)* | `Common:Init`; the `*:Dependency:Download` edge is *internal* |
| `docker.yml` / `buildah.yml` · `build` → `test`, or `promote` on a release | `Image:Build`, `Image:Push`, `.Image:Test`, `Image:Promote` | `needs: [init, build]` when the image copies build output, else `needs: init` | `Common:Init`; one job builds and pushes. `build-artifact` hands the output over: see [image](modules/image.md#build-output-in-the-image). |
| `chart.yml` · `docs` ∥ `lint` → `build` → `push` / `promote` | `Chart:Check:README`, `Chart:Lint`, `Chart:Build`, `Chart:Push`, `Chart:Promote` | `needs: init` | `Common:Init`; `Chart:Build` → `Chart:Lint` is *internal* |
| `scan.yml` (`scan-type: image`) | `Image:Scan` | `needs: [init, image, trivy-cache]` | `Common:Init`, `Image:Build`, `Trivy:Cache:Warm` |
| `scan.yml` (`scan-type: config`) | `Chart:Scan` | `needs: [init, chart, trivy-cache]` | `Common:Init`, `Chart:Lint`, `Trivy:Cache:Warm` |
| `scan.yml` (`scan-type: license`) | `License:Scan` | `needs: trivy-cache`; `init` is *optional* | `Common:Init` |
| `sbom.yml` · `generate` → `scan` | `SBOM:Generate`, `SBOM:Scan` | `needs: trivy-cache`; `init` is *optional* | `Common:Init`, `Trivy:Cache:Warm`, `Java:Dependency:Download`; `SBOM:Scan` → `SBOM:Generate` is *internal* |
| `secret-scanning.yml` | `Git:Secret:Scan` | `needs: init` *(optional)* | `Common:Init` |
| `sonarqube.yml` | `Sonarqube` | `needs: [init, build]` | `Common:Init`, `Project:Build`, `Project:Unit:Test` |
| `terraform.yml` · `init`, `check`, `docs` | `Terraform:Init`, `Terraform:Validate`, `Terraform:Lint`, `Terraform:Check:README` | `needs: init` *(optional)* | `Common:Init`; `Terraform:Init` → `Validate` / `Lint` is *internal* |
| `terraform.yml` · `test` (`test: true`) | `Terraform:Test` | *(nothing)*: called from its own workflow | It runs the `go test` suite in `tests/`; the Terraform config scan lives in `scan.yml` with `scan-type: config`, `config-type: terraform`, and that is the job needing `trivy-cache`. |
| `check.yml` · seven guards → `verdict` | `Tag:Tag Existence`, `Changelog:Check Existence`, `Migration:Check Existence`, `Chart:Check Existence`, `Chart:Check:Dependency`, `Image:Check Existence` | **`needs: init` — and nothing else** | `.check-job-common` → `Common:Init`. See the warning below. |
| `deploy-komodo-gitops.yml` · `validate` → `komodo-deploy` | `Deploy:Komodo:Validate:Image:<env>`, `Deploy:Komodo:<env>` | `needs: init`; add `image` when the same run pushed it | `Common:Init`, `Image:Push`; the `Validate:Image` edge is now *internal* |
| `deploy-argocd-gitops.yml` · `validate` → `gitops-commit` → `argocd-sync` | `Deploy:ArgoCD:Validate:Chart/Image:<env>`, `Deploy:ArgoCD:<env>` | `needs: init`; add `image` / `chart` when the same run published them | `Common:Init`, `Image:Push`, `Chart:Push`; the `Validate:*` edges are *internal* |
| `release.yml` · `collect` → `publish` → `notify` | `Release:Upload`, `Release`, `Release:Notification:Teams` | `needs: [init, image, chart]` — whichever of `image` / `chart` this run promotes | `Release:Upload` → `Common:Init`, `Image:Promote`, `Chart:Promote`; `Release` → `Release:Upload` **(required)** is *internal* |
| `notify.yml` | `Release:Notification:Teams` | `needs: init` **(required, not optional)**; add `check` for the changelog artifact | `Common:Init` — the library's only `optional: false` edge |

> [!WARNING]
> **`check.yml` depends on `init` alone. Never write `needs: [init, build]` or
> `needs: [init, scan]` for it.** Every guard extends GitLab's `.check-job-common`
> (`common/.gitlab-ci.yml:405`), whose only edge is `Common:Init` — not `build`, not `scan`,
> not `image`. The guards ask questions about the *repository*: does this git tag already
> exist, is this chart version taken, does a chart dependency still point at a dev
> repository. Nothing a build or a scan does can change any of those answers. Chaining the
> guards behind `build` delays the one signal that should fail fastest and, because
> `Verdict` is the required status check, holds the pull request open on a verdict
> that was knowable in seconds.

A note on the GitLab edges the table is derived from: `optional: true` there means *"ignore
this edge if the job is not in this pipeline"*, **not** *"ignore it if the job failed"*. The
GitHub equivalent is to list a job in `needs:` only when the caller actually includes it —
which is why the single-focus scenario files declare `needs: init` and nothing more.

---

## Execution Model & Trigger Strategy

### The Two-Tier Release Model

The library implements the same **Two-Tier Release Model** as the GitLab library: maximum
developer velocity, zero redundant builds, and complete supply-chain traceability.

```mermaid
flowchart TD
    subgraph Tier1 ["Tier 1: Pull Request to Protected main"]
        A["Developer opens PR to main"] --> B["🔍 Full Verification Suite"]
        B --> C["• Multi-linter suite & unit tests<br/>• Candidate image & chart builds<br/>• Full Trivy CVE, secret, license & SBOM scans<br/>• SonarQube quality gate"]
    end

    subgraph Tier2 ["Tier 2: Merge into Protected main"]
        D["PR merged to main"] --> E["🚀 Pure Release Stamping & Direct Promotion"]
        E --> F["• Resolves the merged PR and its successful run<br/>• Restores that run's artifacts via the Actions API<br/>• Layerless OCI promotion with crane & helm (dev → prod)<br/>• Creates the GitHub Release & git tag<br/>• Alerts Microsoft Teams"]
    end

    Tier1 --> Tier2
```

- **Silenced feature branches.** `on: pull_request: branches: [main]` and
  `on: push: branches: [main]` mean pushes to `dev` or `feature/*`, and pull requests
  between non-release branches, produce **zero runs**.
- **Release-branch protection on manual runs.** When a workflow is dispatched manually on
  the default branch or a protected `*/master`, `init.yml` forces a
  `-<run_number>.<run_attempt>` candidate suffix and routes every push to the **dev**
  repositories. A manual run can never overwrite a published artifact.
- **Nothing is rebuilt for production.** `docker.yml` and `chart.yml` in `is-release: true`
  mode do not build. They resolve the candidate the pull request scanned. The image is
  promoted by digest, so its released bytes are the scanned bytes; the chart is the same
  content repackaged at the release version.
- **Every dependency is explicit.** Jobs declare `needs:`, and a caller lists only the jobs its
  workflow includes, so single-focus workflows never wait on skipped jobs.

---

### Available Scenario Workflows

GitLab exposes a `WORKFLOW` dropdown on manual runs. GitHub greys out skipped jobs in the
run graph, so **one workflow file per scenario** keeps each graph clean and lets `run-name`
be specific. Add `workflow_dispatch` to any of these for on-demand runs.

| Scenario file | Calls | Description | Key dispatch inputs |
| --- | --- | --- | --- |
| `pr.yml` | `init` + `lint` + `*-build` + `docker` + `scan` + `check` | Full pre-merge verification. | — |
| `release.yml` | `init` + `docker`/`chart` promote + `release` | Tag, promote, publish, notify. | — |
| `deploy.yml` | `deploy-argocd-gitops` / `deploy-komodo-gitops` | Targeted GitOps deployment without building. | `environment` *(required)*, `target-version` |
| `image-scan.yml` | `scan` (`scan-type: image`) | Scans an existing remote image tag. | `target-version` *(required)* |
| `chart-scan.yml` | `scan` (`scan-type: config`) | Renders and scans the chart in the repository. | `helm-values` |
| `license-scan.yml` | `scan` (`scan-type: license`) | Dependency licence compliance audit. | — |
| `sbom.yml` | `sbom` | CycloneDX SBOM generation + CVE scan. | — |
| `secret-scan.yml` | `secret-scanning` | Betterleaks git-history audit. | `full-history` |
| `sonarqube.yml` | `sonarqube` | Analysis and quality gate. | — |
| `lint.yml` | `lint` + language linters | Multi-linter suite. | — |
| `build.yml` | `init` + `*-build` | Build and unit test only. | — |
| `check.yml` | `init` + `check` | Release prerequisite guards only. | — |

### Only stable library versions reach a release

Two guards enforce it, and both are on by default for every consumer:

| Guard | Rejects |
| --- | --- |
| `check.yml` · `Library Pinning` | `uses: …/workflows/x.yml@dev`, `@main`, a commit SHA, or a `-rc` tag |
| `check.yml` · `Chart Dependencies` | a `Chart.yaml` dependency on the dev repository, **or** a version that is a range (`^1.2.0`) or a pre-release |

A branch or a range moves underneath the repository: the pipeline that passed review is not
the one that ships, and the release cannot be reproduced from its tag. A commit SHA is
reproducible but opaque — it says nothing about which migrations the consumer still owes,
which is what `MIGRATION.md` chains are keyed on.

**The escape hatch is for testing only.** `allow-unstable-library-refs: true` downgrades the failure to a warning so a pull
request can track a library branch while that branch is still being written. The run then
says so loudly in its summary. Leaving it on defeats the guard entirely — a release cut with
it enabled is pinned to nothing.

```yaml
  check:
    needs: init
    uses: grootan-devops/github-ci-library/.github/workflows/check.yml@1.0.0
    secrets: inherit
    with:
      tag: ${{ needs.init.outputs.tag }}
      # TESTING ONLY -- remove before merging.
      allow-unstable-library-refs: true
```

> [!NOTE]
> The stable `1.0.0` tag is published and current consumers pin it. Keep the testing escape
> hatch limited to short-lived branch validation and remove it before releasing.

---

### Comprehensive Execution Matrix

| # | Scenario | Trigger | Automatic? | Jobs | Scope & Primary Purpose |
| --- | --- | --- | :---: | :---: | --- |
| **1** | **PR to the default branch** | `pull_request` → `main` | ✅ Yes | ~30 | **Full verification suite**: linters, unit tests, candidate image and chart builds, CVE scans, SonarQube gate. |
| **2** | **Production release** | `push` → `main` | ✅ Yes | 8 | **Release stamping & OCI promotion**: resolves the PR's run, promotes the candidate image and chart, creates the GitHub Release and tag, alerts Teams. No builds, tests or scans; only the chart's docs check and lint run again. |
| **3** | **Branch push / non-release PR** | `push` → `dev`, `feature/*` | ❌ No | 0 | **Silenced**: no runner minutes consumed on developer branches. |
| **4** | **Deploy (ArgoCD / Komodo)** | `workflow_dispatch` | 🔘 Manual | 3 | **Targeted GitOps deployment**: validates inputs, verifies the image and chart exist, commits to the GitOps repository, syncs. |
| **5** | **Container image scan** | `workflow_dispatch` | 🔘 Manual | 1 | **Remote image scan**: resolves the tag against the prod or dev repository and runs Trivy. |
| **6** | **Helm chart scan** | `workflow_dispatch` | 🔘 Manual | 1 | **Chart security scan**: `helm template` render, then Trivy config scan. |
| **7** | **Git secret scan** | `workflow_dispatch` | 🔘 Manual | 1 | **Secret audit**: full git history via betterleaks. |
| **8** | **Licence compliance scan** | `workflow_dispatch` | 🔘 Manual | 1 | **Open-source audit** against the licence classification policy. |
| **9** | **SBOM generation & scan** | `workflow_dispatch` | 🔘 Manual | 2 | **SBOM audit**: CycloneDX generation, then component CVE scan. |
| **10** | **SonarQube analysis** | `workflow_dispatch` | 🔘 Manual | 1 | **Code quality gate**. |
| **11** | **Multi-linter suite** | `workflow_dispatch` | 🔘 Manual | 5–9 | **Unified linting**: Dockerfile, YAML, chart values, changelog, migration guide, plus language linters in parallel. |
| **12** | **Image build & push** | `workflow_dispatch` | 🔘 Manual | 4 | **Isolated image pipeline**: build, push to dev, scan. |
| **13** | **Chart build & push** | `workflow_dispatch` | 🔘 Manual | 4 | **Isolated chart pipeline**: docs check, lint, package, push. |
| **14** | **Build & unit test** | `workflow_dispatch` | 🔘 Manual | 3 | **Isolated build**: dependency resolution, build, unit tests. |
| **15** | **Release prerequisites check** | `workflow_dispatch` | 🔘 Manual | 9 | **Pre-flight verification**: git tag, library pinning, changelog, migration guide, chart version, chart dependencies, image tag, verdict. |

---

## End-to-End Workflow DAGs & Architecture

### 1. Automatic Pull Request Verification

> **Trigger:** `pull_request` targeting the protected default branch (`main`).

```mermaid
flowchart TD
    INIT["init.yml<br/>initialize"]
    TC["trivy-cache.yml<br/>warm"]

    subgraph L ["lint (parallel)"]
        L1["lint.yml<br/>Dockerfile · YAML · chart values<br/>changelog · migration"]
        L2["python-lint.yml<br/>ruff · mypy"]
    end

    subgraph B ["build"]
        DEP["dependency"] --> BLD["build"]
        DEP --> TST["test"]
    end

    subgraph C ["check (parallel guards)"]
        C0["discover"]
        C1["Git Tag Unused"]
        C2["Library Pinning"]
        C3["Changelog"]
        C4["Migration Guide"]
        C5["Chart Version Unused"]
        C6["Chart Dependencies"]
        C7["Image Tag Unused"]
        C0 --> C1 & C2 & C3 & C4 & C5 & C6 & C7 --> CV["verdict"]
    end

    IMG["docker.yml<br/>build → (test)"]
    CHT["chart.yml<br/>docs ∥ lint ∥ unittest → build → push"]
    SCN["scan.yml<br/>image · config · licence"]
    SBM["sbom.yml<br/>generate → scan"]
    SEC["secret-scanning.yml"]
    SQ["sonarqube.yml"]

    INIT --> C
    INIT --> IMG
    INIT --> CHT
    BLD --> IMG
    IMG --> SCN
    TC --> SCN
    TC --> SBM
    TST --> SQ
```

Every leaf publishes a step summary and, where applicable, GitHub Check annotations. `fail-fast: false` on every matrix means one run reports every problem
rather than the first.

---

### 2. Fast-Track Production Release Tagging & OCI Promotion

> **Trigger:** `push` to the default branch (a merged pull request).

```mermaid
flowchart TD
    INIT["init.yml · initialize<br/>• resolves the merged PR<br/>• finds its successful run<br/>• computes the exact candidate tag"]
    INIT --> IP["docker.yml · promote<br/>crane copy (digest kept)<br/>+ latest · MAJOR · MINOR, highest release only"]
    INIT --> CP["chart.yml · promote<br/>helm pull exact candidate → repackage at TAG → helm push"]
    IP --> RC["release.yml · collect<br/>actions/download-artifact<br/>from upstream-run-id"]
    CP --> RC
    RC --> RP["release.yml · publish<br/>git tag + GitHub Release + assets"]
    RP --> RN["release.yml · notify<br/>Teams Adaptive Card"]
```

Nothing is compiled, tested or scanned in this graph; `chart.yml` repeats its docs check and lint. The scan reports attached to the
release are the ones the pull request produced, restored from that run.

---

### 3. GitOps Targeted Deployment

> **Trigger:** `workflow_dispatch` with an `environment` input.

```mermaid
flowchart LR
    V["validate<br/>• resolves branch & version<br/>• verifies chart exists in the registry<br/>• verifies image exists in the registry"]
    V --> G["gitops-commit<br/>yq-patches values / manifest<br/>commits to the GitOps repository"]
    G --> S["argocd-sync<br/>argocd app sync --grpc-web<br/>waits for Healthy"]
```

The validate job refuses to commit a GitOps change that cannot resolve, so a typo in a
version never reaches the cluster as a broken `Application`.

---

### 4. Standalone Quality & Security Audits

Each audit is a single reusable workflow with no `init.yml` dependency, so it runs in
isolation with no version-resolution overhead.

```mermaid
flowchart LR
    SS["secret-scanning.yml<br/>betterleaks git history"]
    LS["scan.yml<br/>scan-type: license"]
    SB["sbom.yml<br/>generate → scan"]
    SQ["sonarqube.yml<br/>analysis + quality gate"]
```

[Documentation index](../README.md)
