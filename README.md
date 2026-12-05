# container-ci

Shared GitHub Actions pipelines for the hardened container images:
[plex](https://github.com/thedudearinoabides/plex),
[radarr](https://github.com/thedudearinoabides/radarr),
[sonarr](https://github.com/thedudearinoabides/sonarr),
[sabnzbd](https://github.com/thedudearinoabides/sabnzbd),
[tautulli](https://github.com/thedudearinoabides/tautulli),
[seerr](https://github.com/thedudearinoabides/seerr) and
[unifi-network](https://github.com/thedudearinoabides/unifi-network).

One copy of the build, scan, test, sign and publish logic, called by every
image repository, so a fix or a tool update (Trivy, cosign, an action) is
made once.

| Workflow | What it does |
|---|---|
| [`image.yaml`](.github/workflows/image.yaml) | Resolves the newest upstream release, builds it natively for amd64 and arm64, scans it with Trivy, smoke-tests it, and on `main` pushes, attests (SBOM, build provenance, vulnerability scan), tags and signs it. Daily, an already-published release is rescanned; if the rescan finds a fixable vulnerability, the same release is rebuilt with current packages and republished in that run. |
| [`code-scan.yaml`](.github/workflows/code-scan.yaml) | ShellCheck, Hadolint, zizmor, CodeQL (Actions) and Trivy (repository) with SARIF upload. |

## Using it

An image repository's `.github/workflows/build.yaml`:

```yaml
name: build-scan-publish
on:
  push:
    branches: ["**"]
  pull_request:
  schedule:
    - cron: "37 9 * * *"
  workflow_dispatch:
    inputs:
      rescan:
        description: Behave like the daily run (rescan; rebuild only on fixable findings)
        type: boolean
        default: false
permissions:
  contents: read
concurrency:
  group: build-scan-publish-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}
jobs:
  image:
    uses: thedudearinoabides/container-ci/.github/workflows/image.yaml@<commit> # v1.1.0
    permissions:
      contents: read
      packages: write
      id-token: write
      attestations: write
      security-events: write
    with:
      name: example
      title: Example
      description: Hardened, minimal Example on Wolfi
      licenses: GPL-3.0-only
      vendor-label: Example's own files
      os-label: Wolfi packages and this repository's layer
      rescan: ${{ inputs.rescan == true }}
  # GitHub stops scheduled workflows after 60 days without repository
  # activity; this re-enables them (only this job gets actions: write).
  keepalive:
    if: github.event_name == 'schedule' || github.event_name == 'workflow_dispatch'
    uses: thedudearinoabides/container-ci/.github/workflows/keepalive.yaml@<commit> # v1.1.0
    permissions:
      actions: write
```

The repository also has a `registry` environment limited to `main`, and
provides:

| File | Contract |
|---|---|
| `Dockerfile` | Build arguments come from `release.sh`. `APK_REFRESH=<run id>` is always passed so the package-update layer is rebuilt every run. |
| `scripts/release.sh` | Finds the newest upstream release and writes to `$GITHUB_OUTPUT` (`GH_TOKEN` is set): `version` (required, the image tag), `tags` (extra tags, space separated), `summary` (one Markdown line), `build_args`, `build_args_amd64`, `build_args_arm64` (`NAME=value` lines, heredoc form). |
| `scripts/smoke-test.sh` | Starts `<name>:<version>` with the hardened runtime options and fails unless it works. |
| `.trivy-vendor-paths` | Upstream's own files (Trivy `--skip-dirs` patterns): reported, never blocking, because only a new upstream release fixes them. |
| `.trivyignore` | Optional accepted findings, each with a reason. |

Pin callers to a full commit SHA with the release tag as a comment;
Dependabot (`github-actions`) proposes updates.

## Verifying an image

Images are signed by this repository's `image.yaml`, run on the image
repository's `main` branch:

```sh
cosign verify ghcr.io/thedudearinoabides/<image>:latest \
  --certificate-identity-regexp '^https://github\.com/thedudearinoabides/container-ci/\.github/workflows/image\.yaml@' \
  --certificate-github-workflow-repository thedudearinoabides/<image> \
  --certificate-github-workflow-ref refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com

gh attestation verify oci://ghcr.io/thedudearinoabides/<image>:latest \
  --repo thedudearinoabides/<image> \
  --signer-workflow thedudearinoabides/container-ci/.github/workflows/image.yaml
```
