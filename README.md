# github-action-actionlint

A composite GitHub Action that lints a repository's GitHub Actions workflows with
[actionlint](https://github.com/rhysd/actionlint). It downloads a pinned actionlint release, checks the archive
against a SHA-256 pinned in [`action.yml`](action.yml), and runs it on the caller's checkout, so every NephoSolutions
repository lints its workflows with the same, verified actionlint, bumped in one place.

## Usage

The calling job checks out its repository, then runs the action:

```yaml
permissions: {}

jobs:
  actionlint:
    name: actionlint
    runs-on: ubuntu-26.04
    timeout-minutes: 10
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<sha> # vX.Y.Z
        with:
          persist-credentials: false

      - uses: nephosolutions/github-action-actionlint@<sha> # v1.0.0
```

actionlint checks the workflows in `.github/workflows/`, with the repository's `.github/actionlint.yaml` (or `.yml`) if
there is one, and runs [shellcheck](https://github.com/koalaman/shellcheck) from the runner image on every `run:`
block. Of a local action (`uses: ./…`) it checks only the `with:` inputs against the action's metadata, not the
action's own steps. Any error fails the step. The action fails with an error if shellcheck isn't on the runner, for
example in a `container:` job, rather than skip those checks silently.

**Runner labels actionlint doesn't know yet:** the pinned actionlint reports `ubuntu-26.04` as an unknown label, so a
repository whose jobs run on it declares the label in `.github/actionlint.yaml`, or the check fails on every such job.
Repositories generated from github-actions-template have this file already:

```yaml
self-hosted-runner:
  labels:
    - ubuntu-26.04
```

Pin the commit SHA of a release, with its version as a comment. A tag can be moved and a branch moves on its own; a
SHA runs exactly the code that was reviewed and released. Take the SHA of a `vX.Y.Z` tag from the releases, not a
commit in between:

```sh
git ls-remote https://github.com/nephosolutions/github-action-actionlint.git refs/tags/v1.0.0
```

### Keeping the pin current

Dependabot's `github-actions` ecosystem proposes the next release's SHA and rewrites the version comment. Exclude
`nephosolutions/*` from the cooldown, so our own releases arrive without waiting (see this repository's
`.github/dependabot.yml`).

## Interface

What callers depend on. Changing any of it incompatibly (a removed or renamed input or output, a new required input,
more permissions, another runner) is a major release.

| Item | Value |
|------|-------|
| Inputs | none |
| Outputs | none |
| Permissions the caller must grant | `contents: read`, for the checkout |
| Before the action | the caller's repository checked out into the workspace (`actions/checkout`, default `path`) |
| Configuration | the caller's `.github/actionlint.yaml` or `.yml`; required for jobs on `ubuntu-26.04`, which it must declare as a label ([Usage](#usage)) |
| Runner | `ubuntu-26.04` (Linux x86_64), with `curl`, `tar`, `sha256sum` and `shellcheck` on `PATH`; not a `container:` job. On another OS or architecture, or without one of these tools, the action fails with an error. |
| Network | `github.com`, and `release-assets.githubusercontent.com`, where it redirects the release download |

## Updating actionlint

Dependabot doesn't see the actionlint version: it's a step `env` in `action.yml`, not an action reference. Bump it by
hand, the version and the SHA-256 together:

1. Take the SHA-256 of `actionlint_<version>_linux_amd64.tar.gz` from the release's checksums file,
   `https://github.com/rhysd/actionlint/releases/download/v<version>/actionlint_<version>_checksums.txt`.
2. Download the archive itself and check that `sha256sum` gives the same value.
3. Set `ACTIONLINT_VERSION` and `ACTIONLINT_SHA256` in the `Install actionlint` step of `action.yml`. Replace the old
   version everywhere else it's named (`git grep -n '<old version>'`: the comment in `.github/actionlint.yaml`).
4. Remove the labels in `.github/actionlint.yaml` that the new version knows. Once it knows `ubuntu-26.04`, also
   remove the note on runner labels under [Usage](#usage), the Configuration row's requirement under
   [Interface](#interface) and the label remark in `action.yml`'s header: callers no longer need the config.
5. Open the pull request as `deps: actionlint <version>`: a patch release that reaches every caller through
   Dependabot. A new actionlint can report findings an older one didn't; say so in the description if its release
   notes add checks.

The `actionlint` check on the pull request runs the action with the new version on this repository's workflows; the
`Test` workflow checks that it still fails on a workflow with an error.

## Lifecycle copies

Copied from [github-actions-template](https://github.com/nephosolutions/github-actions-template), which is their
canonical source; a change to one is made there first. `.github/workflows/test.yaml` is this repository's own: it
checks that the action fails on a workflow with an error.

| File | What it does |
|------|--------------|
| `.github/workflows/pull-request.yaml` | Job **Pull Request Check**: the pull request's title is a Conventional Commit (or GitHub's `Revert "…"`), its description has a *Why* and a *What* section and at least 30 characters besides them. Bots are exempt from the description check, not the title check. |
| `.github/workflows/lint.yaml` | Jobs **actionlint** (lints the workflows, here with this action from the pull request's checkout, `uses: ./`) and **YAML Lint** (lints every YAML file against `.yamllint`, with [github-action-yamllint](https://github.com/nephosolutions/github-action-yamllint) pinned by SHA). |
| `.github/workflows/release.yaml` | Job **Release Please**: opens the release pull request and tags `vX.Y.Z`, as the repository's own release App. Skipped on template repositories. |
| `.github/dependabot.yml` | Weekly grouped update of the action pins, prefix `deps`, a 7-day cooldown except for `nephosolutions/*`. |
| `.github/CODEOWNERS` | `@nephosolutions/github-actions-maintainers` owns everything. |
| `.github/pull_request_template.md` | The *Why* and *What* sections the Pull Request Check asks for. |
| `.github/actionlint.yaml`, `.yamllint`, `.editorconfig` | Linter and editor settings. |
| `release-please-config.json`, `.release-please-manifest.json` | One package at the root, tags `vX.Y.Z` from 1.0.0, one `CHANGELOG.md`. Changes under `.github/` cut no release. |
| `REUSE.toml`, `LICENSES/Apache-2.0.txt` | Copyright and license of the files without an SPDX header (this README, the pull request template, the two JSON files, the `CHANGELOG.md` release-please creates), and the license text where [REUSE](https://reuse.software) looks for it. `LICENSE` holds the same text for GitHub. |

`Pull Request Check`, `actionlint` and `YAML Lint` are the required checks on `main`, set in the organization's
repository settings (managed as code) on the template and every repository generated from it; this repository also
requires `Findings fail the action`, the job of `.github/workflows/test.yaml`. They are the job names, so rename a job
there first.

## Release App

The release job (`.github/workflows/release.yaml`) runs release-please as a GitHub App of this repository's own,
never with `GITHUB_TOKEN`:

- **Why an App:** a pull request opened with `GITHUB_TOKEN` doesn't start its checks until a maintainer approves them,
  so the release pull request's required checks would wait. And the tag ruleset below rejects tags from anyone else.
- **Why one per repository:** an App's private key can mint a token for every repository the App is installed on.
  With a shared App, anyone who can change a workflow in one repository could tag a release in another.

What the job needs:

1. **The App:** installed only on this repository, webhook off, with these repository permissions and no access to
   anything else:

   | Permission | Access | Used for |
   |------------|--------|----------|
   | Contents | Read and write | The release commit, tags and releases |
   | Pull requests | Read and write | The release pull request |
   | Issues | Read and write | release-please's labels (`autorelease: pending` / `tagged`) |
   | Metadata | Read-only | Always required |

   Deliberately no **Workflows** permission: with it, a leaked token could add a workflow that grants itself any
   `GITHUB_TOKEN` scope, OIDC included. release-please doesn't need it. The job requests exactly the three permissions
   above for its token, so an App without one of them fails when the token is created.
2. **The client ID** as the repository variable `RELEASE_PLEASE_CLIENT_ID`. It isn't secret.
3. **The private key** as the secret `RELEASE_PLEASE_PRIVATE_KEY` of an environment named `release` that only `main`
   may deploy from, admins included. Never as a repository secret: that reaches workflows on any branch, so anyone
   with push could mint an App token there.
4. **A ruleset covering all tags** (creation, update, deletion) whose only bypass actor besides admins is the App, so
   only merged code releases.

Until all of this is set up, the job fails on every push to `main` with a pointer to this section.

Maintainers in the nephosolutions organization follow its internal runbook for this setup.

## Versions

The repository is released as a whole by [release-please](https://github.com/googleapis/release-please): tags
`vX.Y.Z` from 1.0.0 on, one `CHANGELOG.md`. Pull requests are squash-merged, so the pull request's title is the
commit message release-please reads; the Pull Request Check makes sure it's a Conventional Commit.

| Commit | Release | Use for |
|--------|---------|---------|
| `feat:` | minor | a new optional input or output, new behaviour that passes what passed before |
| `fix:` | patch | a fix |
| `deps:` | patch | updates of what callers run, such as a new actionlint. Dependabot uses this prefix, so callers receive security fixes. |
| `feat!:`, `fix!:` or a `BREAKING CHANGE:` footer | major | an incompatible change of the [Interface](#interface) |
| `ci:`, `docs:`, `chore:`, `refactor:`, `style:`, `test:`, `build:` | none | the rest; not listed in the changelog |

**Dependabot `deps` bumps of the repository's own CI** cut no release: `release-please-config.json` excludes
`.github` from the package. A hand-made `deps:` bump of actionlint in `action.yml` does
([Updating actionlint](#updating-actionlint)).

**No release loops:** the action itself uses no other action. This repository's CI uses github-action-yamllint, whose
CI uses this action, but Dependabot's bumps of those pins touch only `.github/`, which neither repository releases, so a
release of one never cuts a release of the other. This repository's own CI runs this action from the checkout
(`uses: ./`), which tests each pull request's change rather than the previous release.

### Reviewing a Dependabot pull request

The diff shows only the new SHA and version comment. Open the compare link in the pull request's description (or
`https://github.com/<owner>/<repo>/compare/<old-sha>...<new-sha>`) and read what changed in the action itself, and its
release notes; for a major update, check what callers must change. Never auto-merge the update of an action or
workflow that receives a secret or `id-token: write`.

## Contributing

- Branch off `main` and open a pull request with a Conventional Commit title and the template's *Why* and *What*.
  `main` takes changes only through a pull request that passes the required checks and has a code owner's approval
  of its last push; a new push dismisses earlier approvals. Pull requests are squash-merged. Admins can bypass the
  rules, but only through a pull request, where the bypass stays visible.
- Pin every action to a full commit SHA with its version as a comment, and run jobs on a fixed runner image
  (`ubuntu-26.04`), not `ubuntu-latest`.
- Give every workflow `permissions: {}` at the top, and each job only what it needs.
- Pass values into `run:` scripts through `env:`, never as `${{ }}` expressions inside the script.
- No job fails as its intended result: a negative test asserts the expected failure inside a job that itself
  succeeds (a step with `continue-on-error: true` and a check of its `outcome`), so every check on a pull request is
  green when the change is right.
- Never `pull_request_target`, and never `workflow_run` with secrets: both run with the base repository's secrets on
  code a pull request can influence.
- Run `actionlint` and `yamllint .` before pushing, the same as CI: errors fail, warnings (line length) only show.
  `.yamllint` exempts `.github/workflows/` from `line-length`: pinned `uses:` lines don't fit 120 characters, and
  actionlint checks those files.
