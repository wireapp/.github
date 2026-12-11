# .github
Github Organisation Workflows

## Generate Changelog Workflow

This workflow will automaticaly attach a changelog to a Github release whenever a new [Semantic Versioning](https://semver.org) tag starting with `v` is created in a repository.

### Usage 

The changelog is built from [Semantic Commit Messages](https://sparkbox.com/foundry/semantic_commit_messages).
Therefore, your commit messages have to be in this format:

```
type(category): description [flags]
```

Where type is one of the following:

- `breaking`
- `build`
- `ci`
- `chore`
- `docs`
- `feat`
- `fix`
- `other`
- `perf`
- `refactor`
- `revert`
- `style`
- `test`

Where flags is an optional comma-separated list of one or more of the following (must be surrounded in square brackets):

- `breaking`: alters `type` to be a breaking change

And category can be anything of your choice. If you use a type not found in the list (but it still follows the same format of the message), it'll be grouped under other.

E.g.:

`feat(messaging): Add support for sending images [breaking]`


### Set up

To add this action click on `Actions` in the top bar of the target repository, scroll to `Workflows created by Wire Swiss GmbH` and click `Set up this workflow`.

## Label Pull Request Workflow

This workflow will automaticaly add labels to a pull reques based on it's title. Therefore the title must follow [Semantic Commit Messages](https://sparkbox.com/foundry/semantic_commit_messages).

### Set up

#### Step 1

Add this action but clicking on `Actions` in the top bar of the target repository, scroll to `Workflows created by Wire Swiss GmbH` and click `Set up this workflow`.

### Step 2

In the `.github` folder in your repo, create a file called `labeler.yml` like the following:

```yml
# Types. This are lables such as `type: feature` 
'type: refactoring 🛠':
  title: '^refactor(\(.+\))?:.*'
'type: bug / fix 🐞':
  title: '^(run)?fix(\(.+\))?:.*'
'type: chore 🧹':
  title: '^chore(\(.+\))?:.*'
'type: documentation 📋':
  title: '^docs(\(.+\))?:.*'
'type: feature / request ✨':
  title: '^feat(\(.+\))?:.*'
'type: test 👷':
  title: '^test(\(.+\))?:.*'

# Sizes. Based on the amount of line changed
'👕 size: XS':
  size-below: 10
'👕 size: S':
  size-above: 9
  size-below: 100
'👕 size: M':
  size-above: 99
  size-below: 300
'👕 size: L':
  size-above: 299
  size-below: 500
'👕 size: XL':
  size-above: 499
  size-below: 1000
'👕 size: XXL':
  size-above: 999

# Components. Depens on the files that are changed.
'comp: FooBar':
  files:
    - 'bin/foobar/.*'
'comp: Readme':
  files:
   - 'README.md'
```

The workflow uses the repository's own `GITHUB_TOKEN`, so no bot token is needed.

## Lint and Link PRs to JIRA

Use the reusable workflow in this repo instead of the base action.

### Setup (Reusable Workflow)

Create a workflow in your repository that calls the reusable workflow from this repo:

```yml
name: Link and Lint PR with Jira Ticket Number

on:
  pull_request:
    types: [opened, edited, synchronize, reopened, ready_for_review]

jobs:
  link-jira:
    uses: wireapp/.github/.github/workflows/jira-link-pr-reusable.yml@main
    with:
      # Optional: override defaults below
      # jira-base-url: https://wearezeta.atlassian.net
      # version-name: ''            # omit or leave empty to skip compare
      # fix-version-regex: '(?:^|[\s\-_])(v?\d+\.\d+(?:\.\d+)?(?:[\-\+][\w\.\-]*)?)'
      # fix-version-wildcards: 'Not applicable'
      # skip-branches: '^(production-release|main|master|release\/v\d+)$'
      # skip-actors: 'dependabot[bot],AndroidBob'
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}
      # Map your org/repo secret containing the Jira token
      jira-token: ${{ secrets.OTTO_THE_BOT_JIRA_TOKEN }}
```

Notes:
- `version-name` is optional. If omitted or empty, the workflow will not pass `compare-fix-version` to the underlying action.
- `fix-version-wildcards` defaults to `Not applicable` and can be overridden to match your Jira fix-version wildcard value(s).

### Example

See https://github.com/wireapp/this-is-a-test/pull/2

![example-pr](assets/link-to-jira.png)


## Lint the title of a PR according to Semantic Commit messages

For a complete description see https://github.com/marketplace/actions/semantic-pull-request

### Setup

To add this action click on `Actions` in the top bar of the target repository, scroll to `Workflows created by Wire Swiss GmbH` and click `Set up this workflow`.


## Automatic cherry-pick from release candidate to TARGET_BRANCH

This workflow cherry-picks PRs merged into `release/candidate` to `develop`, using [wireapp/action-auto-cherry-pick](https://github.com/wireapp/action-auto-cherry-pick).
It is triggered whenever a pull request is merged into `release/candidate`.

The action performs the following steps:
1. Checkout the merged PR.
2. If `submodules-target-branch` is set, fast-forward all submodules to the latest version of that branch and squash the update into the merged PR's commit.
3. Cherry-pick the commit to a new branch based on `develop`.
4. If any conflicts arise during the cherry-pick, they are committed.
5. Push the branch and create a pull request against `develop`.

**Note**: The action cherry-picks a single commit, so PRs into `release/candidate` must be squash-merged.

To cherry-pick to a different branch, change the `target-branch` input.
See the [action's README](https://github.com/wireapp/action-auto-cherry-pick#readme) for all inputs.
