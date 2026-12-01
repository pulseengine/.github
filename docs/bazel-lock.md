# MODULE.bazel.lock on Dependabot PRs

A Dependabot cargo PR in a Bazel repo changes `Cargo.lock`, which makes
`MODULE.bazel.lock` stale; with `--lockfile_mode=error` the PR stays red until
someone regenerates the lock by hand. Two reusable workflows in this repository
do it instead:

| workflow | runs | token | what it does |
|---|---|---|---|
| `bazel-lock-check.yml` | on the PR (`pull_request`) | read-only | `bazel mod deps --lockfile_mode=error`; if stale, regenerates the lock and uploads it as the artifact `module-bazel-lock` (`module-bazel-lock-<dir>` for a subdirectory), then fails |
| `bazel-lock-push.yml` | after the check (`workflow_run`), in the base repository | the lock App's, minted per run | checks the PR and the artifact, then commits the lock to the Dependabot branch |

The check executes the PR's code: `bazel mod deps` evaluates module extensions,
which can come from the updated dependencies. So the check path gets **no
secrets and no write token**. Its caller must never write `secrets: inherit` or
pass the App secrets; the self-test fails if `bazel-lock-check.yml` or the check
caller template below mentions either.

The push job runs **nothing from the PR**: no checkout, no `bazel`, no script
from the PR's tree. It downloads the artifact into an empty temporary directory,
validates it, reads the branch's current lock through the contents API, and
sends the artifact's bytes. It refuses unless:

- the PR is authored by `dependabot[bot]`, lives in this repository and sits on a `dependabot/` branch;
- the branch still points at the commit the check ran on;
- the artifact holds exactly one regular file, `MODULE.bazel.lock`, not a symlink, at most 50 MB;
- the target path already holds a lock on the branch.

It then mints a token for this one repository with `contents: write` and commits
through the GraphQL `createCommitOnBranch` mutation, which writes that one path
and nothing else. The commit is signed by GitHub and is refused if the branch
moved. A commit made with the App's token starts the PR's workflows again,
which a `GITHUB_TOKEN` push would not.

**The pushed lock is not an approval.** Its content is as untrusted as the
dependency update itself: a lock can name any URL with a matching hash. The
commit goes through the PR's full CI and merge-on-green like any other commit,
and that is the gate.

`bazel-lock-selftest.yml` checks the two rules above statically, and runs the
push job's Guard and Compare steps, extracted from the shipped file, against 14
planted cases (4 accepted, 10 refused, each refused case with its own reason).

## One-time setup (organisation owner)

Create a GitHub App (Organisation settings → Developer settings → GitHub Apps → New):

| setting | value |
|---|---|
| name | `pulseengine-bazel-lock` |
| homepage URL | `https://github.com/pulseengine` |
| webhook | **Active: off** (no URL, no secret) |
| repository permissions | **Contents: Read and write**; everything else No access (Metadata: read-only is mandatory and set automatically) |
| organisation and account permissions | none |
| subscribe to events | none |
| where can it be installed | only on this account |

Then:

1. Generate a private key (App page → Private keys) and note the App ID.
2. Install the App on the organisation, **Only select repositories**: the Bazel repos that use these workflows.
3. Add two organisation secrets, visible to those repositories, in **both** stores:
   Settings → Secrets and variables → **Actions**, and → **Dependabot**
   (a run started by Dependabot reads the Dependabot store):

   | secret | value |
   |---|---|
   | `BAZEL_LOCK_APP_ID` | the App ID |
   | `BAZEL_LOCK_APP_PRIVATE_KEY` | the full `.pem` contents |

## Per repository

Two caller workflows (pin `@<sha>` of this repository):

```yaml
# .github/workflows/bazel-lock.yml
# This job runs the PR's code: give it no App key and no write token.
name: bazel lock check
on:
  pull_request:
    paths: ["MODULE.bazel", "MODULE.bazel.lock", "**/Cargo.toml", "**/Cargo.lock"]
permissions:
  contents: read
jobs:
  lock:
    uses: pulseengine/.github/.github/workflows/bazel-lock-check.yml@<sha>
    # with: { working-directory: ".", setup-nix: true }
```

```yaml
# .github/workflows/bazel-lock-push.yml
name: bazel lock push
on:
  workflow_run:
    workflows: ["bazel lock check"]
    types: [completed]
permissions:
  actions: read
  contents: read
  pull-requests: read
jobs:
  push:
    if: >-
      github.event.workflow_run.event == 'pull_request' &&
      github.event.workflow_run.conclusion == 'failure' &&
      github.event.workflow_run.actor.login == 'dependabot[bot]'
    uses: pulseengine/.github/.github/workflows/bazel-lock-push.yml@<sha>
    secrets:
      app-id: ${{ secrets.BAZEL_LOCK_APP_ID }}
      app-private-key: ${{ secrets.BAZEL_LOCK_APP_PRIVATE_KEY }}
```

`workflow_run` triggers only from the default branch's copy of the push
workflow, so it takes effect after it is merged there.

Known effect: once a commit from someone else is on a Dependabot branch,
Dependabot stops rebasing that PR on its own; `@dependabot recreate` starts it
over (and the lock is regenerated again).
