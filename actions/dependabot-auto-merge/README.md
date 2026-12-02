# Dependabot auto-merge

Enable squash auto-merge on Dependabot pull requests whose update type is
allowed. The action does **not** approve pull requests. GitHub merges the pull
request after the caller's branch rules are satisfied, including required
reviews and status checks.

The action does nothing unless the event is `pull_request` and both the actor
and the pull request author are `dependabot[bot]`. It then reads the update type
with [`dependabot/fetch-metadata`](https://github.com/dependabot/fetch-metadata)
and runs `gh pr merge --auto --squash` when the type is allowed.

## Usage

```yaml
name: Dependabot auto-merge
on: pull_request

permissions:
  contents: write
  pull-requests: write

jobs:
  dependabot:
    if: github.repository_owner == 'microsoft' && github.actor == 'dependabot[bot]'
    runs-on: ubuntu-latest
    steps:
      - uses: microsoft/vscode-python-ci/actions/dependabot-auto-merge@<reviewed-commit-sha>
```

No checkout is needed. The job-level `if` avoids starting a runner for other
pull requests and forks; the action repeats the Dependabot check itself.

The caller repository must allow auto-merge. GitHub gives Dependabot-triggered
workflows a read-only `GITHUB_TOKEN` unless the workflow grants the permissions
above.

## Inputs

| Input          | Default                                                                                | Description                                                            |
| -------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `github-token` | `${{ github.token }}`                                                                  | Token that can read the pull request and enable auto-merge.            |
| `update-types` | `version-update:semver-major version-update:semver-minor version-update:semver-patch` | Space-separated update types to auto-merge, as reported by Dependabot. |

For example, use `update-types: version-update:semver-minor version-update:semver-patch`
to leave major updates for manual merging. Updates without a semver type, such
as Git submodule bumps, are never auto-merged.

## Outputs

| Output        | Description                                                      |
| ------------- | ---------------------------------------------------------------- |
| `update-type` | Update type reported by Dependabot, empty if unknown or skipped. |
| `enabled`     | `true` if auto-merge was enabled, otherwise `false`.             |

## Validation

[smoke-dependabot-auto-merge-action.yml](../../.github/workflows/smoke-dependabot-auto-merge-action.yml)
runs the action on events not created by Dependabot and verifies that it skips
without calling GitHub. Enabling auto-merge can only be exercised on real
Dependabot pull requests in caller repositories.
