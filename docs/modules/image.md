# image

Container image building and registry management, supporting both Docker/BuildKit and
Buildah.

```mermaid
flowchart LR
    IB["docker.yml · build<br/>buildx build --push"]
    IB --> IT["docker.yml · test<br/>smoke test in the image"]
    IB --> IS["scan.yml<br/>scan-type: image"]
    IP["docker.yml · promote<br/>crane copy"]
    BB["buildah.yml · build<br/>buildah commit + push"]
    BB --> BT["buildah.yml · test<br/>smoke test in the image"]
    BB --> IS
    BP["buildah.yml · promote<br/>crane copy"]
```

| Workflow · Job | Description |
| --- | --- |
| `docker.yml` · `build` | Buildx build and push, with every organisation base image injected as a build argument. Outputs `image-ref-digest` and `image-digest`. |
| `docker.yml` · `test` | Optional smoke test executed **inside** the built image. Off by default. |
| `docker.yml` · `promote` | Release-mode only. Refuses unless the caller passes a successful `scan-result`. Copies the exact `candidate-tag` with `crane copy`, so the released digest is the scanned one, and never searches: an empty or missing candidate refuses the release. A production tag that already holds that digest is a re-run and is skipped; any other digest refuses. `latest`, `MAJOR` and `MINOR` move only when no higher release is published in their range. |
| `buildah.yml` · `build` | Dockerfile-free minimal image assembly from a base image: `microdnf install`, package-manager purge, documentation/systemd/PAM strip, `USER 10001`. |
| `buildah.yml` · `test` | Same optional smoke test as `docker.yml` · `test`, run against the Buildah image's `image-ref-digest`. Off by default. |
| `buildah.yml` · `promote` | Same digest-preserving promotion as `docker.yml`. |

> [!IMPORTANT]
> `docker.yml` · `build` and the `test` job of `docker.yml` and `buildah.yml` run on the
> runner itself, not in a build container: building an image needs the daemon and BuildKit,
> and the smoke test runs the image with the runner's `docker run`. Both `promote` jobs and
> `buildah.yml` · `build` are containerised.

## Build output in the image

`docker.yml` builds in a job of its own, so a Dockerfile that copies `dist/`, `bin/` or a jar needs the
artifact of the language build. Name it with `build-artifact` (from `2.0.0`):

| Language build | `build-artifact` | `build-artifact-path` |
| --- | --- | --- |
| `node-build.yml` | `node-dist` | `dist` (the default), or its own `build-artifact-path` |
| `python-build.yml` | `python-dist` | `dist` |
| `golang-build.yml` | `go-binaries` | `bin` |
| `java-build.yml` | `java-artifacts` | `target` |

```yaml
  image:
    needs: [init, build]
    permissions:
      contents: read
      packages: write
    uses: grootan-devops/github-ci-library/.github/workflows/docker.yml@2.0.0
    secrets: inherit
    with:
      build-artifact: node-dist
      image-tag: ${{ needs.init.outputs.image-push-tag }}
      image-repository: ${{ needs.init.outputs.image-push-repository }}
```

`.dockerignore` must admit the directory. GitHub artifacts do not keep file permissions: copy a binary with
`COPY --chmod=0755`.

## Image smoke test — off unless asked for

`docker.yml` and `buildah.yml` (from `1.6.0`) can run a script **inside the built image**,
pulled by its digest-pinned `image-ref-digest`, alongside the image scan. It is `test: false` by default, so a pipeline that never sets it builds
an artifact nobody executed.

| Input | Default | Meaning |
| --- | --- | --- |
| `test` | `false` | Run the smoke test at all. |
| `test-script` | `ci_image_test.sh` | Script executed inside the image, relative to `test-path`. |
| `test-path` | the project path | Directory mounted into the image at `/tmp/image-test`, read-only. |
| `test-shell` | `bash` | Shell in the image that starts `./<test-script>`. The script needs its executable bit, and its own first line picks the interpreter. |

A Buildah image is minimal and usually ships no `bash`: set `test-shell`, and the first
line of the script, to a shell the image contains (e.g. `sh`), or the test fails before the script starts.

```yaml
  image:
    needs: [init, build]
    permissions:
      contents: read
      packages: write
    uses: grootan-devops/github-ci-library/.github/workflows/docker.yml@1.0.0
    secrets: inherit
    with:
      test: true
      image-tag: ${{ needs.init.outputs.image-push-tag }}
      image-repository: ${{ needs.init.outputs.image-push-repository }}
```

The `buildah.yml` caller takes the same inputs:

```yaml
  image:
    needs: init
    permissions:
      contents: read
      packages: write
    uses: grootan-devops/github-ci-library/.github/workflows/buildah.yml@1.6.0
    secrets: inherit
    with:
      test: true
      test-shell: sh
      image-tag: ${{ needs.init.outputs.image-push-tag }}
      image-repository: ${{ needs.init.outputs.image-push-repository }}
```

Assert the contract the image publishes, not the base image's contents: the entrypoint is
on `PATH` and reports the expected version, the port named in `EXPOSE` is listening, the
process is running as `10001`. A test that greps the package manifest passes on any image
and tells you nothing. GitLab's equivalent is `.Image:Test`, on the same script name.

[Dockerfile standards and examples](../docker.md) · [Documentation index](../../README.md)
