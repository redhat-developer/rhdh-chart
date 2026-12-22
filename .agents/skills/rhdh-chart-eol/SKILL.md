---
name: rhdh-chart-eol
description: >-
  Marks a Red Hat Developer Hub chart release branch end-of-life in
  redhat-developer/rhdh-chart: removes the branch from the nightly matrix
  and the lightspeed config sync matrix, appends a Renovate enabled:false
  rule, and opens a pull request against main. Use for "EOL release-1.10
  in rhdh-chart", "end of life release-1.10", "RHIDP-9776", or dropping a
  release-* line from the chart nightly matrix. Chart nightly and
  lightspeed matrices only.
compatibility: "This rhdh-chart repository; Python 3.9+; git; gh authenticated as the user who will push workflow YAML."
---

# RHDH chart release-branch EOL

Drop one `release-*` branch from `redhat-developer/rhdh-chart` nightly CI,
lightspeed config sync, and Renovate by running this repository's
`.agents/skills/rhdh-chart-eol/scripts/eol_chart.py`, then opening a pull
request as the signed-in user. GitHub allows that identity to edit
`.github/workflows`; a GitHub App or bot PAT without the Workflows
permission cannot.

This skill does not fire on a tag push. A maintainer invokes it with the
EOL branch (`release-1.10`, `1.10`, or `1.10.5` — all name the same
branch). It makes no assumption about release cadence or how many streams
are supported in parallel; it ends the life of exactly the branch it is
given, after checking that the branch exists on the canonical remote and
that the stream has shipped at least one `x.y.*` release tag.

## Route

Load `workflows/eol-release.md` and follow it end to end. Execute
`scripts/eol_chart.py` from `.agents/skills/rhdh-chart-eol` in this
repository. That script normalizes the branch name, validates it against
the canonical remote, and edits the CI and Renovate configuration; it
never commits, pushes, or opens a pull request.

## Boundaries

- Chart values files are never edited: an image tag such as
  `rag-content:release-1.10-lls-...` contains a branch-like substring but
  is not a branch reference.
- The `release-[0-9]+.[0-9]+` push trigger in `release.yaml` matches every
  release branch by pattern and is never edited.
- Do not mint a GitHub App token, and do not set `GH_TOKEN` or
  `GITHUB_TOKEN` to `RHDH_BOT_TOKEN` or an App installation token. Do not
  add `lgtm` or `approved` labels.

## Write boundary

Dry-run, the local review branch, and `--write` file edits stay in the
user's checkout. The user's request to EOL a named branch authorizes the
local edits and the publication: commit, then push the topic branch and
open the pull request with `git` and `gh` without a separate approval
gate. The pull request always needs a human review before merge, and this
skill never adds `lgtm` or `approved` labels. The pull request body fills
the repository's `.github/pull_request_template.md` directly and describes
why the branch is retired, not the file-by-file changes; do not invoke a
prose editor.

## Completion

Name the EOL branch, every path `eol_chart.py` updated or removed (or
that nothing changed), which dead `release-*` references the cleanup
found and what became of them, the local branch and commit, the
pull-request URL from `gh pr create`, and the outcome or skipped state of
every publication operation.
Report explicitly when nothing was pushed. The branch itself is not deleted.
