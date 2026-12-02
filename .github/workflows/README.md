# Reusable snap workflows

The reusable workflows build one architecture or close one snap channel per call.
Callers own their event triggers, permissions, concurrency, matrix and any dependencies between jobs.
Other repositories can call them using `canonical/ubuntu-frame/.github/workflows/reusable-snap.yml@<ref>` and
`canonical/ubuntu-frame/.github/workflows/reusable-close-snap.yml@<ref>`.
Pin `<ref>` to a reviewed commit.

## Building

`reusable-snap.yml` requires `architecture`.
It selects `ubuntu-latest` for amd64 and riscv64, `ubuntu-26.04-arm` for arm64, and the self-hosted labels `self-hosted`, the architecture,
and `medium` otherwise.
Set `runner` to override this selection, for example to use `ubuntu-latest` for a Launchpad remote build.
Remote builds require the optional `launchpad-credentials` secret and explicit `launchpad-accept-public-upload: true`.

The caller can configure `timeout-minutes` (default 90), `repository`, `ref`, `checkout-lfs`, `fetch-depth` (default 0), `snapcraft-channel`,
`review`, `review-opts`, `publish`, `publish-channel` and `upload-artifact`.
The `snapcraft-token` secret is required when publishing.
Publishing is enabled by default, but it occurs only for pull requests from the caller repository.
The default publish channel is `edge/pr-<number>`.
The caller must grant `contents: read`.
Explicitly map the secrets in each caller; secrets are not passed automatically.

The optional `prepare` input contains Bash commands executed after checkout and before building.
It receives `SNAP_ARCHITECTURE`.
Tests belong in dependent caller jobs, not in this build workflow.

The `artifact-name` output is the uploaded artifact filename and `revision` is the Snap Store revision for a successful publication.
By default, the built snap is uploaded as an artifact even when publishing fails or is impossible.
Matrix callers should collect individual results explicitly.

## Closing

`reusable-close-snap.yml` accepts `channel` (defaults to `edge/pr-<number>`), `name` (defaults to the caller repository name),
`snapcraft-channel` and the `snapcraft-token` secret.
Like the original close workflows, errors are ignored by default; set `continue-on-error: false` to make them fail the job.
Call it with a matrix of names and channels to close multiple snaps.

The local `snap.yml` and `close-snap.yml` demonstrate how to call these workflows,
including same-repository pull request publishing and matching per-pull-request channels.
Calling a reusable workflow changes the displayed check names; update any required status checks when migrating.
