# GitHub Action

Versu GitHub Action automates versioning in your CI/CD pipeline.

## Basic Usage

Add to your GitHub Actions workflow:

```yaml
- uses: versuhq/versu@v4
```

## Inputs

| Input | Description | Required | Default |
| ------- | ------------- | ---------- | --------- |
| `prerelease-mode` | Enable prerelease mode for generating pre-release versions. | No | `false` |
| `prerelease-id` | Custom identifier for pre-release versions (e.g., `alpha`, `beta`). | No | `alpha` |
| `bump-unchanged` | Bump version even if there are no changes since the last release. | No | `false` |
| `add-build-metadata` | Add build metadata to the version (e.g., `1.0.0+build.123`). | No | `false` |
| `timestamp-versions` | Use timestamp-based pre-release identifiers (e.g., `1.1.0-alpha.20240101.1234.0`). Requires `prerelease-mode`. | No | `false` |
| `append-snapshot` | Append `-SNAPSHOT` to the version (e.g., `1.0.0-SNAPSHOT`). | No | `false` |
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
| `mode` | `full` does everything in one step. `prepare` writes versions, changelogs and release notes without any git operations; `finalize` then commits, pushes and tags. See [Two-Stage Release](/guide/advanced/two-stage-release). | No | `full` |
| `state-file` | Release state file shared by `prepare` and `finalize`. | No | `.git/versu/release-state.json` |
| `create-releases` | Create a GitHub release for each created tag (`full` and `finalize` modes). See [GitHub Releases and Publishing](#github-releases-and-publishing). | No | `false` |
| `exclude-from-release` | Module names that get no GitHub release, separated by commas or newlines. Their tags are still created. | No | (empty) |
| `publish-workflow` | Workflow file to dispatch once per release, at its first created tag (`full` and `finalize` modes), with the modules to publish as its `modules` input. See [GitHub Releases and Publishing](#github-releases-and-publishing). | No | (empty) |
| `exclude-from-publish` | Module names left out of the publish workflow's `modules` input, separated by commas or newlines. | No | (empty) |
| `github-token` | Token used to create releases and dispatch the publish workflow. | No | The workflow's `GITHUB_TOKEN` |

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
| `created-releases` | A JSON array of `{ moduleId, tag, url }` of the GitHub releases created (with `create-releases`). |
| `dispatched-workflows` | A JSON array of `{ workflow, ref, modules }` of the publish workflow dispatched, with at most one entry (with `publish-workflow`). |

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
        uses: actions/setup-node@v6
        with:
          node-version: 24

      # Install Plugin for your project type (e.g., Gradle, etc.)
      - name: Install Versu Gradle Plugin
        run: npm i -g @versu/plugin-gradle

      - name: Run Versu
        uses: versuhq/versu@v4

      # Note: The above step will automatically
      # create tags and push changes by default.

      # Tags pushed with GITHUB_TOKEN don't trigger
      # other workflows. To create GitHub releases or
      # publish to a package registry, see
      # GitHub Releases and Publishing below.
```

### GitHub Releases and Publishing

The action can create a GitHub release for each tag it creates, and dispatch a publish workflow for it:

```yaml
permissions:
  contents: write # Push commits and tags, create releases
  actions: write  # Dispatch the publish workflow

# ...

      - name: Run Versu
        uses: versuhq/versu@v4
        with:
          create-releases: true
          publish-workflow: publish.yml
```

- **Releases**: each release is named after its tag, with the module's release notes as the body, or GitHub's generated notes when there are none. To skip modules, list their names in `exclude-from-release`.
- **Publishing**: tags pushed with `GITHUB_TOKEN` don't trigger `on: push: tags` workflows, so the action runs `workflow_dispatch` on `publish-workflow`, once per release, at its first created tag. Every tag of a release is on the same release commit, so the publish workflow checks out the whole release.

The publish workflow gets the released modules to publish as its `modules` input: a JSON array of `{ name, version, tag }`, with dependencies first, since Versu orders a release's modules by their dependencies. It must declare that input. To leave modules out, list their names in `exclude-from-publish`; when no module is left, the workflow isn't dispatched.

```yaml [.github/workflows/publish.yml]
name: Publish

on:
  workflow_dispatch:
    inputs:
      modules:
        description: "Modules to publish, dependencies first (JSON, set by Versu)"
        required: true

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7 # checks out the release

      - uses: actions/setup-node@v6
        with:
          node-version: 24
          registry-url: "https://registry.npmjs.org"

      - run: npm ci

      # A single-package repository can simply run `npm publish`
      - name: Publish the released packages
        env:
          MODULES: ${{ inputs.modules }}
        run: |
          for name in $(jq -r '.[].name' <<< "$MODULES"); do
            npm publish --workspace "$name" --access public
          done
```

Both run in `full` and `finalize` modes, after the tags are pushed. In a dry run, the action only logs what it would do. If a release or dispatch fails, the action still attempts the rest, sets `created-releases` and `dispatched-workflows`, and then fails, listing what went wrong.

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
        uses: actions/setup-node@v6
        with:
          node-version: 24

      # Install Plugin for your project type (e.g., Gradle, etc.)
      - name: Install Versu Gradle Plugin
        run: npm i -g @versu/plugin-gradle

      - name: Run Versu in Development Mode
        uses: versuhq/versu@v4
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
uses: versuhq/versu@v4  # Correct
uses: versu@v4           # Wrong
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
  actions: write # only with publish-workflow
```

## Next Steps

- [CLI Tool](/tools/cli) - Local versioning
- [Configuration](/guide/config/configuration-file) - Customize behavior

---

Questions? Check [GitHub Discussions](https://github.com/versuhq/versu/discussions) or open an [issue](https://github.com/versuhq/versu/issues).
