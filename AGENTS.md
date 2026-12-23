# AGENTS.md

Helm chart packaging repo for Red Hat Developer Hub (RHDH). No application
code lives here: product images come from quay.io/rhdh-community/rhdh
(built in redhat-developer/rhdh); this repo only packages and deploys them.

This file records only what you cannot work out from the code: intent behind
deliberate choices, and conventions that live outside the repository. Anything
visible in the source, the workflows, or the existing docs belongs there —
extend the file that owns it instead of adding it here.

`CONTRIBUTING.md`, `.pre-commit-config.yaml` and `.github/workflows/` are
authoritative for the verification loop, generated files, and release
automation.

## Versioning

- In every active chart's `Chart.yaml`, `version` (chart packaging semver)
  and `appVersion` (the deployed product's version, e.g. the RHDH version
  for `charts/rhdh`) move independently and are intentionally out of sync.
  This applies to all active charts, not just `charts/rhdh`.
- CI tests in-place upgrades of charts, so a chart changed in a PR must have
  its `version` bumped in that same PR — but bumping the **major** element
  skips the in-place upgrade test: `ct` assumes the PR may have introduced a
  breaking change and only runs the normal chart test.
- At Feature Freeze (when `release-X.Y` is cut from `main`), bump the minor
  (or major) element of the chart versions in each `Chart.yaml`; from then
  on, changes on a release branch bump **only the patch element** — never
  minor or major — to avoid conflicts at publishing time.

## Publishing

- `release.yaml` publishes a release on every merge that touches `charts/**`,
  keyed on the `Chart.yaml` version; there is no separate release PR. It
  handles **upstream** publishing only and does not follow RHDH downstream
  versioning.
- Additional `X.Y.Z` tags off the `release-X.Y` branches are created by a
  midstream script for downstream productization — expect them, but they are
  not managed in this repo.

## Cluster-scoped `*-infra` charts

- The `*-infra` charts install cluster-scoped resources that require
  cluster-admin permission (operators, CRDs, cluster roles). They are meant
  to be deployed **once per cluster by a cluster admin** — that is what the
  `-infra` suffix means, not just a naming accident. For example,
  `orchestrator-infra` is a prerequisite for the `rhdh` chart whenever the
  orchestrator feature is enabled; the per-instance `rhdh` install then
  needs no admin privileges. The orchestrator setup steps are in
  `charts/rhdh/README.md` — the once-per-cluster, cluster-admin model is
  the convention to preserve.

## Branches

- `main` tracks the next *unreleased* RHDH version (its `appVersion` is not
  GA yet); `release-X.Y` corresponds to RHDH X.Y. Release branches are cut
  across rhdh, rhdh-operator and this repo together.
- A new release branch must be added to the hard-coded matrices in
  `.github/workflows/nightly.yaml` and
  `.github/workflows/sync-lightspeed-configs.yaml`; retiring one is
  automated by the project skill in `.agents/skills/rhdh-chart-eol/` — use
  it instead of editing the workflows by hand.
- Backports are cherry-picks with one PR per release branch, and Renovate
  major updates are disabled on release branches by design.

## CI and downstream consumers

- CI chart builds (`<X.Y>-N-CI` on quay.io/rhdh/chart) are consumed by RHDH
  e2e Prow jobs configured in openshift/release, and GA chart releases feed
  rhdh-operator deployments. Breaking `charts/**` on a release branch breaks
  consumers outside this repo, not just this repo's CI.

## Pull requests

- Every pull request follows `.github/pull_request_template.md`: fill in the
  description, the linked Jira issue and the reviewer test notes rather than
  deleting those sections.

## Conventions

- **Bugs are tracked in Jira in the `RHDHBUGS` project**, not GitHub issues;
  engineering work lives in `RHIDP` and planning in `RHDHPLAN`.
- **Commits follow Conventional Commits with sign-off** (`Signed-off-by:`).

## Looks broken, is intentional

These carry in-repo comments, but they are easy to miss — check before
"fixing":

- The bitnami `postgresql` 16.2.x pin in `charts/rhdh/Chart.yaml` (16.3.0+
  rejects non-bitnami images).
- The commented `rag` block in the vendored
  `charts/rhdh/files/intelligent-assistant/lightspeed-stack.yaml` — a
  deliberate downstream patch; `sync-lightspeed-configs.sh --check`
  legitimately reports a diff for it.
- The exclusions of `charts/backstage` (deprecated and frozen) and
  `charts/orchestrator-software-templates{,-infra}` (demo-only) from
  `ct.yaml`, helm-docs and Renovate.
