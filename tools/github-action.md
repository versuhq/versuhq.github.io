# GitHub Action

Versu GitHub Action automates versioning in your CI/CD pipeline.

## Basic Usage

Add to your GitHub Actions workflow:

```yaml
- uses: versuhq/versu@v6
```

## Inputs

| Input | Description | Required | Default |
| ------- | ------------- | ---------- | --------- |
| `prerelease-mode` | Enable prerelease mode for generating pre-release versions. | No | `false` |
| `prerelease-id` | Custom identifier for pre-release versions (e.g., `alpha`, `beta`). | No | `alpha` |
| `bump-unchanged` | Bump version even if there are no changes since the last release. | No | `false` |
| `add-build-metadata` | Add the short SHA of the commit the run builds from as build metadata (e.g., `1.0.0+abc1234`). | No | `false` |
| `timestamp-versions` | Use timestamp-based pre-release identifiers (e.g., `1.1.0-alpha.20240101.1234.0`). Requires `prerelease-mode`. | No | `false` |
| `append-snapshot` | Append `-SNAPSHOT` to the version (e.g., `1.0.0-SNAPSHOT`). Can't be combined with `add-build-metadata` when the adapter supports snapshots. | No | `false` |
| `create-tags` | Automatically create Git tags for the new version. | No | `true` |
| `generate-changelog` | Generate a changelog based on commits since the last version. | No | `true` |
| `generate-release-notes` | Generate release notes summarizing all changes. | No | `true` |
| `push-changes` | Push version changes and tags to the remote repository. | No | `true` |
| `dry-run` | Run the action without making any changes (for testing). | No | `false` |
| `commit-release-notes` | Whether to commit generated release notes. | No | `false` |
| `adapter` | Specify a custom adapter for versioning. | No | (none) |
| `changelog-filename` | Filename for generated changelog. | No | `CHANGELOG.md` |
| `release-notes-filename` | Filename for generated release notes. | No | `RELEASE.md` |
| `strip-module-prefix` | Strip the module name from tags when the project has a single module. | No | `false` |
| `tag-version-prefix` | Prefix to add to tag versions (e.g., `v`). | No | (empty) |
| `tag-prereleases` | Tag pre-release versions too (e.g., `v1.2.0-rc.1`). `-SNAPSHOT` versions are never tagged. See [Tagging Pre-releases](/guide/config/prerelease#tagging-pre-releases). | No | `false` |
| `mode` | `full` does everything in one step. `prepare` writes versions, changelogs and release notes without any git operations; `finalize` then commits, pushes and tags. See [Two-Stage Release](/guide/advanced/two-stage-release). | No | `full` |
| `working-directory` | Directory of the project to version, relative to the workspace. See [Project in a Subdirectory](#project-in-a-subdirectory). | No | `.` |
| `state-file` | Release state file shared by `prepare` and `finalize`. | No | `.git/versu/release-state.json` |
| `create-releases` | Create a GitHub release for each created tag (`full` and `finalize` modes). See [GitHub Releases and Publishing](#github-releases-and-publishing). | No | `false` |
| `exclude-from-release` | Module names that get no GitHub release, separated by commas or newlines. Their tags are still created. | No | (empty) |
| `draft-releases` | Create the GitHub releases as drafts, for a later job to publish. See [Draft Releases](#draft-releases). | No | `false` |
| `release-name` | Title of each GitHub release: a template with the placeholders `{tag}`, `{version}` and `{module}` (the module's name), e.g. `Acme {version}`. | No | `{tag}` |
| `github-token` | Token used to create GitHub releases. Releases created with the default token start no workflows, so publishing on `on: release` needs another token. See [When You Need a Token](#when-you-need-a-token). | No | The workflow's `GITHUB_TOKEN` |

## Outputs

| Output | Description |
| -------- | ------------- |
| `bumped` | Indicates whether a version bump was performed (`true` or `false`). |
| `discovered-modules` | A JSON array of every module found in the repository. |
| `changed-modules` | A JSON array of modules that were changed and had their versions bumped, with `id`, `name`, `from`, `to`, `bumpType` and `tagName`. |
| `created-tags` | A JSON array of Git tags that were created during the versioning process. |
| `changelog-paths` | A JSON array of file paths where changelogs were generated or updated. |
| `release-notes-paths` | A JSON array of file paths where release notes were generated. |
| `state-file` | Path of the saved release state (`prepare` mode only; empty in dry-run). |
| `created-releases` | A JSON array of `{ moduleId, tag, id, url, draft }` of the GitHub releases created (with `create-releases`). A draft's `url` only works until the draft is published. Its `id` and `tag` stay the same. |

## Examples

### Basic Release Workflow

```yaml
name: Release

on:
  push:
    branches:
      - main

permissions:
  contents: write # Required to push commits and tags

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v7
        with:
          fetch-depth: 0  # Full history for commit analysis

      #### Setup Project Requirements ########

      # Add any additional setup steps here
      # such as installing dependencies or
      # configuring the environment.

      #######################################
      
      - name: Setup Node
        uses: actions/setup-node@v7
        with:
          node-version: 24

      # Install Plugin for your project type (e.g., Gradle, etc.)
      - name: Install Versu Gradle Plugin
        run: npm i -g @versu/plugin-gradle

      - name: Run Versu
        uses: versuhq/versu@v6

      # Note: The above step will automatically
      # create tags and push changes by default.

      # To create GitHub releases or publish to a
      # package registry, see GitHub Releases and
      # Publishing below.
```

### Project in a Subdirectory

Versu versions the project at the root of the workspace. When the build lives in a subdirectory, such as a Gradle project in `api/` next to a frontend in `web/`, point `working-directory` at it:

```yaml
      - name: Run Versu
        uses: versuhq/versu@v6
        with:
          working-directory: api
```

The path is relative to the workspace. Changelogs, release notes and a relative `state-file` are written under it, and only commits and uncommitted changes under it count towards the version and the release commit. A step's `env` can't do this by setting `GITHUB_WORKSPACE`, because the runner overrides it.

Tags are the exception: they belong to the whole repository, and Versu takes the highest one that matches its tag name as the last release. When another project in the repository is versioned too, give each one its own `tag-version-prefix` (`api-v` and `web-v`, for example), so the projects don't read each other's tags as their last release.

### GitHub Releases and Publishing

The action can create a GitHub release for each tag it creates:

```yaml
permissions:
  contents: write # Push commits and tags, create releases

# ...

      - name: Run Versu
        uses: versuhq/versu@v6
        with:
          create-releases: true
```

Each release is titled after its tag, with the module's release notes as the body, or GitHub's generated notes when there are none. Set `release-name` to title them differently: `{tag}`, `{version}` and `{module}` are replaced with the release's tag, version and module name, so `release-name: "Acme {version}"` gives "Acme 0.10.0". An unknown placeholder fails the run before anything is released. A release whose version has a pre-release part, such as `1.2.0-rc.1` with `tag-prereleases`, is marked as a GitHub pre-release. To skip modules, list their names in `exclude-from-release`.

Releases are created in `full` and `finalize` modes, after the tags are pushed. In a two-stage release, the release inputs go on the `finalize` step. A dry run only logs the releases it would create, with their titles. If a release fails, the action still attempts the rest, sets `created-releases`, and then fails, listing what went wrong.

To publish, run a separate workflow at each tag the release creates. Tags pushed, and releases created, with the default `GITHUB_TOKEN` start no workflows, but dispatches do. So the release job dispatches the publish workflow once per tag in the `created-tags` output, with no secret:

```yaml [.github/workflows/release.yml]
permissions:
  contents: write # Push commits and tags, create releases
  actions: write # Dispatch the publish workflow

# ...

      - name: Run Versu
        id: versu
        uses: versuhq/versu@v6
        with:
          create-releases: true

      # Runs even when a GitHub release failed: the tags are pushed by then
      - name: Dispatch publishing
        if: ${{ !cancelled() && steps.versu.outputs.created-tags != '' }}
        env:
          GH_TOKEN: ${{ github.token }}
          GH_REPO: ${{ github.repository }}
          TAGS: ${{ steps.versu.outputs.created-tags }}
        run: |
          for tag in $(echo "$TAGS" | jq -r '.[].tag'); do
            gh workflow run publish.yml --ref "$tag"
          done
```

```yaml [.github/workflows/publish.yml]
name: Publish

on:
  workflow_dispatch:

jobs:
  publish:
    runs-on: ubuntu-latest
    # Only at a release tag
    if: startsWith(github.ref, 'refs/tags/v')
    permissions:
      contents: read
      id-token: write # npm trusted publishing
    steps:
      - uses: actions/checkout@v7 # checks out the tag

      - uses: actions/setup-node@v7
        with:
          node-version: 24
          registry-url: "https://registry.npmjs.org"

      - run: npm ci
      - run: npm publish --access public
```

The job authenticates with npm through [trusted publishing](https://docs.npmjs.com/trusted-publishers), so it needs no token: add the repository and `publish.yml` as a trusted publisher of the package on npmjs.com. To publish a release again, run the workflow by hand at its tag: `gh workflow run publish.yml --ref v1.2.3`.

In a monorepo, each tag gets its own run. Check each published package's tag in the `if:` (`startsWith(github.ref_name, '@acme/core@')`, joined with `||`) and derive the package from `github.ref_name`. Runs for different tags run in parallel, so their order isn't guaranteed.

A publish job in the release workflow itself (`needs:`) works without a secret too. The trusted publisher then names the release workflow, and a failed publish means rerunning the release.

#### When You Need a Token

The release job needs a token other than `GITHUB_TOKEN` in only two cases:

- **The default branch requires pull requests or status checks.** The release commit is pushed to the branch that ran, and `GITHUB_TOKEN` can't be put on the bypass list of branch protection or rulesets. Rules that only block deleting the branch or force pushes to it don't need a token.
- **The publish workflow runs on `on: push: tags` or `on: release`.** Pass the token to `actions/checkout` (`token:`) for the tag pushes, and as `github-token` for the releases. The action pushes with the checkout's credentials, one tag at a time and dependencies first, so each tag gets its own push event. Drop the dispatch step, or each tag is published twice.

Prefer a GitHub App token. It is minted for each run, limited to the repository and `contents: write`, and expires within an hour. Keep the App's key in an environment that only the default branch can deploy to, so workflows on other branches can't read it:

```yaml [.github/workflows/release.yml]
jobs:
  release:
    runs-on: ubuntu-latest
    environment: release # deployment branches: the default branch only
    steps:
      - uses: actions/create-github-app-token@v3
        id: app-token
        with:
          client-id: ${{ vars.RELEASE_APP_CLIENT_ID }}
          private-key: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}
          permission-contents: write

      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
          token: ${{ steps.app-token.outputs.token }}
```

When the branch rules are the reason for the token, add the App to their bypass list. A fine-grained personal access token (_Contents: read and write_ on this repository only, with an expiry) works the same way, but it acts as its owner, so use one only when an App isn't an option.

With a token on the checkout, the release commit's push starts workflows too. If the release workflow runs on pushes to the branch, skip Versu's own commits with `if: github.event_name != 'push' || !startsWith(github.event.head_commit.message, 'chore(release)')`.

#### Draft Releases

When the publish job attaches files to the release, such as installers that take a while to build, create the releases as drafts and publish each one once its files are uploaded. Until then, the release is hidden from anything that reads the repository's releases, such as an auto-updater:

```yaml [.github/workflows/release.yml]
      - name: Run Versu
        id: versu
        uses: versuhq/versu@v6
        with:
          create-releases: true
          draft-releases: true
          release-name: "Acme {version}"

      # ... then the "Dispatch publishing" step above
```

```yaml [.github/workflows/publish.yml]
name: Publish

on:
  workflow_dispatch:

jobs:
  publish:
    runs-on: ubuntu-latest
    if: startsWith(github.ref, 'refs/tags/v')
    permissions:
      contents: write # Upload assets and publish the release
    steps:
      - uses: actions/checkout@v7 # checks out the tag

      # Needed only when this workflow runs on tag pushes instead
      - name: Wait for the draft release
        env:
          GH_TOKEN: ${{ github.token }}
          GH_REPO: ${{ github.repository }}
          TAG: ${{ github.ref_name }}
        run: |
          for i in $(seq 30); do
            gh release view "$TAG" > /dev/null 2>&1 && exit 0
            sleep 10
          done
          echo "No release for $TAG after 5 minutes" >&2
          exit 1

      - run: npm ci && npm run dist # builds the installers into dist/

      - name: Upload the installers and publish the release
        env:
          GH_TOKEN: ${{ github.token }}
          TAG: ${{ github.ref_name }}
        run: |
          gh release upload "$TAG" dist/* --clobber
          gh release edit "$TAG" --draft=false
```

This job builds on Linux. Installers for macOS or Windows need their own jobs on those runners, each uploading its files before one last job publishes the release.

The release job dispatches publishing only after Versu has created the drafts, so each draft is there when its publish run starts. When the publish workflow runs on tag pushes instead, it waits for its draft, because Versu pushes all the tags first and then creates the drafts. A later job in the release workflow can also find each draft by its `id` in the `created-releases` output. A draft's `url` there only works until the draft is published.

### Development Workflow

```yaml
name: Development

on:
  pull_request:
    branches:
      - develop

jobs:
  development:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v7
        with:
          # Full history for commit analysis
          fetch-depth: 0

      #### Setup Project Requirements ########

      # Add any additional setup steps here
      # such as installing dependencies or
      # configuring the environment.

      #######################################
      
      - name: Setup Node
        uses: actions/setup-node@v7
        with:
          node-version: 24

      # Install Plugin for your project type (e.g., Gradle, etc.)
      - name: Install Versu Gradle Plugin
        run: npm i -g @versu/plugin-gradle

      - name: Run Versu in Development Mode
        uses: versuhq/versu@v6
        with:
          bump-unchanged: true
          append-snapshot: true
          create-tags: false
          push-changes: false
          generate-changelog: false

      # Add any additional steps here, such as
      # building the project, running tests, etc.
```

## Troubleshooting

### Action Not Found

Make sure you're using the correct action name:

```yaml
uses: versuhq/versu@v6  # Correct
uses: versu@v6           # Wrong
```

### No Fetch Depth

Always include full history:

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0  # Important!
```

### Permission Issues

Ensure workflow has necessary permissions:

```yaml
permissions:
  contents: write
  actions: write # Only when the job dispatches the publish workflow
```

If the push of the release commit is rejected, the branch requires pull requests or status checks. See [When You Need a Token](#when-you-need-a-token).

### Publish Workflow Doesn't Run

- With dispatch: check that the release job has `actions: write` and the "Dispatch publishing" step. A run that is skipped means the publish job's `if:` doesn't match the tag names.
- With `on: push: tags` or `on: release`: the release job must push and create releases with a token other than `GITHUB_TOKEN`.

## Next Steps

- [CLI Tool](/tools/cli) - Local versioning
- [Configuration](/guide/config/configuration-file) - Customize behavior

---

Questions? Check [GitHub Discussions](https://github.com/versuhq/versu/discussions) or open an [issue](https://github.com/versuhq/versu/issues).
