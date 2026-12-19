# python-bump-dependents

Raises (or refreshes) an upgrade pull request in one repository that depends on a Python
package: it moves the version specifier, relocks, and opens or updates the PR.

This is the second half of a publisher-side dependency fan-out. Pair it with
[`python-discover-dependents`](https://github.com/CVector-Energy/python-discover-dependents),
which finds the repositories worth bumping — so a release reaches its consumers without anyone
opening five PRs by hand.

It is deliberately mechanical: it moves the version specifier and relocks. A release that
changes the API still needs a human to migrate the call sites. The PR is the starting point
for that work, not a substitute for it.

## Why not Dependabot, Renovate, or create-pull-request?

- **Dependabot** and **Renovate** are consumer-side pollers, and both currently struggle with
  `uv.lock` behind a private index — Dependabot doesn't match index URLs carrying userinfo
  (as AWS CodeArtifact's do), and Renovate can silently fall back to public PyPI when
  refreshing a `uv.lock`. They are also per-consumer configuration rather than a single
  publisher-side fan-out.
- **`peter-evans/create-pull-request`** resets the PR branch onto its base and force-pushes.
  This action does the opposite on purpose: it *appends* to the bump branch, so migration
  commits a human pushed onto the PR survive the next release. That difference is the reason
  the branch handling here is not delegated.

If none of that applies to you — a public package on PyPI, no hand-written migration commits
on the bump branch — reach for Dependabot first. It is less machinery.

## Usage

Two steps, because the fan-out is a job matrix and only the caller can declare one.

Each job gets its GitHub token from the CVector token broker, through
`CVector-Energy/meta-software/.github/actions/app-token`, so no workflow holds the GitHub App's
private key: an org-wide read token for discovery, and one write token per dependent for the
bump. Passing `app-id` and `app-private-key` instead, to have the action mint its own token,
still works.

```yaml
name: Bump dependents

on:
  release:
    types: [released]
  workflow_dispatch:

permissions:
  contents: read
  id-token: write # the token broker identifies the workflow by its OIDC token

# Never cancel: two runs racing on the same branch would have the second push rejected as
# non-fast-forward, and a run cancelled mid-fan-out leaves the consumers it had not reached on
# the previous version. Queueing means each release appends its commit in order.
concurrency:
  group: bump-dependents
  cancel-in-progress: false

jobs:
  discover:
    runs-on: ubuntu-24.04
    outputs:
      version: ${{ steps.discover.outputs.version }}
      repositories: ${{ steps.discover.outputs.repositories }}
      has-dependents: ${{ steps.discover.outputs.has-dependents }}
    steps:
      - uses: CVector-Energy/meta-software/.github/actions/app-token@<sha>
        id: token
        with:
          owner: ${{ github.repository_owner }}
          permission-contents: read

      - uses: CVector-Energy/python-discover-dependents@v1.1.0
        id: discover
        with:
          package: my-package
          token: ${{ steps.token.outputs.token }}

  bump:
    needs: discover
    if: needs.discover.outputs.has-dependents == 'true'
    runs-on: ubuntu-24.04
    strategy:
      fail-fast: false      # one broken consumer must not stop the others getting their PR
      max-parallel: 4
      matrix:
        repository: ${{ fromJSON(needs.discover.outputs.repositories) }}
    steps:
      - uses: CVector-Energy/meta-software/.github/actions/app-token@<sha>
        id: token
        with:
          owner: ${{ github.repository_owner }}
          repositories: ${{ matrix.repository }}
          permission-contents: write
          permission-pull-requests: write

      - uses: CVector-Energy/python-bump-dependents@v2.1.0
        with:
          package: my-package
          repository: ${{ matrix.repository }}
          version: ${{ needs.discover.outputs.version }}
          token: ${{ steps.token.outputs.token }}
          reviewer: ${{ github.event.release.author.login || github.actor }}
```

### With a private index

Publishing usually runs off the same release event, so discovery can start before the wheel
is on the index. `wait-command` is polled until it exits zero; it runs with `PACKAGE` and
`VERSION` in the environment. `pre-lock-command` runs just before `uv lock` and can export
credentials to `$GITHUB_ENV`.

Configure cloud credentials in the caller — a composite action cannot host another action's
steps mid-sequence.

```yaml
  discover:
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::000000000000:role/MyPackage-Bump
          aws-region: us-east-1
      # ... the app-token step from the example above ...
      - uses: CVector-Energy/python-discover-dependents@v1.1.0
        id: discover
        with:
          package: my-package
          token: ${{ steps.token.outputs.token }}
          wait-command: |
            aws codeartifact describe-package-version \
              --domain my-domain --domain-owner 000000000000 \
              --repository internal --format pypi \
              --package "$PACKAGE" --package-version "$VERSION" >/dev/null 2>&1
```

```yaml
      - uses: CVector-Energy/python-bump-dependents@v2.1.0
        with:
          # ...
          pre-lock-command: |
            TOKEN=$(aws codeartifact get-authorization-token \
              --domain my-domain --domain-owner 000000000000 \
              --region us-east-1 --query authorizationToken --output text)
            echo "::add-mask::${TOKEN}"
            echo "UV_INDEX_MY_INDEX_USERNAME=aws" >> "$GITHUB_ENV"
            echo "UV_INDEX_MY_INDEX_PASSWORD=${TOKEN}" >> "$GITHUB_ENV"
```

Give the bump role **read-only** index access, not publish. The relock resolves the
dependents' full dependency trees, and uv builds any sdist whose metadata it cannot read
statically — which runs third-party code in the same job that holds the registry token.

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `package` | yes | | Package name as it appears in the dependent's `pyproject.toml`. |
| `repository` | yes | | Bare name of the dependent to bump. |
| `version` | yes | | Version to roll out, no leading `v`. |
| `token` | one of | | A token with contents and pull-requests write on the dependent. Used instead of minting one from the app. |
| `app-id` | one of | | Client ID of a GitHub App installed on the dependent, when no `token` is given. |
| `app-private-key` | one of | | Private key of that app, when no `token` is given. |
| `owner` | no | calling repo's owner | Org that owns the dependent. |
| `branch` | no | `deps/<package>` | Branch to raise the PR from. |
| `committer-name` | no | `github-actions[bot]` | Commit author name. |
| `committer-email` | no | the bot's noreply | Commit author email. |
| `reviewer` | no | | Login to request review from; best-effort. |
| `labels` | no | | Comma-separated labels for the PR. |
| `pre-lock-command` | no | | Shell snippet run before `uv lock`. |
| `setup-uv` | no | `true` | Install uv. |

## Outputs

| Output | Description |
| --- | --- |
| `relevant` | `"true"` if the repository actually resolves the package in a `uv.lock`. |
| `pushed` | `"true"` if a commit was pushed to the bump branch. |
| `pull-request-number` | Number of the PR opened or updated, empty if none. |

## Behaviour worth knowing

**A repository that does not really depend on the package is skipped.** Discovery matches
text, so a `pyproject.toml` naming the package in a comment can land in the matrix. This action
checks `uv.lock` for a resolved `name = "<package>"` entry first and reports `relevant: false`
if it isn't there — the resolver's own answer, rather than the same text the search matched.

**Unconstrained dependencies are left alone.** A bare `"my-package"` already resolves to the
newest release; pinning it would be a policy change nobody asked for. The relock still runs
for those repositories, so their lockfile moves even though the manifest doesn't.

**Names are matched per PEP 503.** A consumer depending on `my_package` is bumped by a
release of `my-package`.

**The bump branch does not follow its base.** A later release appends another commit rather
than rebasing, so unmerged work on the PR is kept. Rebase or merge it as you would any other
long-lived PR.

**Relock runs twice.** A monorepo keeps one lock per project, and a lock records the
requirements of its path dependencies, so raising a shared library's floor leaves dependent
locks stale regardless of the order the first pass ran in. Two passes settle that without
modelling the dependency graph.

**A partial relock failure still raises the PR**, with a warning listing the projects that
need relocking by hand. Every project failing stops the run instead.

## Development

```bash
uv run --group dev pytest
shellcheck scripts/*.sh
```

The logic that would be painful to debug from a failed fan-out lives in `scripts/` and is
tested directly: `rewrite_specifier.py` (which specifiers move and which don't) and
`relock.sh` (the failure policy, driven through a stub `uv`).

## Related projects

- [`python-discover-dependents`](https://github.com/CVector-Energy/python-discover-dependents) —
  the other half: finds the repositories in your org that depend on the package and resolves the
  version to roll out. Its `repositories` output is the matrix this action runs over.

The rest of the Python release pipeline these actions are built for:

- [`publish-to-codeartifact`](https://github.com/CVector-Energy/publish-to-codeartifact) —
  builds and publishes the wheel to AWS CodeArtifact. Its direct counterpart: that action puts
  a release on the index, this one rolls it out to the repositories that depend on it.
- [`pyproject-license-check`](https://github.com/CVector-Energy/pyproject-license-check) —
  audits a project's resolved dependencies for license compliance.
- [`python-test`](https://github.com/CVector-Energy/python-test) — runs ruff, mypy and pytest
  for a Python repository. Worth having on the consumers, since it is their own CI that
  answers whether an upgrade PR from here is safe to merge.
- [`aws-ga-deployment-role`](https://github.com/CVector-Energy/aws-ga-deployment-role) —
  Terraform module for the GitHub OIDC role the `wait-command` and `pre-lock-command` examples
  above assume.

Built on:

- [`actions/create-github-app-token`](https://github.com/actions/create-github-app-token) —
  mints the per-repository write token when the action is given an app key instead of a token.
- [`astral-sh/setup-uv`](https://github.com/astral-sh/setup-uv) and
  [uv](https://github.com/astral-sh/uv) — the resolver behind the relock.

Alternatives worth considering before this one — see
[Why not Dependabot, Renovate, or create-pull-request?](#why-not-dependabot-renovate-or-create-pull-request)
for when each is the better fit:

- [Dependabot](https://docs.github.com/en/code-security/dependabot) and
  [Renovate](https://github.com/renovatebot/renovate) — consumer-side pollers.
- [`peter-evans/create-pull-request`](https://github.com/peter-evans/create-pull-request) — the
  general-purpose way to raise a PR from a workflow, if you do not need the append-only branch
  behaviour.

## License

MIT
